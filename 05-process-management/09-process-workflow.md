# Process Workflow

This chapter ties together everything in Chapter 05 into a complete, end-to-end view of how a process comes into existence, runs, interacts with the system, and terminates.

---

## Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│              COMPLETE PROCESS LIFECYCLE WORKFLOW                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  User types command                                                     │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐             │
│  │ Shell   │───▶│ fork()  │───▶│ exec()  │───▶│ Kernel  │             │
│  │ reads   │    │ creates │    │ replaces│    │ loads   │             │
│  │ command │    │ child   │    │ process │    │ program │             │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘             │
│                                                      │                  │
│       ┌──────────────────────────────────────────────┘                  │
│       ▼                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     PROCESS EXECUTION                            │   │
│  │                                                                   │   │
│  │  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐    │   │
│  │  │ Scheduler │   │ Syscalls │   │ Memory   │   │ Files    │    │   │
│  │  │ assigns  │──▶│ process  │──▶│ manager  │──▶│ system   │    │   │
│  │  │ CPU time │   │ requests │   │ handles  │   │ handles  │    │   │
│  │  └──────────┘   └──────────┘   └──────────┘   └──────────┘    │   │
│  │       │              │              │              │              │   │
│  │       └──────────────┴──────────────┴──────────────┘              │   │
│  │                              │                                    │   │
│  │                              ▼                                    │   │
│  │                     ┌─────────────────┐                          │   │
│  │                     │  Hardware (CPU, │                          │   │
│  │                     │  RAM, Disk, NIC)│                          │   │
│  │                     └─────────────────┘                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│                     ┌─────────────────┐                                │
│                     │  exit() called   │                                │
│                     │  → ZOMBIE state  │                                │
│                     │  → wait() by     │                                │
│                     │    parent        │                                │
│                     │  → TERMINATED    │                                │
│                     └─────────────────┘                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Why This Matters

- **Complete understanding**: Know what happens from keystroke to process exit
- **Debugging**: Trace issues at any stage of the lifecycle
- **Performance**: Identify bottlenecks in process creation, scheduling, I/O
- **System administration**: Manage services, troubleshoot hung processes
- **Security**: Understand permission checks, isolation boundaries

---

## Step-by-Step Walkthrough

### Step 1: Command → Shell

When you type a command in the terminal:

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 1: USER TYPES COMMAND                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  $ ls -la /tmp                                              │
│                                                             │
│  What happens:                                              │
│  1. Terminal emulator reads keystrokes from keyboard        │
│  2. Characters sent to shell (bash/zsh) via stdin           │
│  3. Shell reads line, parses into tokens:                   │
│     args[] = {"ls", "-la", "/tmp", NULL}                    │
│  4. Shell checks for builtins (cd, exit, export, etc.)     │
│  5. ls is NOT a builtin → shell prepares to fork            │
│                                                             │
│  Shell internals:                                           │
│    read_line() → parse_tokens() → check_builtin()          │
│    → not_builtin → prepare_fork()                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```bash
# Verify shell is bash
echo $SHELL
# /bin/bash

# Check what bash reads from
cat /proc/$$/fd/0   # stdin (keyboard)
cat /proc/$$/fd/1   # stdout (terminal)
cat /proc/$$/fd/2   # stderr (terminal)
```

### Step 2: Shell → fork()

The shell creates a child process that is a copy of itself:

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 2: SHELL CALLS fork()                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Parent: bash (PID 5000)                                    │
│  ┌──────────────────────────┐                              │
│  │  Shell code              │                              │
│  │  pid = fork();           │                               │
│  │  if (pid == 0) {         │  ← child path               │
│  │      execvp("ls", args); │                               │
│  │  } else {                │  ← parent path               │
│  │      waitpid(pid, &s, 0);│                               │
│  │  }                       │                               │
│  └────────────┬─────────────┘                              │
│               │ fork()                                      │
│               ▼                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Kernel:                                              │  │
│  │    1. Allocate new task_struct for child               │  │
│  │    2. Copy parent's memory pages (COW)                │  │
│  │    3. Copy parent's page tables                       │  │
│  │    4. Set child PID, parent PID                       │  │
│  │    5. Copy signal masks, file descriptors             │  │
│  │    6. Add child to scheduler run queue                │  │
│  └──────────────────────────────────────────────────────┘  │
│               │                                              │
│               ▼                                              │
│  Child: bash (PID 5001)                                     │
│  ┌──────────────────────────┐                              │
│  │  Copy of parent's state  │                              │
│  │  Same code, same data    │                              │
│  │  Own PID, own address    │                              │
│  │  space (COW)             │                              │
│  └──────────────────────────┘                              │
│                                                             │
│  fork() returns:                                            │
│    Parent: pid = 5001 (child's PID)                        │
│    Child:  pid = 0                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```bash
# Trace fork() calls
strace -f -e trace=process bash -c "ls /tmp"
# clone(child_stack=NULL, flags=CLONE_VFORK|...) = 5001
```

### Step 3: Child → exec()

The child process replaces its memory with the new program:

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 3: CHILD CALLS exec()                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Child process (PID 5001) calls execvp("ls", args):        │
│                                                             │
│  BEFORE exec():                                             │
│  ┌──────────────────────────┐                              │
│  │  Child memory            │                              │
│  │  ┌────────────────────┐  │                              │
│  │  │ bash code + data   │  │                              │
│  │  │ (COW from parent)  │  │                              │
│  │  └────────────────────┘  │                              │
│  └──────────────────────────┘                              │
│               │                                              │
│               ▼ execve()                                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Kernel:                                              │  │
│  │    1. Validate executable (ELF format, permissions)   │  │
│  │    2. Load ELF binary into new address space          │  │
│  │    3. Set up stack with argv[] and envp[]             │  │
│  │    4. Map dynamic libraries (ld-linux.so)             │  │
│  │    5. Set program counter to entry point              │  │
│  │    6. Preserve PID, file descriptors, signals         │  │
│  └──────────────────────────────────────────────────────┘  │
│               │                                              │
│               ▼                                              │
│  AFTER exec():                                              │
│  ┌──────────────────────────┐                              │
│  │  Child memory            │                              │
│  │  ┌────────────────────┐  │                              │
│  │  │ /bin/ls code + data│  │                              │
│  │  │ (completely new)   │  │                              │
│  │  └────────────────────┘  │                              │
│  └──────────────────────────┘                              │
│                                                             │
│  Note: exec() only returns on error!                       │
│  If successful, process image is replaced entirely.         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Step 4: Scheduler Assigns CPU

The scheduler picks which process runs and for how long:

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 4: PROCESS ENTERS SCHEDULER                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Process is now RUNNING (or in run queue):                  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              CFS Red-Black Tree                       │   │
│  │                                                       │   │
│  │                    ┌───────┐                          │   │
│  │                    │Task C │ vruntime=100 (lowest)    │   │
│  │                    │  ← picked first                  │   │
│  │                    └───┬───┘                          │   │
│  │                   ┌────┴────┐                         │   │
│  │              ┌────┴──┐ ┌────┴──┐                     │   │
│  │              │Task A  │ │Task E  │                     │   │
│  │              │vr=120  │ │vr=150  │                     │   │
│  │              └────────┘ └────────┘                     │   │
│  │                                                       │   │
│  │  ls (PID 5001) enters run queue with low vruntime    │   │
│  │  → Scheduler picks it quickly (no other work)        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Scheduler decisions:                                       │
│    • Nice value: ls starts at nice=0 (default)             │
│    • Policy: SCHED_OTHER (normal CFS)                      │
│    • CPU affinity: available CPUs (0-3)                    │
│    • Time slice: determined by CFS algorithm               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Step 5: Process Makes System Calls

The process interacts with the kernel through system calls:

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 5: PROCESS MAKES SYSCALLS                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ls execution flow:                                         │
│                                                             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐               │
│  │ openat() │──▶│ getdents │──▶│ stat()   │               │
│  │ open dir │   │ read dir │   │ get info │               │
│  └──────────┘   │ entries  │   │ for each │               │
│                 └──────────┘   │ file     │               │
│                               └────┬─────┘               │
│                                    │                       │
│                 ┌──────────────────┤                       │
│                 ▼                  ▼                       │
│          ┌──────────┐      ┌──────────┐                   │
│          │ write()  │      │ close()  │                   │
│          │ output   │      │ cleanup  │                   │
│          │ to fd 1  │      │          │                   │
│          └──────────┘      └──────────┘                   │
│                                                             │
│  Each syscall:                                              │
│    1. User space → kernel space (context switch)           │
│    2. Kernel validates arguments                          │
│    3. Kernel performs operation                             │
│    4. Kernel space → user space (context switch back)      │
│                                                             │
│  strace shows all syscalls:                                 │
│  strace ls /tmp                                            │
│    openat(AT_FDCWD, "/tmp", O_RDONLY|O_NONBLOCK) = 3       │
│    getdents64(3, /* entries */, 32768) = 42                │
│    stat("/tmp/file1.txt", {st_mode=0644, ...}) = 0         │
│    write(1, "file1.txt\n", 11) = 11                        │
│    close(3) = 0                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Step 6: Kernel Interacts with Hardware

The kernel mediates all hardware access:

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 6: KERNEL ↔ HARDWARE                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐                                              │
│  │ Process  │                                              │
│  │ (user)   │                                              │
│  └────┬─────┘                                              │
│       │ syscall                                             │
│       ▼                                                     │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                    KERNEL                             │  │
│  │                                                       │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │  │
│  │  │ VFS      │  │ Memory   │  │ Network  │          │  │
│  │  │ (file    │  │ Manager  │  │ Stack    │          │  │
│  │  │  system) │  │ (pages,  │  │ (TCP/IP, │          │  │
│  │  │          │  │  swap)   │  │  sockets)│          │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘          │  │
│  │       │              │              │                  │  │
│  │  ┌────┴──────────────┴──────────────┴────────────┐  │  │
│  │  │           Device Drivers                       │  │  │
│  │  └────┬──────────────┬──────────────┬────────────┘  │  │
│  └───────┼──────────────┼──────────────┼───────────────┘  │
│          │              │              │                    │
│          ▼              ▼              ▼                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                │
│  │  Disk    │  │   RAM    │  │ Network  │                │
│  │  (SATA,  │  │ (DDR4,   │  │ Card     │                │
│  │  NVMe)   │  │  pages)  │  │ (NIC)    │                │
│  └──────────┘  └──────────┘  └──────────┘                │
│                                                             │
│  ls /tmp reads directory from disk:                         │
│    1. VFS resolves path /tmp                                │
│    2. Calls filesystem driver (ext4, xfs, etc.)            │
│    3. Driver issues disk I/O (DMA to NVMe)                │
│    4. Data copied to page cache (RAM)                      │
│    5. Returned to process via buffer                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Step 7: Process Interactions

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 7: PROCESS ↔ SYSTEM INTERACTIONS                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                PROCESS                                │  │
│  │                                                       │  │
│  │  Memory          Files          Network               │  │
│  │  ┌─────┐        ┌─────┐        ┌─────┐              │  │
│  │  │Text │        │stdin│        │ TCP │              │  │
│  │  │Data │        │stdou│        │ UDP │              │  │
│  │  │Heap │        │stder│        │ Unix│              │  │
│  │  │Stack│        │ open│        │ sock│              │  │
│  │  │Mmap │        │ fds │        │ ets │              │  │
│  │  └─────┘        └─────┘        └─────┘              │  │
│  └───────┬────────────┬────────────┬────────────────────┘  │
│          │            │            │                         │
│          ▼            ▼            ▼                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                │
│  │  Page    │  │  VFS     │  │  Socket  │                │
│  │  Cache + │  │  Layer + │  │  Layer + │                │
│  │  Swap    │  │  Block   │  │  Netdev  │                │
│  │          │  │  Layer   │  │  Layer   │                │
│  └──────────┘  └──────────┘  └──────────┘                │
│                                                             │
│  Permissions checked at every interaction:                  │
│    • File access: uid/gid vs file owner/group/mode         │
│    • Network: capabilities, firewall rules                  │
│    • Memory: address space isolation per process           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Step 8: Process Exits

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 8: PROCESS EXIT                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ls finishes, calls exit(0):                               │
│                                                             │
│  exit(0) called:                                           │
│    1. Run atexit() handlers (registered functions)         │
│    2. Flush stdio buffers (printf, fprintf, etc.)          │
│    3. Close open file descriptors                          │
│    4. Release memory (unmap pages)                         │
│    5. Set exit status (0 = success)                        │
│    6. Send SIGCHLD to parent (shell)                       │
│    7. Kernel changes state to ZOMBIE                       │
│                                                             │
│  ┌──────────────────────────┐                              │
│  │  Process State:           │                              │
│  │  RUNNING → ZOMBIE         │                              │
│  │                           │                              │
│  │  Exit status stored in    │                              │
│  │  kernel's process table   │                              │
│  │                           │                              │
│  │  Process entry still      │                              │
│  │  exists (PID, exit code)  │                              │
│  │  but no memory/CPU        │                              │
│  └──────────────────────────┘                              │
│                                                             │
│  exit() vs _exit():                                         │
│    exit(0)    — flushes buffers, runs handlers, slower     │
│    _exit(0)   — immediate, no cleanup, faster              │
│    Use _exit() in child after fork() to avoid double flush │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Step 9: Zombie → Reaped

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 9: PARENT REAPS CHILD (wait())                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Shell receives SIGCHLD:                                   │
│    1. Shell calls waitpid(pid, &status, WNOHANG)           │
│    2. Kernel provides exit status                          │
│    3. Process table entry freed                            │
│    4. PID can be reused                                    │
│                                                             │
│  ┌──────────────────┐     ┌──────────────────┐            │
│  │  Zombie State     │────▶│  Terminated      │            │
│  │  (Z)              │wait()  (removed)       │            │
│  │                   │     │                  │            │
│  │  PID still exists │     │  PID freed       │            │
│  │  Exit code stored │     │  Can be reused   │            │
│  │  Waiting for      │     │                  │            │
│  │  parent to call   │     │                  │            │
│  │  wait()           │     │                  │            │
│  └──────────────────┘     └──────────────────┘            │
│                                                             │
│  If parent doesn't call wait():                            │
│    • Zombie accumulates (PID entry used)                   │
│    • Eventually PID space could fill up                    │
│    • Fix: parent must call wait() or use SA_NOCLDWAIT      │
│    • Orphan zombies reparent to PID 1 (init) which reaps   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Complete Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COMPLETE PROCESS WORKFLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────┐                                                                │
│  │  USER   │                                                                │
│  │ types   │                                                                │
│  │ command │                                                                │
│  └────┬────┘                                                                │
│       │                                                                      │
│       ▼                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  STEP 1: SHELL                                                       │   │
│  │  • Read input (readline/getchar)                                     │   │
│  │  • Parse tokens (strtok)                                             │   │
│  │  • Check builtins (cd, exit, export)                                │   │
│  │  • External command → fork                                           │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  STEP 2: fork()                                                      │   │
│  │  • Kernel allocates new task_struct                                  │   │
│  │  • Copy-on-Write memory pages                                        │   │
│  │  • Copy file descriptors, signals, credentials                      │   │
│  │  • Child added to scheduler run queue                               │   │
│  │  • Returns: 0 to child, child PID to parent                        │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  STEP 3: exec()                                                      │   │
│  │  • Kernel loads ELF binary into new address space                    │   │
│  │  • Maps text, data, heap, stack segments                             │   │
│  │  • Sets up dynamic linker (ld-linux.so)                             │   │
│  │  • Initializes argv[], envp[]                                        │   │
│  │  • Jumps to program entry point (_start → main)                    │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  STEP 4: SCHEDULER                                                   │   │
│  │  • Process enters RUNNABLE state                                     │   │
│  │  • CFS picks process with lowest vruntime                           │   │
│  │  • Assigned to available CPU core                                    │   │
│  │  • Time slice determined by nice value + load                       │   │
│  │  • Context switch: save old, load new registers                    │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  STEP 5: EXECUTION                                                   │   │
│  │                                                                       │   │
│  │  User Space                     Kernel Space                         │   │
│  │  ┌──────────────┐              ┌──────────────────┐                 │   │
│  │  │ Instructions │──syscall───▶│ System call handler│                │   │
│  │  │ execute      │              │ validates args    │                 │   │
│  │  │              │◀──return────│ performs operation │                 │   │
│  │  └──────────────┘              └──────────────────┘                 │   │
│  │                                                                       │   │
│  │  Interactions:                                                        │   │
│  │    • Memory: malloc/brk/mmap → page tables, physical pages          │   │
│  │    • Files: open/read/write → VFS, block device, disk               │   │
│  │    • Network: socket/send/recv → TCP/IP stack, NIC                  │   │
│  │    • Signals: sent by kernel/other processes                        │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  STEP 6: HARDWARE INTERACTION                                        │   │
│  │                                                                       │   │
│  │  ┌─────────────────────────────────────────────────────────────┐   │   │
│  │  │                    KERNEL                                   │   │   │
│  │  │  VFS ──▶ Filesystem Driver ──▶ Block Layer ──▶ Disk Driver │   │   │
│  │  │  MM  ──▶ Page Allocator   ──▶ TLB       ──▶ CPU/MMU      │   │   │
│  │  │  Net ──▶ Socket Layer     ──▶ Protocol  ──▶ NIC Driver   │   │   │
│  │  └─────────────────────────────────────────────────────────────┘   │   │
│  │                              │                                      │   │
│  │                              ▼                                      │   │
│  │                     ┌─────────────────┐                            │   │
│  │                     │    HARDWARE      │                            │   │
│  │                     │  CPU  RAM  Disk  │                            │   │
│  │                     │  NIC  GPU  USB   │                            │   │
│  │                     └─────────────────┘                            │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  STEP 7: EXIT                                                        │   │
│  │  • exit(0) called (or _exit())                                      │   │
│  │  • atexit() handlers run                                            │   │
│  │  • stdio buffers flushed                                             │   │
│  │  • File descriptors closed                                           │   │
│  │  • Memory released (pages freed)                                    │   │
│  │  • Exit status saved                                                 │   │
│  │  • SIGCHLD sent to parent                                            │   │
│  │  • State → ZOMBIE                                                   │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  STEP 8: REAPING                                                     │   │
│  │  • Parent calls wait()/waitpid()                                    │   │
│  │  • Exit status retrieved                                            │   │
│  │  • Process table entry freed                                         │   │
│  │  • PID can be reused                                                │   │
│  │  • State → TERMINATED (removed from system)                        │   │
│  │                                                                       │   │
│  │  Shell prints next prompt "$ "                                      │   │
│  │  Ready for next command                                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Process and System Interaction Map

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              PROCESS ↔ SYSTEM INTERACTION MAP                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                           ┌──────────────┐                                 │
│                           │   PROCESS    │                                 │
│                           │   (User)     │                                 │
│                           └──────┬───────┘                                 │
│                                  │                                          │
│          ┌───────────────────────┼───────────────────────┐                 │
│          │                       │                       │                 │
│          ▼                       ▼                       ▼                 │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐            │
│  │   MEMORY     │      │    FILES     │      │   NETWORK    │            │
│  │              │      │              │      │              │            │
│  │  Text (code) │      │  stdin (0)   │      │  Sockets     │            │
│  │  Data (gvar) │      │  stdout (1)  │      │  TCP/UDP     │            │
│  │  Heap (malloc│      │  stderr (2)  │      │  UNIX domain │            │
│  │  Stack (local│      │  open() fds  │      │  pipes       │            │
│  │  mmap()      │      │  /proc/self  │      │              │            │
│  └──────┬───────┘      └──────┬───────┘      └──────┬───────┘            │
│         │                     │                     │                      │
│         ▼                     ▼                     ▼                      │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                          KERNEL                                      │  │
│  │                                                                      │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  │  │
│  │  │  VM (page  │  │  VFS       │  │  Socket    │  │  Scheduler │  │  │
│  │  │  tables,   │  │  (unified  │  │  layer     │  │  (CFS,     │  │  │
│  │  │  swap,     │  │  file API) │  │  (TCP/IP,  │  │  RT,       │  │  │
│  │  │  COW)      │  │            │  │  UDP)      │  │  priority) │  │  │
│  │  └────────────┘  └────────────┘  └────────────┘  └────────────┘  │  │
│  │                                                                      │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  │  │
│  │  │  Signal    │  │  Cgroup    │  │  Namespace │  │  Security  │  │  │
│  │  │  system    │  │  (resource │  │  (PID,     │  │  (SELinux, │  │  │
│  │  │            │  │  control)  │  │  net, user)│  │  AppArmor) │  │  │
│  │  └────────────┘  └────────────┘  └────────────┘  └────────────┘  │  │
│  └──────────────────────────────┬────────────────────────────────────┘  │
│                                 │                                        │
│                                 ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                        HARDWARE                                     │  │
│  │  CPU   RAM   Disk (SATA/NVMe)   NIC   GPU   USB   TPM            │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Important Commands for Process Debugging

### Process Inspection

```bash
# View all processes
ps aux
ps -ef
ps -eo pid,ppid,stat,comm,%cpu,%mem,etime

# View process tree
pstree
pstree -p    # show PIDs
pstree -a    # show arguments

# View specific process details
cat /proc/<pid>/status    # detailed status
cat /proc/<pid>/maps      # memory map
cat /proc/<pid>/fd/       # open file descriptors
cat /proc/<pid>/cmdline   # command line (null-separated)
cat /proc/<pid>/environ   # environment variables
cat /proc/<pid>/limits    # resource limits
cat /proc/<pid>/stack     # kernel stack trace
cat /proc/<pid>/wchan     # what process is waiting on
```

### Tracing System Calls

```bash
# Trace all system calls
strace ls /tmp

# Trace specific syscall types
strace -e trace=file ls /tmp        # file operations only
strace -e trace=network curl url    # network operations only
strace -e trace=process ps          # process operations only
strace -e trace=signal kill -TERM 1 # signal operations only

# Trace with timing
strace -T ls /tmp                   # time per syscall
strace -c ls /tmp                   # summary of syscall counts

# Follow child processes
strace -f bash -c "ls | grep txt"
```

### Process Profiling

```bash
# CPU profiling with perf
perf top                          # live CPU profiling
perf record -g ./my_program       # record profile
perf report                       # view profile

# Memory profiling
valgrind --leak-check=full ./my_program
valgrind --tool=massif ./my_program
ms_print massif.out.<pid>         # visualize memory

# System-wide profiling
top -H -p <pid>                   # threads
htop                              # interactive top
atop                              # advanced top
glances                           # comprehensive monitoring
```

### Signal Inspection

```bash
# Check pending/blocked/ignored signals
cat /proc/<pid>/status | grep Sig
# SigPnd: pending signals
# SigBlk: blocked signals
# SigIgn: ignored signals
# SigCgt: caught (handled) signals

# Check signal handler
cat /proc/<pid>/status | grep SigCgt
# Bitmask of signals with custom handlers

# Decode signal bitmask
python3 -c "
import sys
mask = int(sys.argv[1], 16)
signals = {1:'HUP', 2:'INT', 3:'QUIT', 4:'ILL', 5:'TRAP',
           6:'ABRT', 7:'BUS', 8:'FPE', 9:'KILL', 10:'USR1',
           11:'SEGV', 12:'USR2', 13:'PIPE', 14:'ALRM', 15:'TERM',
           17:'CHLD', 18:'CONT', 19:'STOP', 20:'TSTP', 28:'WINCH'}
for bit, name in signals.items():
    if mask & (1 << (bit-1)):
        print(f'  SIG{name}')
" 0000000000000046
```

### Resource Limits

```bash
# View resource limits
ulimit -a

# View limits for a specific process
cat /proc/<pid>/limits

# Set limits in shell
ulimit -n 1024      # max open files
ulimit -u 100       # max user processes

# Set limits for daemon
# /etc/security/limits.conf
# <domain>  <type>  <item>  <value>
# myuser    soft    nofile  65535
# myuser    hard    nofile  65535
```

---

## Practical Examples

### Example 1: Complete Lifecycle Trace

```bash
# Trace a simple command through its entire lifecycle
strace -f -e trace=process,signal,clone bash -c "echo hello"
# clone(child_stack=NULL, flags=CLONE_VFORK|...) = 12345
# --- SIGCHLD {si_signo=SIGCHLD, si_code=CLD_EXITED, si_pid=12345, ...} ---
# wait4(12345, [{WIFEXITED(s) && WEXITSTATUS(s) == 0}], 0, NULL) = 12345

# Detailed trace of ls
strace -f -e trace=all ls /tmp 2>&1 | head -50
```

### Example 2: Debug a Hung Process

```bash
# Find process in D state (uninterruptible sleep)
ps aux | awk '$8 == "D"'
# USER  PID %CPU %MEM  VSZ  RSS TTY STAT START TIME COMMAND
# root 5678 0.0 0.0    0    0 ?   D    10:00 0:00 [kworker/u8:2]

# Check what it's waiting on
cat /proc/5678/wchan
# wait_on_page_bit

# Check kernel stack
cat /proc/5678/stack
# [<ffffffff81234567>] wait_on_page_bit+0x47
# [<ffffffff81234589>] io_schedule+0x18

# Check open files
ls -la /proc/5678/fd/

# Check resources
cat /proc/5678/limits
```

### Example 3: Monitor Process Creation in Real-Time

```bash
# Watch for new processes
while true; do
    ps -eo pid,ppid,etime,comm --sort=-pid | head -5
    sleep 1
done

# Watch for specific process
inotifywait -m /proc/ -e create -e delete 2>/dev/null | head -20

# Monitor fork/exec with strace
strace -f -e clone,clone3,execve -p <pid>
```

### Example 4: System-Wide Process Overview

```bash
# Process count by state
ps -eo stat | sort | uniq -c | sort -rn
#  234 S
#   12 R
#    3 D
#    2 Z
#    1 T

# Top CPU consumers
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -10

# Top memory consumers
ps -eo pid,comm,%cpu,%mem --sort=-%mem | head -10

# Process creation rate
ps -eo pid | wc -l          # current count
sleep 5
ps -eo pid | wc -l          # count after 5 seconds
# difference = creation rate

# System load
uptime
# 10:00:00 up 45 days,  load average: 1.23, 0.98, 0.87
# 1-min, 5-min, 15-min averages
# Compare to CPU count: if load > CPUs, system is overloaded
```

---

## Troubleshooting

### Process Stuck in Zombie State

```bash
# Find zombies
ps aux | awk '$8 == "Z"'
# 7890 Z+   python3 <defunct>

# Find parent
ps -p 7890 -o pid,ppid,stat,comm
#   PID  PPID STAT COMMAND
#  7890  4566 Z    python3

# Solution 1: Signal parent to reap
kill -SIGCHLD 4566

# Solution 2: Fix parent code (must call wait())
# Solution 3: Kill buggy parent (zombies reparent to init)
kill -9 4566
```

### Process Uses 100% CPU

```bash
# Find CPU hog
top -H -b -n1 | head -20

# Check what it's doing
strace -p <pid> -c           # syscall summary
perf top -p <pid>            # CPU profile
cat /proc/<pid>/stack        # kernel stack

# Check if it's a known issue
dmesg | tail -20
journalctl --since "1 hour ago" | grep -i error
```

### Process Can't Be Killed

```bash
# Check if process is in D state
ps -p <pid> -o stat=
# D = uninterruptible sleep (cannot be killed)

# Check if signal is ignored
cat /proc/<pid>/status | grep SigIgn
# SigIgn: 0000000000000004  → bit 3 = SIGQUIT ignored

# Try SIGKILL
kill -9 <pid>

# If still alive (D state): must wait for I/O to complete
# Check disk health
smartctl -a /dev/sda
dmesg | grep -i error
```

### Process Limit Reached

```bash
# Check current process count
ps -eo pid | wc -l

# Check limit
ulimit -u

# Find processes by user
ps -u <user> | wc -l

# Set higher limits
# /etc/security/limits.conf:
# <user>  soft  nproc  65535
# <user>  hard  nproc  65535
```

---

## Common Mistakes

1. **Not understanding fork() returns** — 0 in child, child PID in parent
2. **Using exit() in child after fork()** — double-flush of stdio buffers
3. **Not calling wait()** — zombie accumulation
4. **Sending SIGKILL immediately** — process has no chance to clean up
5. **Ignoring SIGCHLD** — zombies accumulate (Linux auto-reaps with SIG_IGN)
6. **Not checking exec() return** — exec only returns on error
7. **Assuming process order** — processes run independently, order is non-deterministic
8. **Forgetting zombie cleanup** — long-running processes must reap children
9. **Not using volatile sig_atomic_t** — signal handler race conditions
10. **Running daemons as root** — use dedicated users for each service

---

## Key Takeaways

```
Complete Process Workflow:

  1. SHELL reads command, parses tokens
  2. FORK() creates child (COW memory)
  3. EXEC() replaces child with new program
  4. SCHEDULER assigns CPU (CFS, nice values)
  5. EXECUTION — instructions run, syscalls made
  6. KERNEL mediates hardware access (disk, RAM, NIC)
  7. INTERACTIONS — memory, files, network, permissions
  8. EXIT() — cleanup, state → ZOMBIE
  9. WAIT() by parent — state → TERMINATED

  Key System Calls:
    fork()   — create child process
    exec()   — replace process image
    exit()   — terminate process
    wait()   — reap child process
    kill()   — send signal to process
    _exit()  — immediate exit (no cleanup)

  Process States:
    R (Running)    → on CPU or in run queue
    S (Sleeping)   → waiting, can be interrupted
    D (Disk sleep) → waiting, cannot be interrupted
    T (Stopped)    → suspended, resumed with SIGCONT
    Z (Zombie)     → dead, waiting for parent to reap

  Debugging Tools:
    ps, top, htop        — process inspection
    strace               — trace system calls
    perf                 — CPU profiling
    /proc/<pid>/         — process kernel info
    ltrace               — trace library calls
```

---

## See Also

- [Programs vs Processes](01-programs-vs-processes.md) — what a program becomes when executed
- [PIDs and PPIDs](02-pids-and-ppids.md) — process identification and parent-child relationships
- [Process Creation](03-process-creation.md) — how processes are created
- [fork() and exec()](04-fork-and-exec.md) — fork/exec mechanics in detail
- [Process States](05-process-states.md) — the five process states
- [Process Scheduling](06-process-scheduling.md) — how processes get CPU time
- [Signals](07-signals.md) — signal handling and delivery
- [Daemons](08-daemons.md) — background service processes
