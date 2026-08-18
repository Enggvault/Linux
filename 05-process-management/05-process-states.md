# Process States

Every process in Linux exists in one of several defined states. Understanding these states is essential for diagnosing system behavior, debugging hangs, and managing system resources.

---

## The Five Process States

```
┌─────────────────────────────────────────────────────────────┐
│                    PROCESS STATE DIAGRAM                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    ┌─────────────┐                          │
│         fork() ──▶│  TASK_INIT  │ (being created)          │
│                    └──────┬──────┘                          │
│                           │                                 │
│                           ▼                                 │
│                    ┌─────────────┐                          │
│                    │   RUNNING   │ ◀─────── Scheduler ─────┐
│                    │    (R)      │ ────▶ picks to run ─────┤
│                    └──┬──────┬──┘                          │
│                       │      │                              │
│           schedule()  │      │  schedule()                 │
│           (preempted) │      │  (blocks on I/O)            │
│                       │      │                              │
│                       │      ▼                              │
│                       │ ┌─────────────┐                     │
│                       │ │  SLEEPING   │                     │
│                       │ │  INTERRUPT- │ ◀── Signal? ──┐    │
│                       │ │  IBLE (S)   │ ──── Yes ────┘    │
│                       │ └──────┬──────┘                    │
│                       │        │                           │
│                       │        │ I/O completes             │
│                       │        │ (wakes up)                │
│                       │        └──────▶ RUNNING            │
│                       │                                     │
│                       │                                     │
│                       ▼                                     │
│                ┌─────────────┐                              │
│                │  SLEEPING   │                              │
│                │  UNINTERRUPT-│ ◀── Cannot be killed       │
│                │  IBLE (D)   │     (waiting for disk)      │
│                └──────┬──────┘                              │
│                       │                                     │
│                       │ I/O completes                       │
│                       └──────▶ RUNNING                      │
│                                                             │
│         ┌──────────────────────────────────┐                │
│         │         STOPPED (T)              │                │
│         │  ▲                               │                │
│         │  │ SIGSTOP / SIGTSTP            │                │
│         │  │                               │                │
│         │  ▼ SIGCONT                       │                │
│         │  RUNNING ◀──────────────────────▶│                │
│         └──────────────────────────────────┘                │
│                                                             │
│                ┌─────────────┐                              │
│                │   ZOMBIE    │ ◀── exit() called            │
│                │    (Z)      │     (waiting for parent      │
│                └──────┬──────┘      to call wait())         │
│                       │                                     │
│                       │ wait() called by parent             │
│                       └──────▶ TERMINATED (removed)         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## State Descriptions

### Running (R)

The process is either currently executing on a CPU or is in the run queue waiting to be scheduled.

```bash
# Find all running processes
ps aux | awk '$8 == "R"'
# USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
# root         9 99.5  0.0      0     0 ?        R    10:00  10:00 [kworker/0:1]
```

```
Running (R) means:
┌─────────────────────────────────────────────┐
│  • Currently on CPU (executing instructions) │
│  OR                                          │
│  • In the run queue, ready to execute        │
│  • Scheduler will pick it up next            │
│  • Can be preempted by higher priority       │
└─────────────────────────────────────────────┘
```

### Sleeping — Interruptible (S)

The process is waiting for an event (I/O completion, signal, timer) and can be interrupted by signals.

```bash
# Most idle processes are in this state
ps aux | awk '$8 == "S" {print $2, $11}' | head
# 1 /sbin/init
# 234 /usr/sbin/sshd
# 456 -bash
```

```
Sleeping (Interruptible) means:
┌─────────────────────────────────────────────┐
│  • Waiting for something (disk, network,     │
│    user input, timer, IPC)                  │
│  • Can be killed with any signal            │
│  • Normal idle state for most processes     │
│  • Wakes up when event occurs               │
└─────────────────────────────────────────────┘
```

### Sleeping — Uninterruptible (D)

The process is waiting for I/O (typically disk) and cannot be interrupted by any signal, not even SIGKILL.

```bash
# Processes in D state (usually disk I/O)
ps aux | awk '$8 == "D"'
# USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
# root      1234  0.0  0.0      0     0 ?        D    10:05  0:00 [kworker/u8:2]

# What's in D state (from /proc)
cat /proc/1234/status | grep State
# State:  D (disk sleep)
```

```
Sleeping (Uninterruptible) means:
┌─────────────────────────────────────────────┐
│  • Waiting for critical I/O (disk, NFS)     │
│  • Cannot be killed (not even SIGKILL)      │
│  • Protects kernel data structures           │
│  • Usually short-lived                      │
│  • If stuck forever → kernel bug            │
│  • 'D' in ps output, '<' in some formats    │
└─────────────────────────────────────────────┘
```

### Stopped (T)

The process has been stopped by a signal (SIGSTOP, SIGTSTP) and can be resumed with SIGCONT.

```bash
# Stop a process
kill -STOP <pid>
# or
kill -19 <pid>

# Resume a process
kill -CONT <pid>
# or
kill -18 <pid>

# Stopped processes shown in ps
ps aux | awk '$8 == "T" || $8 == "t"'
# USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
# tushar    5678  0.0  0.0  12345  6789 pts/0    T    10:00  0:00 vim notes.txt

# Using Ctrl+Z in shell stops foreground process
$ sleep 300
^Z
[1]+  Stopped                 sleep 300

# Resume in foreground
$ fg %1

# Resume in background
$ bg %1
```

```
Stopped means:
┌─────────────────────────────────────────────┐
│  • Process execution suspended               │
│  • No CPU time consumed                     │
│  • Can be resumed with SIGCONT              │
│  • Stopped by: SIGSTOP, SIGTSTP, Ctrl+Z    │
│  • Resumed by: SIGCONT, fg, bg              │
│  • Common for: job control in shells        │
└─────────────────────────────────────────────┘
```

### Zombie (Z)

The process has terminated but its parent has not yet called `wait()` to read its exit status.

```bash
# Find zombie processes
ps aux | awk '$8 == "Z"'
# USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
# tushar    7890  0.0  0.0      0     0 ?        Z    10:10  0:00 [defunct]

# zombies show as [defunct] in ps
ps -p 7890 -o pid,stat,comm
#   PID STAT COMMAND
#  7890 Z    python3 <defunct>
```

```
Zombie means:
┌─────────────────────────────────────────────┐
│  • Process has called exit()                │
│  • Kernel keeps process table entry        │
│  • Exit status stored for parent           │
│  • Parent must call wait()/waitpid()       │
│  • No CPU/memory usage (just PID entry)    │
│  • Fix: kill parent or call wait()         │
└─────────────────────────────────────────────┘
```

---

## ps Output STAT Column

The STAT column in `ps` output uses combinations of letters:

| Letter | Meaning                                  |
|--------|------------------------------------------|
| `R`    | Running (or runnable)                    |
| `S`    | Sleeping (interruptible)                 |
| `D`    | Sleeping (uninterruptible, disk sleep)   |
| `T`    | Stopped by signal                        |
| `t`    | Stopped by debugger during tracing       |
| `Z`    | Zombie (defunct)                         |
| `I`    | Idle kernel thread                       |

### Modifier Letters

| Letter | Meaning                                        |
|--------|------------------------------------------------|
| `<`    | High-priority (not nice to other users)        |
| `N`    | Low-priority (nice to other users)             |
| `L`    | Has pages locked in memory (mlock)             |
| `s`    | Session leader                                 |
| `l`    | Multi-threaded (clone with CLONE_THREAD)       |
| `+`    | Foreground process group                       |

### STAT Combinations

```
Examples:
  R     = Running
  R+    = Running, foreground process group
  S     = Sleeping (interruptible)
  Sl    = Sleeping, multi-threaded
  Ss    = Sleeping, session leader
  S<    = Sleeping, high priority
  SN    = Sleeping, low priority
  D     = Disk sleep (uninterruptible)
  D<    = Disk sleep, high priority
  T     = Stopped
  T+    = Stopped, foreground process group
  t     = Tracing stop (debugger)
  Z     = Zombie
  Z+    = Zombie, foreground (shouldn't happen)
  I     = Idle kernel thread
```

---

## Checking Process States

### Using /proc/[pid]/status

```bash
cat /proc/$$/status | grep -E "^(State|Pid|PPid)"
# State:  S (sleeping)
# Pid:    4567
# PPid:   4566

# Decode the state field
cat /proc/$$/status | grep State
# State:  S (sleeping)
```

### Using /proc/[pid]/stat

```bash
# Single line, space-separated, position 3 is state
cat /proc/$$/stat
# 4567 (bash) S 4566 4567 4567 34816 ...
#                 ^
#                 State (S = sleeping)
```

State codes in /proc/[pid]/stat:

| Code | Meaning                          |
|------|----------------------------------|
| `R`  | Running                          |
| `S`  | Sleeping (interruptible)         |
| `D`  | Sleeping (uninterruptible)       |
| `Z`  | Zombie                           |
| `T`  | Stopped                          |
| `t`  | Tracing stop                     |
| `X`  | Dead (should never be seen)      |
| `x`  | Dead (should never be seen)      |
| `K`  | Wakekill (should never be seen)  |
| `W`  | Waking (should never be seen)    |
| `P`  | Parked (THP worker)              |

### Batch State Check

```bash
# Count processes by state
ps -eo stat | sort | uniq -c | sort -rn
#    234 S
#     12 R
#      3 D
#      2 Z
#      1 T

# Show all states for a specific user
ps -u $USER -o pid,stat,comm | sort -k2
#   PID STAT COMMAND
#  5678 S+   bash
#  6789 S+   vim
#  7890 T    sleep
#  8901 Z+   python3 <defunct>
```

---

## State Transitions

### Complete Transition Map

```
┌─────────────────────────────────────────────────────────────┐
│                  STATE TRANSITION TABLE                      │
├──────────────┬──────────────────┬───────────────────────────┤
│  From        │  To              │  Trigger                  │
├──────────────┼──────────────────┼───────────────────────────┤
│  (created)   │  Running         │  fork() + exec()          │
│  Running     │  Sleeping (S)    │  Blocking I/O, wait()     │
│  Running     │  Sleeping (D)    │  Disk I/O request         │
│  Running     │  Stopped (T)     │  SIGSTOP, SIGTSTP, Ctrl+Z│
│  Running     │  Zombie (Z)      │  exit()                   │
│  Sleeping(S) │  Running         │  I/O completes, signal    │
│  Sleeping(D) │  Running         │  I/O completes            │
│  Stopped (T) │  Running         │  SIGCONT                  │
│  Zombie (Z)  │  (removed)       │  wait() by parent         │
└──────────────┴──────────────────┴───────────────────────────┘
```

### Detailed State Diagram

```
                    ┌──────────────────────────────────┐
                    │          NEW PROCESS              │
                    │         (fork + exec)             │
                    └──────────────┬───────────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────────┐
              ┌────▶│            RUNNING                │◀────┐
              │     │  (on CPU or in run queue)         │     │
              │     └───┬──────┬──────┬──────┬─────────┘     │
              │         │      │      │      │               │
              │    wait()  disk   Ctrl+Z  exit()             │
              │         │      │      │      │               │
              │         ▼      ▼      ▼      ▼               │
              │     ┌─────┐┌─────┐┌─────┐┌───────┐          │
              │     │  S  ││  D  ││  T  ││  Z    │          │
              │     │sleep││disk ││stop ││zombie │          │
              │     │  │  ││  │  ││  │  ││       │          │
              │     └──┼──┘└──┼──┘└──┼──┘└───┬───┘          │
              │        │      │      │       │              │
              │   I/O  │  I/O │  SIGCONT  wait()            │
              │  done  │ done │      │       │              │
              │        │      │      │       ▼              │
              │        └──────┴──────┘    TERMINATED        │
              │             │                                │
              │             └────────────────────────────────┘
              │              (wakes up → back to Running)
              │
              │
    SIGCONT ──┘
    (Stops → Running)
```

---

## Practical Diagnostics

### Finding Hung Processes

```bash
# Processes stuck in D state (disk sleep)
ps -eo pid,stat,wchan,comm | awk '$2 == "D"'
#   PID STAT WCHAN            COMMAND
#  1234 D    wait_on_page_bit  kworker

# What is the process waiting for?
cat /proc/1234/wchan
# wait_on_page_bit

# Check kernel stack of stuck process
cat /proc/1234/stack
# [<ffffffff81234567>] wait_on_page_bit+0x47
# [<ffffffff81234589>] do_read_cache_page+0x109
# [<ffffffff81234601>] read_cache_page+0x11
```

### Finding Zombies

```bash
# List all zombies with their parents
ps -eo pid,ppid,stat,comm | awk '$3 == "Z"'
#   PID  PPID STAT COMMAND
#  7890  4566 Z    python3

# Find the parent process
ps -p 4566 -o pid,ppid,comm
#   PID  PPID COMMAND
#  4566  2345 bash

# Solution: send SIGCHLD to parent to prompt wait()
kill -SIGCHLD 4566

# Or kill the parent if it's buggy
kill -9 4566
# Zombies reparented to PID 1 (init), which calls wait()
```

### Watching State Changes

```bash
# Real-time monitoring of process states
watch -n 0.5 'ps -eo pid,stat,comm --sort=-pid | head -20'

# Monitor a specific process
watch -n 0.5 "ps -p $PID -o pid,stat,etime,comm"

# Track when processes enter D state
while true; do
    ps -eo pid,stat,comm | grep " D " | while read pid stat comm; do
        echo "$(date): PID $pid ($comm) entered D state"
    done
    sleep 1
done
```

### Manipulating States

```bash
# Stop a process
kill -STOP $PID
# or
kill -19 $PID

# Resume in background
kill -CONT $PID
# or
kill -18 $PID

# Job control (bash)
sleep 300 &
jobs          # list background jobs
kill -STOP %1 # stop job 1
jobs          # shows [1]+ Stopped
kill -CONT %1 # resume job 1
bg %1         # resume in background
fg %1         # bring to foreground
```

---

## Process State and Resource Usage

```
┌─────────────┬────────────┬────────────┬─────────────────────┐
│  State      │  CPU Usage │  Memory    │  Killable?          │
├─────────────┼────────────┼────────────┼─────────────────────┤
│  Running    │  Yes       │  Yes       │  Yes (SIGTERM/KILL) │
│  Sleeping(S)│  No        │  Held      │  Yes (any signal)   │
│  Sleeping(D)│  No        │  Held      │  NO (not even KILL) │
│  Stopped (T)│  No        │  Held      │  No (use SIGCONT)   │
│  Zombie (Z) │  No        │  ~0 (just  │  No (parent must    │
│             │            │  PID entry)│   call wait())      │
└─────────────┴────────────┴────────────┴─────────────────────┘
```

---

## Summary

```
5 Process States:

  R (Running)           = On CPU or ready to run
  S (Sleeping)          = Waiting, can be interrupted
  D (Disk sleep)        = Waiting, cannot be interrupted
  T (Stopped)           = Suspended, resumed with SIGCONT
  Z (Zombie)            = Dead, waiting for parent to reap

Key Transitions:
  fork()     → Running
  I/O wait   → Sleeping (S/D)
  I/O done   → Running
  SIGSTOP    → Stopped
  SIGCONT    → Running
  exit()     → Zombie
  wait()     → Terminated

Diagnostics:
  ps -eo pid,stat,comm        ← view states
  /proc/[pid]/status          ← detailed state info
  kill -STOP/-CONT            ← manipulate states
```

---

## See Also

- [Process Creation](03-process-creation.md) — how processes reach Running state
- [fork() and exec()](04-fork-and-exec.md) — fork/exec mechanics
- [Signals](07-signals.md) — SIGSTOP, SIGCONT, SIGKILL
- [Process Scheduling](06-process-scheduling.md) — how Running processes get CPU time
- [PIDs and PPIDs](02-pids-and-ppids.md) — zombie and orphan processes
- [Process Workflow](09-process-workflow.md) — complete lifecycle
