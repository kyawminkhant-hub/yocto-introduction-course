## Toolchain

```bash
aarch64-linux-gcc --version
aarch64-linux-gcc.br_real (toolchains.bootlin.com 2026.08-1) 15.3.0
Copyright (C) 2025 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

## Build Commands

```bash
make clean
make CROSS_COMPILE=aarch64-linux-
```

## Runtime Dynamic Loader

I chose `$ORIGIN`**-based RUNPATH** because it allows the executable to locate its shared library relative to its own location. The executable and shared library can be copied to another machine without changing any absolute paths.

## Run it on ARM64 hardware

Target board: Raspberry Pi Zero 2W

```bash
./hello 
Hello from a shared library!
```

## Problems and Observations

No compilation, linking, or runtime errors occurred.

## Q&A

❓ Which compiler option produces position-independent code, and why is it used for shared-library objects?

💬 The compiler option is `-fPIC` (Position Independent Code). `-fPIC` makes object code suitable for shared libraries that can be loaded at different memory addresses.


❓ Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

💬 Because cross-compilation generates machine code for a different target architecture, not necessarily the architecture of the Linux PC doing the compilation.


❓Use your cross-toolchain's ELF tools to answer these questions:

- Which `NEEDED` entry in `hello` records its dependency on your library?

```bash
aarch64-linux-readelf -d hello | grep NEEDED
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```


- Where is `print_message` undefined, and where is it defined?

**Undefined** in executable `hello` which references `print_message` but does not contain its implementation.

```bash
aarch64-linux-readelf -s hello | grep -E "print_message"
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    75: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
```

**Defined** in `libmessage.so`.

```bash
aarch64-linux-readelf -s libmessage.so | grep -E "print_message"
     8: 00000000000005c4    32 FUNC    GLOBAL DEFAULT   11 print_message
    63: 00000000000005c4    32 FUNC    GLOBAL DEFAULT   11 print_message
```


- Which library supplies the C output routine used by `message.c`?

```bash
aarch64-linux-readelf -d libmessage.so | grep NEEDED
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```


- How will the **runtime dynamic loader** find `libmessage.so` after the two files are copied to another machine?

💬 The runtime dynamic loader finds `libmessage.so` using the `$ORIGIN` **runtime search path (RUNPATH)** embedded in the executable. The dynamic loader expands `$ORIGIN` to the directory containing the executable and searches there for `libmessage.so`.
