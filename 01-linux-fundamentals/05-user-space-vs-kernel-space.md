# Chapter 5: User Space vs Kernel Space

## Overview

Linux enforces a strict separation between **user space** (where applications run) and **kernel space** (where the kernel runs). This separation provides memory protection, security, and system stability. Understanding this boundary is fundamental to understanding how Linux works.

---

## The Protection Rings

Modern CPUs provide hardware-enforced privilege levels. On x86/x86_64, these are called **rings**:

```
┌─────────────────────────────────────────────────────┐
│                    Ring 0 (Kernel)                    │
│                                                      │
│   ┌──────────────────────────────────────────────┐  │
│   │              Ring 1 (unused)                  │  │
│   │                                               │  │
│   │   ┌────────────────────────────────────────┐  │  │
│   │   │          Ring 2 (unused)               │  │  │
│   │   │                                        │  │  │
│   │   │   ┌────────────────────────────────┐   │  │  │
│   │   │   │       Ring 3 (User)            │   │  │  │
│   │   │   │                                │   │  │  │
│   │   │   │   Applications, Libraries,     │   │  │  │
│   │   │   │   Shell, System Utilities      │   │  │  │
│   │   │   │                                │   │  │  │
│   │   │   └────────────────────────────────┘   │  │  │
│   │   └────────────────────────────────────────┘  │  │
│   └──────────────────────────────────────────────┘  │
│                                                      │
│   Kernel, Drivers, Interrupt Handlers                │
└─────────────────────────────────────────────────────┘
```

**Note:** Linux only uses **Ring 0** and **Ring 3**. Rings 1 and 2 exist in the x86 architecture but are unused.

---

## Why Separation Exists

### 1. Stability

```
Without Protection:              With Protection:

User program writes              User program writes
to address 0x0000                to address 0x0000
       │                              │
       ▼                              ▼
  Kernel crash!                  Segmentation fault
  System halts                   (process killed, kernel survives)
```

### 2. Security

User programs cannot:
- Read other processes' memory
- Access hardware directly
- Modify kernel data structures
- Bypass file permissions

### 3. Multiplexing

Multiple programs share the CPU and memory safely:

```
┌────────────────────────────────────────────────┐
│                 Kernel Space                    │
│                                                 │
│  Manages all resources fairly                   │
│                                                 │
└──────────────┬──────────────┬──────────────────┘
               │              │
    ┌──────────▼───┐  ┌──────▼────────┐  ┌──────▼──────┐
    │  Process A   │  │  Process B    │  │  Process C  │
    │  (Firefox)   │  │  (Vim)        │  │  (Python)   │
    │              │  │               │  │             │
    │ Virtual      │  │ Virtual       │  │ Virtual     │
    │ Address      │  │ Address       │  │ Address     │
    │ Space 1      │  │ Space 2       │  │ Space 3     │
    └──────────────┘  └───────────────┘  └─────────────┘
```

---

## Memory Layout Comparison

### Kernel Space Memory

```
0xFFFFFFFFFFFFFFFF ┌─────────────────────────────┐
                   │                             │
                   │      Kernel Space           │
                   │   (same across all procs)   │
                   │                             │
                   │  ┌───────────────────────┐  │
                   │  │ Kernel code (.text)   │  │
                   │  │ Kernel data (.data)   │  │
                   │  │ Kernel BSS (.bss)     │  │
                   │  │ Page tables           │  │
                   │  │ Slab allocator        │  │
                   │  │ Network buffers       │  │
                   │  └───────────────────────┘  │
                   │                             │
0xFFFF888000000000 ├─────────────────────────────┤
                   │      (kernel direct map)    │
0xFFFF888000000000 └─────────────────────────────┘
```

### User Space Memory (per-process)

```
┌─────────────────────────────────────────┐
│     Process A Virtual Address Space      │
│                                          │
│  0x00007FFF ┌───────────────────────┐   │
│             │     Stack ↓           │   │
│             │  (local variables,    │   │
│             │   function frames)    │   │
│             ├───────────────────────┤   │
│             │           ↓           │   │
│             │     (grows down)      │   │
│             │           │           │   │
│             │     ─ ─ ─ ─ ─ ─ ─     │   │
│             │           │           │   │
│             │     (grows up)        │   │
│             │           ↑           │   │
│             ├───────────────────────┤   │
│             │     Heap ↑            │   │
│             │  (malloc/new)         │   │
│             ├───────────────────────┤   │
│             │  mmap regions         │   │
│             │  (shared libraries,   │   │
│             │   shared memory)      │   │
│             ├───────────────────────┤   │
│             │  .bss (uninitialized) │   │
│             ├───────────────────────┤   │
│             │  .data (initialized)  │   │
│             ├───────────────────────┤   │
│             │  .text (code)         │   │
│  0x00000000 └───────────────────────┘   │
└─────────────────────────────────────────┘

Each process has its OWN virtual address space.
The kernel maps its pages into every process at the top.
```

---

## System Call Mechanism

### How a System Call Works

```
        USER SPACE                          KERNEL SPACE
     ┌────────────────┐                ┌──────────────────┐
     │                │                │                   │
     │  C library     │                │                   │
     │  call:         │                │                   │
     │  read(fd,      │                │                   │
     │    buf, count) │                │                   │
     │       │        │                │                   │
     │       ▼        │                │                   │
     │  syscall       │                │                   │
     │  wrapper:      │                │                   │
     │  mov rax, 0    │   ──────────▶  │  CPU switches     │
     │  mov rdi, fd   │   trap to      │  to Ring 0        │
     │  mov rsi, buf  │   kernel       │  Saves user       │
     │  mov rdx, cnt  │                │  registers        │
     │  syscall       │                │       │           │
     │                │                │       ▼           │
     │                │                │  sys_call_table   │
     │                │                │  [rax=0] →        │
     │                │                │  sys_read()       │
     │                │                │       │           │
     │                │                │       ▼           │
     │                │                │  Executes kernel  │
     │                │                │  code with full   │
     │                │                │  privilege        │
     │                │                │       │           │
     │  ◀─────────────│────────────────│  Return value    │
     │  (rax = bytes │   return to    │  in rax           │
     │   read or      │   Ring 3       │                   │
     │   -errno)      │                │                   │
     └────────────────┘                └──────────────────┘
```

### Common System Calls

| Syscall | Purpose | User-Space Wrapper |
|---------|---------|-------------------|
| `read(fd, buf, count)` | Read from file descriptor | `read()` in glibc |
| `write(fd, buf, count)` | Write to file descriptor | `write()` in glibc |
| `open(path, flags, mode)` | Open a file | `open()` in glibc |
| `close(fd)` | Close a file descriptor | `close()` in glibc |
| `fork()` | Create child process | `fork()` in glibc |
| `execve(path, argv, envp)` | Replace process image | `exec()` family |
| `mmap(addr, len, prot, flags, fd, off)` | Map memory/files | `mmap()` in glibc |
| `socket(domain, type, proto)` | Create network socket | `socket()` in glibc |
| `ioctl(fd, request, arg)` | Device-specific operations | `ioctl()` in glibc |
| `prctl(option, ...)` | Process control | `prctl()` in glibc |

---

## Context Switching

When the kernel switches from one process to another, it must save and restore CPU state:

```
Process A Running          Context Switch          Process B Running
─────────────────    ─────────────────────────    ──────────────────
                     1. Timer interrupt fires
                     2. Save Process A state:
                        - General registers
                        - Instruction pointer (RIP)
                        - Stack pointer (RSP)
                        - FPU/SSE state
                        - Page tables
                     3. Choose Process B (scheduler)
                     4. Restore Process B state:
                        - Load registers
                        - Load page tables
                        - TLB flush (if needed)
                     5. Resume Process B
```

### Overhead

| Operation | Approximate Cost |
|-----------|-----------------|
| User → Kernel transition | ~100-200 ns |
| Context switch (same process) | ~1-3 μs |
| Context switch (different process) | ~3-10 μs |
| TLB flush + refill | ~5-20 μs |

This is why:
- **Thread pools** reduce context switching
- **Batching syscalls** (e.g., `readv()`) reduces transitions
- **Lock contention** in kernel is expensive

---

## What Runs Where

### User Space (Ring 3)

| Component | Examples |
|-----------|----------|
| Applications | Firefox, Vim, Docker, Python |
| Shell | Bash, Zsh, Fish |
| Libraries | glibc, libssl, libstdc++ |
| System utilities | `ls`, `cp`, `grep`, `systemctl` |
| Package managers | `apt`, `dnf`, `pacman` |
| Desktop environment | GNOME, KDE, XFCE |
| Window manager | i3, sway, Mutter |
| Display server | X11, Wayland |

### Kernel Space (Ring 0)

| Component | Examples |
|-----------|----------|
| Process scheduler | CFS, EEVDF (6.6+) |
| Memory manager | Page allocator, OOM killer |
| Filesystem drivers | ext4, btrfs, xfs, ntfs3 |
| Network stack | TCP/IP, Netfilter, XDP |
| Device drivers | GPU, NIC, USB, NVMe |
| Security modules | SELinux, AppArmor, seccomp |
| Virtualization | KVM, virtio |
| Containers | Namespaces, cgroups |

### Boundary Cases

Some components operate in both spaces:

```
┌──────────────────────────────────────────────────────┐
│                     User Space                        │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │              /dev/null                           │ │
│  │         (user accesses device)                   │ │
│  └──────────────────────┬──────────────────────────┘ │
│                         │ open("/dev/null")           │
├─────────────────────────┼─────────────────────────────┤
│                         ▼                             │
│  ┌─────────────────────────────────────────────────┐ │
│  │              Kernel Space                        │ │
│  │                                                   │ │
│  │  VFS → Character device driver → /dev/null       │ │
│  │                                                   │ │
│  │  Driver runs in kernel but is triggered          │ │
│  │  by user-space file operations                   │ │
│  └─────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

---

## /proc and /sys: Kernel Exposed to User Space

The kernel exposes internal state through **virtual filesystems**:

```bash
# Process information (kernel → user)
cat /proc/self/maps          # memory mapping of current process
cat /proc/1/status           # status of init process
cat /proc/cpuinfo            # CPU information
cat /proc/meminfo            # memory statistics

# Kernel parameters (user → kernel via sysctl)
sysctl net.ipv4.ip_forward   # read kernel parameter
sysctl -w net.ipv4.ip_forward=1  # write kernel parameter

# Hardware/driver info
ls /sys/class/net/           # network interfaces
cat /sys/block/nvme0n1/size   # disk size
```

---

## Security Implications

### Capability-Based Security

Instead of root/non-root, Linux uses **capabilities**:

```bash
# View capabilities of a process
capsh --print

# Common capabilities
CAP_NET_RAW     # raw socket access
CAP_NET_ADMIN   # network configuration
CAP_SYS_ADMIN   # broad system admin
CAP_SYS_PTRACE  # trace other processes
CAP_DAC_OVERRIDE# bypass file permission checks
```

### Seccomp

**Seccomp** (Secure Computing) restricts which syscalls a process can make:

```c
// Example: seccomp filter allowing only read/write/exit
#include <linux/seccomp.h>
#include <linux/filter.h>

// Kernel checks every syscall against the filter
// If denied, process is killed or gets EPERM
```

### Namespaces

Namespaces provide **process isolation** (used in containers):

| Namespace | Isolates |
|-----------|----------|
| PID | Process IDs |
| Mount | Filesystem mount points |
| Network | Network stack, interfaces |
| UTS | Hostname, domain |
| IPC | Inter-process communication |
| User | User/group IDs |
| Cgroup | Cgroup root directory |

---

## Tracing the Boundary

### strace: See Syscalls in Action

```bash
# Trace system calls of a program
strace ls /tmp

# Sample output:
execve("/usr/bin/ls", ["ls", "/tmp"], 0x7ffd...) = 0
brk(NULL)                               = 0x55a...
openat(AT_FDCWD, "/tmp", O_RDONLY|O_NONBLOCK|O_CLOEXEC|O_DIRECTORY) = 3
getdents64(3, /* entries */, 32768)     = 456
write(1, "file1.txt  file2.log  dir1/\n", 28) = 28
close(3)                                = 0
exit_group(0)                           = ?
```

### perf: Kernel Tracing

```bash
# Trace kernel functions
sudo perf trace -e openat,read,write -- ls /tmp

# Record kernel events
sudo perf record -e sched:sched_switch -- sleep 5
sudo perf report
```

---

## Summary Diagram: Complete Call Path

```
┌─────────────────────────────────────────────────────────┐
│  USER SPACE                                              │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐          │
│  │  ls -la  │    │   cat    │    │   gcc    │          │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘          │
│       │               │               │                  │
│  ┌────▼───────────────▼───────────────▼─────┐          │
│  │              glibc (libc.so.6)            │          │
│  │   read()  write()  open()  malloc()      │          │
│  └────────────────────┬─────────────────────┘          │
│                       │                                  │
├───────────────────────┼──────────────────────────────────┤
│                       │ syscall instruction               │
├───────────────────────┼──────────────────────────────────┤
│                       ▼                                  │
│  ┌─────────────────────────────────────────────┐        │
│  │              KERNEL SPACE                    │        │
│  │                                              │        │
│  │  ┌─────────┐  ┌────────┐  ┌─────────────┐ │        │
│  │  │  VFS    │  │ sched  │  │  net/ipv4   │ │        │
│  │  │  ext4   │  │  CFS   │  │    TCP      │ │        │
│  │  │  btrfs  │  │        │  │    UDP      │ │        │
│  │  └────┬────┘  └───┬────┘  └──────┬──────┘ │        │
│  │       │           │              │          │        │
│  │  ┌────▼───────────▼──────────────▼──────┐  │        │
│  │  │         Device Drivers               │  │        │
│  │  │    NVMe, e1000e, i915, usb-storage   │  │        │
│  │  └────────────────┬─────────────────────┘  │        │
│  └───────────────────┼────────────────────────┘        │
│                      │                                   │
├──────────────────────┼───────────────────────────────────┤
│                      ▼                                   │
│  ┌─────────────────────────────────────────────┐        │
│  │              HARDWARE                        │        │
│  │    CPU ←→ RAM ←→ Disk ←→ NIC ←→ GPU         │        │
│  └─────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────┘
```

---

## See Also

- [01-linux-fundamentals/04-linux-architecture.md](04-linux-architecture.md) — The full layered architecture
- [01-linux-fundamentals/02-linux-vs-gnu-linux.md](02-linux-vs-gnu-linux.md) — GNU components that live in user space
- [01-linux-fundamentals/03-linux-distributions.md](03-linux-distributions.md) — How distributions configure these boundaries
