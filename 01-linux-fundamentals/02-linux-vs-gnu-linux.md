# Chapter 2: Linux vs GNU/Linux

## Overview

The naming debate between "Linux" and "GNU/Linux" reflects two distinct but intertwined histories: Linus Torvalds' kernel and the GNU Project's userland tools. Understanding both is essential for technical literacy.

---

## The GNU Project

### Origins

The **GNU Project** was launched in **1983** by Richard Stallman at MIT. Its goal: create a complete, free operating system.

| Year | Milestone |
|------|-----------|
| 1983 | GNU Project announced |
| 1985 | Free Software Foundation (FSF) founded |
| 1989 | GNU General Public License (GPL) v1 released |
| 1991 | GNU C Library (glibc) published |

### GNU Core Components

The GNU Project produced foundational tools that nearly every Linux distribution ships today:

| Component | Purpose | Replaced |
|-----------|---------|----------|
| **Bash** | Bourne Again Shell — command interpreter | sh (Bourne Shell) |
| **GCC** | GNU Compiler Collection (C, C++, Fortran...) | Portable C Compiler |
| **glibc** | GNU C Library — core system calls and functions | Various vendor libc |
| **coreutils** | Basic file, shell, and text manipulation utilities | Unix utilities |
| **GNU Make** | Build automation tool | make |
| **GNU Emacs** | Extensible text editor | vi variants |
| **GDB** | GNU Debugger | dbx, adb |
| **binutils** | Assembler, linker, objdump | vendor tools |

### What GNU Provides

```
┌─────────────────────────────────────────────┐
│              GNU Userland                    │
│                                              │
│  ┌─────────┐  ┌──────┐  ┌────────────────┐  │
│  │  Bash   │  │ GCC  │  │   coreutils    │  │
│  │ (shell) │  │(cc1) │  │ ls, cat, cp... │  │
│  └────┬────┘  └──┬───┘  └───────┬────────┘  │
│       │          │              │            │
│       └──────────┴──────────────┘            │
│                      │                       │
│              ┌───────┴───────┐               │
│              │    glibc      │               │
│              │  (libc.so.6)  │               │
│              └───────┬───────┘               │
│                      │                       │
└──────────────────────┼───────────────────────┘
                       │
                  System Calls
                       │
              ┌────────┴────────┐
              │  Linux Kernel   │
              │  (Linus Torvalds)│
              └─────────────────┘
```

---

## The Linux Kernel

### Origins

**Linus Torvalds** began writing the Linux kernel in **1991** as a student at the University of Helsinki. He released version 0.01 on September 17, 1991.

| Year | Milestone |
|------|-----------|
| 1991 | Linux 0.01 released (kernel only) |
| 1992 | Linux relicensed under GPL v2 |
| 1994 | Linux 1.0 released |
| 1996 | Linux 2.0 — SMP support |
| 2003 | Linux 2.6 — O(1) scheduler, preemptive kernel |
| 2011 | Linux 3.0 — no major API break |
| 2015 | Linux 4.0 — live kernel patching |
| 2022 | Linux 6.0 — Rust support begins |

### What the Kernel Does

The Linux kernel is the **core hardware abstraction layer**. It manages:

- **Process scheduling** — which thread runs on which CPU core
- **Memory management** — virtual memory, page tables, swapping
- **Filesystems** — VFS layer, ext4, btrfs, xfs, etc.
- **Networking** — TCP/IP stack, sockets, Netfilter
- **Device drivers** — hardware communication
- **Security** — SELinux, seccomp, capabilities

### Kernel Size

A typical Linux kernel with default configuration compiles to approximately **10–15 MB** of compressed binary (vmlinuz).

---

## The Naming Debate

### The FSF Perspective

The Free Software Foundation argues that "Linux" is a misnomer because:

1. The kernel alone is not useful — it needs userland tools
2. GNU contributed the majority of the userland
3. The system should be called **GNU/Linux** to credit the GNU Project

> *"Linux is the kernel. The operating system is GNU/Linux."*
> — Richard Stallman

### The Practical Reality

Most people, developers, and companies use **"Linux"** because:

1. The kernel is the unique, defining component
2. GNU tools exist for many platforms (BSD, macOS, Hurd)
3. The term "Linux" became popular first
4. Commercial adoption solidified the name

### Historical Timeline

```
1983───────1985───────1991───────1992───────1994───────2024
  │          │          │          │          │          │
  ▼          ▼          ▼          ▼          ▼          ▼
GNU        FSF       Linux      Linux     Linux 1.0  Modern
Project   founded   0.01       goes GPL   released   distros
announced                     (GPL v2)
```

---

## The Complete System

Neither the GNU tools nor the Linux kernel works in isolation as a complete OS. A functional distribution requires both:

```
┌───────────────────────────────────────────────────┐
│                  Applications                      │
│        Firefox, LibreOffice, Vim, Docker           │
├───────────────────────────────────────────────────┤
│                    Shell                           │
│               Bash, Zsh, Fish                      │
├───────────────────────────────────────────────────┤
│                 GNU Coreutils                      │
│         ls, cp, mv, grep, awk, sed                 │
├───────────────────────────────────────────────────┤
│              GNU C Library (glibc)                 │
│     malloc(), printf(), socket(), fork()           │
├───────────────────────────────────────────────────┤
│               System Call Interface                │
│         read(), write(), open(), ioctl()           │
├───────────────────────────────────────────────────┤
│                  Linux Kernel                      │
│    Scheduler, VFS, Network Stack, Memory Mgmt      │
├───────────────────────────────────────────────────┤
│                     Hardware                       │
│         CPU, RAM, Disk, NIC, GPU                   │
└───────────────────────────────────────────────────┘
```

---

## Key Distinctions

| Aspect | GNU | Linux |
|--------|-----|-------|
| **Primary creator** | Richard Stallman | Linus Torvalds |
| **What it is** | Userland tools + libraries | Kernel |
| **License** | GPL v2, GPL v3, LGPL | GPL v2 |
| **First release** | 1983 (announced) | 1991 (v0.01) |
| **Language** | C | C + Rust (2022+) |
| **Other kernels** | Works with BSD, Hurd | Linux-only |
| **Unique contribution** | Compiler, shell, coreutils | Scheduler, drivers, VM |

---

## What Matters Practically

For day-to-day use, the distinction is academic. When you:

- **Compile code**: You use GCC (GNU) calling kernel syscalls
- **Run a script**: You use Bash (GNU) calling kernel syscalls
- **List files**: You use `ls` (GNU coreutils) calling `getdents64` (kernel)
- **Install packages**: You use `apt`/`dnf` (GNU-based) calling kernel I/O syscalls

The system only functions when both layers cooperate.

---

## See Also

- [01-linux-fundamentals/03-linux-distributions.md](03-linux-distributions.md) — How distributions bundle these components
- [01-linux-fundamentals/04-linux-architecture.md](04-linux-architecture.md) — Layered architecture deep dive
- [01-linux-fundamentals/05-user-space-vs-kernel-space.md](05-user-space-vs-kernel-space.md) — Where GNU tools and kernel interact
