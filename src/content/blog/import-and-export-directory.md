---
title: 'Import and Export Directory'
date: 2026-12-23
description: 'Why do the IAT and INT have the same values on disk? What happens to the IAT once our exe is loaded?'
category: reversing
tags: ['windows-internals', 'pe', 'iat', 'eat', 'reversing']
cover: '../../assets/blog/import-and-export-directory/data-directories.png'
coverAlt: 'Export and Import Directory RVAs and sizes of test.dll in CFF Explorer'
draft: false
---

Well in this post im gonna talk about some principles of parsing pe files. Starting with the basics. Parsing IAT and EAT.

What are those? Lets say our exe uses a function from a dll. Our exe is gonna use the Import Address Table (IAT) to call that function. Now on the dll side we have the Export Address Table (EAT).

On EAT we dont usually see it on exes, is more frecuently used on DLLs for example.

Its an important concept that will defenitely help you to understand pe files a little bit more.

First of all, we need to locate the optional header, there you have plenty of information but we are going to focus on the data directory.

Data directory is usually an array of 16 slots, what we are interested on is entry 0 and 1 that are for the Export Directory and Import Directory respectively. In the photo above we are seeing rva and size but how does this look like in the file?

```c
typedef struct _IMAGE_DATA_DIRECTORY {
    DWORD VirtualAddress;
    DWORD Size;
} IMAGE_DATA_DIRECTORY, *PIMAGE_DATA_DIRECTORY;
```

Well, VirtualAddress is the rva. If you look at test.dll we have 0x17130 for the Export Directory and 0x1717C for the Import Directory.

Now we need to separate EAT from IAT.

## Import Address Table

This is pretty well known but basically is the table that our exe is gonna use for external functions that come from dlls.

If you look again at the photo theres also an Import Address Table Directory way below. So why are we looking at entry 1?

Well the VirtualAddress of entry 1 points to an array of `IMAGE_IMPORT_DESCRIPTOR` and each descriptor will represent a DLL.

```c
typedef struct _IMAGE_IMPORT_DESCRIPTOR {
    DWORD OriginalFirstThunk; // points to the INT
    DWORD TimeDateStamp;
    DWORD ForwarderChain;
    DWORD Name;               // RVA of the string with the DLL name
    DWORD FirstThunk;         // RVA of the IAT
} IMAGE_IMPORT_DESCRIPTOR;
```

- Name points to the name of the dll.
- OriginalFirstThunk (OFT) points to the INT (Import Name Table), where we can find the names of the functions if we are importing by name.
- FirstThunk points to the IAT where we are gonna have the addresses of those functions.

Each import descriptor points to its corresponding portion of the IAT and INT through FirstThunk and OriginalFirstThunk, respectively. These portions are typically stored consecutively, with each DLL's array terminated by a NULL entry.

For example, lets say we are importing functions from kernel32, user32 and gdi32. Im skipping the NULL entries here.

```text
          ┌──────────── IAT (one block) ────────────┐
IAT       [k0][k1][k2]  [u0][u1][u2][u3]  [g0][g1]
           └─kernel32┘   └────user32───┘   └gdi32┘
           ▲             ▲                 ▲
           │             │                 │
       FirstThunk    FirstThunk        FirstThunk
       (kernel32)    (user32)          (gdi32)

          ┌────────────── INT block ────────────────┐
INT       [k0][k1][k2]  [u0][u1][u2][u3]  [g0][g1]
           └─kernel32┘   └────user32───┘   └gdi32┘
           ▲             ▲                 ▲
        OFT k32       OFT user32        OFT gdi32
```

Remember INT and IAT are **parallel arrays, same length, same order**. The loader uses the same index `i` for both of them.

- Reads `INT[i]` → gets the thunk → follows `AddressOfData` → gets to `IMAGE_IMPORT_BY_NAME` → gets the name.
- Resolves the name using the hint or searching for it and gets the address.
- **Writes the address in `IAT[i]`.**

```c
typedef struct _IMAGE_THUNK_DATA32 {
    union {
        DWORD ForwarderString;
        DWORD Function;      // address once its resolved in the IAT
        DWORD Ordinal;       // ordinal if the highest bit is set
        DWORD AddressOfData; // RVA of IMAGE_IMPORT_BY_NAME, the usual case
    } u1;
} IMAGE_THUNK_DATA32;
```

Now on disk this looks a little bit different because the addresses we are gonna have on the IAT depend on where the dlls are loaded in our process.

| Field of the `union` | When do we use it? | Where do we see it? |
| --- | --- | --- |
| `AddressOfData` | Import **by name**. Its an RVA that points to an `IMAGE_IMPORT_BY_NAME` struct. | In the **INT** and in the **IAT on disk** before binding. |
| `Ordinal` | Import **by ordinal**. The highest bit (bit 31 on 32 bits) is set and the lower 16 bits have the ordinal. | In the **INT** and in the **IAT on disk** before binding. |
| `Function` | The actual virtual address (VA) of the function in memory. | In the **IAT once its resolved**. |
| `ForwarderString` | RVA of a forwarder string. | We wont be using this field in our example. |

AddressOfData points to IMAGE_IMPORT_BY_NAME.

```c
typedef struct _IMAGE_IMPORT_BY_NAME {
    WORD Hint;
    CHAR Name[1];
} IMAGE_IMPORT_BY_NAME;
```

- **`Name`** is the string itself. The bytes of the name are right there. `"CreateFileW\0"`. It doesnt point to the name, it _is_ the name.
- **`Hint`** is a number (2 bytes). Its a hint of where to start looking for the name in the Export Name Pointer Table of the DLL. It doesnt point to anything, it _is_ the number.

## What happens to the thunk?

Lets take MessageBoxA for example. Im using a 64 bit exe here.

**Before (on disk)**

```text
FirstThunk[i] = [ 0x0000000000001234 ]  // RVA of IMAGE_IMPORT_BY_NAME
```

We read this as `u1.AddressOfData`. If we go to that rva thats where we are gonna find `Hint` and `Name`.

```text
0x00001234 -> [ Hint (2 bytes) ][ "MessageBoxA\0" ... ]   // IMAGE_IMPORT_BY_NAME
```

So **Hint and Name arent inside the thunk**. They are in a separate struct (IMAGE_IMPORT_BY_NAME) that the thunk points to.

**After the loader resolves it**

```text
FirstThunk[i] = [ 0x00007FFB12345678 ]  // actual address of MessageBoxA in this example
```

Now we read it as `u1.Function`. What happened to 0x1234? It got **completely overwritten** by the virtual address of MessageBoxA.

Remember the thunk itself is only 8 bytes or 4 depending if we are on 64 or 32 bits. If you look at the struct again its a union, so all those fields are using the same bytes.

And this is why if you look at the IAT and INT on disk before binding you are gonna see the same rvas in two different places. Both point to the same IMAGE_IMPORT_BY_NAME. Once its resolved the INT still has 0x1234 and the IAT has the address of MessageBoxA.

## Export Directory

Here it has its own structure and its called `IMAGE_EXPORT_DIRECTORY`, learning this is very important and probably part of the fundamentals while learning malware dev and windows internals.

```c
typedef struct _IMAGE_EXPORT_DIRECTORY {
    DWORD   Characteristics;
    DWORD   TimeDateStamp;
    WORD    MajorVersion;
    WORD    MinorVersion;
    DWORD   Name;
    DWORD   Base;
    DWORD   NumberOfFunctions;
    DWORD   NumberOfNames;
    DWORD   AddressOfFunctions;
    DWORD   AddressOfNames;
    DWORD   AddressOfNameOrdinals;
} IMAGE_EXPORT_DIRECTORY, *PIMAGE_EXPORT_DIRECTORY;
```

Well is much simpler than the Import Directory, but the interesting part is in the last 3 fields. AddressOfFunctions points to the EAT.

If we are looking for an exported function by name the order goes like this

```text
AddressOfNames -> AddressOfNameOrdinals -> AddressOfFunctions
```

Both are important, especially in the nexts posts where im gonna explain how this can be used on manual mapping and iterating through the functions of dlls.
