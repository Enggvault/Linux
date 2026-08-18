# Process Scheduling

The Linux process scheduler determines which process runs on which CPU and for how long. The default scheduler is the **Completely Fair Scheduler (CFS)**.

---

## Scheduler Overview

```
┌─────────────────────────────────────────────────────────────┐
│                  LINUX SCHEDULER ARCHITECTURE                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Process Scheduler (CFS)                 │   │
│  │                                                     │   │
│  │  Inputs:                                            │   │
│  │    • Nice value (-20 to +19)                        │   │
│  │    • Process weight (from nice -> weight table)     │   │
│  │    • vruntime (virtual runtime per process)         │   │
│  │    • CPU load (run queue length)                    │   │
│  │                                                     │   │
│  │  Algorithm: Red-Black Tree keyed on vruntime        │   │
│  │  Goal: Fair share of CPU across all processes       │   │
│  └──────────────────────┬──────────────────────────────┘   │
│                         │                                   │
│                         v                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  CPU 0   │  │  CPU 1   │  │  CPU 2   │  │  CPU 3   │  │
│  │ Task A   │  │ Task C   │  │ Task E   │  │ Task G   │  │
│  │ 10ms     │  │ 10ms     │  │ 10ms     │  │ 10ms     │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Completely Fair Scheduler (CFS)

CFS uses a **red-black tree** to track all runnable processes, keyed on **virtual runtime (vruntime)**.

### How CFS Works

```
Red-Black Tree (runnable processes):
                    ┌───────────┐
                    │  Task C   │  Leftmost = lowest vruntime
                    │  vruntime │  (first to be scheduled)
                    │  = 100    │
                    └─────┬─────┘
                    ┌─────┴─────┐
              ┌─────┴───┐ ┌─────┴───┐
              │  Task A  │ │  Task E  │
              │ vruntime │ │ vruntime │
              │  = 120   │ │  = 150   │
              └──────────┘ └──────────┘

CFS picks leftmost node (Task C) -> runs it -> updates vruntime
When Task C's vruntime exceeds next-lowest, Task A is picked
Result: all processes get roughly equal CPU time
```

### Virtual Runtime

- Each process tracks its **virtual runtime** (weighted CPU time)
- Nice -20 process: vruntime increases **slowly** (gets more CPU)
- Nice +19 process: vruntime increases **quickly** (gets less CPU)
- CFS always picks the process with the lowest vruntime

```
Weight table (simplified):

Nice   Weight    Relative Share
-20    88761     12.8x
-10    35695     5.1x
  0    1024      1.0x (baseline)
+10    411       0.4x
+19    15        0.02x
```

---

## Nice Values

Nice values control process priority, ranging from **-20** (highest priority) to **+19** (lowest priority).

### Nice Value Table

| Nice | Weight | Relative CPU Share | Meaning           |
|------|--------|-------------------|-------------------|
| -20  | 88761  | 12.8x             | Highest priority  |
| -19  | 71755  | 10.5x             |                   |
| -18  | 58255  | 8.5x              |                   |
| -15  | 29381  | 4.3x              |                   |
| -10  | 13625  | 2.0x              |                   |
| -5   | 4913   | 0.7x              |                   |
| 0    | 1024   | 1.0x              | Normal            |
| +5   | 376    | 0.4x              |                   |
| +10  | 136    | 0.2x              |                   |
| +15  | 50     | 0.07x             |                   |
| +19  | 15     | 0.02x             | Lowest priority   |

### Setting Nice Values

```bash
# Start a process with nice value
nice -n 10 tar czf backup.tar.gz /home
# tar runs at nice +10 (lower priority)

nice -n -5 ./my_program
# Run with nice -5 (higher priority, requires root)

nice -n -20 /usr/sbin/realtime_task
# Maximum priority (requires root/CAP_SYS_NICE)

# Change nice value of running process
renice -n 10 -p 1234
# Set PID 1234 to nice +10

renice -n -5 -p 1234
# Set PID 1234 to nice -5 (requires root)

# Change nice value of all processes for a user
renice -n 5 -u tushar

# Check current nice value
ps -eo pid,ni,comm | grep bash
#   PID  NI COMMAND
#  4567   0 bash

# nice value from /proc
cat /proc/$$/stat | awk '{print $19}'
# 0
```

### Nice Value Permissions

```
┌─────────────────────────────────────────────────────────────┐
│                NICE VALUE PERMISSIONS                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  To INCREASE nice (lower priority, e.g., +5):              │
│    • Any user can do this                                   │
│    • No special privileges needed                           │
│                                                             │
│  To DECREASE nice (higher priority, e.g., -5):              │
│    • Requires CAP_SYS_NICE capability                       │
│    • Typically means running as root                        │
│                                                             │
│  Unprivileged users:                                        │
│    • Can set nice from 0 to +19                             │
│    • Cannot set nice below 0                                │
│                                                             │
│  Root / CAP_SYS_NICE:                                      │
│    • Can set nice from -20 to +19                           │
│    • Can set real-time priorities                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Real-Time Scheduling Policies

Linux supports two real-time scheduling policies that always preempt normal CFS processes.

### SCHED_FIFO (First-In, First-Out)

```bash
# Set a process to SCHED_FIFO with priority 10
chrt -f 10 ./my_realtime_program

# Check scheduling policy
chrt -p 1234
# pid 1234's current scheduling policy: SCHED_FIFO
# pid 1234's current scheduling priority: 10

# SCHED_FIFO behavior:
# - Process runs until it voluntarily yields, blocks, or is preempted
# - Higher priority FIFO processes always preempt lower ones
# - Same priority: first to run keeps running
# - Real-time processes always preempt CFS processes
```

### SCHED_RR (Round-Robin)

```bash
# Set a process to SCHED_RR with priority 10
chrt -r 10 ./my_realtime_program

# Check scheduling policy
chrt -p 1234
# pid 1234's current scheduling policy: SCHED_RR
# pid 1234's current scheduling priority: 10

# SCHED_RR behavior:
# - Like SCHED_FIFO, but same-priority processes get time slices
# - Processes at same priority rotate via time quantum
# - When time slice expires, process goes to end of queue
```

### Real-Time Priority Range

```bash
# Check RT runtime limit
cat /proc/sys/kernel/sched_rt_runtime_us
# 950000 (950ms out of 1000ms period)

cat /proc/sys/kernel/sched_rt_period_us
# 1000000 (1 second period)

# RT priority range: 1 to 99
# Higher number = higher priority
# All RT processes preempt all CFS processes

# Set RT priority
chrt -f 50 ./my_rt_task
# Priority 50 out of 99
```

### Scheduling Policy Comparison

```
┌──────────────┬───────────────────────────────────────────────┐
│  Policy      │  Behavior                                     │
├──────────────┼───────────────────────────────────────────────┤
│  SCHED_OTHER │  CFS default (time-sharing, nice values)      │
│  SCHED_BATCH │  CFS, optimized for batch workloads           │
│  SCHED_IDLE  │  CFS, very low priority                       │
│  SCHED_FIFO  │  Real-time, runs until yield/block/preempt    │
│  SCHED_RR    │  Real-time, round-robin at same priority      │
│  SCHED_DEADLINE │ Real-time, deadline-based (Linux 3.14+)   │
└──────────────┴───────────────────────────────────────────────┘
```

---

## CPU Affinity

CPU affinity controls which CPUs a process can run on.

### Viewing CPU Affinity

```bash
# Show CPU affinity of a process
taskset -p 1234
# pid 1234's current affinity mask: 0f
# (binary 00001111 = CPUs 0,1,2,3)

# More readable format
taskset -cp 1234
# pid 1234's current affinity list: 0,1,2,3

# Show all CPUs and their usage
mpstat -P ALL 1 3
```

### Setting CPU Affinity

```bash
# Pin process to CPU 0 only
taskset -c 0 ./my_program

# Pin to CPUs 0 and 2
taskset -c 0,2 ./my_program

# Pin to CPUs 0-3
taskset -c 0-3 ./my_program

# Change affinity of running process
taskset -cp 0 1234
# Move PID 1234 to CPU 0 only

# Using numactl for NUMA-aware affinity
numactl --cpunodebind=0 --membind=0 ./my_program

# Using cgroup for CPU affinity
cgcreate -g cpuset:mygroup
cgset -r cpuset.cpus=0-2 mygroup
cgset -r cpuset.mems=0 mygroup
cgexec -g cpuset:mygroup ./my_program
```

### Affinity Masks

```
Affinity mask is a bitmask:
  Bit 0 = CPU 0
  Bit 1 = CPU 1
  Bit 2 = CPU 2
  Bit 3 = CPU 3

Examples:
  0x01 (0001)     = CPU 0 only
  0x03 (0011)     = CPUs 0, 1
  0x05 (0101)     = CPUs 0, 2
  0x0F (1111)     = CPUs 0, 1, 2, 3
  0xFF (11111111) = CPUs 0-7
```

---

## /proc/[pid]/sched

The `/proc/[pid]/sched` file provides scheduling statistics for a process.

```bash
# View scheduling info for current shell
cat /proc/$$/sched
# bash (4567, #threads: 1)
# -------------------------------------------------------------------
# se.sum_exec_runtime                          :      1234.567890
# se.nr_migrations                             :           5
# se.statistics.sum_exec_runtime               :      1234.567890
# se.statistics.sum_sleep_runtime              :     98765.432100
# se.statistics.exec_max                       :          12.345678
# se.statistics.wait_max                       :           5.678901
# se.statistics.wait_sum                       :         123.456789
# se.statistics.wait_count                     :            1234
# nr_switches                                  :            5678
# nr_voluntary_switches                        :            5432
# nr_involuntary_switches                      :             246
# prio                                         :             120
```

### Key Fields

| Field                         | Description                                |
|-------------------------------|--------------------------------------------|
| `se.sum_exec_runtime`         | Total CPU time consumed (nanoseconds)      |
| `se.nr_migrations`            | Times moved between CPUs                   |
| `nr_switches`                 | Total context switches                     |
| `nr_voluntary_switches`       | Blocked (waiting for I/O)                  |
| `nr_involuntary_switches`     | Preempted by scheduler                     |
| `prio`                        | Kernel priority (0-139, lower = higher)    |
| `se.statistics.sum_sleep_runtime` | Total time spent sleeping              |
| `se.statistics.wait_sum`      | Total time spent waiting on run queue      |
| `se.statistics.exec_max`      | Maximum single execution slice             |

### Context Switches

```bash
# Monitor context switches
vmstat 1
# procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
#  r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
#  1  0      0 123456  78901 234567    0    0     0     0  123  456  5  1 94  0  0
#
# r = runnable processes
# b = processes in D state (blocked)
# in = interrupts per second
# cs = context switches per second

# Per-process context switches
cat /proc/$$/status | grep -E "^(voluntary|nonvoluntary)"
# voluntary_ctxt_switches:        1234
# nonvoluntary_ctxt_switches:      56
```

---

## Summary

```
Scheduling:
  CFS (Completely Fair Scheduler) — default Linux scheduler
  Uses vruntime + red-black tree for fair CPU distribution

Nice Values:
  -20 (highest priority) to +19 (lowest priority)
  nice -n <val> <cmd>     — start with nice value
  renice -n <val> -p <pid> — change running process

Real-Time Policies:
  SCHED_FIFO  — runs until yield/block/preempt
  SCHED_RR    — round-robin at same priority
  Priority 1-99, always preempt CFS processes

CPU Affinity:
  taskset -c <cpus> <cmd>  — pin to specific CPUs
  Prevents migration between CPUs (cache locality)

Tools:
  nice, renice, chrt, taskset, numactl
  /proc/[pid]/sched — per-process scheduling stats
  vmstat, mpstat — system-wide scheduling stats
```

---

## See Also

- [Process States](05-process-states.md) — states that affect scheduling
- [Signals](07-signals.md) — signals that interact with scheduling
- [Process Creation](03-process-creation.md) — new processes enter the scheduler
- [Process Workflow](09-process-workflow.md) — scheduling in context of full lifecycle
