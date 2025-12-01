# XINU_OS

This repository contains a compact, 32-bit Xinu operating system with a demand-paging subsystem. The paging code is part of the kernel, so the tree also includes the process, interrupt, memory, and device support it works with.

## Project layout

- `paging/` contains the virtual-memory code, including page-fault handling, frame management, backing-store access, mappings, and virtual-heap calls.
- `sys/` and `h/` hold the kernel routines and shared headers.
- `com/`, `tty/`, and `mon/` contain communication, terminal, and monitor support.
- `lib/libxc/` provides the small runtime library used by the system.
- `compile/` contains the build files, while `config/` contains the configuration tool.
- `misc/` has sample programs and example output.

## Build and run

The Makefile targets 32-bit x86. From the repository root, build the kernel with:

```sh
cd compile
make
```

This produces `compile/xinu.elf`. If `qemu-system-i386` is installed, you can start it with:

```sh
make run
```

The project uses GCC and the GNU assembler and linker. Since it targets an older 32-bit Xinu environment, building with a newer toolchain may require some setup.
