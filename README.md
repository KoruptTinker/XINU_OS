# XINU OS with Demand Paging

This repository contains a compact, 32-bit version of XINU for x86. Its main
feature is a virtual-memory system that supports demand paging, backing-store
management, shared memory mappings, and private heaps for virtual processes.

Demand paging lets a process use a large virtual address space without keeping
all of its pages in physical memory at once. XINU loads a page into a physical
frame when the process first accesses it. Pages that are not currently in RAM
are kept in a reserved area of memory that acts like a disk-based swap store.
This XINU version has no file system, so the backing stores are simulated with
physical memory.

## Main features

- **Virtual memory mappings:** `xmmap()` maps a range of a backing store into a
  process. Multiple processes can map the same store and share its contents.
  `xmunmap()` removes a process's mapping.
- **Private virtual heaps:** `vcreate()` creates a process with its own virtual
  heap. `vgetmem()` allocates blocks from that heap, and `vfreemem()` returns
  them. The regular `create()` call still creates a process without a private
  virtual heap. `getmem()` and `freemem()` continue to use the kernel heap.
- **Page-fault handling:** The page-fault handler checks whether the address is
  mapped. If it is, XINU brings the needed page into RAM. An access to an
  unmapped address is treated as an error and the process is stopped.
- **Page replacement:** When all page frames are in use, XINU chooses a page to
  remove. Dirty pages are written back to their backing store so their contents
  are preserved.
- **Per-process address spaces:** Each process has paging data that describes
  its own virtual memory. XINU switches that address space when it switches
  processes.

## Demand paging in simple terms

Memory is divided into small, equal-sized pieces called **pages**. A page is
4,096 bytes (4 KiB). Physical memory is divided into same-sized pieces called
**frames**. A virtual page can be in a frame while it is being used, or in a
backing store while it is not in RAM.

The virtual address seen by a process does not have to match the physical
location of its data. XINU keeps page tables to translate between the two. A
page directory points to page tables, and page tables point to frames. Page
tables are created when needed, so unused parts of a process's address space do
not take up frame space.

When a process accesses a page that is not in RAM, the CPU raises a page fault.
The assembly interrupt handler in [`paging/pfintr.S`](paging/pfintr.S) passes
the work to the C handler in [`paging/pfint.c`](paging/pfint.c). The handler
checks the process's mappings, finds the right backing-store page, allocates a
frame, and loads the page. The process can then continue using the address.

If the address is not covered by a valid mapping or virtual heap, it is an
illegal access. XINU reports the fault and stops the process. This prevents a
process from accessing memory that was never assigned to it.

## Memory and backing stores

The system models 16 MiB of physical memory. Each row below shows which page
numbers are used for each part of the system:

| Physical pages | Use |
| --- | --- |
| 0–24 | XINU program image |
| 25–159 | Kernel memory |
| 160–405 | Reserved memory hole |
| 406–1023 | Regular physical heap used by kernel memory calls |
| 1024–2047 | 1,024 frames for page directories, page tables, and virtual pages |
| 2048–4095 | Eight backing stores |
| 4096 and above | Virtual address space used for mapped pages and virtual heaps |

Each backing store holds 256 pages, or 1 MiB. The stores occupy the final 8 MiB
of the 16 MiB physical-memory area:

| Store ID | Physical address range |
| --- | --- |
| 0 | `0x00800000`–`0x008fffff` |
| 1 | `0x00900000`–`0x009fffff` |
| 2 | `0x00a00000`–`0x00afffff` |
| 3 | `0x00b00000`–`0x00bfffff` |
| 4 | `0x00c00000`–`0x00cfffff` |
| 5 | `0x00d00000`–`0x00dfffff` |
| 6 | `0x00e00000`–`0x00efffff` |
| 7 | `0x00f00000`–`0x00ffffff` |

The kernel accesses these stores through `read_bs()` and `write_bs()`, which
copy one page at a time. Paging code keeps track of which process and virtual
page belong to each mapping. The backing-store table declarations are in
[`h/paging.h`](h/paging.h), and the table is managed by
[`paging/bsm.c`](paging/bsm.c).

The frame table, also called the inverted page table, records which process and
virtual page are held in each frame. It also tracks whether a frame contains a
page, page table, or page directory. This lets the kernel find a page's owner
without searching every process's page tables. Frame management is handled in
[`paging/frame.c`](paging/frame.c).

## Page replacement

The frame manager uses **Second-Chance** replacement. Page frames are kept in a
circular queue. When it needs a frame, XINU checks the page at the front of the
queue:

1. If the page's access bit is clear, that page can be replaced.
2. If the access bit is set, XINU clears it and gives the page another chance.
3. XINU continues through the queue until it finds a page that has not been
   accessed since its bit was last cleared.

If the selected page is dirty, XINU writes it to its backing store before
reusing the frame. The replacement code can print the replaced frame number
when page-replacement debugging is enabled.

An **Aging** policy is another way to choose a page. It keeps a short history
of page use and favors pages that have been used less recently. The `AGING`
policy value is defined in [`h/paging.h`](h/paging.h), but the checked-in frame
allocator does not have a runtime Aging path. Second-Chance is the implemented
policy, and the system selects `SC` at startup in
[`sys/initialize.c`](sys/initialize.c).

## Paging calls

| Call | Purpose |
| --- | --- |
| `xmmap(virtpage, source, npages)` | Map up to 256 pages from a backing store at a virtual page. The mapping must not overlap XINU's first 16 MiB. |
| `xmunmap(virtpage)` | Remove the caller's mapping that contains the given virtual page. Other processes' mappings are kept. |
| `vcreate(procaddr, ssize, hsize, priority, name, nargs, args)` | Create a process with a private virtual heap of `hsize` pages. |
| `vgetmem(nbytes)` | Allocate `nbytes` from the current process's private virtual heap. |
| `vfreemem(block, size)` | Return a block to the current process's virtual heap. |
| `read_bs(dst, bs_id, page)` | Copy one 4 KiB page from a backing store into memory. |
| `write_bs(src, bs_id, page)` | Copy one 4 KiB page from memory into a backing store. |
| `enable_pr_debug()` / `disable_pr_debug()` | Turn page-replacement frame-number logging on or off. |

`xmmap()` is useful for shared data: two processes can map the same backing
store and access the same stored pages through different virtual addresses.
`vcreate()` is for a process that needs its own heap. The private heap is
separate from the regular kernel heap used by `getmem()`.

## What happens during startup and process changes

At startup, XINU initializes the frame and backing-store tables, creates global
page tables for the first 16 MiB, and creates a page directory for the null
process. It installs the page-fault handler and then enables paging. These steps
are in [`sys/initialize.c`](sys/initialize.c).

When XINU switches processes, it loads the next process's page-directory
address into the processor's page-directory register. When a virtual process
ends, XINU releases its page frames and page tables, removes its mappings, and
releases the backing store reserved for its private heap.

## Example and sample output

[`misc/testmain.c`](misc/testmain.c) shows example uses of the paging calls. It
maps pages from a backing store, writes and reads values from those pages, and
creates a process that allocates and frees memory from a private virtual heap.
The expected example output is in [`misc/testmain.output`](misc/testmain.output).

## Project layout

- `paging/` contains page-fault handling, frame management, backing-store
  access, virtual mappings, and virtual-heap calls.
- `sys/` contains the kernel, including startup, process management, memory
  setup, and context switching.
- `h/` contains shared kernel and paging headers.
- `com/`, `tty/`, and `mon/` contain communication, terminal, and monitor
  support.
- `lib/libxc/` contains the small runtime library used by XINU.
- `compile/` contains the build files, and `config/` contains the configuration
  tool.
- `misc/` contains sample programs and example output.

## Build and run

The build targets 32-bit x86. From the repository root, enter `compile/` and
build the kernel:

```sh
cd compile
make
```

The build creates `compile/xinu.elf`. To run it in QEMU, from the `compile/`
directory use:

```sh
make run
```

The build uses GCC, the GNU assembler, and the GNU linker. Running the kernel
requires `qemu-system-i386`. Because this project targets an older 32-bit XINU
environment, a modern toolchain may need additional setup.
