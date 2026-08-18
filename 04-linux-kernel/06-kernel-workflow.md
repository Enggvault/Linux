# Kernel Workflow

This chapter covers the end-to-end lifecycle of the Linux kernel: from boot to runtime, interrupt handling, bottom halves, scheduling, and context switches.

---

## Kernel Boot-to-Runtime Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                    KERNEL BOOT WORKFLOW                               │
│                                                                      │
│  ┌──────────────┐                                                    │
│  │   Firmware    │  BIOS/UEFI initializes hardware                   │
│  │  (POST)       │  Detects memory, CPUs, devices                    │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │   Bootloader  │  GRUB/systemd-boot loads kernel image             │
│  │   (GRUB)      │  Passes boot parameters                          │
│  │               │  Loads initramfs                                  │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │   Kernel      │  Decompresses into memory                         │
│  │   Image       │  Sets up memory layout                            │
│  │  (vmlinux)    │  Detects CPU features (SSE, AVX, etc.)            │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  start_kernel │  Initializes all subsystems                       │
│  │  (init/main.c)│  Sets up:                                         │
│  │               │   - Memory management (mm_init)                   │
│  │               │   - Scheduler (sched_init)                        │
│  │               │   - IRQ handling (init_IRQ)                       │
│  │               │   - Timers (time_init)                            │
│  │               │   - Console (console_init)                        │
│  │               │   - VFS (vfs_caches_init)                         │
│  │               │   - Network (net_dev_init)                        │
│  │               │   - Device drivers (do_initcalls)                 │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  rest_init()  │  Creates kernel_init (PID 1)                      │
│  │               │  Creates kthreadd (PID 2)                         │
│  │               │  Starts scheduler (cpu_idle)                      │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  kernel_init  │  Mounts root filesystem                           │
│  │  (PID 1)      │  Executes /sbin/init (systemd, SysV, OpenRC)     │
│  │               │  → System services start                          │
│  └──────────────┘                                                    │
│                                                                      │
│  KERNEL RUNTIME                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Kernel Initialization Sequence

| Phase | Function | Description |
|---|---|---|
| 1 | `setup_arch()` | Architecture-specific setup (memory, CPU) |
| 2 | `mm_init()` | Memory management initialization |
| 3 | `sched_init()` | Scheduler data structures |
| 4 | `init_IRQ()` | Interrupt vector table setup |
| 5 | `time_init()` | Timer and clock source initialization |
| 6 | `console_init()` | Early console for printk output |
| 7 | `vfs_caches_init()` | VFS inode and dentry caches |
| 8 | `net_dev_init()` | Network device queues |
| 9 | `do_initcalls()` | Load all built-in and module init functions |
| 10 | `kernel_init()` | PID 1; mount rootfs, exec init |

```bash
# View kernel boot messages
$ dmesg | head -30
[    0.000000] Linux version 6.6.52-generic (buildd@...) (gcc (Ubuntu 13.2.0) 13.2.0) ...
[    0.000000] Command line: BOOT_IMAGE=/vmlinuz-6.6.52-generic root=UUID=...
[    0.000000] BIOS-provided physical RAM map:
[    0.000000] BIOS-e820: [mem 0x0000000000000000-0x000000000009fbff] usable
[    0.000000] NX (Execute Disable) protection: active
[    0.000000] SMBIOS 3.3.0 present
[    0.000000] DMI: Dell Inc. ...
[    0.000000] tsc: Fast TSC calibration using PIT
[    0.000000] e820: update [mem 0x00000000-0x00000fff] usable ==> reserved
...
[    0.150000] Calibrating delay loop (skipped), value calculated using timer frequency.. 3984.00 BogoMIPS (lpj=1992000)
[    0.150000] pid_max: default: 32768 minimum: 301
[    0.150000] Security Framework initialized
[    0.150000] AppArmor: AppArmor initialized
...
```

---

## Process Scheduling Loop

The scheduler is the kernel component that decides which task runs on which CPU and for how long.

### Scheduling Timeline

```
┌──────────────────────────────────────────────────────────────┐
│                  CPU SCHEDULING LOOP                          │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐  │
│  │                  Scheduler Tick                         │  │
│  │            (timer interrupt, e.g., 1000 Hz)            │  │
│  └──────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  1. Update time accounting                              │  │
│  │     - Update current task's runtime                     │  │
│  │     - Update CPU statistics                              │  │
│  └──────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  2. Check preemption                                    │  │
│  │     - Is current task preemptible? (TIF_NEED_RESCHED)  │  │
│  │     - Is a higher-priority task runnable?               │  │
│  └──────────┬─────────────────────────┬───────────────────┘  │
│             │ YES                     │ NO                    │
│             ▼                         ▼                       │
│  ┌────────────────────┐  ┌──────────────────────────────┐   │
│  │  3. Pick next task  │  │  Continue current task       │   │
│  │     (CFS/RT/DL)     │  │  Return to user space        │   │
│  └────────┬───────────┘  └──────────────────────────────┘   │
│           │                                                   │
│           ▼                                                   │
│  ┌────────────────────┐                                      │
│  │  4. Context switch  │                                      │
│  │  - Save current regs│                                      │
│  │  - Switch page tables│                                     │
│  │  - Load next regs   │                                      │
│  └────────┬───────────┘                                      │
│           │                                                   │
│           ▼                                                   │
│  ┌────────────────────┐                                      │
│  │  5. Run next task   │                                      │
│  │  (in user space)    │                                      │
│  └────────────────────┘                                      │
└──────────────────────────────────────────────────────────────┘
```

### Completely Fair Scheduler (CFS)

CFS is the default scheduler for normal processes (SCHED_NORMAL, SCHED_BATCH).

| Concept | Description |
|---|---|
| **Virtual Runtime (vruntime)** | Tracks how much CPU time a task has consumed |
| **Red-Black Tree** | Tasks sorted by vruntime; leftmost node is next to run |
| **Nice Values** | -20 to +19; higher nice = lower priority = more vruntime per real time |
| **Time Slice** | Proportional to weight; nice 0 gets ~100ms default slice |
| **Preemption** | When a task's vruntime exceeds the leftmost node, it is preempted |

```
CFS Red-Black Tree:

              ┌──────────┐
              │ vruntime │
              │  = 100   │
              └──┬────┬──┘
                 │    │
          ┌──────┘    └──────┐
          │                  │
    ┌──────────┐        ┌──────────┐
    │ vruntime │        │ vruntime │
    │  = 50    │        │  = 150   │
    └──────────┘        └──────────┘

    ← Leftmost node has lowest vruntime
       → This task runs next
```

### Real-Time Scheduling

| Policy | Behavior | Use Case |
|---|---|---|
| `SCHED_FIFO` | Runs until it yields or blocks; no time slice | Hard real-time tasks |
| `SCHED_RR` | Time-sliced within same priority level | Time-sharing RT tasks |
| `SCHED_DEADLINE` | Earliest deadline first; highest priority | Hard real-time with deadlines |

---

## Interrupt Handling

Interrupts are hardware or software signals that cause the CPU to pause its current execution and handle the event.

### Interrupt Flow

```
┌──────────────────────────────────────────────────────────────────────┐
│                    INTERRUPT HANDLING FLOW                             │
│                                                                       │
│  ┌──────────────┐                                                    │
│  │  Hardware      │  Device generates interrupt (IRQ line)           │
│  │  Device        │  e.g., NIC receives packet, timer fires         │
│  └──────┬───────┘                                                    │
│         │                                                             │
│         │  IRQ signal to CPU                                          │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  CPU receives │  Saves current context (registers, PC)            │
│  │  interrupt    │  Switches to kernel stack                         │
│  │               │  Looks up IDT (Interrupt Descriptor Table)        │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  IRQ Handler  │  Generic interrupt handler                        │
│  │  (top half)   │  Identifies interrupt source                      │
│  │               │  Calls registered handler                         │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  Device-      │  Driver-specific interrupt handler                │
│  │  Specific     │  Reads device status                              │
│  │  Handler      │  Schedules bottom half                             │
│  │  (top half)   │  Acknowledges interrupt                           │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  Schedule     │  Defer non-critical work to bottom half           │
│  │  Bottom Half  │  (softirq, tasklet, or workqueue)                 │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  Return from  │  Restore context                                   │
│  │  interrupt    │  Resume interrupted code                          │
│  └──────────────┘                                                    │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### IRQ Descriptor Table

```bash
# View interrupt statistics
$ cat /proc/interrupts
           CPU0       CPU1       CPU2       CPU3
  0:         28          0          0          0   IO-APIC-edge      timer
  1:          0          0          0        156   IO-APIC-edge      i8042
  8:          0          0          0          1   IO-APIC-edge      rtc0
  9:          0          0          0          0   IO-APIC-fasteoi   acpi
 16:          0          0          0       1024   IO-APIC-fasteoi   ehci_hcd:usb1
 23:          0          0          0        512   IO-APIC-fasteoi   ath9k
 24:          0       2048          0          0   PCI-MSI-edge      nvme0q0
 25:          0          0       4096          0   PCI-MSI-edge      nvme0q1
```

---

## Bottom Halves

Bottom halves handle deferred interrupt work. They run with interrupts enabled but at lower priority than the interrupted context.

### Types of Bottom Halves

| Type | Context | Parallelism | Use Case |
|---|---|---|---|
| **Softirq** | Interrupt | Per-CPU; can run simultaneously on different CPUs | Network, block I/O, timers |
| **Tasklet** | Interrupt | Serialized per-tasklet; no concurrent execution | Driver deferred work |
| **Workqueue** | Process (kernel thread) | Full concurrency; can sleep | Complex deferred work |
| **Threaded IRQ** | Kernel thread | Full concurrency; can sleep | Modern driver model |

### Softirq

```bash
# View active softirqs
$ cat /proc/softirqs
                    CPU0       CPU1       CPU2       CPU3
          HI:          0          0          0          0
       TIMER:      12345      11234      10987      11567
      NET_TX:        123         45         67         89
      NET_RX:       4567       3456       2345       3456
       BLOCK:       1234       1098        876        654
    IRQ_POLL:          0          0          0          0
     TASKLET:        234        189        156        123
       SCHED:       5678       5432       4567       4321
     HRTIMER:          0          0          0          0
         RCU:       8901       7654       6543       5432
```

### Tasklets

```c
/* Tasklet example */
static void my_tasklet_handler(struct tasklet_struct *t)
{
    /* Deferred work here */
    pr_info("Tasklet running on CPU %d\n", smp_processor_id());
}

DECLARE_TASKLET(my_tasklet, my_tasklet_handler);

/* In interrupt handler: */
irqreturn_t my_irq_handler(int irq, void *dev_id)
{
    /* Do urgent work (top half) */
    ...
    /* Schedule deferred work (bottom half) */
    tasklet_schedule(&my_tasklet);
    return IRQ_HANDLED;
}
```

### Workqueues

```c
/* Workqueue example */
static struct work_struct my_work;

static void my_work_handler(struct work_struct *work)
{
    /* Runs in process context (kernel thread) */
    /* Can sleep, do I/O, acquire mutexes */
    pr_info("Work handler running\n");
}

/* In driver init: */
INIT_WORK(&my_work, my_work_handler);

/* Schedule work: */
queue_work(system_wq, &my_work);
```

### Bottom Half Execution Context

```
┌────────────────────────────────────────────────────────────────────┐
│                     INTERRUPT CONTEXT STACK                          │
│                                                                      │
│  ┌──────────────┐                                                   │
│  │  Top Half      │  Runs with interrupts DISABLED                  │
│  │  (HW IRQ)      │  Must be fast, no sleeping                      │
│  │                │  Handles urgent device acknowledgment            │
│  └──────┬───────┘                                                   │
│         │                                                             │
│  ┌──────▼───────┐                                                   │
│  │  Softirq      │  Runs with interrupts ENABLED                   │
│  │               │  Per-CPU; can run concurrently                   │
│  │               │  Cannot sleep                                    │
│  └──────┬───────┘                                                   │
│         │                                                             │
│  ┌──────▼───────┐                                                   │
│  │  Tasklet      │  Runs in softirq context                         │
│  │               │  Serialized per-tasklet                           │
│  │               │  Cannot sleep                                    │
│  └──────┬───────┘                                                   │
│         │                                                             │
│  ┌──────▼───────┐                                                   │
│  │  Workqueue    │  Runs in PROCESS context (kernel thread)          │
│  │               │  Full concurrency                                │
│  │               │  CAN sleep, do I/O, acquire mutexes              │
│  └──────────────┘                                                   │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Kernel Preemption

Kernel preemption allows the scheduler to interrupt a running kernel-space task to run a higher-priority task.

### Preemption Models

| Config | Description |
|---|---|
| `PREEMPT_NONE` | No kernel preemption; best throughput for servers |
| `PREEMPT_VOLUNTARY` | Preemption points in explicit locations |
| `PREEMPT` | Full preemption; lowest latency for desktops |
| `PREEMPT_RT` | Real-time preemption; converts spinlocks to mutexes |

```bash
# Check current preemption model
$ cat /proc/config.gz | gunzip | grep PREEMPT
CONFIG_PREEMPT=y
# CONFIG_PREEMPT_NONE is not set
# CONFIG_PREEMPT_VOLUNTARY is not set
# CONFIG_PREEMPT_RT is not set

# View preemption statistics
$ cat /proc/stat | grep -i preempt
```

### Preemption Points

The kernel checks `TIF_NEED_RESCHED` at:

- Return from interrupt handlers
- Return from system calls
- Within explicitly marked preemption points
- After acquiring/releasing sleeping locks

```
┌────────────────────────────────────────────────────────────────┐
│              PREEMPTION DECISION POINTS                         │
│                                                                  │
│  Running kernel code                                            │
│         │                                                        │
│  ┌──────▼──────┐                                                │
│  │  Interrupt?  │──── YES ───► Handle IRQ                       │
│  └──────┬──────┘              │                                  │
│          │ NO                  │                                  │
│  ┌──────▼──────┐              │                                  │
│  │  Preemption  │              │                                  │
│  │  needed?     │◄─────────────┘                                  │
│  └──────┬──────┘                                                │
│    YES  │  │ NO                                                  │
│         │  └────► Continue                                       │
│         ▼                                                        │
│  ┌──────────────┐                                               │
│  │  Call schedule│                                               │
│  │  ()           │                                               │
│  └──────────────┘                                               │
└────────────────────────────────────────────────────────────────┘
```

---

## Context Switches

A context switch is the process of saving the state of one task and restoring the state of another.

### Context Switch Flow

```
┌──────────────────────────────────────────────────────────────────────┐
│                    CONTEXT SWITCH FLOW                                │
│                                                                       │
│  Task A is running on CPU                                            │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  Scheduler    │  Decides to switch from Task A to Task B          │
│  │  picks Task B │                                                   │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  Save Task A  │  Save registers to Task A's task_struct           │
│  │  context      │  Save FPU/SSE/AVX state                          │
│  │               │  Save floating point registers                    │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  Switch MMU   │  Load Task B's page table base (CR3)              │
│  │  (Page Tables)│  TLB flush (if needed)                           │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  Switch Kernel│  Switch kernel stack pointer                      │
│  │  Stack        │  Update per-CPU current task pointer              │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  ┌──────▼───────┐                                                    │
│  │  Load Task B  │  Restore registers from Task B's task_struct      │
│  │  context      │  Restore FPU/SSE/AVX state                       │
│  │               │                                                   │
│  └──────┬───────┘                                                    │
│         │                                                             │
│  Task B is now running on CPU                                        │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### Context Switch Statistics

```bash
# View context switch count
$ cat /proc/stat
cpu  12345678 0 9876543 23456789 0 123456 0 0 0 0
# Field 5 (column 5) = ctxt (context switches)
$ grep ctxt /proc/stat
ctxt 123456789

# Per-process context switches
$ ps -eo pid,comm,nvcsw,voluntary_cs,invlcsw,non_voluntary_cs
   PID COMMAND         NVCSW  VOLUNTARY_CS  INVLCSW  NON_VOLUNTARY_CS
     1 systemd         1234      1100        134          134
  1234 bash            5678      5400        278          278

# Real-time monitoring
$ vmstat 1 5
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 2  0      0 512000  64000 2048000    0    0     0     0  500 1000  5  2 93  0  0
```

---

## Comprehensive Kernel Runtime Workflow

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    COMPREHENSIVE KERNEL WORKFLOW                          │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                    KERNEL BOOT                                       │ │
│  │  Firmware → Bootloader → start_kernel() → PID 1 → init           │ │
│  └───────────────────────────────┬────────────────────────────────────┘ │
│                                  │                                       │
│  ┌───────────────────────────────▼────────────────────────────────────┐ │
│  │                    KERNEL RUNTIME                                   │ │
│  │                                                                    │ │
│  │  ┌─────────────────────────────────────────────────────────────┐  │ │
│  │  │              MAIN KERNEL LOOP                               │  │ │
│  │  │                                                              │  │ │
│  │  │  ┌──────────┐    ┌──────────┐    ┌──────────┐              │  │ │
│  │  │  │  Idle     │◄──│ Scheduler│◄──│ Interrupt│              │  │ │
│  │  │  │  (hlt)   │    │  Loop    │    │ Handler  │              │  │ │
│  │  │  └────┬─────┘    └────┬─────┘    └────┬─────┘              │  │ │
│  │  │       │               │               │                      │  │ │
│  │  │       ▼               ▼               ▼                      │  │ │
│  │  │  ┌──────────┐    ┌──────────┐    ┌──────────┐              │  │ │
│  │  │  │  Wait for │    │  Pick    │    │  Handle  │              │  │ │
│  │  │  │  next     │    │  next    │    │  HW IRQ  │              │  │ │
│  │  │  │  event    │    │  task    │    │          │              │  │ │
│  │  │  └──────────┘    └────┬─────┘    └────┬─────┘              │  │ │
│  │  │                       │               │                      │  │ │
│  │  │                       ▼               ▼                      │  │ │
│  │  │                  ┌──────────┐    ┌──────────┐              │  │ │
│  │  │                  │ Context  │    │ Bottom   │              │  │ │
│  │  │                  │ Switch   │    │ Half     │              │  │ │
│  │  │                  └────┬─────┘    │ (softirq │              │  │ │
│  │  │                       │          │ tasklet  │              │  │ │
│  │  │                       ▼          │ workq)   │              │  │ │
│  │  │                  ┌──────────┐    └──────────┘              │  │ │
│  │  │                  │ Run Task │                              │  │ │
│  │  │                  │ in User  │                              │  │ │
│  │  │                  │ Space    │                              │  │ │
│  │  │                  └──────────┘                              │  │ │
│  │  └─────────────────────────────────────────────────────────────┘  │ │
│  │                                                                    │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                    KERNEL SUBSYSTEM INTERACTION                     │ │
│  │                                                                    │ │
│  │  Process Mgmt ◄──────► Memory Mgmt ◄──────► VFS                  │ │
│  │       ▲                       ▲                    ▲                │ │
│  │       │                       │                    │                │ │
│  │       ▼                       ▼                    ▼                │ │
│  │  Network Stack ◄──────► Device Drivers ◄──────► Security (LSM)   │ │
│  │                                                                    │ │
│  │           All subsystems communicate via:                          │ │
│  │           • Function calls (direct, in same address space)         │ │
│  │           • Shared data structures                                 │ │
│  │           • Reference counting                                     │ │
│  │           • Locking (spinlocks, mutexes, RCU)                     │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Locking Mechanisms

| Lock | Type | Context | Use Case |
|---|---|---|---|
| `spinlock_t` | Spin | Interrupt | Short critical sections |
| `rwlock_t` | Read-Write spin | Interrupt | Many readers, few writers |
| `mutex` | Sleeping | Process | Long critical sections |
| `rw_semaphore` | Read-Write sleeping | Process | Many readers, few writers |
| `RCU` | Read-Copy-Update | Interrupt | Read-heavy, wait-free readers |
| `semaphore` | Counting | Process | Resource counting |
| `seqlock` | Sequence lock | Interrupt | Frequently read, rarely written |

### Lock Ordering

```
Lock hierarchy (acquire in this order):
1.    cpu_lock
2.      device_lock
3.        inode_lock
4.          sb_lock
5.            page_lock

Violating lock order → deadlock (kernel panic or hung task)
```

---

## Related Topics

| Topic | Chapter |
|---|---|
| Kernel overview | [Kernel Overview](01-kernel-overview.md) |
| Kernel space | [Kernel Space](02-kernel-space.md) |
| Kernel subsystems | [Kernel Subsystems](03-kernel-subsystems.md) |
| Kernel modules | [Kernel Modules](04-kernel-modules.md) |
| System calls | [System Calls](05-system-calls.md) |
| Process scheduling | [Process Management](../05-process-management/) |
| Memory management | [Memory Management](../06-memory-management/) |
| Boot process | [Boot Process](../03-boot-process/) |
| Kernel troubleshooting | [Linux Troubleshooting](../27-linux-troubleshooting/) |
| Real-time Linux | [Power Management](../25-power-management/) |
