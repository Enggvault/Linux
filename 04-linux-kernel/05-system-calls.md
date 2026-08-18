# System Calls

System calls (syscalls) are the interface between user-space applications and the kernel. They are the only way a user-space process can request privileged operations such as file I/O, process creation, and network communication.

---

## What Are System Calls?

Every operation that requires hardware access or kernel privileges goes through the system call interface. When a program calls `read()`, `write()`, `fork()`, or any other syscall, it transitions from user space to kernel space.

### System Call vs Library Call

| Feature | System Call | Library Call |
|---|---|---|
| **Execution** | Kernel mode | User mode |
| **Privilege** | Full kernel access | Restricted (user permissions) |
| **Overhead** | High (context switch) | Low (function call) |
| **Example** | `read(fd, buf, len)` | `printf()` (calls `write()` internally) |
| **Frequency** | Hundreds to thousands/sec | Millions/sec |
| **Interface** | Fixed ABI (number + args) | C library API |

### POSIX System Calls

POSIX defines approximately **300+** standard system calls. The actual Linux syscall count is larger (over **450** on x86_64) due to Linux-specific extensions.

---

## User Space to Kernel Space Transition

### The Transition Process

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER SPACE                                   │
│                                                                       │
│   ┌───────────────────────────────────────────────────────────────┐  │
│   │  User Application                                             │  │
│   │  ┌─────────────────────────────────────────────────────────┐  │  │
│   │  │  C Library (glibc, musl, uclibc)                       │  │  │
│   │  │  printf() → write() wrapper                            │  │  │
│   │  └─────────────────────────────────────────────────────────┘  │  │
│   └──────────────────────────┬────────────────────────────────────┘  │
│                              │                                        │
└──────────────────────────────┼────────────────────────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │   CPU Privilege     │
                    │   Ring 3 → Ring 0   │
                    └──────────┬──────────┘
                               │
═══════════════════════════════╪═════════════════════════════════════════
                               │
┌──────────────────────────────┼────────────────────────────────────────┐
│                              ▼                                        │
│                    ┌──────────────────┐                              │
│                    │  System Call     │                              │
│                    │  Handler         │                              │
│                    │  (entry_SYSCALL) │                              │
│                    └────────┬─────────┘                              │
│                             │                                         │
│                    ┌────────▼─────────┐                              │
│                    │  Syscall Table   │                              │
│                    │  (sys_call_table)│                              │
│                    └────────┬─────────┘                              │
│                             │                                         │
│                    ┌────────▼─────────┐                              │
│                    │  Kernel Function │                              │
│                    │  (e.g., sys_read)│                              │
│                    └────────┬─────────┘                              │
│                             │                                         │
│                    ┌────────▼─────────┐                              │
│                    │  Return to User  │                              │
│                    │  (Ring 0 → Ring 3)│                              │
│                    └──────────────────┘                              │
│                                                                       │
│                         KERNEL SPACE                                  │
└───────────────────────────────────────────────────────────────────────┘
```

### The `syscall` Instruction (x86_64)

On x86_64 Linux, the system call mechanism uses the `syscall` instruction:

| Register | Purpose |
|---|---|
| `rax` | System call number |
| `rdi` | Argument 1 |
| `rsi` | Argument 2 |
| `rdx` | Argument 3 |
| `r10` | Argument 4 |
| `r8` | Argument 5 |
| `r9` | Argument 6 |
| `rax` (return) | Return value (0 = success, -errno = error) |

### Example: `write()` Syscall

```c
// User-space code
const char *msg = "Hello, world!\n";
write(1, msg, 14);  // fd=1 (stdout), buf=msg, count=14
```

```
; Assembly representation (x86_64)
mov rax, 1          ; syscall number for write (sys_write = 1)
mov rdi, 1          ; fd = stdout
lea rsi, [msg]      ; buf = pointer to message
mov rdx, 14         ; count = 14 bytes
syscall             ; Enter kernel
```

### 32-bit vs 64-bit Syscall Mechanism

| Architecture | Mechanism | Notes |
|---|---|---|
| x86 (32-bit) | `int 0x80` | Legacy; slow (software interrupt) |
| x86 (32-bit) | `sysenter`/`sysexit` | Fast syscall (Intel) |
| x86_64 | `syscall`/`sysret` | Fast syscall (AMD/Intel) |
| arm64 | `svc #0` | Supervisor call |
| riscv | `ecall` | Environment call |

---

## Common System Calls

### File I/O

| Syscall | Number (x86_64) | Description |
|---|---|---|
| `open` | 2 | Open a file |
| `close` | 3 | Close a file descriptor |
| `read` | 0 | Read from a file descriptor |
| `write` | 1 | Write to a file descriptor |
| `lseek` | 8 | Reposition file offset |
| `stat` | 4 | Get file status |
| `fstat` | 5 | Get file status (by fd) |
| `mmap` | 9 | Map files into memory |
| `ioctl` | 16 | Device-specific operations |

### Process Management

| Syscall | Number (x86_64) | Description |
|---|---|---|
| `fork` | 57 | Create a new process |
| `vfork` | 58 | Create process (share address space) |
| `execve` | 59 | Execute a program |
| `exit` | 60 | Terminate process |
| `wait4` | 61 | Wait for process state change |
| `getpid` | 39 | Get process ID |
| `getppid` | 110 | Get parent process ID |
| `kill` | 62 | Send signal to process |
| `clone` | 56 | Create process/thread |
| `arch_prctl` | 158 | Set architecture-specific state |

### Memory

| Syscall | Number (x86_64) | Description |
|---|---|---|
| `brk` | 12 | Change data segment size (heap) |
| `mmap` | 9 | Map memory/files |
| `munmap` | 11 | Unmap memory |
| `mprotect` | 10 | Change memory protection |
| `madvise` | 28 | Give advice about memory usage |
| `mlock` | 140 | Lock memory pages |
| `mlockall` | 143 | Lock all memory |

### Networking

| Syscall | Number (x86_64) | Description |
|---|---|---|
| `socket` | 41 | Create a socket |
| `connect` | 42 | Initiate a connection |
| `accept` | 43 | Accept a connection |
| `sendto` | 44 | Send message on socket |
| `recvfrom` | 45 | Receive message from socket |
| `bind` | 49 | Bind socket to address |
| `listen` | 50 | Listen for connections |
| `getsockname` | 51 | Get socket name |
| `setsockopt` | 54 | Set socket option |

---

## The Syscall Table

The syscall table is an array of function pointers indexed by syscall number.

### x86_64 Syscall Table

```bash
# View syscall table
$ cat /usr/include/asm/unistd_64.h | head -20
#define __NR_read 0
#define __NR_write 1
#define __NR_open 2
#define __NR_close 3
#define __NR_stat 4
#define __NR_fstat 5
#define __NR_lstat 6
#define __NR_poll 7
#define __NR_lseek 8
#define __NR_mmap 9
#define __NR_mprotect 10
#define __NR_munmap 11
...

# Full list
$ cat /usr/include/asm/unistd_64.h | wc -l
486
```

### Syscall Numbering

| Architecture | Max Syscalls | Table |
|---|---|---|
| x86_64 | 450+ | `arch/x86/entry/syscalls/syscall_64.tbl` |
| arm64 | 300+ | `include/uapi/asm-generic/unistd.h` |
| i386 | 450+ | `arch/x86/entry/syscalls/syscall_32.tbl` |

---

## strace — System Call Tracing

`strace` traces system calls made by a program.

### Basic Usage

```bash
# Trace a command
$ strace ls /tmp
execve("/usr/bin/ls", ["ls", "/tmp"], 0x7ffd5a3b8b10 /* 23 vars */) = 0
brk(NULL)                               = 0x55a8e0b8a000
access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0"..., 832) = 832
...
write(1, "file1.txt  file2.txt\n", 21) = 21
close(1)                                = 0
exit_group(0)                           = ?
```

### Common strace Options

| Option | Description |
|---|---|
| `-e trace=FILE` | Trace specific syscalls (e.g., `-e trace=open,read,write`) |
| `-e trace=network` | Trace all network-related syscalls |
| `-e trace=file` | Trace all file-related syscalls |
| `-e trace=process` | Trace process-related syscalls |
| `-e trace=memory` | Trace memory-related syscalls |
| `-c` | Summary statistics |
| `-p PID` | Attach to running process |
| `-f` | Follow child processes (fork/clone) |
| `-t` | Timestamp (seconds) |
| `-tt` | Timestamp (microseconds) |
| `-T` | Show time spent in each syscall |
| `-o FILE` | Write output to file |
| `-s LEN` | Truncate string arguments to LEN characters |

### Advanced Usage

```bash
# Trace specific syscalls
$ strace -e trace=open,read,write ls

# Trace with time spent
$ strace -T cat /dev/null
read(0, "", 131072)                     = 0           <0.000012>
write(1, "", 0)                         = 0           <0.000008>

# Count syscall frequency
$ strace -c ls
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- --------
 23.45    0.000012          12         1           getdents64
 19.23    0.000010          10         1           write
 15.38    0.000008           8         1           close
 ...
------ ----------- ----------- --------- --------- --------
100.00    0.000051                     18         2 total

# Trace a running process
$ strace -p 12345
$ strace -p 12345 -e trace=network
```

### strace Output Format

```
syscall(args...) = return_value [error_message]
     │       │         │              │
     │       │         │              └─ Optional: errno string
     │       │         └────────────── Return value (-1 = error)
     │       └──────────────────────── Arguments (strings, addresses, sizes)
     └──────────────────────────────── System call name
```

---

## System Call Error Handling

### errno Values

Every failed syscall sets `errno` to indicate the error:

```c
#include <errno.h>
#include <string.h>

int fd = open("/nonexistent", O_RDONLY);
if (fd == -1) {
    fprintf(stderr, "Error: %s (errno=%d)\n", strerror(errno), errno);
    // Output: Error: No such file or directory (errno=2)
}
```

### Common errno Values

| errno | Name | Description |
|---|---|---|
| 1 | `EPERM` | Operation not permitted |
| 2 | `ENOENT` | No such file or directory |
| 3 | `ESRCH` | No such process |
| 4 | `EINTR` | Interrupted system call |
| 5 | `EIO` | I/O error |
| 9 | `EBADF` | Bad file descriptor |
| 12 | `ENOMEM` | Out of memory |
| 13 | `EACCES` | Permission denied |
| 14 | `EFAULT` | Bad address |
| 16 | `EBUSY` | Device or resource busy |
| 17 | `EEXIST` | File exists |
| 20 | `ENOTDIR` | Not a directory |
| 21 | `EISDIR` | Is a directory |
| 22 | `EINVAL` | Invalid argument |
| 24 | `EMFILE` | Too many open files |
| 28 | `ENOSPC` | No space left on device |
| 32 | `EPIPE` | Broken pipe |
| 38 | `ENOSYS` | Function not implemented |
| 97 | `EAFNOSUPPORT` | Address family not supported |

---

## System Call Flow Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                        USER SPACE                                     │
│                                                                        │
│  ┌──────────────┐                                                     │
│  │  Application  │                                                     │
│  │  (e.g., cat)  │                                                     │
│  └──────┬───────┘                                                     │
│         │                                                              │
│  ┌──────▼───────┐                                                     │
│  │  glibc       │                                                     │
│  │  (C library) │                                                     │
│  └──────┬───────┘                                                     │
│         │                                                              │
│  ┌──────▼───────┐                                                     │
│  │  Syscall      │                                                     │
│  │  Wrapper      │  Sets up registers:                                 │
│  │  (open)       │  rax = syscall number                               │
│  │               │  rdi, rsi, rdx = arguments                         │
│  └──────┬───────┘                                                     │
│         │                                                              │
└─────────┼──────────────────────────────────────────────────────────────┘
          │
          │  syscall instruction
          │  (CPU transitions Ring 3 → Ring 0)
          │
┌─────────┼──────────────────────────────────────────────────────────────┐
│         ▼                                                              │
│  ┌───────────────┐                                                    │
│  │ entry_SYSCALL  │  Saves user-space registers                       │
│  │ (arch/x86)     │  Switches to kernel stack                         │
│  └──────┬────────┘                                                    │
│         │                                                              │
│  ┌──────▼────────┐                                                    │
│  │  Security      │  LSM checks (SELinux, AppArmor)                   │
│  │  Checks        │  Seccomp filter                                   │
│  └──────┬────────┘                                                    │
│         │                                                              │
│  ┌──────▼────────┐                                                    │
│  │  Syscall Table │  sys_call_table[rax] → function pointer           │
│  │  Lookup        │  e.g., sys_call_table[2] → sys_openat             │
│  └──────┬────────┘                                                    │
│         │                                                              │
│  ┌──────▼────────┐                                                    │
│  │  Kernel        │  Executes the actual operation:                    │
│  │  Function      │  VFS lookup, memory allocation, device I/O        │
│  │  (sys_openat)  │  Scheduler interaction, etc.                      │
│  └──────┬────────┘                                                    │
│         │                                                              │
│  ┌──────▼────────┐                                                    │
│  │  Return        │  Set rax = return value                           │
│  │  Path          │  Set rdx = errno (if error)                       │
│  │                 │  Restore user-space registers                     │
│  └──────┬────────┘                                                    │
│         │                                                              │
│  ┌──────▼────────┐                                                    │
│  │  sysretq       │  CPU transitions Ring 0 → Ring 3                  │
│  └──────┬────────┘  Returns to user-space wrapper                     │
│         │                                                              │
│  KERNEL SPACE                                                          │
└─────────┼──────────────────────────────────────────────────────────────┘
          │
┌─────────┼──────────────────────────────────────────────────────────────┐
│         ▼                                                              │
│  ┌───────────────┐                                                    │
│  │  glibc wrapper │  Checks return value                              │
│  │  returns       │  Sets errno if error                               │
│  └──────┬────────┘  Returns to application                            │
│         │                                                              │
│  ┌──────▼────────┐                                                    │
│  │  Application   │  Checks return value                              │
│  │  handles       │  Handles success or error                         │
│  │  result        │                                                   │
│  └───────────────┘                                                    │
│                                                                        │
│  USER SPACE                                                             │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Kernel-Side System Call Implementation

### Defining a New Syscall (Internal)

```c
/* kernel/read_write.c */

#include <linux/syscalls.h>
#include <linux/kernel.h>
#include <linux/fs.h>

SYSCALL_DEFINE3(read_write, int, fd, char __user *, buf, size_t, count)
{
    struct fd f;
    ssize_t ret;

    /* 1. Get file descriptor from current process */
    f = fdget(fd);
    if (!f.file)
        return -EBADF;

    /* 2. Check permissions via LSM */
    ret = security_file_permission(f.file, MAY_READ);
    if (ret)
        goto out;

    /* 3. Execute the actual operation */
    ret = vfs_read(f.file, buf, count, &f.file->f_pos);

out:
    fdput(f);
    return ret;
}
```

### Syscall Registration

```c
/* arch/x86/entry/syscalls/syscall_64.tbl */
# Format:
# number  abi  name  entry_point

0    common    read              sys_read
1    common    write             sys_write
2    common    open              sys_openat
3    common    close             sys_close
...
450  common    read_write        sys_read_write
```

---

## Seccomp — System Call Filtering

Seccomp (Secure Computing Mode) restricts which syscalls a process can make.

```bash
# Check seccomp status
$ grep Seccomp /proc/self/status
Seccomp:    0
Seccomp_filters:    0

# Filter modes:
# 0 = disabled
# 1 = strict (only read, write, exit, sigreturn)
# 2 = filter (BPF programs define allowed syscalls)
```

See [Linux Security](../17-linux-security/) for seccomp details.

---

## Related Topics

| Topic | Chapter |
|---|---|
| Kernel overview | [Kernel Overview](01-kernel-overview.md) |
| Kernel space | [Kernel Space](02-kernel-space.md) |
| Kernel subsystems | [Kernel Subsystems](03-kernel-subsystems.md) |
| Kernel modules | [Kernel Modules](04-kernel-modules.md) |
| Kernel workflow | [Kernel Workflow](06-kernel-workflow.md) |
| Process management | [Process Management](../05-process-management/) |
| Memory management | [Memory Management](../06-memory-management/) |
| Shell and commands | [Shell and Terminal](../10-shell-and-terminal/) |
| Linux security | [Linux Security](../17-linux-security/) |
