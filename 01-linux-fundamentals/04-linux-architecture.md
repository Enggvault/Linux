# Chapter 4: Linux Architecture

## Overview

Linux follows a **layered architecture** where hardware is abstracted by the kernel, which exposes a system call interface to user-space programs. Understanding these layers explains how applications interact with hardware and why the system behaves as it does.

---

## High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                       USER SPACE                                │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   Applications                            │  │
│  │          Firefox, Vim, Docker, Python, gcc                 │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                   │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │                  Shell / Interpreter                      │  │
│  │            Bash, Zsh, Fish, sh                            │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                   │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │               Libraries (glibc, libssl...)                │  │
│  │      printf(), malloc(), socket(), pthread_create()       │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                   │
├──────────────────────────────┼───────────────────────────────────┤
│                     SYSTEM CALL INTERFACE                        │
│          read() write() open() fork() exec() ioctl() mmap()     │
│                     ~450 system calls (x86_64)                  │
├──────────────────────────────┼───────────────────────────────────┤
│                      KERNEL SPACE                                │
│                              │                                   │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │                                                           │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │  │
│  │  │   Process    │  │   Memory     │  │  Filesystem  │   │  │
│  │  │  Management  │  │  Management  │  │    (VFS)     │   │  │
│  │  │              │  │              │  │              │   │  │
│  │  │ • Scheduler  │  │ • Page tables│  │ • ext4       │   │  │
│  │  │ • fork/exec  │  │ • Swapping   │  │ • btrfs      │   │  │
│  │  │ • signals    │  │ • mmap       │  │ • xfs        │   │  │
│  │  │ • threads    │  │ • COW        │  │ • tmpfs      │   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │  │
│  │                                                           │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │  │
│  │  │  Networking  │  │   Device     │  │  Security    │   │  │
│  │  │   Stack      │  │   Drivers   │  │              │   │  │
│  │  │              │  │              │  │ • SELinux    │   │  │
│  │  │ • TCP/IP     │  │ • Block dev  │  │ • seccomp    │   │  │
│  │  │ • Sockets    │  │ • Char dev   │  │ • Capabilities│  │  │
│  │  │ • Netfilter  │  │ • GPU (DRM)  │  │ • Namespaces │   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
├──────────────────────────────┼───────────────────────────────────┤
│                        HARDWARE                                  │
│  ┌──────────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐   │
│  │   CPU    │ │ RAM  │ │ SSD  │ │ NIC  │ │ GPU  │ │ USB  │   │
│  │ (x86_64, │ │      │ │      │ │      │ │      │ │      │   │
│  │  ARM64)  │ │      │ │      │ │      │ │      │ │      │   │
│  └──────────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Layer-by-Layer Breakdown

### Layer 1: Hardware

Physical or virtual components:

| Component | Kernel Interface |
|-----------|-----------------|
| CPU | Scheduler, context switching, IRQ handling |
| RAM | Memory management unit (MMU), page tables |
| Storage | Block device layer, I/O schedulers |
| Network | Network interface cards (NIC), DMA |
| GPU | Direct Rendering Manager (DRM/KMS) |
| Input | Input subsystem (evdev) |

### Layer 2: Kernel Space

The kernel runs in **privileged mode** (Ring 0 on x86) with direct hardware access. It is divided into subsystems:

#### Process Management

```
┌─────────────────────────────────────────┐
│          Process Management              │
│                                          │
│  task_struct (per-process state)         │
│       │                                  │
│       ├── PID, PPID                     │
│       ├── State: RUNNING/SLEEPING/etc   │
│       ├── Credentials (UID, GID)        │
│       ├── Memory map (mm_struct)         │
│       ├── Open files (files_struct)     │
│       └── Signal handlers               │
│                                          │
│  Scheduler: CFS (Completely Fair)        │
│       ├── virtual runtime tracking      │
│       ├── priority-based preemption     │
│       └── SMP load balancing            │
└─────────────────────────────────────────┘
```

#### Memory Management

```
┌─────────────────────────────────────────┐
│         Memory Management                │
│                                          │
│  Virtual Address Space (per-process)     │
│  ┌─────────────────────┐ 0xFFFFFFFF     │
│  │     Kernel Space     │                │
│  │   (shared, read-only │                │
│  │    from user space)  │                │
│  ├─────────────────────┤                │
│  │     Stack ↓          │                │
│  │         ↓            │                │
│  │   (grows down)       │                │
│  ├─────────────────────┤                │
│  │         ↑            │                │
│  │         ↑            │                │
│  │     Heap ↑           │                │
│  │   (grows up)         │                │
│  ├─────────────────────┤                │
│  │     mmap regions     │                │
│  │  (shared libs, files)│                │
│  ├─────────────────────┤                │
│  │     Text (code)      │                │
│  └─────────────────────┘ 0x00000000     │
│                                          │
│  Page allocator, SLAB/SLUB, OOM killer  │
└─────────────────────────────────────────┘
```

#### Virtual Filesystem (VFS)

```
┌──────────────────────────────────────────────────┐
│                 VFS Layer                         │
│                                                   │
│  User calls: open("/etc/passwd", O_RDONLY)        │
│       │                                           │
│       ▼                                           │
│  ┌─────────┐                                     │
│  │  VFS    │  Uniform interface                  │
│  └────┬────┘                                     │
│       │                                           │
│  ┌────┴────┬────────┬────────┬────────┐          │
│  ▼         ▼        ▼        ▼        ▼          │
│ ext4     btrfs     xfs     tmpfs   procfs        │
│                                                   │
│  Each filesystem implements:                      │
│    inode operations, dentry operations,           │
│    file operations, superblock operations         │
└──────────────────────────────────────────────────┘
```

#### Networking Stack

```
┌─────────────────────────────────────────┐
│         Networking Stack                 │
│                                          │
│  ┌─────────────────────────┐            │
│  │      Applications       │            │
│  │    socket(), send()     │            │
│  └───────────┬─────────────┘            │
│              │                           │
│  ┌───────────▼─────────────┐            │
│  │    Transport Layer      │            │
│  │     TCP / UDP / SCTP    │            │
│  └───────────┬─────────────┘            │
│              │                           │
│  ┌───────────▼─────────────┐            │
│  │     Network Layer       │            │
│  │     IPv4 / IPv6         │            │
│  └───────────┬─────────────┘            │
│              │                           │
│  ┌───────────▼─────────────┐            │
│  │   Netfilter / iptables  │            │
│  │   nftables / XDP        │            │
│  └───────────┬─────────────┘            │
│              │                           │
│  ┌───────────▼─────────────┐            │
│  │    Link Layer           │            │
│  │    Ethernet, WiFi       │            │
│  └───────────┬─────────────┘            │
│              │                           │
│  ┌───────────▼─────────────┐            │
│  │    Network Drivers      │            │
│  └─────────────────────────┘            │
└─────────────────────────────────────────┘
```

### Layer 3: System Call Interface

The **system call interface** (SCI) is the boundary between user space and kernel space. It is the only legal way user programs access kernel services.

```
User Program                  Kernel
─────────────                 ──────────
mov rax, 0       ──────▶    sys_call_table[rax]
mov rdi, fd         │        ──▶ sys_read(fd, buf, count)
mov rsi, buf        │
mov rdx, count      │
syscall  ───────────┘
                    │
         ◀─────────┘
         rax = bytes read (or -errno)
```

**Common system call categories:**

| Category | Syscalls |
|----------|----------|
| Process | `fork`, `exec`, `wait`, `exit`, `clone` |
| File I/O | `open`, `read`, `write`, `close`, `lseek` |
| Memory | `mmap`, `munmap`, `brk`, `mprotect` |
| Network | `socket`, `bind`, `listen`, `accept`, `connect` |
| Signals | `kill`, `sigaction`, `sigprocmask` |
| IPC | `pipe`, `shmget`, `semop`, `msgget` |

### Layer 4: User Space

Programs run here in **unprivileged mode** (Ring 3). They cannot access hardware directly and must use system calls.

#### Libraries

| Library | Purpose |
|---------|---------|
| **glibc** | GNU C Library — standard C functions, NPTL threads |
| **musl** | Lightweight alternative to glibc (used in Alpine) |
| **libstdc++** | C++ standard library |
| **libssl** | OpenSSL — TLS/SSL encryption |
| **libsystemd** | systemd integration functions |
| **libpthread** | POSIX threads (part of glibc) |

#### Shell

The shell is a **user-space program** that interprets commands:

```bash
# The shell itself runs in user space
# It makes system calls to the kernel
ls -la /tmp

# Behind the scenes:
# 1. Shell parses the command
# 2. Shell calls fork() → creates child process
# 3. Child calls execve("/usr/bin/ls", ...)
# 4. Kernel loads ls binary
# 5. ls calls getdents64() to read directory
# 6. ls calls write() to print results
# 7. ls calls exit()
```

---

## Data Flow: Reading a File

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  User    │     │  Shell   │     │  glibc   │
│  types:  │────▶│  Bash    │────▶│  printf  │
│  cat f   │     │  parses  │     │  reads f │
└──────────┘     └──────────┘     └─────┬────┘
                                        │
                                   open("f")
                                   read()
                                   write()
                                        │
                              ┌─────────▼─────────┐
                              │  System Call Trap  │
                              │   (syscall instruction)│
                              └─────────┬─────────┘
                                        │
                              ┌─────────▼─────────┐
                              │     Kernel         │
                              │  sys_open → VFS    │
                              │  sys_read → page   │
                              │    cache → disk    │
                              │  sys_write → tty   │
                              └─────────┬─────────┘
                                        │
                              ┌─────────▼─────────┐
                              │     Hardware       │
                              │   Disk → RAM → CPU │
                              └───────────────────┘
```

---

## Kernel Configuration

The kernel is configurable at compile time:

```bash
# View current kernel config
zcat /proc/config.gz | grep CONFIG_SCHED

# Or on older systems
cat /boot/config-$(uname -r) | grep CONFIG_SCHED

# Common configuration areas
CONFIG_SCHED_CFS     # Completely Fair Scheduler
CONFIG_EXT4_FS       # ext4 filesystem support
CONFIG_NETFILTER     # Firewall framework
CONFIG_SECURITY_SELinux  # SELinux support
```

---

## Kernel Modules

The kernel supports **loadable modules** — kernel code that can be loaded/unloaded at runtime:

```bash
# List loaded modules
lsmod

# Load a module
sudo modprobe vfat

# Remove a module
sudo modprobe -r vfat

# Module information
modinfo ext4
```

Modules provide:
- Device drivers
- Filesystem support
- Network protocols
- Security modules

---

## See Also

- [01-linux-fundamentals/02-linux-vs-gnu-linux.md](02-linux-vs-gnu-linux.md) — The GNU components in user space
- [01-linux-fundamentals/03-linux-distributions.md](03-linux-distributions.md) — How distributions package this architecture
- [01-linux-fundamentals/05-user-space-vs-kernel-space.md](05-user-space-vs-kernel-space.md) — Deep dive into the boundary between layers
