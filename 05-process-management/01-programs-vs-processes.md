# Programs vs Processes

A **program** is a static entity—a file stored on disk containing instructions. A **process** is a dynamic entity—a program in execution, with allocated resources and a lifetime.

---

## Conceptual Overview

```
┌─────────────────────────────────────────────────────────┐
│                      DISK STORAGE                       │
│  ┌─────────────────────────────────────────────────┐    │
│  │  /usr/bin/bash  (ELF binary, static file)       │    │
│  │  - Code (text segment)                          │    │
│  │  - Data (initialized data segment)              │    │
│  │  - BSS (uninitialized data segment)             │    │
│  │  - Symbol table, debug info                     │    │
│  │  - Entry point (_start → main)                  │    │
│  └─────────────────────────────────────────────────┘    │
│                        PROGRAM                           │
└──────────────────────────┬──────────────────────────────┘
                           │  fork() + execve()
                           ▼
┌─────────────────────────────────────────────────────────┐
│                      MEMORY (RAM)                        │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Process PID 1234 (running instance)            │    │
│  │  - Code segment (mapped from file)              │    │
│  │  - Data segment (runtime values)                │    │
│  │  - Heap (dynamic allocation)                    │    │
│  │  - Stack (function calls, local vars)           │    │
│  │  - File descriptors, signals, registers         │    │
│  │  - PID, PPID, UID, GID                         │    │
│  └─────────────────────────────────────────────────┘    │
│                        PROCESS                           │
└─────────────────────────────────────────────────────────┘
```

---

## Program: The Static Entity

A program is a file on disk that conforms to a binary format understood by the kernel.

### ELF Binary Format

On Linux, executables use the **Executable and Linkable Format (ELF)**:

```bash
# Inspect an ELF binary
file /bin/ls
# /bin/ls: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), ...

readelf -h /bin/ls
# ELF Header:
#   Class:                             ELF64
#   Type:                              DYN (Position-Independent Executable)
#   Machine:                           Advanced Micro Devices X86-64
#   Entry point address:               0x6a40
```

### ELF Segments

```
┌───────────────────────────────┐
│         ELF File              │
├───────────────────────────────┤
│  ELF Header                   │  ← Magic number, architecture, entry point
├───────────────────────────────┤
│  Program Header Table         │  ← Describes segments for the loader
├───────────────────────────────┤
│  .text  (code)                │  ← Read-only executable instructions
├───────────────────────────────┤
│  .rodata (read-only data)     │  ← String literals, constants
├───────────────────────────────┤
│  .data  (initialized data)    │  ← Global/static variables with initial values
├───────────────────────────────┤
│  .bss   (uninitialized data)  │  ← Global/static variables initialized to zero
├───────────────────────────────┤
│  Section Header Table         │  ← Describes sections for the linker
└───────────────────────────────┘
```

### Listing Program Files

```bash
# Executable files in standard locations
ls /bin /usr/bin /usr/local/bin

# Check if a file is a binary executable
file /usr/bin/awk
# /usr/bin/awk: ELF 64-bit LSB pie executable, x86-64

# Shell scripts are NOT ELF binaries (they are interpreted)
file /bin/bash
# /bin/bash: ELF 64-bit LSB pie executable, x86-64

file /usr/bin/env
# /usr/bin/env: ELF 64-bit LSB pie executable, x86-64
```

---

## Process: The Dynamic Entity

A process is a program loaded into memory and executing. It consists of:

| Component         | Description                                              |
|-------------------|----------------------------------------------------------|
| Program code      | Instructions mapped from the ELF text segment            |
| Data              | Initialized and uninitialized variables                  |
| Heap              | Dynamically allocated memory (malloc, calloc)            |
| Stack             | Function frames, local variables, return addresses       |
| File descriptors  | Open files, sockets, pipes                               |
| Signals           | Pending signals, signal mask, handlers                   |
| Credentials       | UID, GID, effective UID/GID, saved set-ID                |
| Process table entry | PID, PPID, state, scheduling info, resource limits     |
| Address space     | Virtual memory mappings (text, data, heap, stack, vDSO)  |

### Process Table Entry (Simplified)

```
┌─────────────────────────────────────────────────────┐
│              Kernel Process Table Entry              │
├─────────────────────┬───────────────────────────────┤
│  PID                │  1234                         │
│  PPID               │  5678                         │
│  State              │  S (sleeping)                 │
│  UID / GID          │  1000 / 1000                  │
│  Effective UID      │  1000                         │
│  Nice value         │  0                            │
│  CPU affinity       │  0-3                          │
│  Memory             │  VmRSS: 4520 kB               │
│  File descriptors   │  0→stdin, 1→stdout, 2→stderr  │
│  Signals            │  blocked: none, pending: none  │
│  Resource limits    │  nofile: 1024, nproc: 30720   │
└─────────────────────┴───────────────────────────────┘
```

---

## Program vs Process: Side-by-Side

| Attribute       | Program                        | Process                              |
|-----------------|--------------------------------|--------------------------------------|
| Nature          | Static (file on disk)          | Dynamic (in execution)               |
| Storage         | Persistent on disk             | Exists in memory while running       |
| Lifecycle       | Created by editing/copying     | Created by fork/exec, ends by exit   |
| Overhead        | No CPU/memory usage            | Consumes CPU, memory, I/O            |
| State           | Code, data, symbols            | Code + data + resources + state      |
| Identification  | File path (e.g., `/bin/ls`)    | PID (e.g., 1234)                     |
| Sharing         | Read by many processes         | Each process has independent state   |
| Modification    | Edit the file                  | Modify via signals, IPC, syscalls    |

---

## Multiple Processes Running the Same Program

A single program file can spawn many independent processes:

```bash
# Each of these is a separate process running the same program (/bin/sleep)
sleep 300 &
sleep 300 &
sleep 300 &

# All three share the same on-disk binary, but each has:
# - Its own PID
# - Its own address space (copy-on-write)
# - Its own file descriptors
# - Its own scheduling state
```

```
/bin/sleep (ELF binary on disk)
    │
    ├──→ Process PID 1001  [sleep 300]  State: S  Memory: 1.2 MB
    ├──→ Process PID 1002  [sleep 300]  State: S  Memory: 1.2 MB
    └──→ Process PID 1003  [sleep 300]  State: S  Memory: 1.2 MB
```

### Viewing This in Practice

```bash
# See all processes running the same program
ps aux | grep sleep

# See all processes with their executable path
ls -l /proc/*/exe 2>/dev/null | grep bash

# Count how many bash processes exist
pgrep -c bash
```

---

## From Program to Process: The Loading Steps

When you run a command, the kernel performs these steps:

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Shell   │    │  fork()  │    │ execve() │    │ Process  │
│ receives │───▶│ creates  │───▶│ replaces │───▶│ now runs │
│  command │    │  child   │    │  image   │    │  new pgm │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

1. **Shell reads input** — parses the command line
2. **fork()** — creates a child process (copy of shell)
3. **execve()** — loads the ELF binary, replaces the child's address space
4. **Kernel sets up** — maps segments, sets up stack, initializes registers
5. **Process runs** — execution begins at the entry point

```bash
# You can observe this with strace
strace -f -e trace=process bash -c "ls /tmp"
# clone(...)           = 1234          # fork
# execve("/usr/bin/ls", ["ls", "/tmp"], ...) = 0  # exec
```

---

## Copy-on-Write (COW) Optimization

When `fork()` creates a child, the kernel does **not** immediately copy all memory. Instead:

```
Parent Process                    Child Process
┌──────────────┐                 ┌──────────────┐
│ Page Table   │──── shared ────│ Page Table   │
│ (virtual→    │   physical     │ (virtual→    │
│  physical)   │   pages        │  physical)   │
└──────────────┘                 └──────────────┘
       │                               │
       ▼                               ▼
  Writes trigger                 Writes trigger
  COW: copy page,                COW: copy page,
  update page table              update page table
```

This makes `fork()` very fast—only page tables are duplicated, not the actual memory contents.

---

## Relationship to Other Chapters

- **Process Creation** (`03-process-creation.md`) — fork/exec mechanics
- **fork() and exec()** (`04-fork-and-exec.md`) — detailed system call behavior
- **PIDs and PPIDs** (`02-pids-and-ppids.md`) — process identification
- **Process States** (`05-process-states.md`) — runtime states of a process
- **ELF and binaries** — relates to how programs are structured on disk

---

## Summary

```
PROGRAM (static)                    PROCESS (dynamic)
─────────────────                   ─────────────────
File on disk                        Instance in memory
ELF binary format                   Kernel process structure
No CPU usage                        Consumes CPU time
No memory footprint                 Own address space, heap, stack
Identified by path                  Identified by PID
Persistent                          Ephemeral (lifetime = execution)
Can be read by many                 Each has independent state
```

A **program** is what you write. A **process** is what the kernel runs.
