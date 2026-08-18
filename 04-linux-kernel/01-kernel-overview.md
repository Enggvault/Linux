# Kernel Overview

The Linux kernel is the core component of any Linux-based operating system. It acts as the intermediary between hardware and software, managing resources, enforcing security, and providing abstractions that applications rely on.

---

## What the Kernel Does

The kernel is responsible for:

| Function | Description |
|---|---|
| **Process Scheduling** | Decides which process runs on which CPU core and for how long |
| **Memory Management** | Allocates and deallocates RAM, manages virtual memory and paging |
| **Device Management** | Communicates with hardware through device drivers |
| **Filesystem Management** | Provides a unified interface to disk, network, and virtual filesystems |
| **Networking** | Implements TCP/IP stack, packet filtering, socket interfaces |
| **Security & Access Control** | Enforces permissions, capabilities, and mandatory access control |
| **Inter-Process Communication** | Provides signals, pipes, shared memory, message queues, semaphores |
| **System Call Interface** | Exposes a well-defined API for user-space programs to request kernel services |

---

## Monolithic Kernel Design

Linux follows a **monolithic kernel** architecture. In a monolithic design, all kernel subsystems run in a single address space (kernel space) and can call each other directly through function calls.

### Monolithic vs. Microkernel

| Aspect | Monolithic (Linux) | Microkernel (e.g., Minix, QNX, seL4) |
|---|---|---|
| **Design** | All services in kernel space | Only minimal services in kernel space (IPC, scheduling, memory) |
| **Performance** | Fast — direct function calls between subsystems | Slower — IPC messages between user-space services |
| **Reliability** | A single driver crash can panic the kernel | Drivers run in user space; failures are isolated |
| **Complexity** | Larger codebase in kernel space | Smaller kernel, larger user-space system |
| **Modularity** | Loadable kernel modules (`.ko`) | Services are separate user-space processes |
| **Examples** | Linux, FreeBSD, Windows (hybrid) | Minix, QNX, seL4, L4 |

Linux mitigates some monolithic risks through:

- **Loadable Kernel Modules (LKM):** Drivers can be loaded/unloaded at runtime
- **Kernel Preemption:** Improved responsiveness
- **Namespaces and cgroups:** Resource isolation (see [Process Management](../05-process-management/) and [Linux Containers](../22-linux-containers/))
- **Security Modules (LSM):** Pluggable security frameworks (see [Kernel Subsystems](03-kernel-subsystems.md))

---

## Kernel History

| Year | Event |
|---|---|
| 1991 | Linus Torvalds releases Linux 0.01 (10,239 lines of code) |
| 1992 | Linux 0.95 — first release under GPL v2 |
| 1994 | Linux 1.0 — networking support added |
| 1996 | Linux 2.0 — SMP support, kernel modules standardized |
| 2001 | Linux 2.4 — improved networking, NUMA support |
| 2003 | Linux 2.6 — O(1) scheduler, preemptible kernel, ~6 million lines |
| 2011 | Linux 3.0 — BTRFS, cgroups v1, KVM improvements |
| 2015 | Linux 4.0 — live kernel patching (`kpatch`, `livepatch`) |
| 2018 | Linux 4.20 — cgroups v2, `io_uring` (5.1), ~25 million lines |
| 2022 | Linux 5.19+ — Rust experimental support in kernel |
| 2023+ | Linux 6.x — real-time PREEMPT_RT merging, Rust driver examples |

---

## Kernel Versions

Linux uses a versioning scheme: **MAJOR.MINOR.PATCH**

```
6.6.52
│  │  └── Patch (bug fixes, security updates)
│  └───── Minor (new features, drivers)
└──────── Major (large-scale changes, architectural shifts)
```

### Release Types

| Type | Description | Example |
|---|---|---|
| **Prepatch** | Development version (e.g., 6.9-rc1) | Not for production |
| **Mainline** | Latest Linus Torvalds release | Latest features, may have regressions |
| **Stable** | Maintained by Greg Kroah-Hartman | Bug fixes backported from mainline |
| **Long-Term (LTS)** | Maintained for 2–6+ years | Recommended for production systems |
| **Distribution** | Patched and packaged by distros (Ubuntu, Fedora, etc.) | May include non-mainline patches |

### Current LTS Versions (as of 2026)

| Branch | Maintained Until | Notes |
|---|---|---|
| 6.6.x | December 2026 | Current LTS |
| 6.1.x | December 2026 | Previous LTS |
| 5.15.x | December 2026 | LTS for older hardware |
| 5.10.x | December 2026 | Extended LTS |
| 5.4.x | December 2026 | Legacy LTS |

---

## Identifying Your Kernel

### `uname` Command

```bash
$ uname -a
Linux myhost 6.6.52-generic #1 SMP PREEMPT_DYNAMIC Thu Jan 1 12:00:00 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
```

### `uname` Field Breakdown

| Flag | Output | Meaning |
|---|---|---|
| `-s` | `Linux` | Kernel name |
| `-n` | `myhost` | Network hostname |
| `-r` | `6.6.52-generic` | Kernel release (version) |
| `-v` | `#1 SMP PREEMPT_DYNAMIC...` | Kernel version (build timestamp, config) |
| `-m` | `x86_64` | Machine hardware architecture |
| `-o` | `GNU/Linux` | Operating system |

### Other Identification Methods

```bash
# Kernel version string
$ cat /proc/version
Linux version 6.6.52-generic (buildd@lcy02-amd64-055) (gcc (Ubuntu 13.2.0) 13.2.0, GNU ld ...) #1 SMP PREEMPT_DYNAMIC

# Kernel release
$ uname -r
6.6.52-generic

# Kernel configuration (if available)
$ zcat /proc/config.gz | head -5
# Linux/x86 6.6.52 Kernel Configuration

# Compiled-in kernel info
$ cat /proc/sys/kernel/osrelease
6.6.52
```

---

## Kernel Source Structure

The Linux kernel source is organized into functional directories:

```
linux/
├── arch/               # Architecture-specific code (x86, arm64, riscv, etc.)
│   ├── x86/
│   ├── arm64/
│   └── riscv/
├── block/              # Block device I/O layer
├── certs/              # Kernel module signing certificates
├── crypto/             # Cryptographic API
├── Documentation/      # Kernel documentation (rst format)
├── drivers/            # Device drivers
│   ├── gpu/
│   ├── net/
│   ├── usb/
│   ├── nvme/
│   └── ...
├── fs/                 # Filesystem implementations
│   ├── ext4/
│   ├── btrfs/
│   ├── xfs/
│   ├── proc/
│   ├── sysfs/
│   └── ...
├── include/            # Kernel headers
│   ├── linux/
│   ├── asm-generic/
│   └── uapi/
├── init/               # Kernel initialization (main.c, do_mounts.c)
├── ipc/                # Inter-process communication
├── kernel/             # Core kernel subsystems
│   ├── sched/          # Scheduler
│   ├── time/           # Timekeeping
│   ├── irq/            # Interrupt handling
│   ├── trace/          # Ftrace, perf tracing
│   └── ...
├── lib/                # Kernel library functions
├── mm/                 # Memory management
├── net/                # Networking stack
│   ├── ipv4/
│   ├── ipv6/
│   ├── netfilter/
│   └── ...
├── samples/            # Example kernel code
├── scripts/            # Build scripts and tools
├── security/           # Security modules (SELinux, AppArmor, etc.)
├── tools/              # User-space tools for kernel development
├── usr/                # initramfs generation
├── virt/               # Virtualization (KVM)
├── COPYING             # GPL v2 license
├── Kconfig             # Top-level kernel configuration
├── Makefile            # Top-level Makefile
└── README              # Kernel README
```

---

## Kernel Subsystem Architecture

The following ASCII diagram illustrates how the major kernel subsystems interact:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         USER SPACE                                      │
│                                                                         │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│   │ Process A │  │ Process B │  │ Process C │  │ Process D │              │
│   └─────┬────┘  └─────┬────┘  └─────┬────┘  └─────┬────┘              │
└─────────┼──────────────┼──────────────┼──────────────┼─────────────────┘
          │              │              │              │
     ═════╪══════════════╪══════════════╪══════════════╪═════  SYSTEM CALL
          │              │              │              │       INTERFACE
┌─────────┼──────────────┼──────────────┼──────────────┼─────────────────┐
│         ▼              ▼              ▼              ▼                   │
│  ┌─────────────────────────────────────────────────────────────┐        │
│  │              SYSTEM CALL INTERFACE                           │        │
│  │         (read, write, fork, exec, mmap, ioctl, ...)         │        │
│  └──────┬──────────┬──────────┬──────────┬──────────┬──────────┘        │
│         │          │          │          │          │                    │
│         ▼          ▼          ▼          ▼          ▼                    │
│  ┌──────────┐ ┌────────┐ ┌───────┐ ┌────────┐ ┌───────────┐           │
│  │ Process  │ │ Memory │ │  VFS  │ │Network │ │  Device   │           │
│  │Management│ │Mgmt    │ │       │ │ Stack  │ │  Drivers  │           │
│  │          │ │        │ │       │ │        │ │           │           │
│  │• scheduler│ │• page  │ │• inodes│ │• TCP/IP│ │• character│           │
│  │• signals │ │  alloc │ │• dcache│ │• UDP   │ │• block    │           │
│  │• threads │ │• vma   │ │• super │ │• socket│ │• network  │           │
│  │• cgroups │ │• swap  │ │• file  │ │• netfilter│• USB     │           │
│  └────┬─────┘ └───┬────┘ └───┬───┘ └───┬────┘ └─────┬─────┘           │
│       │           │          │         │             │                  │
│       │           │          │         │             │                  │
│  ┌────▼───────────▼──────────▼─────────▼─────────────▼─────┐           │
│  │                    SECURITY (LSM)                        │           │
│  │            SELinux / AppArmor / SMACK / Yama             │           │
│  └─────────────────────────┬───────────────────────────────┘           │
│                            │                                            │
│  ┌─────────────────────────▼───────────────────────────────┐           │
│  │                      IPC                                │           │
│  │         signals, pipes, shared memory, semaphores       │           │
│  └─────────────────────────┬───────────────────────────────┘           │
│                            │                                            │
│  ┌─────────────────────────▼───────────────────────────────┐           │
│  │                    HARDWARE ABSTRACTION                 │           │
│  │          ACPI / Device Tree / Platform Bus              │           │
│  └─────────────────────────┬───────────────────────────────┘           │
│                            │                                            │
└────────────────────────────┼────────────────────────────────────────────┘
                             │
                             ▼
                    ┌────────────────┐
                    │    HARDWARE     │
                    │ CPU, RAM, Disk │
                    │ NIC, USB, GPU  │
                    └────────────────┘
```

---

## Kernel Build Configuration

The kernel is configured before compilation using one of:

```bash
# Interactive menu-based configuration
$ make menuconfig

# X11-based configuration
$ make xconfig

# Terminal-based configuration
$ make nconfig

# Use distribution default
$ make defconfig

# Save/load configuration
$ make savedefconfig   # saves to defconfig
$ make olddefconfig    # updates with defaults for new options
```

Configuration outputs a `.config` file, which drives the build:

```bash
# Compile the kernel
$ make -j$(nproc)

# Build modules
$ make modules

# Install modules
$ sudo make modules_install

# Install kernel
$ sudo make install
```

See [Compilation and Build System](../20-compilation-and-build-system/) for more on the build toolchain.

---

## Related Topics

| Topic | Chapter |
|---|---|
| Boot process (kernel loading) | [Boot Process](../03-boot-process/) |
| Process scheduling | [Process Management](../05-process-management/) |
| Memory management | [Memory Management](../06-memory-management/) |
| Kernel modules | [Kernel Modules](04-kernel-modules.md) |
| System calls | [System Calls](05-system-calls.md) |
| Kernel workflow | [Kernel Workflow](06-kernel-workflow.md) |
| Device management | [Device Management](../16-device-management/) |
| Kernel security | [Linux Security](../17-linux-security/) |
