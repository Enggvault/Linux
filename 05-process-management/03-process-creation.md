# Process Creation

Linux creates processes through a combination of `fork()`, `exec()`, and `wait()` system calls. This chapter covers the mechanics of how processes come into existence.

---

## The Three-Step Process Creation Model

Every new process in Linux follows this fundamental sequence:

```
┌─────────────────────────────────────────────────────────────┐
│                   PROCESS CREATION FLOW                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Parent Process (PID 1000)                                  │
│  ┌───────────────────────────┐                              │
│  │  fork() ──────────────────┼──── Creates child copy       │
│  └───────────┬───────────────┘                              │
│              │                                              │
│              │  Parent continues                            │
│              │  Child is created                            │
│              ▼                                              │
│  ┌───────────────────────────┐     ┌────────────────────┐  │
│  │  Parent                  │     │  Child (PID 1001)   │  │
│  │  continue                │     │  ┌──────────────┐   │  │
│  │  ...                     │     │  │ exec()       │   │  │
│  │                          │     │  │ replaces     │   │  │
│  │  wait() ─────────────────┼────▶│  │ program image│   │  │
│  │  (block until child      │     │  └──────┬───────┘   │  │
│  │   finishes)              │     │         │           │  │
│  │                          │     │    New program      │  │
│  │  wait() returns          │     │    runs here        │  │
│  │  (child exit status)     │     │         │           │  │
│  └───────────────────────────┘     │    exit()          │  │
│                                    │    (return to      │  │
│                                    │     parent via     │  │
│                                    │     wait)          │  │
│                                    └────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Step 1: fork() — Create a Child

`fork()` creates a new process by duplicating the calling process.

### fork() Behavior

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();

    if (pid < 0) {
        // fork() failed
        perror("fork");
        return 1;
    } else if (pid == 0) {
        // CHILD PROCESS
        printf("Child: PID=%d, PPID=%d\n", getpid(), getppid());
        // Child continues here...
    } else {
        // PARENT PROCESS
        printf("Parent: PID=%d, created child PID=%d\n", getpid(), pid);
        // Parent continues here...
    }

    return 0;
}
```

### What fork() Duplicates

| Resource              | Duplicated?         | Notes                                    |
|-----------------------|---------------------|------------------------------------------|
| Code segment          | Shared (COW)        | Both point to same physical pages        |
| Data/heap/stack       | Copy-on-Write       | Copies only when modified                |
| File descriptors      | Duplicated          | Both share open file descriptions        |
| File position         | Shared              | Both advance same file offset            |
| Signals               | Reset in child       | Default handlers restored                |
| Pending signals       | Cleared in child     | No signals inherited                    |
| Timers                | Stopped in child     | Alarm timers reset                       |
| Locks                 | Released in child    | No file locks inherited                  |
| Credentials           | Inherited            | Same UID/GID                             |
| Environment           | Copied               | Child gets own copy                      |
| Working directory     | Inherited            | Same CWD                                 |

### Return Values of fork()

```
fork() returns:
├── -1        → Error (process creation failed)
├── 0         → In the CHILD process
└── child PID → In the PARENT process
```

---

## Step 2: exec() — Replace the Program

After fork(), the child typically calls `exec()` to replace its program image with a new program.

### exec() Family of Functions

```c
// The 6 variants of exec()
#include <unistd.h>

// 1. execl - path, argument list (NULL-terminated)
execl("/bin/ls", "ls", "-la", NULL);

// 2. execv - path, argument vector (array)
char *args[] = {"ls", "-la", NULL};
execv("/bin/ls", args);

// 3. execle - path, argument list, environment
char *env[] = {"PATH=/usr/bin", NULL};
execle("/bin/ls", "ls", "-la", NULL, env);

// 4. execve - path, argument vector, environment (THE syscall)
char *args[] = {"ls", "-la", NULL};
char *env[] = {"PATH=/usr/bin", NULL};
execve("/bin/ls", args, env);

// 5. execlp - filename (PATH search), argument list
execlp("ls", "ls", "-la", NULL);

// 6. execvp - filename (PATH search), argument vector
char *args[] = {"ls", "-la", NULL};
execvp("ls", args);
```

### Naming Convention

```
exec[v/l][e][p]

  v = vector (args as array)
  l = list   (args as variadic arguments, NULL-terminated)
  e = environment (custom environment passed)
  p = PATH (search PATH for executable)
```

### exec() Replaces, Not Adds

```
Before exec():
┌────────────────────────────────┐
│  Child Process (PID 1001)      │
│  Code: bash code               │
│  Data: bash variables          │
│  Heap: bash allocations        │
│  Stack: bash call frames       │
│  FDs: stdin, stdout, stderr    │
│  Signals: default handlers     │
└────────────────────────────────┘

After execve("/bin/ls", ...):
┌────────────────────────────────┐
│  Same Process (PID 1001)       │
│  Code: /bin/ls code            │  ← REPLACED
│  Data: /bin/ls variables       │  ← REPLACED
│  Heap: /bin/ls allocations     │  ← REPLACED
│  Stack: /bin/ls call frames    │  ← REPLACED
│  FDs: stdin, stdout, stderr    │  ← PRESERVED
│  PID: 1001                     │  ← PRESERVED
│  Signals: default handlers     │  ← RESET
└────────────────────────────────┘
```

---

## Step 3: wait() — Synchronize with Child

The parent uses `wait()` to wait for the child to terminate and collect its exit status.

```c
#include <sys/wait.h>
#include <stdio.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();

    if (pid == 0) {
        // Child: do work, then exit
        printf("Child working...\n");
        _exit(42);  // Exit with status 42
    } else {
        // Parent: wait for child
        int status;
        pid_t child_pid = wait(&status);

        if (WIFEXITED(status)) {
            printf("Child %d exited with status %d\n",
                   child_pid, WEXITSTATUS(status));
        }
    }

    return 0;
}
```

### wait() vs waitpid()

| Function   | Behavior                                                      |
|------------|---------------------------------------------------------------|
| `wait()`   | Waits for ANY child, blocks, returns PID of terminated child  |
| `waitpid()`| Can wait for specific PID, non-blocking with WNOHANG          |
| `waitid()` | More flexible, can wait for specific child state changes      |

```c
// waitpid examples
int status;

// Wait for specific child
waitpid(child_pid, &status, 0);

// Non-blocking check
waitpid(-1, &status, WNOHANG);  // -1 = any child

// Wait for any child in same process group
waitpid(-child_pid, &status, 0);
```

---

## Complete Fork+Exec+Wait Example

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    printf("Shell starting (PID %d)\n", getpid());

    pid_t pid = fork();

    switch (pid) {
    case -1:
        perror("fork");
        exit(EXIT_FAILURE);

    case 0:
        // Child process: replace with new program
        char *args[] = {"ls", "-la", "/tmp", NULL};
        execvp("ls", args);

        // execvp only returns on error
        perror("execvp");
        exit(EXIT_FAILURE);

    default:
        // Parent process: wait for child
        int status;
        waitpid(pid, &status, 0);

        if (WIFEXITED(status)) {
            printf("Child exited with status %d\n",
                   WEXITSTATUS(status));
        } else if (WIFSIGNALED(status)) {
            printf("Child killed by signal %d\n",
                   WTERMSIG(status));
        }
    }

    return 0;
}
```

---

## Process Creation Diagram: Shell Command Execution

```
┌────────────────────────────────────────────────────────────────┐
│              SHELL EXECUTES: grep "error" /var/log/syslog      │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  1. Shell reads command line                                   │
│     "grep" "error" "/var/log/syslog"                           │
│                    │                                           │
│                    ▼                                           │
│  2. Shell calls fork()                                         │
│     ┌──────────────────────────┐                               │
│     │  Shell (PID 500)         │                               │
│     │  fork() ─────────────────┼──┐                            │
│     └──────────────────────────┘  │                            │
│                                   │                            │
│     ┌──────────────────────────┐  │                            │
│     │  Child (PID 501)         │◀─┘                            │
│     │  fork() returns 0        │                               │
│     └──────────┬───────────────┘                               │
│                │                                               │
│                ▼                                               │
│  3. Child calls execvp("grep", ["grep", "error",              │
│                                  "/var/log/syslog", NULL])     │
│     ┌──────────────────────────┐                               │
│     │  PID 501                 │                               │
│     │  Old image: bash code    │──▶ replaced by ──▶ grep code  │
│     │  argv: ["grep","error",  │                               │
│     │         "/var/log/syslog"]│                               │
│     │  FDs: stdin, stdout,     │  (inherited from shell)       │
│     │        stderr            │                               │
│     └──────────┬───────────────┘                               │
│                │                                               │
│                ▼                                               │
│  4. grep runs and writes to stdout                             │
│     grep reads /var/log/syslog, matches "error",              │
│     writes matching lines to stdout                            │
│     │                                                          │
│                ▼                                               │
│  5. grep calls exit(0)                                         │
│     ┌──────────────────────────┐                               │
│     │  PID 501                 │                               │
│     │  exit(0) ────────────────┼── Terminated                  │
│     └──────────────────────────┘                               │
│                │                                               │
│                ▼                                               │
│  6. Shell calls waitpid(501, &status, 0)                      │
│     ┌──────────────────────────┐                               │
│     │  Shell (PID 500)         │                               │
│     │  waitpid returns 501     │                               │
│     │  WIFEXITED(status) = 1   │                               │
│     │  WEXITSTATUS(status) = 0 │                               │
│     └──────────────────────────┘                               │
│                │                                               │
│                ▼                                               │
│  7. Shell displays prompt, reads next command                  │
│     $ _                                                        │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## clone() — The Underlying System Call

On modern Linux, `fork()` is implemented using the `clone()` system call, which provides fine-grained control over what is shared between parent and child.

```
┌─────────────────────────────────────────────────────────────────┐
│                    clone() Flags                                 │
├─────────────────────────┬───────────────────────────────────────┤
│  Flag                   │  Effect                               │
├─────────────────────────┼───────────────────────────────────────┤
│  CLONE_VM               │  Share virtual memory (threads)       │
│  CLONE_FS               │  Share filesystem info                 │
│  CLONE_FILES            │  Share file descriptor table           │
│  CLONE_SIGHAND          │  Share signal handlers                 │
│  CLONE_PIDFD            │  Create PID file descriptor            │
│  CLONE_NEWNS            │  New mount namespace                   │
│  CLONE_NEWUTS           │  New UTS namespace (hostname)          │
│  CLONE_NEWIPC           │  New IPC namespace                     │
│  CLONE_NEWNET           │  New network namespace                 │
│  CLONE_NEWPID           │  New PID namespace                     │
│  CLONE_NEWUSER          │  New user namespace                    │
│  CLONE_PARENT           │  Share parent (same PPID)              │
│  CLONE_THREAD           │  Thread (same TID group)               │
└─────────────────────────┴───────────────────────────────────────┘
```

### Relationship Between fork, vfork, clone, pthread_create

```
┌─────────────────────────────────────────────────────────────┐
│                    System Call Hierarchy                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  clone()                    ← Lowest level, most control    │
│    │                                                       │
│    ├── fork()               ← CLONE_VM|CLONE_FS|...         │
│    │                         (separate everything)          │
│    │                                                       │
│    ├── vfork()              ← CLONE_VM|CLONE_VFORK           │
│    │                         (share memory, suspend parent) │
│    │                                                       │
│    ├── clone3()             ← Modern clone interface         │
│    │                                                       │
│    └── pthread_create()     ← CLONE_VM|CLONE_FS|CLONE_FILES │
│                              |CLONE_SIGHAND|CLONE_THREAD    │
│                              (share everything, same thread) │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Process Creation via the Shell

The shell implements process creation differently depending on the command type:

### External Commands (fork + exec)

```bash
# Shell runs external program
ls -la /tmp
# 1. fork() → child
# 2. execvp("ls", ...) → replace with /bin/ls
# 3. waitpid() → parent waits for ls to finish
```

### Built-in Commands (no fork)

```bash
# Shell built-in: no fork needed
cd /tmp
# Shell changes its own working directory directly

export FOO=bar
# Shell modifies its own environment directly
```

### Background Processes

```bash
# Background: fork + exec, no wait
sleep 300 &
# 1. fork() → child
# 2. execvp("sleep", ...) → replace with sleep
# 3. Parent does NOT wait → child runs in background
# 4. Child exits → parent gets SIGCHLD, reaps via wait()

# Multiple background processes
sleep 100 &
sleep 200 &
sleep 300 &
# All fork+exec'd without blocking the shell
```

---

## Fork Bomb: Exhausting Process Resources

A fork bomb is a process that recursively forks itself to exhaust the PID table.

```bash
# Fork bomb (DO NOT RUN)
:(){ :|:& };:

# Equivalent expanded version:
fork_bomb() {
    fork_bomb &
    fork_bomb
}
fork_bomb

# What it does:
# 1. Define function that calls itself twice (one background)
# 2. Each invocation spawns 2 more
# 3. 2 → 4 → 8 → 16 → ... → pid_max
# 4. System becomes unresponsive
```

### Protection Against Fork Bombs

```bash
# Limit number of processes per user
# /etc/security/limits.conf
# <user>    <type>    <item>    <value>
# tushar    hard      nproc     1024

# Current limit
ulimit -u
# 30720

# Set a hard limit
ulimit -u 1024

# Check running process count
ps -u $USER | wc -l
```

---

## Error Handling in Process Creation

### Common fork() Errors

```c
pid_t pid = fork();

if (pid == -1) {
    switch (errno) {
    case EAGAIN:
        // System limit on number of processes reached
        fprintf(stderr, "Process limit reached\n");
        break;
    case ENOMEM:
        // Kernel memory allocation failed
        fprintf(stderr, "Out of memory\n");
        break;
    case ENOSYS:
        // fork() not supported (e.g., in some namespaces)
        fprintf(stderr, "fork() not supported\n");
        break;
    default:
        perror("fork");
    }
    exit(EXIT_FAILURE);
}
```

### Common exec() Errors

```c
char *args[] = {"ls", "-la", NULL};
execvp("ls", args);

// execvp only returns on error
if (errno == ENOENT) {
    // Command not found
    fprintf(stderr, "Command not found: ls\n");
} else if (errno == EACCES) {
    // Permission denied
    fprintf(stderr, "Permission denied: ls\n");
} else if (errno == ENOEXEC) {
    // Not a valid executable format
    fprintf(stderr, "Invalid executable format\n");
}
exit(EXIT_FAILURE);
```

---

## Summary

```
Process Creation:
  fork()   → Creates child copy (copy-on-write)
  exec()   → Replaces program image
  wait()   → Parent collects exit status

Key Facts:
  • fork() returns 0 to child, child PID to parent
  • exec() replaces code, data, heap, stack; preserves FDs, PID
  • wait() blocks until child terminates
  • Orphan → reparented to PID 1
  • Zombie → exited, parent hasn't called wait()

Under the hood:
  clone() → fork() / vfork() / pthread_create()
  All eventually call clone() with different flags
```

---

## See Also

- [fork() and exec()](04-fork-and-exec.md) — detailed system call behavior
- [Programs vs Processes](01-programs-vs-processes.md) — static vs dynamic
- [PIDs and PPIDs](02-pids-and-ppids.md) — process identification
- [Process States](05-process-states.md) — states after creation
- [Process Workflow](09-process-workflow.md) — complete lifecycle
