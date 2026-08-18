# fork() and exec()

`fork()` and `exec()` are the two fundamental system calls for process creation in Linux. This chapter provides detailed coverage of their behavior, variants, and real-world usage.

---

## fork() — Detailed Behavior

`fork()` creates a child process that is a near-exact duplicate of the calling process.

### System Call Signature

```c
#include <sys/types.h>
#include <unistd.h>

pid_t fork(void);
// Returns:
//   0        → in child process
//   child PID → in parent process
//   -1       → error (check errno)
```

### Copy-on-Write (COW)

When `fork()` is called, the kernel does **not** copy physical memory pages. Instead:

```
BEFORE fork():
┌─────────────────────────────────┐
│  Parent Process (PID 1000)      │
│                                 │
│  Virtual    Page Table    Physical
│  0x4000 ──→ Page A  ───→ [Code]     ← Shared
│  0x6000 ──→ Page B  ───→ [Data]     ← Shared
│  0x8000 ──→ Page C  ───→ [Heap]     ← Shared
│                                 │
└─────────────────────────────────┘

AFTER fork() — COW:
┌──────────────────────┐   ┌──────────────────────┐
│  Parent (PID 1000)   │   │  Child (PID 1001)    │
│                      │   │                      │
│  Virtual   Page Table│   │  Virtual   Page Table│
│  0x4000 ──→ PTE_R ──┐   │  0x4000 ──→ PTE_R ──┤
│  0x6000 ──→ PTE_R ──┤   │  0x6000 ──→ PTE_R ──┤
│  0x8000 ──→ PTE_R ──┤   │  0x8000 ──→ PTE_R ──┤
│                      │   │                      │
└──────────────────────┘   └──────────────────────┘
         │                           │
         └─────────┬─────────────────┘
                   ▼
            ┌─────────────┐
            │  Physical   │
            │  Page A (R) │  ← Shared, read-only
            │  Page B (R) │  ← Shared, read-only
            │  Page C (R) │  ← Shared, read-only
            └─────────────┘

When PARENT writes to Page B:
┌──────────────────────┐   ┌──────────────────────┐
│  Parent (PID 1000)   │   │  Child (PID 1001)    │
│  0x6000 ──→ PTE_RW──┐   │  0x6000 ──→ PTE_R ──→│
│         (now writable)  │         (still points │
└──────────────────────┘   └──────────────────────┘
         │                           │
         ▼                           ▼
  ┌─────────────┐          ┌─────────────┐
  │  Page B_new │          │  Page B_old │  ← Child still sees
  │  (modified) │          │  (original) │    old value
  └─────────────┘          └─────────────┘
```

### fork() Cost

- **Very fast** — only page table entries are duplicated
- **Memory** — page tables themselves are duplicated (a few KB per process)
- **COW overhead** — writing to memory triggers page copies (actual cost)
- **Typical fork()** — microseconds on modern hardware

---

## exec() Family — Detailed Variants

All `exec()` functions ultimately call the `execve()` system call.

### Comparison Table

| Function   | Path/Name | Arg Format | Env Format | PATH Search |
|------------|-----------|------------|------------|-------------|
| `execl()`  | Path      | List       | Inherited  | No          |
| `execv()`  | Path      | Vector     | Inherited  | No          |
| `execle()` | Path      | List       | Custom     | No          |
| `execve()` | Path      | Vector     | Custom     | No          |
| `execlp()` | Name      | List       | Inherited  | Yes         |
| `execvp()` | Name      | Vector     | Inherited  | Yes         |
| `execvpe()`| Name      | Vector     | Custom     | Yes         |

### Variants Explained

**execl() — List with path**
```c
// Args passed as individual arguments, NULL-terminated
execl("/bin/ls", "ls", "-la", "/tmp", NULL);
// argv[0] = "ls", argv[1] = "-la", argv[2] = "/tmp", argv[3] = NULL
```

**execv() — Vector with path**
```c
// Args as array of strings
char *args[] = {"ls", "-la", "/tmp", NULL};
execv("/bin/ls", args);
```

**execle() — List with custom environment**
```c
char *env[] = {"PATH=/usr/bin", "HOME=/home/user", NULL};
execle("/bin/ls", "ls", "-la", NULL, env);
```

**execve() — Vector with custom environment (the actual syscall)**
```c
// This is the raw system call; all others call this
char *args[] = {"ls", "-la", "/tmp", NULL};
char *env[] = {"PATH=/usr/bin", "HOME=/home/user", NULL};
execve("/bin/ls", args, env);
```

**execlp() — List with PATH search**
```c
// Searches PATH for "ls", doesn't need full path
execlp("ls", "ls", "-la", NULL);
// Equivalent to: execvp("ls", args)
```

**execvp() — Vector with PATH search**
```c
char *args[] = {"ls", "-la", NULL};
execvp("ls", args);
// Searches PATH for "ls"
```

**execvpe() — Vector with PATH and custom environment**
```c
char *args[] = {"ls", "-la", NULL};
char *env[] = {"PATH=/usr/bin", NULL};
execvpe("ls", args, env);
```

### Decision Flowchart

```
Do you know the full path?
├── Yes → execv() / execl() / execve() / execle()
│         Do you need custom environment?
│         ├── Yes → execve() or execle()
│         └── No  → execv() or execl()
│                   Do you have args as array?
│                   ├── Yes → execv()
│                   └── No  → execl()
│
└── No  → execvp() / execlp() / execvpe()
          Do you need custom environment?
          ├── Yes → execvpe()
          └── No  → execvp() or execlp()
                    Do you have args as array?
                    ├── Yes → execvp()
                    └── No  → execlp()
```

---

## Return Values and Error Handling

### fork() Returns

```c
pid_t pid = fork();

if (pid < 0) {
    // Error — no child created
    // Common errors: EAGAIN (limit), ENOMEM (memory)
    perror("fork");
    exit(1);
} else if (pid == 0) {
    // Child process
    // getpid() returns child's PID
    // getppid() returns parent's PID
} else {
    // Parent process
    // pid = child's PID
}
```

### exec() Returns

```c
// exec() ONLY returns on error
// If successful, the process image is replaced
// and execution continues at the new program's entry point

if (execvp("ls", args) == -1) {
    // This code only runs if exec failed
    perror("execvp");
    // Common errors:
    // ENOENT  - command not found
    // EACCES  - permission denied
    // ENOEXEC - not a valid executable
    // E2BIG   - argument list too long
    exit(1);
}
```

### exit() vs _exit()

```c
// exit() — calls atexit handlers, flushes stdio buffers
exit(0);  // Clean exit with status 0

// _exit() — immediate termination, no cleanup
_exit(0); // Used in child after fork() to avoid flushing parent's buffers

// In child after fork():
if (pid == 0) {
    // Child code
    execvp("ls", args);
    // If exec fails:
    _exit(127);  // Use _exit, not exit!
}
```

---

## Real-World: Shell Implementation

A simplified shell demonstrating fork/exec:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>

#define MAX_ARGS 64
#define MAX_LINE 1024

int main(void) {
    char line[MAX_LINE];
    char *args[MAX_ARGS];

    while (1) {
        // Print prompt
        printf("$ ");
        fflush(stdout);

        // Read command line
        if (!fgets(line, sizeof(line), stdin))
            break;

        // Parse line into args array
        char *token = strtok(line, " \t\n");
        int i = 0;
        while (token && i < MAX_ARGS - 1) {
            args[i++] = token;
            token = strtok(NULL, " \t\n");
        }
        args[i] = NULL;

        // Skip empty lines
        if (i == 0)
            continue;

        // Check for built-in "exit"
        if (strcmp(args[0], "exit") == 0)
            break;

        // Check for background execution (& at end)
        int background = 0;
        if (i > 1 && strcmp(args[i - 1], "&") == 0) {
            background = 1;
            args[i - 1] = NULL;
        }

        // Create child process
        pid_t pid = fork();

        if (pid < 0) {
            perror("fork");
            continue;
        }

        if (pid == 0) {
            // Child: execute the command
            execvp(args[0], args);
            // If exec returns, it's an error
            fprintf(stderr, "%s: command not found\n", args[0]);
            _exit(127);
        }

        // Parent: wait for child (unless background)
        if (!background) {
            int status;
            waitpid(pid, &status, 0);
        }
    }

    return 0;
}
```

### Shell Execution Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                USER TYPES: ls -la /tmp &                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  SHELL (PID 500)                                         │   │
│  │                                                          │   │
│  │  1. Read input: "ls -la /tmp &"                          │   │
│  │  2. Parse: args[] = {"ls", "-la", "/tmp", NULL}          │   │
│  │  3. Detect '&' → background = true                       │   │
│  │                                                          │   │
│  │  4. fork() ──────────────────────────────────────────┐   │   │
│  │     │                                                 │   │   │
│  │     │  Parent continues                               │   │   │
│  │     │  Child created (PID 501)                        │   │   │
│  │     │                                                 │   │   │
│  │     │  Parent: background=true, so NO wait()          │   │   │
│  │     │  Parent: prints next prompt "$ " immediately    │   │   │
│  │     │                                                 │   │   │
│  └─────┼─────────────────────────────────────────────────┘   │
│        │                                                      │
│        │  ┌────────────────────────────────────────────────┐  │
│        └─▶│  CHILD (PID 501)                              │  │
│           │                                                │  │
│           │  5. execvp("ls", ["ls", "-la", "/tmp", NULL]) │  │
│           │     → replaces bash image with /bin/ls         │  │
│           │                                                │  │
│           │  6. ls runs, writes to stdout (terminal)       │  │
│           │                                                │  │
│           │  7. ls calls exit(0)                           │  │
│           │     → child terminated                         │  │
│           │                                                │  │
│           │  8. Kernel sends SIGCHLD to shell              │  │
│           │     → shell reaps via waitpid(WNOHANG)         │  │
│           └────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Error Patterns and Pitfalls

### Pitfall 1: Forgetting to Check fork() Return

```c
// BAD: No error checking
pid_t pid = fork();
// If fork() fails, pid is -1
// Child code below would run with pid == -1 (getpid() ≠ -1)
// But execvp might run in the parent by mistake

// GOOD: Check return value
pid_t pid = fork();
if (pid < 0) {
    perror("fork");
    exit(1);
}
```

### Pitfall 2: Using exit() in Child After fork()

```c
// BAD: exit() flushes stdio buffers
pid_t pid = fork();
if (pid == 0) {
    printf("child message\n");
    exit(0);  // flushes parent's buffered output too!
}

// GOOD: Use _exit() in child
pid_t pid = fork();
if (pid == 0) {
    printf("child message\n");
    _exit(0);  // no cleanup, no buffer flushing
}
```

### Pitfall 3: Not Waiting for Children

```c
// BAD: Parent exits without waiting
pid_t pid = fork();
if (pid == 0) {
    execvp("ls", args);
    _exit(127);
}
// Parent continues — child becomes zombie

// GOOD: Wait for child
pid_t pid = fork();
if (pid == 0) {
    execvp("ls", args);
    _exit(127);
}
int status;
waitpid(pid, &status, 0);
```

### Pitfall 4: exec() with Untrusted Input

```c
// BAD: User input in args (shell injection risk)
char *user_input = "ls; rm -rf /";
execlp(user_input, user_input, NULL);

// GOOD: Validate input, use execvp with controlled args
if (is_valid_command(user_input)) {
    char *args[] = {user_input, NULL};
    execvp(user_input, args);
}
```

---

## strace: Observing fork/exec

```bash
# Trace process creation syscalls
strace -f -e trace=process bash -c "ls /tmp"
# execve("/usr/bin/bash", ["bash", "-c", "ls /tmp"], ...) = 0
# clone(child_stack=NULL, flags=CLONE_VFORK|...) = 12345
# execve("/usr/bin/ls", ["ls", "/tmp"], ...) = 0
# wait4(12345, [{WIFEXITED(s) && WEXITSTATUS(s) == 0}], 0, NULL) = 12345

# Trace just fork
strace -f -e trace=fork bash -c "echo hello &"
# clone(...) = 12346

# Trace just exec
strace -e trace=execve bash -c "ls"
# execve("/usr/bin/ls", ["ls"], ...) = 0
```

---

## Summary

```
fork():
  • Creates child copy of parent
  • Copy-on-Write (COW) for memory efficiency
  • Returns 0 to child, child PID to parent
  • Very fast (microseconds)

exec() family:
  • Replaces process image with new program
  • Only returns on error
  • 6+ variants (execl, execv, execle, execve, execlp, execvp)
  • execve() is the actual system call
  • Preserves PID, file descriptors, signals

Combined usage:
  fork() → exec() → wait()
  Child exec's new program
  Parent waits for child to finish

Common errors:
  • Not checking fork() return value
  • Using exit() instead of _exit() in child
  • Not calling wait() (zombie processes)
  • exec() only returns on error
```

---

## See Also

- [Process Creation](03-process-creation.md) — overview of the creation model
- [Programs vs Processes](01-programs-vs-processes.md) — ELF binary format
- [Process States](05-process-states.md) — states after creation
- [Signals](07-signals.md) — SIGCHLD for child notification
- [Daemons](08-daemons.md) — daemon creation uses fork/setsid/fork
