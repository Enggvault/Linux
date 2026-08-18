# Kernel Subsystems

The Linux kernel is composed of several interacting subsystems, each responsible for a distinct area of system functionality. This chapter provides an overview of each subsystem and how they work together.

---

## Subsystem Overview

```
┌─────────────────────────────────────────────────────────────┐
│                       USER SPACE                            │
│          (Applications, Libraries, System Utilities)        │
└────────────────────────┬────────────────────────────────────┘
                         │ System Calls
═════════════════════════╪═════════════════════════════════════
                         │
┌────────────────────────▼────────────────────────────────────┐
│                     KERNEL SPACE                             │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │    Process    │  │    Memory    │  │      VFS      │     │
│  │  Management   │  │  Management  │  │               │     │
│  │              │  │              │  │  ┌─────┐      │     │
│  │ • Scheduler  │  │ • Page Alloc │  │  │ext4 │      │     │
│  │ • Signals    │  │ • Virtual Mem│  │  ├─────┤      │     │
│  │ • Fork/Exec  │  │ • Swap       │  │  │xfs  │      │     │
│  │ • Cgroups    │  │ • mmap       │  │  ├─────┤      │     │
│  │ • Namespaces │  │ • NUMA       │  │  │proc │      │     │
│  └──────┬───────┘  └──────┬───────┘  │  ├─────┤      │     │
│         │                 │           │  │sysfs│      │     │
│         │                 │           │  └─────┘      │     │
│         │                 │           └────────────────┘     │
│         │                 │                   │              │
│  ┌──────▼─────────────────▼───────────────────▼──────┐     │
│  │                    SECURITY (LSM)                   │     │
│  │         SELinux / AppArmor / SMACK / Yama          │     │
│  └──────────────────────┬─────────────────────────────┘     │
│                         │                                    │
│  ┌──────────────────────▼─────────────────────────────┐     │
│  │                        IPC                          │     │
│  │     Signals, Pipes, Shared Memory, Semaphores,     │     │
│  │              Message Queues, Sockets                │     │
│  └──────────────────────┬─────────────────────────────┘     │
│                         │                                    │
│  ┌──────────────────────▼─────────────────────────────┐     │
│  │                  Networking Stack                    │     │
│  │    Sockets, TCP/IP, Netfilter, Packet Scheduling   │     │
│  └──────────────────────┬─────────────────────────────┘     │
│                         │                                    │
│  ┌──────────────────────▼─────────────────────────────┐     │
│  │                  Device Drivers                      │     │
│  │     Character, Block, Network, USB, GPU, etc.       │     │
│  └──────────────────────┬─────────────────────────────┘     │
│                         │                                    │
└─────────────────────────┼────────────────────────────────────┘
                          │
                          ▼
                 ┌────────────────┐
                 │    HARDWARE     │
                 └────────────────┘
```

---

## 1. Process Management

**Location:** `kernel/sched/`, `kernel/fork.c`, `kernel/exit.c`, `kernel/signal.c`

Process management handles the creation, scheduling, termination, and communication of processes and threads.

### Responsibilities

| Function | Description |
|---|---|
| **Process Creation** | `fork()`, `vfork()`, `clone()`, `kernel_thread()` |
| **Process Termination** | `exit()`, signal delivery, parent notification |
| **Scheduler** | Decides which task runs on which CPU and for how long |
| **Signals** | Software signals (SIGKILL, SIGTERM, etc.) |
| **Cgroups** | Resource accounting and limits (CPU, memory, I/O) |
| **Namespaces** | Process isolation (PID, network, mount, user, etc.) |

### Key Data Structures

```c
struct task_struct {
    pid_t pid;                    /* Process ID */
    pid_t tgid;                   /* Thread group ID (thread leader = process) */
    struct task_struct __rcu *parent;
    struct list_head children;
    struct mm_struct *mm;         /* Memory descriptor */
    struct sched_class *sched_class;
    unsigned int flags;
    ...
};
```

### Scheduler Classes

| Class | Policy | Description |
|---|---|---|
| `stop_sched_class` | — | Highest priority; migration/stop tasks |
| `dl_sched_class` | SCHED_DEADLINE | Earliest deadline first; hard real-time |
| `rt_sched_class` | SCHED_FIFO, SCHED_RR | Real-time scheduling |
| `fair_sched_class` | SCHED_NORMAL, SCHED_BATCH | Completely Fair Scheduler (CFS); normal processes |
| `idle_sched_class` | SCHED_IDLE | Idle task |

See [Process Management](../05-process-management/) for detailed scheduling information.

---

## 2. Memory Management

**Location:** `mm/`, `include/linux/mm.h`

The memory manager allocates, tracks, and reclaims physical and virtual memory.

### Responsibilities

| Function | Description |
|---|---|
| **Page Allocation** | Buddy allocator for physical pages |
| **Virtual Memory** | Per-process address spaces, page tables |
| **Slab/SLUB Allocator** | Small object caching (inodes, dentries, etc.) |
| **Page Cache** | Caches file data in RAM |
| **Swap** | Moves inactive pages to disk |
| **mmap** | Maps files and devices into memory |
| **OOM Killer** | Terminates processes when memory is exhausted |
| **NUMA** | Non-Uniform Memory Access awareness |

### Memory Zones

```
Physical Memory
┌──────────────┐
│  ZONE_DMA    │  0 – 16 MB
├──────────────┤
│ ZONE_DMA32   │  16 MB – 4 GB
├──────────────┤
│ ZONE_NORMAL  │  16 MB – End (directly mapped)
├──────────────┤
│ ZONE_MOVABLE │  Movable pages (for hotplug, fragmentation)
└──────────────┘
```

### Page Allocation Flow

```
User requests memory
        │
        ▼
┌───────────────┐
│  Buddy System  │ ──→ Finds free pages of requested order
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  SLUB Allocator│ ──→ Serves small objects from slab caches
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  Page Tables   │ ──→ Maps virtual → physical addresses
└───────────────┘
```

See [Memory Management](../06-memory-management/) for comprehensive coverage.

---

## 3. Virtual Filesystem (VFS)

**Location:** `fs/`, `include/linux/fs.h`

VFS provides a unified abstraction layer over all filesystem types, allowing user-space programs to use the same `read()`, `write()`, `open()`, and `close()` calls regardless of the underlying filesystem.

### Responsibilities

| Function | Description |
|---|---|
| **File Operations** | Open, read, write, close, seek, truncate |
| **Directory Operations** | Lookup, create, remove, rename |
| **Inode Management** | File metadata (permissions, timestamps, size) |
| **Dentry Cache** | Caches path-to-inode mappings |
| **Superblock Management** | Filesystem-level metadata |
| **Mount/Unmount** | Filesystem attachment points |

### VFS Architecture

```
┌────────────────────────────────────────────────────────┐
│                    User Applications                     │
│              open(), read(), write(), close()            │
└───────────────────────────┬────────────────────────────┘
                            │
                    ┌───────▼───────┐
                    │     VFS       │
                    │  (Generic)    │
                    │               │
                    │ • inode ops   │
                    │ • file ops    │
                    │ • dentry ops  │
                    │ • super ops   │
                    └───┬───┬───┬───┘
                        │   │   │
            ┌───────────┘   │   └───────────┐
            ▼               ▼               ▼
     ┌──────────┐   ┌──────────┐   ┌──────────┐
     │   ext4   │   │   xfs    │   │  procfs  │
     │          │   │          │   │  sysfs   │
     └──────────┘   └──────────┘   └──────────┘
```

### Filesystem Types

| Category | Examples |
|---|---|
| **Disk-based** | ext4, xfs, btrfs, f2fs, ntfs, fat32, exfat |
| **Network** | NFS, CIFS/SMB, AFS, Ceph |
| **Virtual** | procfs, sysfs, tmpfs, devtmpfs, debugfs, securityfs |
| **Special** | overlayfs, fuse, squashfs, erofs |

### Key Data Structures

```c
struct super_block { ... };    /* Filesystem metadata */
struct inode { ... };           /* File metadata */
struct dentry { ... };          /* Directory entry (name → inode) */
struct file { ... };            /* Open file descriptor */
struct file_operations { ... }; /* Read, write, mmap, etc. */
struct inode_operations { ... }; /* Lookup, create, link, etc. */
```

See [Filesystems and Storage](../07-filesystems-and-storage/) and [Linux Filesystem Hierarchy](../08-linux-filesystem-hierarchy/) for more.

---

## 4. Networking Stack

**Location:** `net/`, `include/net/`

The Linux networking stack implements the full TCP/IP protocol suite and provides socket interfaces for applications.

### Responsibilities

| Function | Description |
|---|---|
| **Socket Layer** | BSD socket API (TCP, UDP, Unix, Raw) |
| **Transport** | TCP, UDP, SCTP, DCCP |
| **Network** | IPv4, IPv6, ICMP, routing |
| **Link Layer** | Ethernet, ARP, bridge, bonding |
| **Packet Filtering** | Netfilter, iptables/nftables |
| **Traffic Control** | QoS, shaping, prioritization |
| **Network Namespaces** | Isolated network stacks per namespace |
| **TLS** | Kernel TLS offload (kTLS) |

### Networking Stack Layers

```
┌─────────────────────────────────────────┐
│           Application Layer              │
│     (Sockets: TCP, UDP, Unix, etc.)     │
├─────────────────────────────────────────┤
│           Transport Layer                │
│         TCP, UDP, SCTP, DCCP            │
├─────────────────────────────────────────┤
│           Network Layer                  │
│        IPv4, IPv6, Routing, ICMP        │
├─────────────────────────────────────────┤
│           Link Layer                     │
│      Ethernet, Bridge, Bonding, VLAN    │
├─────────────────────────────────────────┤
│        Packet Filtering (Netfilter)      │
│         iptables, nftables              │
├─────────────────────────────────────────┤
│        Traffic Control (TC)              │
│         qdisc, class, filter            │
├─────────────────────────────────────────┤
│           Device Drivers                 │
│      NIC, WiFi, Bluetooth, etc.         │
└─────────────────────────────────────────┘
```

See [Networking](../13-networking/) for more on the network stack.

---

## 5. Device Drivers

**Location:** `drivers/`

Device drivers are kernel modules that translate between the kernel's generic device model and specific hardware.

### Driver Categories

| Category | Location | Examples |
|---|---|---|
| **Character** | `drivers/char/` | TTY, serial, input, random |
| **Block** | `drivers/block/` | HDD, SSD, NVMe |
| **Network** | `drivers/net/` | Ethernet, WiFi, Bluetooth |
| **USB** | `drivers/usb/` | Mass storage, HID, audio |
| **GPU/Display** | `drivers/gpu/` | DRM/KMS (Intel, AMD, NVIDIA) |
| **Sound** | `sound/` | ALSA, HDA, USB audio |
| **Bus** | `drivers/pci/`, `drivers/acpi/` | PCI, PCIe, ACPI |
| **Platform** | `drivers/firmware/` | UEFI, EFI, device tree |

### Device Model

```
┌─────────────────────────────────────────────┐
│              Linux Device Model               │
│                                               │
│  ┌─────────┐                                  │
│  │  Bus     │  (PCI, USB, platform, i2c, etc.)│
│  └────┬────┘                                  │
│       │                                       │
│  ┌────▼────┐   ┌─────────┐                   │
│  │  Driver  │◄──│  Device  │                   │
│  └────┬────┘   └─────────┘                   │
│       │                                       │
│  ┌────▼────┐                                  │
│  │  Class   │  (net, block, tty, input, etc.) │
│  └─────────┘                                  │
└─────────────────────────────────────────────┘
```

```bash
# List devices and drivers
$ ls /sys/bus/pci/drivers/
$ ls /sys/class/net/
$ ls /sys/class/block/

# View device-tree (ARM)
$ ls /sys/firmware/devicetree/base/
```

See [Device Management](../16-device-management/) for more.

---

## 6. Security (LSM Framework)

**Location:** `security/`, `include/linux/lsm.h`

The **Linux Security Module (LSM)** framework provides pluggable security enforcement hooks throughout the kernel.

### Responsibilities

| Function | Description |
|---|---|
| **Access Control** | Enforce permissions beyond DAC (discretionary access control) |
| **Mandatory Access Control** | SELinux, AppArmor, SMACK |
| **Auditing** | Audit subsystem for security event logging |
| **Capabilities** | Fine-grained root privilege decomposition |
| **Seccomp** | System call filtering |
| **Yama** | ptrace restrictions, /proc restrictions |

### LSM Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Security Modules                      │
│                                                           │
│  ┌─────────┐ ┌──────────┐ ┌───────┐ ┌─────────┐        │
│  │ SELinux  │ │AppArmor  │ │ SMACK │ │  Yama   │        │
│  └────┬────┘ └────┬─────┘ └───┬───┘ └────┬────┘        │
│       │           │           │           │              │
│  ┌────▼───────────▼───────────▼───────────▼────┐        │
│  │              LSM Hook Points                 │        │
│  │                                              │        │
│  │  security_file_open()                        │        │
│  │  security_inode_permission()                 │        │
│  │  security_socket_connect()                   │        │
│  │  security_task_kill()                        │        │
│  │  ... (100+ hook points)                      │        │
│  └──────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────┘
```

```bash
# Check active LSM
$ cat /sys/kernel/security/lsm
landlock,lockdown,yama,apparmor,bpf

# Check SELinux status
$ sestatus
SELinux status: enabled

# Check AppArmor status
$ aa-status
apparmor module is loaded.
```

See [Linux Security](../17-linux-security/) for detailed security coverage.

---

## 7. Inter-Process Communication (IPC)

**Location:** `ipc/`, `include/linux/ipc.h`

IPC mechanisms allow processes to communicate and synchronize.

### IPC Mechanisms

| Mechanism | Type | Location | Description |
|---|---|---|---|
| **Pipes** | Stream | `fs/pipe.c` | Unidirectional byte stream between related processes |
| **Named Pipes (FIFOs)** | Stream | `fs/fifo.c` | Pipe accessible via filesystem path |
| **Unix Sockets** | Stream/Dgram | `net/unix/` | Efficient IPC on same machine |
| **System V Signals** | Notification | `kernel/signal.c` | Asynchronous notifications |
| **System V Semaphores** | Synchronization | `ipc/sem.c` | Process synchronization |
| **System V Shared Memory** | Shared | `ipc/shm.c` | Fastest IPC; shared memory segment |
| **POSIX Semaphores** | Synchronization | `kernel/posix-timers.c` | POSIX-compliant semaphores |
| **POSIX Shared Memory** | Shared | `mm/shmem.c` | POSIX-compliant shared memory |
| **Message Queues** | Message | `ipc/msg.c` | Typed message passing |
| **Eventfd** | Notification | `fs/eventfd.c` | Kernel event notification |
| **Futex** | Synchronization | `kernel/futex.c` | Fast userspace mutex |
| **D-Bus (via socket)** | Message | userspace | Desktop bus (not kernel) |

### IPC Selection Guide

```
Need IPC between processes?
        │
        ├─ Related processes (parent/child)?
        │      └─ Use pipes or Unix sockets
        │
        ├─ Unrelated processes on same machine?
        │      ├─ High bandwidth? → Shared memory + semaphore
        │      ├─ Structured messages? → Message queues
        │      └─ Simple signaling? → eventfd or signals
        │
        ├─ Processes on different machines?
        │      └─ Network sockets (TCP/UDP)
        │
        └─ Real-time synchronization?
               └─ POSIX semaphores or futexes
```

See [Inter-Process Communication](../21-inter-process-communication/) for comprehensive IPC coverage.

---

## Subsystem Interactions

### Process Creation Flow

```
fork() syscall
    │
    ├──► Process Management: Create task_struct, copy state
    │         │
    │         ├──► Memory Management: Duplicate mm_struct, page tables (COW)
    │         │
    │         ├──► VFS: Copy file descriptors, reference files
    │         │
    │         ├──► Security (LSM): Check permissions
    │         │
    │         └──► IPC: Copy signal handlers, pending signals
    │
    └──► Return to user space with child PID
```

### File Read Flow

```
read(fd, buf, count) syscall
    │
    ├──► VFS: Resolve fd → struct file → inode
    │         │
    │         ├──► Page Cache: Check if data is cached
    │         │         │
    │         │         ├─ HIT:  Copy to user buffer (return)
    │         │         │
    │         │         └─ MISS:
    │         │              │
    │         │              ├──► Block Layer: Submit I/O request
    │         │              │         │
    │         │              │         ├──► Device Driver: Issue hardware command
    │         │              │         │
    │         │              │         └──► Interrupt Handler: I/O completion
    │         │              │
    │         │              └──► Memory Management: Allocate page, update page cache
    │         │
    │         └──► Security (LSM): Check read permission
    │
    └──► Return bytes read to user space
```

### Network Packet Flow

```
Application sends data via socket
    │
    ├──► Socket Layer: Validate socket, copy from user
    │
    ├──► Transport Layer: TCP/UDP segment creation
    │
    ├──► Network Layer: IP routing, fragmentation
    │
    ├──► Netfilter: Packet filtering (iptables/nftables rules)
    │
    ├──► Traffic Control: QoS, shaping
    │
    ├──► Device Driver: Ring buffer, DMA to NIC
    │
    └──► NIC: Hardware transmission
```

---

## Related Topics

| Topic | Chapter |
|---|---|
| Process scheduling | [Process Management](../05-process-management/) |
| Memory allocation | [Memory Management](../06-memory-management/) |
| Kernel modules | [Kernel Modules](04-kernel-modules.md) |
| System calls | [System Calls](05-system-calls.md) |
| Kernel workflow | [Kernel Workflow](06-kernel-workflow.md) |
| Filesystem internals | [Filesystems and Storage](../07-filesystems-and-storage/) |
| Device management | [Device Management](../16-device-management/) |
| Network configuration | [Networking](../13-networking/) |
| Security hardening | [Linux Security](../17-linux-security/) |
