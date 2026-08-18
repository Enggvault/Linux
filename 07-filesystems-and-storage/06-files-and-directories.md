# 06 - Files and Directories

## Overview

Linux follows the philosophy "everything is a file." Beyond regular files and directories, Linux represents devices, processes, network sockets, and pipes as file-like objects. Understanding the eight file types in Linux, how file operations work, and the directory hierarchy is fundamental to navigating and managing a Linux system.

---

## Why This Matters

Every interaction with a Linux system — reading configuration, running programs, managing devices — involves files and directories. Understanding file types helps you interpret `ls` output, diagnose permission issues, and work with special files like device nodes, pipes, and sockets.

---

## Core Concepts

### The Eight File Types in Linux

```
┌─────────────────────────────────────────────────────────────┐
│                   LINUX FILE TYPES                           │
├──────┬─────────────┬───────────────────────────────────────┤
│ Char │ Type        │ Description                           │
├──────┼─────────────┼───────────────────────────────────────┤
│  -   │ Regular     │ Ordinary file containing data         │
│  d   │ Directory   │ Contains other files/directories      │
│  l   │ Symlink     │ Symbolic link to another file         │
│  b   │ Block       │ Block device (random access)          │
│  c   │ Character   │ Character device (stream)             │
│  p   │ Pipe (FIFO) │ Named pipe for IPC                    │
│  s   │ Socket      │ Network/domain socket                 │
│  D   │ Door        │ Solaris-specific (rare on Linux)      │
└──────┴─────────────┴───────────────────────────────────────┘
```

### File Type Identification

```
$ ls -la /dev/sda /dev/tty /tmp/myfifo /tmp/mysock /tmp/mylink
brw-rw---- 1 root disk  8,  0 Mar 10 10:00 /dev/sda       # b = block
crw-rw---- 1 root tty   5,  0 Mar 10 10:00 /dev/tty       # c = character
prwxrwxrwx 1 user user   0 Mar 10 11:00 /tmp/myfifo      # p = pipe
srwxrwxrwx 1 user user   0 Mar 10 11:00 /tmp/mysock      # s = socket
lrwxrwxrwx 1 user user  18 Mar 10 12:00 /tmp/mylink -> /etc/hosts  # l = symlink
drwxr-xr-x 2 user user 4096 Mar 10 13:00 /tmp/mydir      # d = directory
-rw-r--r-- 1 user user  45 Mar 10 14:00 /tmp/myfile      # - = regular
```

### Regular Files

Regular files are the most common type, containing arbitrary data:

```
┌─────────────────────────────────────────────────────────────┐
│                  REGULAR FILE TYPES                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Text Files:                                               │
│  ├── Configuration: /etc/fstab, /etc/ssh/sshd_config       │
│  ├── Logs: /var/log/syslog, /var/log/auth.log              │
│  ├── Scripts: /usr/bin/my-script.sh                         │
│  └── Data: CSV, JSON, XML, plain text                      │
│                                                             │
│  Binary Files:                                             │
│  ├── Executables: /bin/ls, /usr/bin/python3                │
│  ├── Libraries: /lib/x86_64-linux-gnu/libc.so.6           │
│  ├── Object files: *.o (compiled but not linked)           │
│  └── Archives: *.tar.gz, *.zip, *.deb                      │
│                                                             │
│  Special Data Files:                                       │
│  ├── /dev/null (bit bucket, discards all data)             │
│  ├── /dev/zero (generates infinite zeros)                  │
│  ├── /dev/random, /dev/urandom (random data)               │
│  └── /dev/full (returns ENOSPC on write)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Directories

Directories are special files that map filenames to inode numbers:

```
┌─────────────────────────────────────────────────────────────┐
│                 DIRECTORY STRUCTURE                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Directory Data Blocks (filename → inode mapping):          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ "."          → inode #234  (self)                    │   │
│  │ ".."         → inode #2    (parent)                  │   │
│  │ "file.txt"   → inode #567                            │   │
│  │ "subdir"     → inode #890                            │   │
│  │ "link"       → inode #123                            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Root Directory (/):                                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Inode #2                                             │   │
│  │ ├── "." → inode #2                                   │   │
│  │ ├── ".." → inode #2 (root's parent is itself)       │   │
│  │ ├── "bin" → inode #456                               │   │
│  │ ├── "etc" → inode #789                               │   │
│  │ ├── "home" → inode #101                              │   │
│  │ ├── "var" → inode #202                               │   │
│  │ └── ...                                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Linux Directory Hierarchy (FHS)

```
┌─────────────────────────────────────────────────────────────┐
│              FILESYSTEM HIERARCHY STANDARD (FHS)             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  /              Root directory                              │
│  ├── bin/       Essential user binaries                    │
│  ├── boot/      Boot loader files, kernel                  │
│  ├── dev/       Device nodes                               │
│  ├── etc/       System configuration files                 │
│  ├── home/      User home directories                      │
│  ├── lib/       Essential shared libraries                 │
│  ├── media/     Mount points for removable media           │
│  ├── mnt/       Temporary mount points                     │
│  ├── opt/       Optional application software              │
│  ├── proc/      Process and kernel information (pseudo)    │
│  ├── root/      Root user home directory                   │
│  ├── run/       Runtime data (tmpfs)                       │
│  ├── sbin/      Essential system binaries                  │
│  ├── srv/       Service data (web, FTP)                    │
│  ├── sys/       Kernel and hardware info (pseudo)          │
│  ├── tmp/       Temporary files (world-writable)           │
│  ├── usr/       Secondary hierarchy (programs, libraries)  │
│  │   ├── bin/   User programs                              │
│  │   ├── lib/   Libraries                                  │
│  │   ├── local/ Locally installed software                 │
│  │   ├── sbin/  System binaries                            │
│  │   └── share/ Architecture-independent data             │
│  └── var/       Variable data (logs, caches, spools)       │
│      ├── cache/ Application cache data                     │
│      ├── log/   Log files                                  │
│      ├── mail/  User mailboxes                             │
│      ├── spool/ Printer spools, mail queues                │
│      └── tmp/   Temporary files preserved between reboots  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### File Permissions and Modes

```
┌─────────────────────────────────────────────────────────────┐
│                 FILE PERMISSION MODEL                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  $ ls -la /etc/passwd                                       │
│  -rw-r--r-- 1 root root 2841 Mar 10 10:00 /etc/passwd     │
│  ─┬──┬──┬──┬                                                  │
│   │  │  │  │                                                  │
│   │  │  │  └── Other: read (r)                               │
│   │  │  └──── Group: read (r)                               │
│   │  └─────── Owner: read + write (rw)                      │
│   └────────── Type: regular file (-)                         │
│                                                             │
│  Permission Matrix:                                         │
│  ┌───────┬──────┬──────┬──────┬───────────────────────┐   │
│  │ Octal │ Read │Write │ Exec │ Use Case               │   │
│  ├───────┼──────┼──────┼──────┼───────────────────────┤   │
│  │  000  │  -   │  -   │  -   │ No access             │   │
│  │  001  │  -   │  -   │  x   │ Execute only          │   │
│  │  004  │  r   │  -   │  -   │ Read only             │   │
│  │  005  │  r   │  -   │  x   │ Read + execute        │   │
│  │  006  │  r   │  w   │  -   │ Read + write          │   │
│  │  007  │  r   │  w   │  x   │ Full access           │   │
│  │  044  │  r   │  -   │  -   │ Read for all          │   │
│  │  064  │  r   │  w   │  -   │ RW for owner, R for all│   │
│  │  075  │  r   │  w   │  x   │ Owner full, others R+X│   │
│  │  077  │  r   │  w   │  x   │ Full access for all   │   │
│  └───────┴──────┴──────┴──────┴───────────────────────┘   │
│                                                             │
│  Special Permissions:                                       │
│  ├── SUID (4): Run as file owner (e.g., /usr/bin/passwd)  │
│  ├── SGID (2): Run as file group (or inherit for dirs)    │
│  └── Sticky (1): Only owner can delete files (e.g., /tmp) │
│                                                             │
│  $ ls -ld /tmp                                              │
│  drwxrwxrwt 15 root root 4096 Mar 10 15:00 /tmp           │
│  └─t = sticky bit                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Internal Architecture

### File Operation System Calls

```
┌─────────────────────────────────────────────────────────────┐
│              FILE OPERATION SYSTEM CALLS                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  open(path, flags, mode)                                    │
│  ├── O_RDONLY, O_WRONLY, O_RDWR                             │
│  ├── O_CREAT (create if not exists)                         │
│  ├── O_TRUNC (truncate to zero)                             │
│  ├── O_APPEND (append mode)                                 │
│  └── Returns file descriptor (int)                          │
│                                                             │
│  read(fd, buf, count)                                       │
│  ├── Reads up to count bytes                                │
│  ├── Returns bytes actually read (0 = EOF)                  │
│  └── Data copied to buf                                     │
│                                                             │
│  write(fd, buf, count)                                      │
│  ├── Writes count bytes from buf                            │
│  ├── Returns bytes actually written                         │
│  └── May be less than count (partial write)                 │
│                                                             │
│  close(fd)                                                  │
│  ├── Releases file descriptor                               │
│  ├── Flushes pending writes                                 │
│  └── Frees kernel resources                                 │
│                                                             │
│  lseek(fd, offset, whence)                                  │
│  ├── SEEK_SET: offset from beginning                        │
│  ├── SEEK_CUR: offset from current position                 │
│  └── SEEK_END: offset from end                             │
│                                                             │
│  stat(path, &statbuf) / fstat(fd, &statbuf)                │
│  ├── Get file metadata (inode info)                         │
│  └── No file content access                                 │
│                                                             │
│  unlink(path) / rename(old, new)                            │
│  ├── Remove directory entry                                 │
│  └── Decrement link count                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### File Descriptor Table

```
┌─────────────────────────────────────────────────────────────┐
│              FILE DESCRIPTOR TABLE                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Per-Process File Descriptor Table:                         │
│  ┌──────┬────────────┬──────────────┬───────────────┐      │
│  │  FD  │ File       │ Offset       │ Flags         │      │
│  ├──────┼────────────┼──────────────┼───────────────┤      │
│  │  0   │ stdin      │ -            │ O_RDONLY      │      │
│  │  1   │ stdout     │ -            │ O_WRONLY      │      │
│  │  2   │ stderr     │ -            │ O_WRONLY      │      │
│  │  3   │ /etc/passwd│ 0            │ O_RDONLY      │      │
│  │  4   │ /tmp/out   │ 1024         │ O_WRONLY|O_CREAT│    │
│  │  5   │ socket     │ -            │ O_RDWR        │      │
│  └──────┴────────────┴──────────────┴───────────────┘      │
│                                                             │
│  Kernel File Table:                                         │
│  ┌────────────────┬──────────────┬─────────────────────┐   │
│  │ File Structure │ f_pos        │ f_inode             │   │
│  ├────────────────┼──────────────┼─────────────────────┤   │
│  │ file_struct 1  │ 0            │ inode #234          │   │
│  │ file_struct 2  │ 1024         │ inode #567          │   │
│  │ file_struct 3  │ -            │ socket inode        │   │
│  └────────────────┴──────────────┴─────────────────────┘   │
│                                                             │
│  Inode Table (global):                                      │
│  ┌────────────────┬──────────────┬─────────────────────┐   │
│  │ Inode #234     │ /etc/passwd  │ link_count: 1       │   │
│  │ Inode #567     │ /tmp/out     │ link_count: 1       │   │
│  │ Inode #890     │ /            │ link_count: 20      │   │
│  └────────────────┴──────────────┴─────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## How It Works

### File Creation Workflow

```
    open("/home/user/newfile.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644)
        │
        ▼
    ┌──────────────────────────────────────────┐
    │ 1. VFS path resolution                    │
    │    ├── Walk / → home → user               │
    │    └── Find parent directory inode         │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 2. Allocate new inode                     │
    │    └── Get free inode from bitmap         │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 3. Initialize inode                       │
    │    ├── Set permissions (0644)             │
    │    ├── Set UID/GID (current user)        │
    │    ├── Set timestamps                     │
    │    └── Set link count = 1                 │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 4. Add directory entry                    │
    │    └── Parent: "newfile.txt" → inode#     │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 5. Return file descriptor (fd = 3)        │
    └──────────────────────────────────────────┘
```

### File Read Workflow

```
    read(fd, buffer, 4096)
        │
        ▼
    ┌──────────────────────────────────────────┐
    │ 1. Look up file descriptor                │
    │    └── fd=3 → file_struct → inode #234   │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 2. Check page cache                       │
    │    ├── HIT: return cached data            │
    │    └── MISS: continue                     │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 3. Map logical → physical blocks          │
    │    └── inode block pointers → disk blocks │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 4. Issue block I/O                        │
    │    └── Read from disk into page cache     │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 5. Copy data to user buffer               │
    │    └── update file position (f_pos)       │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 6. Return bytes_read                      │
    └──────────────────────────────────────────┘
```

---

## Important Commands/Tools

### File Type Commands

```bash
# Identify file type
file /usr/bin/ls
# Output: ELF 64-bit LSB shared object... (binary executable)

file /etc/passwd
# Output: ASCII text

file /dev/sda
# Output: block special (8,0)

# Check file type with stat
stat -c "%F" /etc/passwd
# Output: regular file

# Find files by type
find / -type f -name "*.conf"     # Regular files
find / -type d -name "cache"      # Directories
find / -type l                    # Symbolic links
find / -type b                    # Block devices
find / -type c                    # Character devices
find / -type p                    # Pipes (FIFOs)
find / -type s                    # Sockets
```

### File Information Commands

```bash
# Detailed file info
ls -la /etc/passwd
# -rw-r--r-- 1 root root 2841 Mar 10 10:00 /etc/passwd

# Inode number
ls -i /etc/passwd
# 131073 /etc/passwd

# File size in human-readable
ls -lh /var/log/syslog
# -rw-r----- 1 syslog adm 2.3M Mar 10 15:00 /var/log/syslog

# File timestamps
stat /etc/passwd
# Access: 2024-03-10 15:30:00.000000000 -0500
# Modify: 2024-03-08 10:15:00.000000000 -0500
# Change: 2024-03-08 10:15:00.000000000 -0500
```

### Directory Commands

```bash
# List directory contents
ls -la /etc

# Show directory tree
tree -L 2 /var
find /var -type d -maxdepth 2

# Create directory
mkdir -p /path/to/nested/dir

# Remove empty directory
rmdir /path/to/empty/dir

# Remove directory and contents
rm -rf /path/to/dir

# Copy directory recursively
cp -r /source/dir /dest/dir

# Move directory
mv /old/path /new/path

# Find directory by name
find / -type d -name "logs" 2>/dev/null
```

### Permission Commands

```bash
# Change permissions
chmod 755 /path/to/file      # rwxr-xr-x
chmod u+rw,g+r,o-rwx file   # Symbolic mode
chmod -R 644 /path/to/dir   # Recursive

# Change ownership
chown user:group file
chown -R user:group /path/to/dir

# Set special permissions
chmod u+s /usr/bin/passwd    # SUID
chmod g+s /shared/dir        # SGID
chmod +t /tmp                # Sticky bit
```

---

## Practical Examples

### Example 1: Identify All File Types in /dev

```bash
$ ls -la /dev | head -20
crw-rw-rw- 1 root root    1, 3 Mar 10 10:00 null      # char
crw-rw-rw- 1 root root    1, 5 Mar 10 10:00 zero      # char
crw-rw-rw- 1 root root    1, 8 Mar 10 10:00 random    # char
brw-rw---- 1 root disk   8,  0 Mar 10 10:00 sda       # block
brw-rw---- 1 root disk   8,  1 Mar 10 10:00 sda1      # block
lrwxrwxrwx 1 root root       15 Mar 10 10:00 fd -> /proc/self/fd  # symlink
drwxr-xr-x 2 root root       60 Mar 10 10:00 pts      # directory
crw-rw-rw- 1 root tty    5,  0 Mar 10 10:00 tty       # char
```

### Example 2: Create and Use Pipes

```bash
# Create named pipe (FIFO)
$ mkfifo /tmp/mypipe

# Writer terminal
$ echo "Hello from writer" > /tmp/mypipe

# Reader terminal (in another terminal)
$ cat /tmp/mypipe
Hello from writer

# Verify it's a pipe
$ ls -la /tmp/mypipe
prwxrwxrwx 1 user user 0 Mar 10 11:00 /tmp/mypipe
```

### Example 3: Create and Use Sockets

```bash
# Using socat to create a Unix domain socket
$ socat - UNIX-LISTEN:/tmp/mysock &
$ echo "Hello socket" | socat - UNIX-CONNECT:/tmp/mysock

# Or using Python
$ python3 -c "
import socket, os
s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
s.connect('/tmp/mysock')
s.send(b'Hello socket')
s.close()
"

# Verify socket exists
$ ls -la /tmp/mysock
srwxrwxrwx 1 user user 0 Mar 10 11:00 /tmp/mysock
```

### Example 4: Working with /dev/null and /dev/zero

```bash
# Discard output
$ command > /dev/null 2>&1

# Discard both stdout and stderr separately
$ command > /dev/null 2>/dev/null

# Create file filled with zeros
$ dd if=/dev/zero of=/tmp/zeroes bs=1M count=100
100+0 records in
100+0 records out
104857600 bytes (105 MB) copied, 0.0312 s, 3.4 GB/s

# Generate random data
$ dd if=/dev/urandom of=/tmp/random bs=1M count=10
10+0 records in
10+0 records out
10485760 bytes (10 MB) copied, 0.0234 s, 448 MB/s
```

---

## Troubleshooting

### Problem: Permission Denied on File Operations

```bash
# Check permissions
$ ls -la /path/to/file
-rw------- 1 root root 1234 Mar 10 10:00 /path/to/file
# Only root can read/write

# Fix ownership
$ sudo chown user:group /path/to/file

# Fix permissions
$ sudo chmod 644 /path/to/file  # rw-r--r--
```

### Problem: Too Many Open Files

```bash
# Check current limits
$ ulimit -n
1024

# Check per-process file descriptors
$ ls /proc/self/fd | wc -l
6

# Increase limit
$ ulimit -n 65536

# Check system-wide limits
$ cat /proc/sys/fs/file-nr
# allocated  max  used
```

### Problem: Device Files Missing

```bash
# Check if udev is running
$ systemctl status systemd-udevd

# Manually create device node
$ sudo mknod /dev/mydevice b 8 16

# Trigger udev
$ udevadm trigger --action=add
```

---

## Common Mistakes

1. **Confusing file type with extension** — Linux doesn't use file extensions to determine type. Use `file` command.

2. **Not understanding `.` and `..`** — `.` is current directory, `..` is parent. Every directory has them.

3. **Using `rm -rf` carelessly** — `rm -rf /` destroys the system. Always double-check paths.

4. **Ignoring file permissions** — Incorrect permissions can lock out users or expose sensitive data.

5. **Confusing `unlink` with `delete`** — `unlink` removes a directory entry, but data persists if hard links remain.

---

## Key Takeaways

- Linux has 8 file types: regular (-), directory (d), symlink (l), block (b), character (c), pipe (p), socket (s).
- Regular files contain data; directories map filenames to inodes.
- File permissions use rwx for owner/group/other, with special bits (SUID, SGID, sticky).
- File descriptors (0-2) are stdin/stdout/stderr; new files get fd ≥ 3.
- `file` command identifies true file type regardless of extension.
- `/dev/null` discards data; `/dev/zero` generates zeros; `/dev/urandom` generates random data.

---

## See Also

- [05 - Inodes](05-inodes.md) — Inode structure and file metadata
- [07 - VFS](07-vfs.md) — Virtual Filesystem layer
- [08 - Mounting](08-mounting.md) — Mounting filesystems
- [01 - Storage Overview](01-storage-overview.md) — Storage hierarchy
- `man ls`, `man stat`, `man find`, `man chmod`
