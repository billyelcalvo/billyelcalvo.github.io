---
title: 'Intihuatana'
date: 2026-12-01
description: 'The insane-difficulty reversing challenge from CSH CTF (UTEC): beating a TracerPid anti-debug and reversing a self-modifying, SIGTRAP-driven multi-stage binary, using FNV-1a key chaining and modular inverses to recover the flag.'
category: ctf
tags: ['ctf', 'reversing', 'ghidra', 'anti-debug', 'self-modifying-code', 'insane', 'python']
cover: '../../assets/blog/intihuatana/handler.png'
coverAlt: 'Ghidra pseudocode of the SIGTRAP handler that drives the stages'
draft: false
---

This was an insane-difficulty reversing challenge from the CSH CTF, made by UTEC university.

If you look at the file you'll find it's an ELF. First I check whether there's any section out of the ordinary:

```bash
readelf -S
```

![readelf -S output](../../assets/blog/intihuatana/readelf.png)

Everything seems normal. Then I try `strings` and `ltrace`. The program dies the moment you use `ltrace`, and you notice there's a string called `TracerPid`.

![ltrace dropping, with the TracerPid string](../../assets/blog/intihuatana/ltrace-tracerpid.png)

Nothing crazy here, but we've found an anti-debug technique that is apparently very classic in reversing.

## TracerPid

If you're more comfortable with Windows, this is the equivalent of `IsDebuggerPresent`, which is managed by the PEB. Linux exposes its processes on the virtual filesystem `/proc`, where there's a path like `/proc/[pid]/status` that contains a lot of metadata, one of them being `TracerPid`.

You can try to bypass this anti-debug, but it isn't necessary at all. How did I get to that conclusion? You only need to look at Ghidra.

![Ghidra pseudocode checking TracerPid](../../assets/blog/intihuatana/ghidra-tracerpid.png)

Looking at the pseudocode, you find the first thing the code does is check whether the `TracerPid` flag is active or not.

Of course, one of the principles I follow for this kind of challenge is to not try to understand every control flow at the beginning, just to search for interesting functions, addresses and values.

![mmap call in Ghidra](../../assets/blog/intihuatana/mmap.png)

`mmap` is a function capable of reserving dynamic memory. There are some details about its use and why it isn't an allocator like my friend `malloc`, but for the moment we can say they're similar (`malloc` uses it under the hood anyway).

The interesting part is the length: `0x400` is 1024 bytes.

![Reading the first and last 8 bytes](../../assets/blog/intihuatana/read-bounds.png)

Then it looks for any error and reads the first 8 bytes of a memory block and the last 8 bytes of that area. Honestly, I'm now noticing it was pretty obvious this block was very suspicious, given that we just reserved 1024 bytes and this area has the exact same length.

Anyway, it starts reading this area + 8 bytes, and that's stored in our renamed variable `blobAddress`.

Apparently `memsetStarAddress` was a variable name I changed but I don't remember exactly why, so we'll ignore that and treat it as a random variable.

![The copy loop filling the reserved area](../../assets/blog/intihuatana/copy-loop.png)

So this random variable was assigned to the space we reserved earlier plus eight bytes, and in this loop it's copying everything there.

![The sigaction setup](../../assets/blog/intihuatana/sigaction.png)

Now this part of the code is where the meat is. We can see a `SegAction`, and if we look at the variables:

![The sigaction struct variables](../../assets/blog/intihuatana/sigaction-struct.png)

It's a `sigaction` struct. I didn't know what that was; I'd read about `SIGINT`, the signal when you do Ctrl+C, but nothing further than that.

Well, a signal is more like error handling: you can configure a handler function for each time a signal occurs.

```c
struct sigaction {
    void     (*sa_handler)(int);
    void     (*sa_sigaction)(int, siginfo_t *, void *);
    sigset_t   sa_mask;
    int        sa_flags;
    void     (*sa_restorer)(void); // Obsolete; not for application use
};
```

So the first thing is that `sa_mask` is emptied, then a function is assigned as a handler, and finally a flag is added to the struct. The `sigaction` function will "register" our handler.

```c
sigaction(int signum, const struct sigaction *act, struct sigaction *oldact);
```

| Code | Signal Name | Default Action | Description |
|---|---|---|---|
| **1** | `SIGHUP` | Terminate | Hangup detected on controlling terminal or death of controlling process. |
| **2** | `SIGINT` | Terminate | Interrupt from keyboard (`Ctrl + C`). |
| **3** | `SIGQUIT` | Core Dump | Quit from keyboard (`Ctrl + \`). |
| **4** | `SIGILL` | Core Dump | Illegal or malformed instruction. |
| **5** | `SIGTRAP` | Core Dump | Trace or breakpoint trap (used by debuggers). |
| **6** | `SIGABRT` / `SIGIOT` | Core Dump | Abort signal triggered by `abort()`. |
| **7** | `SIGBUS` | Core Dump | Bus error (misaligned or invalid physical memory access). |
| **8** | `SIGFPE` | Core Dump | Floating-point exception or arithmetic error (such as division by zero). |
| **9** | `SIGKILL` | Terminate | Forced kill signal (**cannot be caught, blocked, or ignored**). |
| **10** | `SIGUSR1` | Terminate | User-defined signal 1. |

The `signum` in this case is 5. `SIGTRAP` is apparently quite similar to an error-handling method, as I said before.

To be clearer, I'm going to explain the definition and the basic fundamentals of `SIGTRAP`.

Signals are managed by the OS and can be executed at any point in the code by it.

Right now we know that `sa_mask` is empty, the function `FUN_001012f4` will be executed wherever the signal is emitted, the flags assigned are `0x40000004`, and the signal that will use this information is `SIGTRAP`, which fires whenever a debugger is attached to our process.

Of course, we're going to inspect what's happening in the handler function.

## The handler function

There's a lot of theory here. I'll try my best to give the simple explanation.

First we need to decompose `sa_flags`, which works bit by bit.

```text
0x40000004

In binary looks like:

0100 ... ... 0100
```

So this flag has bits 2 and 30 active.

- **Bit 0 (`0x00000001` / `1 << 0`)** is `SA_NOCLDSTOP`.
- **Bit 1 (`0x00000002` / `1 << 1`)** is `SA_NOCLDWAIT`.
- **Bit 2 (`0x00000004` / `1 << 2`)** is `SA_SIGINFO`.

Now we understand that `SA_SIGINFO` is the active flag (I won't explain the other one because it isn't necessary yet). By default, the handler just receives one parameter, which is `signum`. But with this flag active, that's going to change.

```c
void handler(int signum, siginfo_t *info, void *ucontext);
```

Our handler function will receive 3 arguments.

![The handler function in Ghidra](../../assets/blog/intihuatana/handler.png)

Welcome to our handler function! This part of the code is our main difficulty right now. For this function you need to rename and understand some pieces of data that were used in main.

The first interesting part is when we see `uVar2` storing our base address plus `param_3 + 0xa8`. We know `param_3` is a pointer to different variables, so what exactly is this sum reaching?

```text
Linux (x86_64): offset 0xa8 inside ucontext_t corresponds directly to RIP, the
instruction pointer. Reading `ucontext + 0xa8` retrieves the exact memory address
of the instruction right after the trap occurred.
```

What does that mean? You need to remember that we're in a handler function right now, and it will only run when the interruption we added with `sigaction` fires. So we can say that at some moment the interruption will be forced at some point, and our address will store the exact address of when that interruption occurs.

But what's more suspicious is that if it's zero, it adds 127 bytes. And not only that:

```c
if( 0x3ff < uVar2)
```

In decimal that's `1023`, the same amount we reserved with `mmap`.

![The uVar5 != 7 conditional](../../assets/blog/intihuatana/stage-check.png)

Moreover, `uVar5` has a conditional that needs to be different from 7. This could be a coincidence, but now we clarify what's happening in the `mmap` space. It looks like the code is copying data there and then deobfuscating it.

```text
1024 / 128 = 8
```

We can say the 1024 bytes are divided into blocks of 128, so we end up with 8 stages of code. Why not 7? Because the first block is already in main.

![After sigaction, the FUN_00101260 call](../../assets/blog/intihuatana/stage-call.png)

Right after the `sigaction` function we can see a zero and a bunch of hex numbers being sent to `FUN_00101260`, which executes `mmapAddress` with one argument: the input.

![The XOR with the key](../../assets/blog/intihuatana/xor-key.png)

It's not very complicated to understand this, so I'll explain it fast and simple. `param_2` is our key, and `local_14` saves it byte by byte, so we have:

```text
0xc5481337
on local_14 : [ 0x37 , 0x13, 0x48, 0xc5 ]
```

And then the obfuscation part saves 128 bytes, so we confirm our hypothesis: it's saving it into the area reserved with `mmap`, according to the stage passed through the first parameter.

```text
byte_obfuscated xor key[i % 4]
```

It's just a XOR with the key. Now that we have every piece unlocked (meaning we've already understood the code), I'm going to start using Python to see what we have in the first stage, because we already have the first key. Then we need the full review of the handler function, which is probably called after the first stage.

```python
with open('intihuatana', 'rb') as f:
   data = f.read()

offset = 0x20e0
key = 0xc5481337

ks = key.to_bytes(4, 'little')
blob = data[offset:offset + 1024]

stage = bytearray(blob[:128])

for i in range(len(stage)):
   stage[i] = stage[i] ^ ks[i % 4]

stage = bytes(stage)
print(f"[+] Primeros 8 bytes : {stage[:8].hex(" ")}")
print(f"[+] Ultimos 8 bytes : {stage[-8:].hex(" ")}")
```

To get the offset you need to understand concepts like RVA and VA, but I'm going to explain that in another post. Basically you see where your data is, in this case in the `.rodata` section, and you can see the offset of that with `readelf -S`, then look for the offset of the data taking that section as a base.

![rodata offset with readelf](../../assets/blog/intihuatana/rodata-offset.png)

You'd see something like this. We know this is assembly code. How do we know that? Because the program executes that part as code. So this is likely opcodes.

Now we need a way to read it, so writing everything to a file will be good for `objdump` to read.

```python
open('stage0.bin','wb').write(stage)
```

And then we run the following command:

```bash
objdump -D -b binary -m i386:x86-64 -M intel stage0.bin
```

Now we can actually read what's going on.

![objdump of stage0](../../assets/blog/intihuatana/objdump-stage0.png)

Our job is to understand this. In my case I know how to read assembly, but even if you do, the best way is to read it as pseudocode, so I grab a notepad and start writing:

```text
constant[10] = [b7, 95, 4a, 95 ,18, 29 ,99, 7a ,e3, f9]
index = 0
var2 = 0x3b

while(index < 10){

var1 = (byte)*(input_bytes + index) ^ var2
var1 *= 0x35

rol var1,index + 1

var1 += 0x41
var1 ^= 0x6

var2 = var1


if(var1 != constant[index]){
    mov    BYTE PTR [rdi+0x50],0x1
    int3
}
index++

}
	int3
```

Looking at it clearly to get the correct `int3`, we need to enter an input that fulfills all the conditions.

Now we need to remember some things. For obfuscating the code it uses a key, and for deobfuscating it uses our input.

First, the program deobfuscates the code with `KEY0`, which is hardcoded. Then it uses `sigaction` to set a handler whenever `SIGTRAP` is called, and after that, when the first stage executes and finishes correctly, it calls the handler function, which will call itself as a chain, one by one, until the program finishes.

We're missing the last part of our handler, which will finish that part of the code.

![The last part of the handler](../../assets/blog/intihuatana/handler-chain.png)

The first call to `FUN_00101260` obfuscates the previous one, so if you try to debug this dynamically you'll never find the stages in cleartext. It looks like a coincidence, but it's exactly 10 bytes from the input, the same amount compared in our first-stage code. Then it does a byte-by-byte operation, storing each one in the `sus` variable and using the result for the next iteration.

Then it saves the result next to `KEY0` and deobfuscates the next stage with that key. After that, it sets RIP to the start of the next stage and gives the input address as an argument in RDI (`param_3 + 0x68`).

Now that we know what the first stage does, we need to get the input that fulfills all the conditions. The idea is simple: we already have the result (`constant`), so we just need to do every operation backwards, starting from the last one and going up.

Most of them are easy to reverse:

- `xor` is undone with the same `xor`
- `+ 0x41` is undone with `- 0x41`
- `rol` is undone with `ror` (same number of bits)

But the multiplication is the tricky part. My first idea was to just divide by `0x35`, and it didn't work at all. To understand why, we need to remember all of this is happening on `al`, so it's only 1 byte. A byte can only hold values from 0 to 255, so when a number gets bigger the CPU just cuts the extra part and keeps the rest. That's basically doing `% 256` (or `& 0xff`).

So for example, if our input is 10:

```text
10 * 0x35 = 530
530 = 2 * 256 + 18   -> only 18 stays on al
```

When we try to go back, we only have the 18. If we divide `18 // 0x35` we get 0, not 10, because the 2 times it "wrapped around" are lost. And this isn't a rare case: every printable character is 32 or more, so every byte of the flag wraps around.

This is where the **modular inverse** comes in. Instead of dividing, we look for a number that, multiplied by `0x35`, gives 1 inside the byte:

```text
0x35 * x ≡ 1 (mod 256)
```

If multiplying by `0x35` and then by `x` is the same as multiplying by 1, then multiplying by `x` undoes the first one. And it doesn't matter how many times it wrapped around, because all that extra part is a multiple of 256 and the byte throws it away anyway.

To make it easier to see, think only about the last digit of a number (that's mod 10). If you multiply by 3, the numbers just get shuffled:

```text
input  | 1 2 3 4 5 6 7 8 9
output | 3 6 9 2 5 8 1 4 7
```

Every output appears only once, so we can go back. And `3 * 7 = 21` ends in 1, so multiplying by 7 reads that table backwards:

```text
4 * 3 = 12 -> 2
2 * 7 = 14 -> 4   back to the original
```

On our stage it's the same thing but with 256. For `0x35` the inverse is `0x1d` (29):

```text
53 * 29 = 1537 = 6 * 256 + 1   -> 1 on the byte
```

You can find it with brute force since there are only 256 options, or with Python `pow(0x35, -1, 256)`. One important thing: this only works if the multiplier is **odd**. With an even number, two different inputs can give the same output, so there's no way to know which one was the original.

And this isn't something only for this challenge. It happens with every number that has a limit from its size: 8 bits wrap at 256, 16 bits at 65536, 32 bits at 2^32, and so on. That's also why the FNV-1a in the handler uses `& 0xFFFFFFFF`. So every time you see a multiplication by a constant on a fixed-size register and you need to reverse it, don't divide, look for the modular inverse.

Also remember that `var2` takes the value after all the operations, so on each iteration `prev` is the previous `constant`, not the input we recovered.

```python
constant = [0xb7, 0x95, 0x4a, 0x95, 0x18, 0x29, 0x99, 0x7a, 0xe3, 0xf9]
prev = 0x3b
resultado = []

def ror(value: int, shift: int, bits: int = 8) -> int:
  shift %= bits
  mask = (1 << bits) - 1
  value &= mask
  return ((value >> shift) | (value << (bits - shift))) & mask

for index in range(10):
    var1 = constant[index]
    var1 ^= 0x6
    var1 = (var1 - 0x41) & 0xff
    var1 = ror(var1, index + 1, 8)
    var1 = (var1 * 0x1d) & 0xff
    var1 ^= prev

    prev = constant[index]

    resultado.append(var1)

print(bytes(resultado))
```

```text
b'csh{c7e600'
```

And now we have the first 10 bytes of the flag, which are also what we need to get the key for the next stage.

For this we only need to look at the handler function, where we'll find the FNV-1a algorithm.

```python
def getKey(secret) -> int:
  seed = 0x811c9dc5
  number = 0x1000193

  for i in range(10):
    seed = (seed ^ secret[i]) * number
    seed = seed & 0xffffffff
  return seed
```

This gives us the next key, and with the same script we XOR the next stage to get the opcodes and then read it with `objdump`.

![objdump of the next stage](../../assets/blog/intihuatana/objdump-next.png)

So practically all the stages do the same operations; the only difference is the numbers. That means what we really need are the offsets of those numbers.

Now that we know how the stages are built, this part isn't too difficult. We just need to look at the `objdump` output and see where each number is inside the stage:

```text
first xor (iv)  -> byte 2
imul            -> byte 20
rol             -> doesn't use a constant, it rotates by index + 1
add             -> byte 28
second xor      -> byte 30
constant table  -> byte 0x3e (62), 10 bytes
```

And here we are, we have everything to solve this.

Just so you know, I wrote the whole script without using AI, for the sake of practice.

```python
def ror(value: int, shift: int, bits: int = 32) -> int:
  shift %= bits
  mask = (1 << bits) - 1
  value &= mask
  return ((value >> shift) | (value << (bits - shift))) & mask

def getKey(secret) -> int:
  seed = 0x811c9dc5
  number = 0x1000193

  for i in range(10):
    seed = (seed ^ secret[i]) * number
    seed = seed & 0xffffffff
  return seed

def getFlag(constant, xor_var1,imul_var,add_var,xor_var2) -> bytes:
  result = []
  rev = 0
  for i in range(256):
     rev = (imul_var * i) % 256
     if rev == 1:
        rev = i
        break

  for index in range(10):
      var1 = constant[index]
      var1 ^= xor_var2
      var1 -= add_var
      var1 = ror(var1, index + 1, 8)
      var1 = (var1 * rev) & 0xff
      var1 ^= xor_var1

      xor_var1 = constant[index]

      result.append(var1)

  return bytes(result)

raw = open('./intihuatana','rb').read()
blob = raw[0x20e0 : 0x20e0 + 1024]

index = 0

key = 0xc5481337

res = []
while index < 7:
   ks = key.to_bytes(4, 'little')
   blob = bytearray(blob)

   data = blob[128*index:128*(index + 1)]

   for i in range(128):
      data[i] ^= ks[i % 4]
   constant = data[0x3e: 0x3e + 10]

   xor_var1 = data[2]
   imul_var = data[20]
   add_var = data[28]
   xor_var2 = data[30]

   flag = getFlag(constant, xor_var1,imul_var,add_var,xor_var2)
   key = getKey(flag)

   res.append(flag)
   print(f"flag : {flag}, key : {hex(key)}")

   index += 1
print(b"".join([i for i in res]))
```

That's everything from me. My next post will probably be about the FLARE-On Christmas 2026.

![Teaser for the next post](../../assets/blog/intihuatana/flare-teaser.png)
