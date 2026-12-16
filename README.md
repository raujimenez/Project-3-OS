# Project 3 for Operating Systems (CSE 3320)
This project was to test our understanding of VBA in the Linux kernel and how they relate to processes. \
This project will print out all page table information about a process. \
It will also display the status of the page table (referenced, dirty, etc) and display permissions and display file location. 

# Structure of file
We provided all modified files made to the linux kernel. These modified files are stored in the source folder.
Additionally I wrote some tests for the system calls that were added in identifying page tables and process memory.

# Target kernel
Linux 2.6.32 (32-bit x86). `patch3` was generated against the pristine 2.6.32
tree (`diff -uNr linux-2.6.32 clean_modified/linux-2.6.32`). For this project,
it adds two system calls and registers them in the syscall table:

| Syscall | Number | Source | What it does |
| --- | --- | --- | --- |
| `virtual_mem(int pid)` | 340 | `source/virtual_mem.c` | Walks the process's `vm_area_struct` list and prints each area's size, permissions (r/w/x) and backing file, plus the total size. |
| `virtual_mem_status(unsigned long v_mem, int pid)` | 341 | `source/virtual_mem_status.c` | Walks the page tables (pgd, pud, pmd, pte) for the address and reports whether the page is present, referenced (`pte_young`) and dirty. |

Output goes to the kernel log (`printk`), so read it with `dmesg`.

# Applying the patch
  - Download a fresh copy of the [2.6.32 linux kernel](https://mirrors.edge.kernel.org/pub/linux/kernel/v2.6/) and extract it
  - From the kernel source root: `patch -p1 --dry-run < /path/to/patch3`, then without `--dry-run`
    (the patch also contains `.config`, generated build files from the author's tree, and leftover files from an earlier lab in `my_source/` — `sys_helloworld.c`, `print_self.c`, `print_other.c`, and editor backup `print_other.c~`, with `sys_helloworld`/`print_self`/`print_other` registered as syscalls 337–339 ahead of 340–341)
  - [Recompile](https://medium.freecodecamp.org/building-and-installing-the-latest-linux-kernel-from-source-6d8df5345980) the kernel and install it
  - Reboot into the new kernel

# Running the tests
The tests are user-space programs that invoke the new syscalls; run them on the patched kernel.

```sh
gcc -o test_part1 tests/test_part1.c
./test_part1            # enter a pid (for example one from `ps`)
dmesg | tail -50

gcc -o test_part2 tests/test_part2.c
./test_part2            # enter a pid, then a decimal virtual address taken from part 1's output
dmesg | tail
```

# Report
The full report is `project3_report.docx` (a PDF version was not generated).
Summary: part 1 finds the `task_struct` with `pid_task(find_vpid(pid), ...)`,
iterates the sorted `mm->mmap` list, derives size from `vm_end - vm_start`,
permissions from `vm_flags`, and file names with `d_path` on `vm_file` (checking
for NULL since not every area is file-backed). Part 2 walks the page table
(remembering to go through the PUD level) and uses `pte_present`, `pte_young`
and `pte_dirty` to report page status.

Note: this is kernel code and the tests need the patched kernel, so none of it
can be built or run on a non-Linux machine.
