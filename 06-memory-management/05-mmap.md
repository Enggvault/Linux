# 05 - mmap

## Overview

`mmap()` is a system call that maps files, devices, or anonymous memory regions
into a process's virtual address space. This enables file I/O through memory
access rather than traditional `read()`/`write()` system calls.

```
Traditional I/O:
  User buffer <--read()--> Kernel buffer cache <--DMA--> Disk
  (copy overhead)          (copy overhead)

mmap I/O:
  Virtual Address <--page fault/page cache--> Physical Page <--DMA--> Disk
  (zero copy - direct mapping to page cache)
```

## mmap() System Call

```c
#include <sys/mman.h>

void *mmap(void *addr, size_t length, int prot, int flags,
           int fd, off_t offset);
// Returns: mapped address on success, MAP_FAILED on error

int munmap(void *addr, size_t length);
// Returns: 0 on success, -1 on error
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `addr` | Desired starting address (NULL = kernel chooses) |
| `length` | Number of bytes to map (rounded up to page boundary) |
| `prot` | Memory protection (PROT_READ, PROT_WRITE, PROT_EXEC, PROT_NONE) |
| `flags` | Mapping type and behavior flags |
| `fd` | File descriptor (ignored for anonymous mappings) |
| `offset` | File offset to map from (must be page-aligned) |

### Return Values

```
Success: Returns mapped virtual address (page-aligned)
Failure: Returns MAP_FAILED ((void *)-1)

Common errno values:
- EINVAL: invalid arguments
- ENOMEM: no memory available
- EACCES: permission denied
- EBADF: invalid file descriptor
```

## MAP_SHARED vs MAP_PRIVATE

This is the most important distinction in mmap behavior.

```
MAP_SHARED:
- Changes visible to ALL processes mapping the same file
- Changes written back to the file on disk
- Shared pages in page cache

MAP_PRIVATE:
- Copy-on-Write (COW) semantics
- Changes NOT visible to other processes
- Changes NOT written back to the file
- Private copy created on first write
```

### Visual Comparison

```
Process A and B both mmap the same file:

MAP_SHARED:
  Process A                Process B
  VA 0x1000 ----+    +---- VA 0x1000
                 |    |
                 v    v
           +------------------+
           | Shared Physical  |  <-- Same page cache page
           | Page (PFN 0x1A3) |
           +------------------+
                    |
                    v
              [File on disk]    <-- Changes synced

MAP_PRIVATE:
  Process A                Process B
  VA 0x1000 ----+    +---- VA 0x1000
                 |    |
                 v    v
           +------------------+  +------------------+
           | Private Copy A   |  | Private Copy B   |
           | (PFN 0x7F2)      |  | (PFN 0x3E8)      |
           +------------------+  +------------------+
                    |                      |
                    v                      v
           (not synced)          (not synced)
```

### Copy-on-Write (COW) Detail

```
Initial state (MAP_PRIVATE, no writes yet):
  Process A and B share the same physical page
  Both PTEs marked read-only

  Process A VA 0x1000 -->+   <-- Process B VA 0x1000 -->+
                          |                              |
                    +-----v------------------------------v----+
                    |  Shared Physical Page (read-only)      |
                    +----------------------------------------+

Process A writes to 0x1000:
  1. CPU detects write to read-only page (page fault)
  2. Kernel allocates new physical page
  3. Copies original content to new page
  4. Updates Process A's PTE to point to new page (writable)
  5. Process B's PTE unchanged (still points to original)

  Process A VA 0x1000 --+        Process B VA 0x1000 --+
                         |                             |
                   +-----v-----+               +------v----+
                   | New Copy A |               | Original   |
                   | (PFN 0x9E1)|               | (PFN 0x1A3)|
                   +------------+               +------------+
```

### Flag Combinations

| flags | Behavior | Use Case |
|-------|----------|----------|
| `MAP_SHARED` | Shared, synced to file | Shared memory, IPC |
| `MAP_PRIVATE` | Private COW, not synced | Private file mapping |
| `MAP_SHARED \| MAP_ANONYMOUS` | Shared anonymous | POSIX shm |
| `MAP_PRIVATE \| MAP_ANONYMOUS` | Private anonymous | malloc large allocs |
| `MAP_SHARED \| MAP_FIXED` | Exact addr, shared | Shared memory at known addr |
| `MAP_PRIVATE \| MAP_FIXED` | Exact addr, private | Code injection, debuggers |
| `MAP_HUGETLB` | Use huge pages | Large memory, performance |
| `MAP_LOCKED` | Don't swap out | Real-time applications |
| `MAP_POPULATE` | Pre-fault pages | Reduce first-access latency |
| `MAP_FIXED_NOREPLACE` | Fixed addr, fail if taken | Safe fixed mapping |

## Anonymous Mappings

Anonymous mappings have no file backing. They are used for heap, stack, and
anonymous memory allocations.

```c
// Anonymous private mapping
void *p = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
               MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
// p points to zero-filled anonymous memory

// Anonymous shared mapping (like shm_open)
void *p = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
               MAP_SHARED | MAP_ANONYMOUS, -1, 0);
// Two processes can map this and share data
```

```
Anonymous Mapping:
  Process
  +--------+
  |  VA    | ---> Physical Page (zero-filled, no file backing)
  +--------+

Used by:
- brk()/sbrk() - heap expansion (small allocations)
- mmap(MAP_ANONYMOUS) - large malloc allocations
- Thread stacks
- Stack expansion
```

### mmap vs brk/sbrk

| Aspect | brk/sbrk | mmap |
|--------|----------|------|
| Allocation size | Small (< 128 KB default) | Large (> 128 KB default) |
| Granularity | Program break (end of data) | Arbitrary boundaries |
| Deallocation | Only at program break end | Any mapped region |
| Fragmentation | Potential for gaps | No external fragmentation |
| Free behavior | Shrink only | munmap immediately releases |

## mmap for I/O

Memory-mapped files replace traditional I/O for certain workloads.

```c
#include <sys/mman.h>
#include <fcntl.h>
#include <unistd.h>

// Traditional read
char buf[4096];
int fd = open("data.bin", O_RDONLY);
read(fd, buf, 4096);  // Copy: disk -> kernel -> user buffer
process(buf);
close(fd);

// mmap read
int fd = open("data.bin", O_RDONLY);
struct stat st;
fstat(fd, &st);
void *map = mmap(NULL, st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
process(map);  // Direct access - page fault brings data into page cache
munmap(map, st.st_size);
close(fd);
```

### Performance Characteristics

```
                        Random Access    Sequential Access
                        ---------------  ------------------
read()/write()          Better           Better (sequential buffering)
mmap                    Better           Comparable

Why mmap is better for random access:
- No explicit read() system call overhead
- Page fault only on first access to each page
- TLB caches virtual->physical translation
- No extra copy (directly in page cache)

Why read() can be better for sequential:
- readahead works well with read()
- No page fault overhead per page
- Better for streaming workloads
```

## Shared Libraries via mmap

Shared libraries (`.so` files) are mapped into every process that uses them.

```bash
# View shared library mappings
cat /proc/self/maps | grep "\.so"

# Example output:
7f8000000-7f8020000 r-xp 00000000 08:01 123456  /usr/lib/libc.so.6
7f8020000-7f8040000 r--p 00020000 08:01 123456  /usr/lib/libc.so.6
7f8040000-7f8044000 rw-p 00040000 08:01 123456  /usr/lib/libc.so.6

Permissions explained:
r-xp  -> read + execute (text/code segment)
r--p  -> read-only (data segment)
rw-p  -> read + write (data segment, writable globals)
```

```
Multiple processes sharing libc:

Process A                    Process B
+-----------+                +-----------+
| VA libc   |---+           | VA libc   |---+
+-----------+   |           +-----------+   |
                v                           v
         +-------------------+
         | Shared Physical   |  (libc code pages in page cache)
         | Pages             |  (read-only, shared across processes)
         +-------------------+
         | libc.so.6         |
         | (text segment)    |
         +-------------------+

Only writable segments (like global variables) get COW copies.
Text/code segments remain shared.
```

## /proc/[pid]/maps

The `/proc/[pid]/maps` file shows all memory mappings for a process.

```bash
cat /proc/self/maps
```

### Output Format

```
address           perms offset  dev   inode   pathname
00400000-00452000 r-xp 00000000 08:01 123456  /usr/bin/bash
00651000-00656000 rw-p 00051000 08:01 123456  /usr/bin/bash
00656000-00680000 rw-p 00000000 00:00 0       [heap]
7f8000000-7f8020000 r-xp 00000000 08:01 123456 /usr/lib/libc.so.6
7f8020000-7f8040000 r--p 00020000 08:01 123456 /usr/lib/libc.so.6
7f8040000-7f8044000 rw-p 00040000 08:01 123456 /usr/lib/libc.so.6
7ffc12340-7ffc12560 rw-p 00000000 00:00 0       [stack]
7ffc127ff-7ffc12800 r-xp 00000000 00:00 0       [vdso]
```

| Field | Description |
|-------|-------------|
| `address` | Start and end virtual addresses |
| `perms` | r=read, w=write, x=execute, p=private, s=shared |
| `offset` | Offset into the mapped file |
| `dev` | Device (major:minor) |
| `inode` | Inode number of the file |
| `pathname` | Path to mapped file, or special name |

### Special Pathnames

| Name | Description |
|------|-------------|
| `[heap]` | Process heap (brk region) |
| `[stack]` | Main thread stack |
| `[vdso]` | Virtual Dynamic Shared Object (fast syscalls) |
| `[vvar]` | Virtual variable pages (kernel data) |
| `[anon:...]` | Named anonymous mapping |
| `[anon]` | Unnamed anonymous mapping |
| (deleted) | File was unmapped but pages still resident |

### Reading /proc/[pid]/maps

```bash
# Total mapped memory for a process
awk '{split($1,a,"-"); print strtonum("0x"a[2])-strtonum("0x"a[1])}' /proc/self/maps | \
    awk '{sum+=$1} END{printf "%.1f MB\n", sum/1024/1024}'

# Count mappings per permission type
awk '{print $2}' /proc/self/maps | sort | uniq -c | sort -rn

# Find all file-backed mappings
awk '$6 != "" && $6 !~ /\[/' /proc/self/maps

# Show only heap
grep '\[heap\]' /proc/self/maps

# Show only stack
grep '\[stack' /proc/self/maps
```

## pmap Command

`pmap` provides a more readable format of `/proc/[pid]/maps`.

```bash
# Basic output
pmap <pid>

# Extended output (more detail)
pmap -x <pid>

# Detailed output
pmap -XX <pid>
```

### pmap Output Example

```
$ pmap -x 1234
1234:   /usr/bin/bash
Address           Kbytes     RSS   Dirty Mode  Mapping
0000000000400000     328     248       0 r-x-- bash
0000000000651000      20      20      20 rw--- bash
0000000000656000     168      48      48 rw---   [ anon ]
00007f8000000     128     128       0 r-x-- libc.so.6
00007f8020000     128     128     128 r---- libc.so.6
00007f8040000      16      16      16 rw--- libc.so.6
00007ffc12340     132      12      12 rw---   [ stack ]
---------------- ------- ------- ------- 
total kB         15600    3200     800
```

### pmap Options

```bash
# Show page size information
pmap -s <pid>

# Show mapping with hex addresses
pmap -x <pid> | head

# Summary of memory usage
pmap -X <pid> | tail

# Per-mapping RSS and dirty pages
pmap -XX <pid> 2>/dev/null | grep -E "^0"
```

## mmap Flags Reference

```c
// Mapping type (mutually exclusive)
MAP_SHARED      // Shared with other processes, synced to file
MAP_PRIVATE     // Private copy (COW), not synced to file

// Optional modifiers
MAP_FIXED       // Use exact address (dangerous - may clobber existing mappings)
MAP_FIXED_NOREPLACE // MAP_FIXED but fail if addr already taken
MAP_ANONYMOUS   // No file backing (fd ignored)
MAP_ANONYMOUS | MAP_SHARED  // Shared anonymous (POSIX shm alternative)
MAP_HUGETLB     // Use huge pages for this mapping
MAP_LOCKED      // Lock pages in RAM (no swap)
MAP_POPULATE    // Pre-fault pages (reduce page faults)
MAP_NORESERVE   // Don't reserve swap space
MAP_DENYWRITE   // Deny write access (legacy)
MAP_STACK       // Allocate stack-like region (guard pages)

// Protection flags (can be OR'd)
PROT_NONE       // No access
PROT_READ       // Read access
PROT_WRITE      // Write access
PROT_EXEC       // Execute access

// Example combinations:
mmap(NULL, size, PROT_READ, MAP_PRIVATE, fd, 0);           // Read-only file
mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);  // Private anonymous
mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_SHARED|MAP_ANONYMOUS, -1, 0);   // Shared anonymous
```

## See Also

- [02-virtual-memory.md](02-virtual-memory.md) - Virtual memory concepts
- [03-pages-and-page-tables.md](03-pages-and-page-tables.md) - Page table internals
- [04-heap-and-stack.md](04-heap-and-stack.md) - Process memory layout
- [06-page-cache.md](06-page-cache.md) - Page cache internals
