# Signals

Signals are one of the most fundamental inter-process communication (IPC) mechanisms in Linux. They allow the kernel, processes, and users to notify processes of asynchronous events such as termination requests, illegal operations, or I/O completion.

---

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     SIGNAL OVERVIEW                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Sender                 Kernel                Receiver      │
│  ┌────────┐      ┌──────────────────┐      ┌────────┐      │
│  │ kill() │─────▶│  Delivers signal │─────▶│ Process│      │
│  │ raise()│      │  to target       │      │        │      │
│  │ Kernel │      │  process         │      │        │      │
│  └────────┘      └──────────────────┘      └───┬────┘      │
│                                                 │           │
│                              ┌──────────────────┤           │
│                              ▼                  ▼           │
│                     ┌─────────────┐   ┌─────────────────┐   │
│                     │  Default    │   │  Custom handler  │   │
│                     │  action     │   │  (sigaction)     │   │
│                     │  (terminate,│   │  (user-defined)  │   │
│                     │   ignore,   │   │                  │   │
│                     │   core dump,│   │                  │   │
│                     │   stop,     │   │                  │   │
│                     │   continue) │   │                  │   │
│                     └─────────────┘   └─────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Why This Matters

- **Process control**: Signals terminate, stop, or resume processes (SIGTERM, SIGSTOP, SIGCONT)
- **Error handling**: Hardware faults generate signals (SIGSEGV, SIGFPE, SIGBUS)
- **Shell job control**: Ctrl+C sends SIGINT, Ctrl+Z sends SIGTSTP
- **Daemon management**: SIGHUP reloads config, SIGUSR1/SIGUSR2 for custom actions
- **Child notification**: SIGCHLD tells parents when children exit
- **Graceful shutdown**: Services trap SIGTERM to clean up before exiting

---

## Core Concepts

### Signal Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                   SIGNAL LIFECYCLE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. GENERATION        2. PENDING        3. DELIVERY         │
│  ┌────────────┐      ┌────────────┐    ┌──────────────┐    │
│  │ Signal     │─────▶│ Signal     │───▶│ Signal       │    │
│  │ Generated  │      │ Pending    │    │ Delivered    │    │
│  │ (raised)   │      │ (queued)   │    │ (handled)    │    │
│  └────────────┘      └────────────┘    └──────┬───────┘    │
│                                               │             │
│                                               ▼             │
│                                      ┌──────────────────┐   │
│                                      │ Handler runs:    │   │
│                                      │ • Default action │   │
│                                      │ • Custom handler │   │
│                                      │ • Ignored        │   │
│                                      └──────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### When Signals Are Generated

| Generator          | Example                                         |
|--------------------|-------------------------------------------------|
| Kernel             | SIGSEGV (segfault), SIGCHLD (child exit)        |
| Another process    | `kill -SIGTERM 1234`                             |
| Self               | `raise(SIGUSR1)`                                 |
| Terminal           | Ctrl+C (SIGINT), Ctrl+Z (SIGTSTP), Ctrl+\ (SIGQUIT) |
| Hardware           | SIGFPE (divide by zero), SIGBUS (bad memory access) |

---

## Signal Types

### Standard (Legacy) Signals

Standard signals are the original Unix signals numbered 1-31. They have a key limitation: **if the same signal is sent multiple times while blocked, only one is delivered**.

```
┌─────────────────────────────────────────────────────────────────────┐
│                     STANDARD SIGNALS (1-31)                         │
├──────┬────────────┬─────────────────────────────────────────────────┤
│ Num  │ Name       │ Default Action / Description                   │
├──────┼────────────┼─────────────────────────────────────────────────┤
│  1   │ SIGHUP     │ Terminate — Hangup (terminal disconnected)     │
│  2   │ SIGINT     │ Terminate — Interrupt (Ctrl+C)                 │
│  3   │ SIGQUIT    │ Core dump — Quit (Ctrl+\)                      │
│  4   │ SIGILL     │ Core dump — Illegal instruction                │
│  5   │ SIGTRAP    │ Core dump — Breakpoint/trace trap              │
│  6   │ SIGABRT    │ Core dump — Abort (abort())                    │
│  7   │ SIGBUS     │ Core dump — Bus error (bad memory access)      │
│  8   │ SIGFPE     │ Core dump — Floating point exception           │
│  9   │ SIGKILL    │ Terminate — Kill (cannot be caught/ignored)    │
│ 10   │ SIGUSR1    │ Terminate — User-defined signal 1              │
│ 11   │ SIGSEGV    │ Core dump — Segmentation fault                 │
│ 12   │ SIGUSR2    │ Terminate — User-defined signal 2              │
│ 13   │ SIGPIPE    │ Terminate — Broken pipe                         │
│ 14   │ SIGALRM    │ Terminate — Timer expired (alarm())             │
│ 15   │ SIGTERM    │ Terminate — Terminate (graceful kill)           │
│ 16   │ SIGSTKFLT  │ Core dump — Stack fault                        │
│ 17   │ SIGCHLD    │ Ignore — Child stopped/exited                  │
│ 18   │ SIGCONT    │ Continue — Continue if stopped                  │
│ 19   │ SIGSTOP    │ Stop — Stop process (cannot be caught/ignored) │
│ 20   │ SIGTSTP    │ Stop — Stop typed (Ctrl+Z)                     │
│ 21   │ SIGTTIN    │ Stop — Background read from terminal           │
│ 22   │ SIGTTOU    │ Stop — Background write to terminal            │
│ 23   │ SIGURG     │ Ignore — Urgent condition on socket            │
│ 24   │ SIGXCPU    │ Core dump — CPU time limit exceeded            │
│ 25   │ SIGXFSZ    │ Core dump — File size limit exceeded           │
│ 26   │ SIGVTALRM  │ Terminate — Virtual timer expired              │
│ 27   │ SIGPROF    │ Terminate — Profiling timer expired            │
│ 28   │ SIGWINCH   │ Ignore — Window resize                         │
│ 29   │ SIGIO      │ Terminate — I/O now possible                   │
│ 30   │ SIGPWR     │ Terminate — Power failure                       │
│ 31   │ SIGSYS     │ Core dump — Bad system call                    │
└──────┴────────────┴─────────────────────────────────────────────────┘
```

### Real-Time Signals (33-64)

Real-time signals (SIGRTMIN=33 to SIGRTMAX=64) are POSIX additions that overcome standard signal limitations:

```
Standard vs Real-Time Signals:
┌─────────────────────────────────────────────────────────────┐
│  Standard Signals:                                          │
│    • If sent 10 times while blocked, only 1 delivered      │
│    • No guaranteed ordering                                 │
│    • Limited number (1-31, many reserved)                   │
│                                                             │
│  Real-Time Signals:                                         │
│    • ALL queued signals delivered (no loss)                 │
│    • Guaranteed FIFO ordering                               │
│    • Can carry data (sigqueue)                              │
│    • More available (33-64)                                 │
└─────────────────────────────────────────────────────────────┘
```

```bash
# Check SIGRTMIN value
python3 -c "import signal; print(signal.SIGRTMIN)"
# 34

# Send real-time signal with data
sigqueue -s 34 -i 42 1234
# Send signal 34 to PID 1234 with integer value 42
```

---

## Signal Dispositions

Every signal has a **disposition** — what happens when it's delivered to a process.

```
┌─────────────────────────────────────────────────────────────┐
│                  SIGNAL DISPOSITIONS                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐                                        │
│  │ Signal arrives   │                                        │
│  └────────┬────────┘                                        │
│           │                                                  │
│           ▼                                                  │
│  ┌─────────────────┐     ┌─────────────────────────┐        │
│  │ Caught by       │ Yes │ Custom handler runs     │        │
│  │ sigaction()?    │────▶│ Handler executes        │        │
│  └────────┬────────┘     └─────────────────────────┘        │
│           │ No                                               │
│           ▼                                                  │
│  ┌─────────────────┐     ┌─────────────────────────┐        │
│  │ Signal ignored? │ Yes │ Signal discarded        │        │
│  │ (SIG_IGN)?      │────▶│ Nothing happens         │        │
│  └────────┬────────┘     └─────────────────────────┘        │
│           │ No                                               │
│           ▼                                                  │
│  ┌─────────────────┐     ┌─────────────────────────┐        │
│  │ Default action? │────▶│ See table below         │        │
│  └─────────────────┘     └─────────────────────────┘        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Default Actions Summary

| Action       | Signals                                    | What Happens                        |
|--------------|--------------------------------------------|-------------------------------------|
| Terminate    | SIGHUP, SIGINT, SIGKILL, SIGTERM, SIGUSR1 | Process killed, exit status 128+N   |
| Core Dump    | SIGQUIT, SIGILL, SIGSEGV, SIGABRT         | Core file created, then terminated  |
| Stop         | SIGSTOP, SIGTSTP, SIGTTIN, SIGTTOU        | Process suspended                   |
| Continue     | SIGCONT                                    | Process resumes if stopped          |
| Ignore       | SIGCHLD, SIGURG, SIGWINCH                  | Nothing happens                     |

### Important: SIGKILL and SIGSTOP Cannot Be Caught

```c
// This will NOT work — SIGKILL and SIGSTOP are special
struct sigaction sa;
sa.sa_handler = my_handler;
sigaction(SIGKILL, &sa, NULL);   // Returns -1, errno = EINVAL
sigaction(SIGSTOP, &sa, NULL);  // Returns -1, errno = EINVAL

// Why? Root/system must always be able to stop/kill processes
// This prevents runaway processes from disabling kill
```

---

## How Signals Are Delivered

### Signal Delivery Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  SIGNAL DELIVERY FLOW                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Process A          Kernel              Process B           │
│  ┌────────┐    ┌─────────────────┐    ┌────────┐           │
│  │kill(B,  │───▶│ 1. Find task B  │───▶│        │           │
│  │ SIGTERM)│    │ 2. Set bit in   │    │        │           │
│  └────────┘    │    pending mask  │    │        │           │
│                │ 3. Check if B is │    │        │           │
│                │    in syscall    │    │        │           │
│                │    (may need to  │    │        │           │
│                │    interrupt)    │    │        │           │
│                └────────┬────────┘    │        │           │
│                         │             │        │           │
│   On return to          │             │        │           │
│   userspace:            ▼             │        │           │
│                ┌─────────────────┐    │        │           │
│                │ 4. Check pending│───▶│        │           │
│                │    signals      │    │        │           │
│                │ 5. Invoke       │    │ Signal │           │
│                │    handler or   │    │ handler│           │
│                │    default      │    │ runs   │           │
│                └─────────────────┘    └────────┘           │
│                                                             │
│  Key: Signals are delivered when process returns to         │
│       userspace from a syscall or when explicitly checked   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Signal Masks and Pending Signals

Each process has a **signal mask** (blocked signals) and a **pending signal set**.

```bash
# View blocked (masked) signals for current shell
cat /proc/$$/status | grep SigBlk
# SigBlk: 0000000000000000

# View pending signals
cat /proc/$$/status | grep SigPnd
# SigPnd: 0000000000000000

# Decoded formats
cat /proc/$$/status | grep -E "^Sig"
# SigPnd: 0000000000000000    (pending signals for thread)
# SigBlk: 0000000000000000    (blocked signals)
# SigIgn: 0000000000000046    (ignored signals)
# SigCgt: 0000000000000000    (caught/handled signals)
```

### Signal Bitmask Interpretation

```
SigIgn: 0000000000000046
        ║║║║║║║║║║║║║║║║
        ║║║║║║║║║║║║║║║╚─ Bit 1  (2)  = SIGINT    → ignored
        ║║║║║║║║║║║║║║║  Bit 2  (4)  = SIGQUIT   → ignored
        ║║║║║║║║║║║║║║╚  Bit 3  (8)  = SIGILL    → not ignored
        ║║║║║║║║║║║║║║   Bit 4  (16) = SIGTRAP   → not ignored
        ║║║║║║║║║║║║║║   Bit 5  (32) = SIGABRT   → not ignored
        ║║║║║║║║║║║║║╚   Bit 6  (64) = SIGBUS    → ignored
        ╚════════════╝

Each bit corresponds to a signal number (bit N = signal N+1)
```

### Blocking Signals with sigprocmask

```c
#include <signal.h>

sigset_t mask, oldmask;

// Initialize mask with SIGTERM
sigemptyset(&mask);
sigaddset(&mask, SIGTERM);

// Block SIGTERM
sigprocmask(SIG_BLOCK, &mask, &oldmask);

// ... do critical work without SIGTERM interruption ...

// Restore previous mask (unblock SIGTERM)
sigprocmask(SIG_SETMASK, &oldmask, NULL);

// Check pending signals
sigset_t pending;
sigpending(&pending);
if (sigismember(&pending, SIGTERM)) {
    // SIGTERM is pending but blocked
}
```

---

## System Calls

### kill() — Send Signal to Process

```c
#include <sys/types.h>
#include <signal.h>

int kill(pid_t pid, int sig);
// Returns: 0 on success, -1 on error
```

```
kill() behavior based on pid:
┌──────────────┬─────────────────────────────────────────────────┐
│  pid value   │  Behavior                                       │
├──────────────┼─────────────────────────────────────────────────┤
│  pid > 0     │  Send signal to process with that PID           │
│  pid = 0     │  Send signal to all processes in same process   │
│              │  group (including sender)                        │
│  pid = -1    │  Send signal to all processes the sender can    │
│              │  signal (except init)                            │
│  pid < -1    │  Send signal to all processes in process group  │
│              │  |pid|                                           │
└──────────────┴─────────────────────────────────────────────────┘
```

```bash
# Send SIGTERM to process 1234
kill 1234
# Equivalent to:
kill -15 1234
kill -SIGTERM 1234

# Send SIGKILL to process 1234
kill -9 1234

# Send SIGHUP to all processes in group 500
kill -1 -500

# Send SIGUSR1 to all processes user can signal
kill -10 -1

# List available signals
kill -l
#  1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL
#  5) SIGTRAP      6) SIGABRT      7) SIGBUS       8) SIGFPE
#  9) SIGKILL     10) SIGUSR1     11) SIGSEGV     12) SIGUSR2
# 13) SIGPIPE     14) SIGALRM     15) SIGTERM     ...
```

### raise() — Send Signal to Self

```c
#include <signal.h>

int raise(int sig);
// Returns: 0 on success, non-zero on failure
// Equivalent to: kill(getpid(), sig)
```

```c
// Common usage
raise(SIGSTOP);   // Stop self
raise(SIGUSR1);   // Notify parent
raise(SIGABRT);   // Abort with core dump
```

### sigaction() — Advanced Signal Handling

```c
#include <signal.h>

int sigaction(int signum, const struct sigaction *act,
              struct sigaction *oldact);
// Returns: 0 on success, -1 on error
```

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

volatile sig_atomic_t got_signal = 0;

void handler(int sig) {
    // Signal-safe: only use async-signal-safe functions
    got_signal = sig;
}

int main(void) {
    struct sigaction sa;

    // Set up handler for SIGTERM
    sa.sa_handler = handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;  // or SA_RESTART to restart interrupted syscalls

    sigaction(SIGTERM, &sa, NULL);

    // Block SIGTERM temporarily
    sigset_t mask, oldmask;
    sigemptyset(&mask);
    sigaddset(&mask, SIGTERM);
    sigprocmask(SIG_BLOCK, &mask, &oldmask);

    // Critical section — SIGTERM won't be delivered here
    printf("Critical work...\n");

    // Unblock and check pending
    sigprocmask(SIG_UNBLOCK, &mask, NULL);

    if (got_signal == SIGTERM) {
        printf("Caught SIGTERM, cleaning up...\n");
    }

    return 0;
}
```

### sigaction Flags

| Flag           | Description                                            |
|----------------|--------------------------------------------------------|
| `SA_SIGINFO`   | Handler receives `siginfo_t` with detailed info        |
| `SA_RESTART`   | Restart interrupted system calls automatically          |
| `SA_NOCLDSTOP` | Don't notify on child stops (only child exit)          |
| `SA_NOCLDWAIT` | Don't create zombies for children (auto-reaped)        |
| `SA_ONSTACK`   | Execute handler on alternate signal stack              |
| `SA_RESETHAND` | Reset handler to SIG_DFL after one invocation          |
| `SA_NODEFER`   | Don't block signal while handler is running            |

---

## signal() — Simpler but Less Portable

```c
#include <signal.h>

void (*signal(int signum, void (*handler)(int)))(int);
// Returns: previous handler, or SIG_ERR on error

// Simplified usage:
signal(SIGINT, SIG_IGN);    // Ignore SIGINT
signal(SIGINT, SIG_DFL);    // Reset to default
signal(SIGINT, my_handler); // Custom handler
```

```
signal() vs sigaction():
┌─────────────────────────────────────────────────────────────┐
│  signal():                                                  │
│    • Simpler API                                            │
│    • Behavior varies between systems (System V vs BSD)      │
│    • Handler may be reset to SIG_DFL after delivery         │
│    • May not block other signals during handler             │
│                                                             │
│  sigaction():                                               │
│    • More complex but consistent across all POSIX systems   │
│    • Explicit control over signal mask                      │
│    • SA_RESTART, SA_SIGINFO, SA_NOCLDWAIT flags            │
│    • Can get sender info (pid, uid) via siginfo_t           │
│    • ALWAYS prefer sigaction() for new code                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Common Signal Handling Patterns

### Pattern 1: Graceful Shutdown

```c
volatile sig_atomic_t shutdown_requested = 0;

void handle_sigterm(int sig) {
    shutdown_requested = 1;
}

int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = handle_sigterm;
    sigaction(SIGTERM, &sa, NULL);
    sigaction(SIGINT, &sa, NULL);

    while (!shutdown_requested) {
        // Do work
        sleep(1);
    }

    // Cleanup
    printf("Shutting down gracefully...\n");
    cleanup_resources();
    return 0;
}
```

### Pattern 2: Restart Interrupted Syscalls

```c
struct sigaction sa = {0};
sa.sa_handler = handle_signal;
sa.sa_flags = SA_RESTART;  // read()/write() restart automatically
sigaction(SIGTERM, &sa, NULL);

// Without SA_RESTART, read() returns -1 with errno = EINTR
// With SA_RESTART, read() is automatically retried
```

### Pattern 3: Self-Pipe Trick (for select/poll)

```c
int pipefd[2];
pipe(pipefd);

// Add pipefd[0] to your select() read set
// In signal handler, write to pipefd[1]
void handler(int sig) {
    char c = 'X';
    write(pipefd[1], &c, 1);  // async-signal-safe
}

// select() wakes up when pipe becomes readable
// This avoids calling non-async-signal-safe functions in handler
```

---

## Important Commands

### kill

```bash
# Send signal by name
kill -SIGTERM 1234
kill -TERM 1234
kill -15 1234

# Send signal by number
kill -9 1234         # SIGKILL
kill -1 1234         # SIGHUP
kill -2 1234         # SIGINT

# List signals
kill -l
kill -l SIGTERM      # Get number for signal name
kill -l 15           # Get name for signal number

# Send to process group
kill -TERM -500      # Group 500

# Send to all processes (careful!)
kill -15 -1          # All processes you can signal

# Check if signal was sent (exit status)
kill -0 1234         # Check if process exists (no signal sent)
echo $?              # 0 = exists, 1 = doesn't exist
```

### killall

```bash
# Kill all instances of a command by name
killall firefox
killall -9 python3

# Kill by pattern (regex)
killall -9 "python.*"

# Interactive (confirm each kill)
killall -i vim

# Verbose
killall -v nginx

# Only send signal, don't kill (useful with -0)
killall -0 firefox   # Check if firefox is running
```

### pkill

```bash
# Kill by process name pattern
pkill -f "python3 myscript.py"

# Kill by user
pkill -u nobody

# Kill by tty
pkill -t pts/0

# Signal options
pkill -SIGHUP sshd
pkill -SIGUSR1 nginx

# List matching PIDs without killing
pgrep -f "my_script"
pgrep -l firefox     # Show PID and name

# Combined pgrep + kill pattern
pgrep -f "python3" | xargs kill -9
```

### trap (Bash/Shell)

```bash
# Trap signals in a script
trap 'echo "Caught SIGINT"; exit 1' INT
trap 'echo "Caught SIGTERM"; exit 1' TERM
trap 'echo "Caught SIGHUP"; exit 1' HUP

# Ignore signals
trap '' INT TERM HUP

# Reset to default
trap - INT TERM

# Cleanup on exit
cleanup() {
    rm -f /tmp/myfile.$$
    echo "Cleaned up"
}
trap cleanup EXIT

# Trap multiple signals
trap 'echo "Got signal $1"; exit' INT TERM HUP QUIT

# Practical script example
#!/bin/bash
trap 'echo "Stopping..."; kill $(jobs -p); exit' INT TERM

for i in {1..5}; do
    sleep 5 &
done
wait
```

---

## Practical Examples

### Example 1: Signal Handler with siginfo_t

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

void handler(int sig, siginfo_t *info, void *context) {
    printf("Signal %d from PID %d, UID %d\n",
           sig,
           info->si_pid,
           info->si_uid);

    if (sig == SIGCHLD) {
        printf("Child %d exited with status %d\n",
               info->si_pid,
               info->si_status);
    }
}

int main(void) {
    struct sigaction sa;
    sa.sa_sigaction = handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_SIGINFO | SA_NOCLDSTOP;

    sigaction(SIGCHLD, &sa, NULL);

    if (fork() == 0) {
        _exit(42);
    }

    pause();  // Wait for signal
    return 0;
}
```

### Example 2: Timed Operations with SIGALRM

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

volatile int timed_out = 0;

void alarm_handler(int sig) {
    timed_out = 1;
}

int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = alarm_handler;
    sigaction(SIGALRM, &sa, NULL);

    alarm(5);  // Fire SIGALRM in 5 seconds

    while (!timed_out) {
        printf("Working...\n");
        sleep(1);
    }

    printf("Time's up!\n");
    return 0;
}
```

### Example 3: Real-Time Signal with Data

```c
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

void rt_handler(int sig, siginfo_t *info, void *context) {
    printf("RT signal %d with value %d from PID %d\n",
           sig,
           info->si_value.sival_int,
           info->si_pid);
}

int main(void) {
    struct sigaction sa;
    sa.sa_sigaction = rt_handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_SIGINFO;

    sigaction(SIGRTMIN, &sa, NULL);

    if (fork() == 0) {
        // Child sends real-time signal with data
        union sigval val;
        val.sival_int = 42;
        sigqueue(getppid(), SIGRTMIN, val);
        _exit(0);
    }

    pause();
    return 0;
}
```

### Example 4: Shell Script Signal Handling

```bash
#!/bin/bash
# Robust signal handling script

LOGFILE="/var/log/myservice.log"

cleanup() {
    echo "$(date): Service shutting down" >> "$LOGFILE"
    # Kill child processes
    kill $(jobs -p) 2>/dev/null
    exit 0
}

reload_config() {
    echo "$(date): Reloading configuration" >> "$LOGFILE"
    source /etc/myservice.conf
}

log_error() {
    echo "$(date): Error occurred" >> "$LOGFILE"
}

trap cleanup EXIT INT TERM HUP
trap reload_config USR1
trap log_error ERR

# Main loop
while true; do
    echo "$(date): Running task" >> "$LOGFILE"
    # Do work here
    sleep 10
done &
wait
```

---

## Signal Safety (Async-Signal-Safety)

When writing signal handlers, only use **async-signal-safe** functions:

```
Async-signal-safe functions (POSIX):
┌─────────────────────────────────────────────────────────────┐
│  Allowed in signal handlers:                                │
│    _exit()        _Exit()       abort()                     │
│    read()         write()       close()                     │
│    lseek()        alarm()       kill()                      │
│    getpid()       getppid()     sigaction()                 │
│    sigprocmask()  raise()       pause()                     │
│    sleep()        nanosleep()   wait()                      │
│    waitpid()      sigemptyset() sigfillset()                │
│    sigaddset()    sigdelset()   sigismember()               │
│                                                             │
│  NOT allowed (may deadlock or corrupt state):               │
│    malloc()       free()        printf()                    │
│    fprintf()      fopen()       fclose()                    │
│    syslog()       getenv()      setenv()                    │
│    system()       popen()       exec*()                     │
│                                                             │
│  Common solution: set a flag, check in main loop            │
│  Or use "self-pipe trick" with select()/poll()             │
└─────────────────────────────────────────────────────────────┘
```

---

## Troubleshooting

### Signals Not Being Delivered

```bash
# Check if signal is blocked
cat /proc/$$/status | grep SigBlk

# Check if signal is ignored
cat /proc/$$/status | grep SigIgn

# Check pending signals
cat /proc/$$/status | grep SigPnd

# Common cause: SA_RESTART flag restarts syscalls
# Instead of returning with EINTR
```

### Zombie Processes (SIGCHLD Not Handled)

```bash
# Find zombies
ps aux | awk '$8 == "Z"'

# Check parent's signal handling
cat /proc/<parent_pid>/status | grep SigCgt

# Solution 1: Parent must call wait()/waitpid()
# Solution 2: Use SA_NOCLDWAIT flag
# Solution 3: Set SIGCHLD to SIG_IGN (Linux auto-reaps)
```

### Process Won't Die (Ignoring SIGTERM)

```bash
# Check if process ignores SIGTERM
cat /proc/<pid>/status | grep SigIgn
# If SIGTERM is ignored, process catches/ignores it

# Force kill with SIGKILL
kill -9 <pid>

# Check if process is in D state (uninterruptible sleep)
ps -p <pid> -o stat=
# D = disk sleep, cannot be killed even with -9
```

### Signal Storm

```bash
# Processes can flood with signals
# Check signal queue length
cat /proc/<pid>/status | grep SigQ
# SigQ: 0/256513  (current/max queued)

# Real-time signals can queue; standard signals are coalesced
# Solution: block signals during critical sections
```

---

## Common Mistakes

1. **Using non-async-signal-safe functions in handlers** — leads to undefined behavior
2. **Forgetting volatile sig_atomic_t** — compiler may optimize out flag variables
3. **Not checking kill() return value** — target may not exist or you may lack permission
4. **Using signal() instead of sigaction()** — non-portable behavior across systems
5. **Ignoring SIGCHLD** — zombie processes accumulate
6. **Sending SIGKILL too quickly** — process has no chance to clean up
7. **Assuming signal delivery order** — signals may be delivered in any order
8. **Blocking SIGKILL/SIGSTOP** — impossible, kernel ignores these in the mask

---

## Key Takeaways

```
Signals Summary:

  Standard Signals (1-31):
    • SIGHUP(1)   — terminal hangup, daemon reload
    • SIGINT(2)    — Ctrl+C, interrupt
    • SIGQUIT(3)   — Ctrl+\, core dump
    • SIGKILL(9)   — uncatchable kill
    • SIGTERM(15)  — graceful termination (default kill)
    • SIGSTOP(19)  — unstoppably pause process
    • SIGCONT(18)  — resume stopped process
    • SIGCHLD(17)  — child exited

  Real-Time Signals (33-64):
    • Queued, ordered, can carry data
    • Use for reliable inter-process communication

  Key System Calls:
    kill(pid, sig)         — send signal to process
    raise(sig)             — send signal to self
    sigaction()            — set up signal handler (preferred)
    sigprocmask()          — block/unblock signals
    sigpending()           — check pending signals

  Rules:
    • SIGKILL and SIGSTOP cannot be caught, blocked, or ignored
    • Only use async-signal-safe functions in handlers
    • Use volatile sig_atomic_t for handler flags
    • Always prefer sigaction() over signal()
```

---

## See Also

- [Process States](05-process-states.md) — SIGSTOP/SIGCONT and stopped state
- [fork() and exec()](04-fork-and-exec.md) — SIGCHLD for child notification
- [Daemons](08-daemons.md) — daemon signal handling patterns
- [PIDs and PPIDs](02-pids-and-ppids.md) — process groups and signal delivery
- [Process Scheduling](06-process-scheduling.md) — signals interact with scheduling
- [Process Workflow](09-process-workflow.md) — signals in the complete lifecycle
