
# What is Linux

---

## Overview

Linux is an open-source Unix-like operating system kernel first created by **Linus Torvalds** in 1991. It is important to understand a critical distinction:

- **Linux** itself is NOT a complete operating system — it is the **kernel**
- The complete OS is formally called **GNU/Linux** (Linux kernel + GNU utilities + additional software)
- Linux is the foundation for servers, desktops, mobile devices (Android), embedded systems, supercomputers, and cloud infrastructure
- Licensed under the **GNU General Public License v2 (GPLv2)**

| Attribute | Details |
|-----------|---------|
| Creator | Linus Torvalds |
| Year | 1991 |
| License | GPL v2 |
| Type | Unix-like kernel |
| Repository | kernel.org |
| Language | Primarily C, with some Assembly |
| Architecture | x86, ARM, RISC-V, PowerPC, MIPS, and more |

---

## Why This Matters

Understanding what Linux actually is prevents fundamental misconceptions that plague new users:

- Distinguishes the **kernel** from **userspace tools** and the **distribution**
- Provides the foundation for all subsequent chapters in this documentation
- Clarifies why "Linux" means different things in different contexts
- Explains the relationship between the kernel, GNU project, and distributions
- Understanding the architecture helps troubleshoot system issues effectively

---

## Core Concepts

### Kernel vs Operating System

| Component | Role | Examples |
|-----------|------|----------|
| **Kernel** | Core component managing hardware and system resources | Linux kernel |
| **GNU Utilities** | Userland tools, shell, compilers, core utilities | bash, gcc, coreutils |
| **Distribution** | Complete packaged OS combining kernel + GNU + extras | Ubuntu, Fedora, Arch, Debian |
| **Operating System** | Complete system = Kernel + Utilities + Package Manager + Desktop | GNU/Linux distribution |

### Open Source Philosophy

- Source code is freely available for anyone to read, modify, and distribute
- Community-driven development with thousands of contributors worldwide
- Transparency in code allows for security auditing and rapid bug fixes
- No vendor lock-in — users have complete control over their systems

### The GNU Project Contribution

- Started by **Richard Stallman** in 1983 at MIT
- Created free alternatives to proprietary Unix utilities
- Provides: shell, compiler (gcc), coreutils, Emacs, and more
- Without GNU, the Linux kernel alone would have no userland tools

### History Timeline

```
1983 - Richard Stallman begins GNU Project
1985 - Free Software Foundation (FSF) founded
1989 - GNU General Public License (GPL) published
1991 - Linus Torvalds posts Linux kernel 0.01 on Usenet
1992 - Linux relicensed under GPL v2
1993 - Debian Linux project begins
1994 - Linux kernel 1.0 released
1996 - Linux 2.0 released; Torvalds creates Tux penguin mascot
2003 - Red Hat Enterprise Linux 3 launched
2004 - Ubuntu Linux first release
2008 - Android (Linux-based) launches
2011 - Linux 3.0 released
2015 - Linux runs on 90%+ of public cloud workloads
2022 - Linux kernel 6.0 released
2024 - Linux continues powering supercomputers, cloud, IoT, and mobile
```

### Linux Naming History

- Torvalds originally wanted to name the kernel **"Freax"** (free + freak + Unix)
- Ari Lemmke, an FTP admin, named the directory **"linux"** instead
- The name stuck and became universally recognized
- Strictly speaking, "Linux" refers to the kernel, not the distribution

---

## Internal Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER INTERACTION                        │
│                    (Keyboard, Mouse, Display)                   │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                         │
│           (Web Browser, Text Editor, Games, etc.)              │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SHELL / COMMAND LAYER                     │
│            (bash, zsh, fish, sh — User Interface)              │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                     GNU CORE UTILITIES                         │
│       (ls, cp, mv, grep, sed, awk, cat, echo, etc.)           │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SYSTEM CALL INTERFACE                        │
│         (open, read, write, fork, exec, mmap, etc.)            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                       LINUX KERNEL                             │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────────────────┐ │
│  │  Process Mgr │ │  Memory Mgr  │ │    File System (VFS)    │ │
│  └──────────────┘ └──────────────┘ └─────────────────────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────────────────┐ │
│  │  Device Mgr  │ │  Network Mgr │ │    Scheduler            │ │
│  └──────────────┘ └──────────────┘ └─────────────────────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────────────────┐ │
│  │  Security    │ │  IPC Manager │ │    Module Loader        │ │
│  └──────────────┘ └──────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    HARDWARE ABSTRACTION                         │
│                 (CPU, RAM, Disk, Network, I/O)                 │
└─────────────────────────────────────────────────────────────────┘
```

### Kernel Subsystem Breakdown

| Subsystem | Purpose | Key Functions |
|-----------|---------|---------------|
| **Process Manager** | Creates, schedules, and terminates processes | fork(), exec(), wait(), kill() |
| **Memory Manager** | Allocates and manages system memory | mmap(), brk(), page fault handling |
| **File System (VFS)** | Provides unified interface to disk storage | open(), read(), write(), mount() |
| **Device Manager** | Handles communication with hardware devices | ioctl(), device drivers, /dev |
| **Network Manager** | Handles networking protocols and stack | TCP/IP, sockets, packet filtering |
| **Scheduler** | Determines which process runs on which CPU core | CFS, RT scheduling, SMP load balancing |
| **Security** | Access control and permissions | UIDs, capabilities, SELinux/AppArmor |
| **IPC Manager** | Inter-process communication | pipes, signals, shared memory, D-Bus |
| **Module Loader** | Loads kernel modules at runtime | insmod, modprobe, rmmod |

---

## How It Works

### Kernel-Userspace Interaction

1. **User applications** make requests through **system calls** (the API between user space and kernel space)
2. The **kernel** validates the request, performs the operation on hardware, and returns the result
3. **GNU utilities** provide user-friendly wrappers around system calls
4. The **shell** interprets user commands and invokes programs

### System Call Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    USER SPACE                               │
│                                                             │
│  User types: $ cat /etc/hostname                            │
│                     │                                       │
│                     ▼                                       │
│  Shell (bash) parses command and invokes cat binary         │
│                     │                                       │
│                     ▼                                       │
│  cat program calls: open("/etc/hostname", O_RDONLY)         │
│                     │                                       │
│  ───────────── SYSCALL BOUNDARY ──────────────────────     │
│                     │                                       │
│                     ▼                                       │
│                    KERNEL SPACE                             │
│                                                             │
│  Kernel validates permissions and performs I/O              │
│  Reads file from disk into kernel buffer                    │
│  Copies data back to user space                             │
│                     │                                       │
│  ───────────── SYSCALL BOUNDARY ──────────────────────     │
│                     │                                       │
│                     ▼                                       │
│  cat program receives data and prints to stdout             │
│  Output: my-hostname                                        │
└─────────────────────────────────────────────────────────────┘
```

### How the Kernel Manages Resources

The kernel operates in **privileged mode** (ring 0 on x86) and has exclusive access to:
- Direct hardware I/O
- All of physical memory
- CPU scheduling decisions
- Network stack configuration

Applications run in **unprivileged mode** (ring 3) and must request resources through system calls.

---

## Workflow

### Linux Boot Process

```
┌──────────┐     ┌──────────┐     ┌────────────┐     ┌────────────┐
│  Power   │────▶│ Firmware  │────▶│ Bootloader │────▶│   Linux    │
│   On     │     │ (BIOS/UEFI)│    │ (GRUB/     │     │   Kernel   │
│          │     │          │     │  systemd-   │     │  (vmlinuz) │
│          │     │          │     │  boot)      │     │            │
└──────────┘     └──────────┘     └────────────┘     └─────┬──────┘
                                                           │
                                                           ▼
┌──────────┐     ┌──────────┐     ┌────────────┐     ┌────────────┐
│  User    │◀────│ Desktop/ │◀────│ Services   │◀────│ init/      │
│  Space   │     │  Shell   │     │ (systemd)  │     │ Systemd    │
│          │     │          │     │            │     │ (PID 1)    │
└──────────┘     └──────────┘     └────────────┘     └────────────┘
```

### Boot Process Detailed Steps

1. **Power On**: Hardware powers up, BIOS/UEFI initializes
2. **POST (Power-On Self-Test)**: Firmware checks hardware integrity
3. **Boot Device Selection**: BIOS/UEFI identifies boot device
4. **Bootloader Loading**: GRUB2 or systemd-boot loads from disk
5. **Kernel Selection**: Bootloader presents available kernels
6. **Kernel Loading**: Kernel (vmlinuz) loaded into memory with initramfs
7. **Kernel Initialization**: Kernel initializes drivers, mounts root filesystem
8. **Init Process**: Kernel launches init system (systemd, OpenRC, runit)
9. **Service Startup**: Init system starts required services (networking, logging, etc.)
10. **Login Prompt/Display Manager**: System presents login interface
11. **User Session**: User authenticates, shell or desktop environment loads

---

## Important Commands

### System Information Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `uname -a` | Display all kernel information | `uname -a` |
| `uname -r` | Show kernel release version | `uname -r` |
| `cat /etc/os-release` | Display distribution information | `cat /etc/os-release` |
| `hostnamectl` | Show system hostname and OS info | `hostnamectl` |
| `lsb_release -a` | Show distribution info (LSB) | `lsb_release -a` |
| `uname --help` | Display uname help | `uname --help` |

### Kernel-Related Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `lsmod` | List loaded kernel modules | `lsmod` |
| `modinfo` | Display module information | `modinfo ext4` |
| `lsblk` | List block devices | `lsblk` |
| `lscpu` | Display CPU information | `lscpu` |
| `lsmem` | Display memory information | `lsmem` |
| `dmesg` | Display kernel ring buffer | `dmesg \| tail` |

### System Calls and Tracing

| Command | Purpose | Example |
|---------|---------|---------|
| `strace` | Trace system calls of a process | `strace ls` |
| `ltrace` | Trace library calls | `ltrace ls` |
| `cat /proc/version` | Show kernel version from procfs | `cat /proc/version` |

---

## Practical Examples

### Example 1: Identify Your Linux Kernel Version

```bash
# Display full system information
$ uname -a
Linux myhost 6.1.0-23-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.99-1 (2024-04-22) x86_64 GNU/Linux

# Display only kernel release
$ uname -r
6.1.0-23-amd64

# Display kernel version details
$ cat /proc/version
Linux version 6.1.0-23-amd64 (gcc version 12.2.0 (Debian 12.2.0-14)) #1 SMP PREEMPT_DYNAMIC Debian 6.1.99-1 (2024-04-22)
```

### Example 2: Check Distribution Information

```bash
# Method 1: Using /etc/os-release (most universal)
$ cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 12"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"

# Method 2: Using hostnamectl
$ hostnamectl
   Static hostname: myhost
         Icon name: computer-vm
           Chassis: vm
  Operating System: Debian GNU/Linux 12 (bookworm)
            Kernel: Linux 6.1.0-23-amd64
      Architecture: x86-64
```

### Example 3: Trace System Calls

```bash
# Trace what system calls a command makes
$ strace -e trace=open,read,write cat /etc/hostname
openat(AT_FDCWD, "/etc/hostname", O_RDONLY|O_CLOEXEC) = 3
read(3, "myhost\n", 65536)           = 7
write(1, "myhost\n", 7)              = 7
+++ exited with 0 +++

# Count system calls made by a process
$ strace -c ls
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
  3.12    0.000015           1        15           getdents64
  2.08    0.000010           2         6           write
  1.46    0.000007           1        10           close
  1.04    0.000005           1         8           fstat
  0.62    0.000003           1         6           openat
  ...
```

### Example 4: Explore Kernel Modules

```bash
# List all loaded kernel modules
$ lsmod | head -10
Module                  Size  Used by
binfmt_misc            16384  1
nls_ascii              16384  1
nls_cp437              20480  1
vfat                   20480  1
fat                    73728  1 vfat
ext4                  786432  3
crc32c_generic         16384  0
```

### Example 5: Explore /proc (Kernel Virtual Filesystem)

```bash
# View kernel command line parameters
$ cat /proc/cmdline
BOOT_IMAGE=/vmlinuz-6.1.0-23-amd64 root=/dev/sda1 ro quiet

# View memory information from kernel perspective
$ cat /proc/meminfo | head -5
MemTotal:       16384000 kB
MemFree:         8192000 kB
MemAvailable:   12288000 kB
Buffers:          512000 kB
Cached:          3072000 kB

# View CPU information
$ cat /proc/cpuinfo | head -5
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 85
model name	: Intel(R) Xeon(R) CPU E5-2680 v4 @ 2.40GHz
```

---

## Troubleshooting

### Common Issues

| Problem | Symptom | Solution |
|---------|---------|----------|
| Wrong kernel version running | System calls behave unexpectedly | `uname -r` to verify, check bootloader config |
| Kernel module not loading | `insmod` or `modprobe` fails | Check `dmesg` for errors, verify module compatibility |
| System appears to be Linux but behaves differently | Tool outputs unexpected | Check `/etc/os-release` — could be busybox or minimal |
| Cannot trace system calls | `strace` permission denied | Run as root or with `sudo` |
| Kernel panics | System fails to boot | Boot from recovery mode, check kernel logs |

### Diagnostic Commands

```bash
# Check for kernel errors in ring buffer
$ dmesg | grep -i error

# Verify kernel module is loaded
$ lsmod | grep <module_name>

# Check if a system call is supported
$ man 2 <syscall_name>

# View kernel configuration
$ cat /boot/config-$(uname -r) | grep CONFIG_OPTION

# Check kernel parameters
$ sysctl -a | grep <parameter>
```

---

## Common Mistakes

| Mistake | Correct Understanding |
|---------|----------------------|
| "Linux is an operating system" | Linux is a kernel; GNU/Linux is the OS |
| "Linux = Ubuntu" | Ubuntu is one of many distributions using Linux kernel |
| "Linux is only for servers" | Linux runs on desktops, phones, IoT, cars, supercomputers |
| "The kernel and the OS are the same thing" | Kernel manages hardware; OS includes userland tools |
| "Linux is free but has no support" | Many companies offer paid enterprise support |
| "All Linux distributions are the same" | Each distro has unique package management, defaults, and philosophy |
| "The kernel is compiled in user space" | Kernel runs in kernel space (ring 0), privileged mode |

---

## Key Takeaways

```
┌─────────────────────────────────────────────────────────────────┐
│                     KEY TAKEAWAYS                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Linux = kernel (the core of the operating system)           │
│                                                                 │
│  2. GNU/Linux = complete OS (kernel + GNU utilities)            │
│                                                                 │
│  3. Distributions package kernel + GNU + extras into            │
│     installable systems (Ubuntu, Fedora, Arch, etc.)           │
│                                                                 │
│  4. Linux kernel manages hardware; applications interact        │
│     through system calls                                        │
│                                                                 │
│  5. Open source, community-driven, free to use and modify       │
│                                                                 │
│  6. Runs on everything from microcontrollers to                 │
│     supercomputers                                              │
│                                                                 │
│  7. Created by Linus Torvalds in 1991, licensed under GPL v2    │
│                                                                 │
│  8. Understanding the kernel vs. userspace distinction is       │
│     fundamental to Linux mastery                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cross References

- **[02-choosing-a-distribution](./02-choosing-a-distribution.md)** — Learn which GNU/Linux distribution suits your needs
- **[03-linux-installation](./03-linux-installation.md)** — Install your first GNU/Linux system
- **[04-system-architecture](./04-system-architecture.md)** — Deep dive into Linux kernel architecture
- **[Chapter 02: System Administration](../02-system-administration/)** — Manage your Linux system effectively
- **[Chapter 03: File System](../03-file-system/)** — Understand how Linux organizes data on disk
- **[Chapter 04: Process Management](../04-process-management/)** — Learn how the kernel manages processes

---

*Last Updated: 2026*
