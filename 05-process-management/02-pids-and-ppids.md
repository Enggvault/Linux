# PIDs and PPIDs

Every process in Linux is identified by a **Process ID (PID)**. Every process (except PID 1) has a **Parent Process ID (PPID)** that identifies the process that created it.

---

## Process ID (PID)

The PID is a unique integer assigned to each process by the kernel. It is the primary handle used to manage processes.

### Finding PIDs

```bash
# PID of a running command
pidof sshd
# 1234

# PID via $$
echo $$
# 4567

# PID of current shell's parent
echo $PPID
# 4566

# PID using pgrep
pgrep -l nginx
# 891 nginx: master process
# 892 nginx: worker process

# All PIDs of a specific program
pgrep -a bash
# 4567 bash
# 7890 bash
```

### Viewing PID Information

```bash
# Quick PID listing
ps -eo pid,ppid,comm | head
#   PID  PPID COMMAND
#     1     0 systemd
#   234     1 sshd
#   456   234 sshd
#   789   456 bash

# Detailed process info
ps -fp 1234
#   UID   PID  PPID  C STIME TTY          TIME CMD
#  1000  1234   567  0 10:00 pts/0    00:00:00 bash

# Top-style view with PIDs
top -bn1 | head -20
```

---

## Parent Process ID (PPID)

The PPID links every process to its creator. This forms a tree structure.

### Process Tree

```
PID 1 (systemd/init)
│
├── PID 100 (sshd)
│   ├── PID 500 (sshd)          ← session for user A
│   │   └── PID 501 (bash)
│   │       └── PID 600 (vim)
│   │
│   └── PID 510 (sshd)          ← session for user B
│       └── PID 511 (bash)
│           └── PID 520 (python3 app.py)
│
├── PID 200 (nginx)
│   ├── PID 201 (nginx: master)
│   ├── PID 210 (nginx: worker)
│   ├── PID 211 (nginx: worker)
│   └── PID 212 (nginx: worker)
│
├── PID 300 (cron)
│   └── PID 400 (atd)
│
└── PID 50 (dbus-daemon)
```

### Viewing the Process Tree

```bash
# pstree: display process tree
pstree
pstree -p          # include PIDs
pstree -p -u       # include user transitions
pstree -a          # include command line arguments

# Example output:
# systemd─┬─NetworkManager───2*[{NetworkManager}]
#         ├─sshd───sshd───bash───pstree
#         ├─nginx───3*[nginx]
#         └─systemd-journal

# Tree of a specific process and its descendants
pstree -p 1234

# ps showing parent-child relationships
ps -eo pid,ppid,comm --forest
#   PID  PPID COMMAND
#     1     0 systemd
#   100     1 sshd
#   500   100 sshd
#   501   500 bash
#   600   501 vim
```

---

## The /proc Filesystem and Process Info

The kernel exposes process information through the `/proc` virtual filesystem.

### /proc/[pid]/status

```bash
# View process status
cat /proc/$$/status
# Name:   bash
# State:  S (sleeping)
# Tgid:   4567
# Pid:    4567
# PPid:   4566
# TracerPid:      0
# Uid:    1000    1000    1000    1000
# Gid:    1000    1000    1000    1000
# FDSize: 256
# Threads:        1
# SigQ:   0/30720
# SigPnd: 0000000000000000
# SigBlk: 0000000000000000
# SigIgn: 0000000000100000
# SigCgt: 0000000180000000
# CapEff: 0000000000000000
# CapBnd: 0000003fffffffff
# CapPrm: 0000000000000000
# CapInh: 0000000000000000
# Seccomp:       0
# voluntary_ctxt_switches:        1234
# nonvoluntary_ctxt_switches:     56
```

### Key /proc/[pid]/ Files

| File                  | Description                                    |
|-----------------------|------------------------------------------------|
| `/proc/[pid]/status`  | Process status (name, state, PID, PPID, etc.)  |
| `/proc/[pid]/stat`    | Single-line status for programmatic parsing     |
| `/proc/[pid]/cmdline` | Command line arguments (null-separated)         |
| `/proc/[pid]/exe`     | Symlink to the executable file                  |
| `/proc/[pid]/cwd`     | Symlink to the current working directory        |
| `/proc/[pid]/fd/`     | Directory of open file descriptors               |
| `/proc/[pid]/maps`    | Memory mappings                                 |
| `/proc/[pid]/environ` | Environment variables                           |
| `/proc/[pid]/oom_score` | OOM killer score (higher = more likely to kill) |
| `/proc/[pid]/limits`  | Resource limits                                 |

```bash
# Read a process's command line
cat /proc/1/cmdline | tr '\0' ' '
# /sbin/init

# Check open file descriptors
ls -la /proc/$$/fd
# lrwx------ 1 tushar tushar 64 ... 0 -> /dev/pts/0
# lrwx------ 1 tushar tushar 64 ... 1 -> /dev/pts/0
# lrwx------ 1 tushar tushar 64 ... 2 -> /dev/pts/0

# Check which file a process has open
ls -la /proc/$(pgrep -o nginx)/fd | head
```

---

## PID 1: The Init Process

PID 1 is the first user-space process started by the kernel. It is the ancestor of all other processes.

### Modern Linux: systemd

```bash
# PID 1 is typically systemd (or init)
ps -p 1 -o pid,comm
#   PID COMMAND
#     1 systemd

# What PID 1 looks like
cat /proc/1/status | head -10
# Name:   systemd
# State:  S (sleeping)
# Pid:    1
# PPid:   0

# Verify init system
readlink /sbin/init
# /lib/systemd/systemd
```

### PID 1 Responsibilities

```
┌──────────────────────────────────────────────────┐
│                   PID 1 (systemd)                 │
├──────────────────────────────────────────────────┤
│  • First process (kexec'd by kernel)             │
│  • Reaps orphaned zombies (see PPID → 1)         │
│  • Manages system services (unit files)           │
│  • Manages user sessions (logind)                 │
│  • Handles system shutdown/reboot                 │
│  • Mounts filesystems (via mount units)           │
│  • Sets hostname, locale, timezone                │
│  • Applies sysctl settings                        │
└──────────────────────────────────────────────────┘
```

### PID 0: The Kernel

```bash
# PID 0 is the kernel's scheduler (swapper/idle)
ps -p 0 -o pid,comm
#   PID COMMAND
#     0 swapper/0

# You cannot signal or interact with PID 0
# It only runs when no other process needs the CPU
```

---

## PID Recycling

PIDs are finite and recycled by the kernel.

### PID Space

```bash
# Check the maximum PID value (default: 32768)
cat /proc/sys/kernel/pid_max
# 32768

# On 64-bit systems, this can be increased up to 4194304
sudo sysctl -w kernel.pid_max=4194304

# Check the current range
cat /proc/sys/kernel/pid_max
```

### How PID Recycling Works

```
PID Space: 1 ──────────────────────────────────── 32768
           │                                       │
           │  ┌─ Active PIDs (in use)             │
           │  │                                   │
           │  ▼                                   │
           ├─ 1 (systemd)                        │
           ├─ 100 (sshd)                         │
           ├─ 200 (nginx)                        │
           ├─ ...                                 │
           ├─ 3000 (bash)                        │
           │                                       │
           │  ┌─ Freed PIDs (available for reuse) │
           │  │                                   │
           │  ▼                                   │
           ├─ 234 (was sshd, now terminated)      │
           ├─ 567 (was python, now terminated)    │
           │  ...                                 │
           └───────────────────────────────────────│

The kernel:
1. Allocates PIDs incrementally
2. Wraps around when pid_max is reached
3. Skips PIDs still in use
4. Does NOT reuse PIDs immediately (avoids race conditions)
```

```bash
# Demonstrate PID assignment
for i in $(seq 1 5); do
    sleep 300 &
    echo "PID: $!"
done
# PID: 12345
# PID: 12346
# PID: 12347
# PID: 12348
# PID: 12349

# Kill them and observe recycling
kill %1 %2 %3 %4 %5
sleep 1

# New processes may get recycled PIDs
sleep 300 &
echo "PID: $!"
# PID: 12345  (recycled)
```

---

## Orphan Processes

An orphan is a process whose parent has terminated. It is reparented to PID 1 (or a subreaper).

### Orphan Lifecycle

```
Before parent exits:
┌──────────────┐
│  Parent      │  PID 1000
│  (bash)      │
└──────┬───────┘
       │ fork()
       ▼
┌──────────────┐
│  Child       │  PID 1001
│  (sleep)     │  PPID: 1000
└──────────────┘

Parent exits (Ctrl+D):
┌──────────────┐
│  Parent      │  PID 1000  ← TERMINATED
│  (bash)      │
└──────────────┘

Child is orphaned and reparented:
┌──────────────┐
│  Child       │  PID 1001
│  (sleep)     │  PPID: 1  ← reparented to systemd
└──────────────┘
```

### Creating and Observing Orphans

```bash
# Create an orphan: parent exits, child continues
bash -c 'sleep 300 & echo "Child PID: $!"; exit'
# Child PID: 12345

# The child is now an orphan
ps -p 12345 -o pid,ppid,comm
#   PID  PPID COMMAND
#  12345     1 sleep

# Find all orphan processes
ps -eo pid,ppid,comm | awk '$2 == 1 && $1 != 1' | head
#   PID  PPID COMMAND
#   100     1 systemd (not an orphan, it's a service)
#   12345   1 sleep   ← orphan
```

### Subreapers

A process can become a subreaper using `prctl(PR_SET_CHILD_SUBREAPER, 1)`. When its children are orphaned, they reparent to the subreaper instead of PID 1.

```bash
# systemd uses this for service management
# When a service process forks children, those children
# reparent to the service manager (subreaper) instead of PID 1
```

---

## Zombie Processes

A zombie is a process that has terminated but whose parent has not yet called `wait()` to read its exit status.

### Zombie Lifecycle

```
Step 1: Child calls exit()
┌──────────────┐
│  Child       │  PID 1001  State: Z (zombie)
│  (exit)      │  Exit status stored in kernel
└──────────────┘

Step 2: Kernel keeps entry until parent reaps
┌──────────────┐
│  Kernel      │  Still has process table entry
│  Process     │  PID 1001, exit status: 0
│  Table       │
└──────────────┘

Step 3: Parent calls wait()/waitpid()
┌──────────────┐
│  Parent      │  PID 1000
│  (bash)      │  └── wait() reads exit status
└──────────────┘

Step 4: Kernel removes process table entry
┌──────────────┐
│  Kernel      │  PID 1001 freed
│  Process     │  Resources released
│  Table       │
└──────────────┘
```

### Finding Zombies

```bash
# Find all zombie processes
ps aux | awk '$8 == "Z" {print}'
# USER       PID  %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
# tushar    5678  0.0  0.0      0     0 ?        Z    10:00   0:00 [defunct]

# Or using ps format
ps -eo pid,ppid,stat,comm | grep Z
#  5678  4566 Z     python3 <defunct>

# Check what the zombie was
cat /proc/5678/status 2>/dev/null | grep Name
# Name:   python3

# Count zombies
ps -eo stat | grep -c Z
# 2
```

### Zombie Impact

```
┌─────────────────────────────────────────────────────────┐
│              Zombie Process Impact                       │
├─────────────────────────────────────────────────────────┤
│  • Minimal resource usage (no CPU, no memory)           │
│  • Consumes one PID (minor)                             │
│  • Kernel process table entry remains                   │
│  • Hundreds/thousands of zombies = problem              │
│  • Parent bug: not calling wait()                       │
│  • Fix: kill the parent (orphans → PID 1 reaps)        │
└─────────────────────────────────────────────────────────┘
```

### Cleaning Up Zombies

```bash
# Method 1: Kill the parent (if parent is buggy)
kill -9 <parent_pid>
# Zombies reparent to PID 1, which calls wait() and reaps them

# Method 2: Send SIGCHLD to parent (remind it to wait)
kill -SIGCHLD <parent_pid>

# Method 3: Find and fix the bug in the parent process
# The parent must call wait() or waitpid() after fork()
```

### Demonstrating Zombie Creation

```bash
# Create a zombie process (bash won't wait for background children)
bash -c '
    sleep 300 &
    sleep 300 &
    sleep 300 &
    wait  # bash waits here, but only for first child
' &

# Check for zombies after the shell exits
ps aux | grep Z
```

---

## Practical Examples

### Find a Process by Name

```bash
# Find PID of a running program
pgrep -l nginx
# 201 nginx: master process
# 210 nginx: worker process

# Find PID with full path
pgrep -a nginx
# 201 nginx: master process /usr/sbin/nginx

# Find all bash processes for current user
pgrep -u $USER bash
```

### Track Process Creation

```bash
# Follow process creation in real-time
# Terminal 1: watch for new processes
watch -n 0.5 'ps -eo pid,ppid,comm --sort=-pid | head -20'

# Terminal 2: create new processes
for i in $(seq 1 10); do sleep 60 & done

# Observe PIDs incrementing and parent-child relationships
```

### Find Process by PID

```bash
# What is this process?
PID=1234
ps -p $PID -o pid,ppid,user,comm,args
cat /proc/$PID/cmdline | tr '\0' ' '
ls -la /proc/$PID/exe
ls -la /proc/$PID/cwd
cat /proc/$PID/environ | tr '\0' '\n'
```

---

## Summary

```
PID  = Process Identifier (unique number)
PPID = Parent Process Identifier (who created this process)

PID 0  = Kernel scheduler (swapper)
PID 1  = Init (systemd) — ancestor of all user processes
PID 2+ = Regular user processes

Orphan  = Parent exited, reparented to PID 1
Zombie  = Exited, parent hasn't called wait() yet

Process Tree:
  PID 1 (systemd)
    ├── PID 100 (service A)
    │     └── PID 200 (worker)
    └── PID 150 (service B)
          └── PID 250 (worker)
```

---

## See Also

- [Programs vs Processes](01-programs-vs-processes.md) — static vs dynamic entities
- [Process Creation](03-process-creation.md) — fork/exec mechanics
- [Process States](05-process-states.md) — what the STAT column means
- [Daemons](08-daemons.md) — long-running background processes
