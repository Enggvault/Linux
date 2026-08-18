# 01 - Storage Overview

## Overview

Linux manages storage through a layered architecture that abstracts physical hardware into a unified interface. Understanding the storage hierarchy, device types, and how Linux orchestrates data flow between memory and persistent storage is fundamental to system administration, performance tuning, and troubleshooting.

---

## Why This Matters

Every application, process, and user interaction with data depends on the storage subsystem. A misconfigured storage stack leads to data loss, poor performance, or system instability. Understanding the full picture—from RAM to network-attached storage—enables informed decisions about architecture, capacity planning, and disaster recovery.

---

## Core Concepts

### Storage Hierarchy

Storage devices exist on a spectrum of speed, cost, and persistence:

```
┌─────────────────────────────────────────────────────────────┐
│                    STORAGE HIERARCHY                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SPEED/COST ▲                                               │
│             │                                               │
│   Registers │  ~1 ns     │ L1/L2 CPU cache                  │
│             │            │                                  │
│   L3 Cache  │  ~3 ns     │ CPU shared cache                 │
│             │            │                                  │
│   DRAM/RAM  │  ~100 ns   │ Main memory (volatile)           │
│             │            │                                  │
│   SSD/NVMe  │  ~10 μs    │ Flash storage (persistent)       │
│             │            │                                  │
│   SATA SSD  │  ~100 μs   │ Flash over SATA (persistent)     │
│             │            │                                  │
│   HDD       │  ~5 ms     │ Spinning disk (persistent)       │
│             │            │                                  │
│   Tape      │  ~seconds  │ Sequential access (archival)     │
│             │            │                                  │
│   Network   │  ~1-100 ms │ iSCSI, NFS, CIFS                 │
│             │                                               │
└─────────────────────────────────────────────────────────────┘
         └──────────────────────────────────────────────┘
              SLOWER ←──────────────────→ FASTER
              CHEAPER ←─────────────────→ MORE EXPENSIVE
```

### Storage Device Types

| Type | Interface | Speed | Persistence | Typical Use |
|------|-----------|-------|-------------|-------------|
| **HDD** | SATA/SAS | 80-200 MB/s | Persistent | Bulk storage, archives |
| **SATA SSD** | SATA III | 500-560 MB/s | Persistent | Boot drives, general use |
| **NVMe SSD** | PCIe | 2-7 GB/s | Persistent | High-performance workloads |
| **M.2 NVMe** | PCIe/NVMe | 2-7 GB/s | Persistent | Laptops, desktops, servers |
| **RAM** | Memory bus | 20-50 GB/s | Volatile | Caching, swap, tmpfs |
| **USB Flash** | USB 2/3 | 20-400 MB/s | Persistent | Portable storage |
| **Network (NFS)** | Ethernet | 100 MB/s-10 Gb/s | Persistent | Shared storage |
| **iSCSI** | Ethernet | 1-10 Gb/s | Persistent | SAN storage |
| **Tape** | SAS/FC | 100-400 MB/s | Persistent | Backup, archival |

### Storage Stack Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                         │
│              (User programs, editors, databases)             │
└────────────────────────┬────────────────────────────────────┘
                         │  read(), write(), open(), close()
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                 SYSTEM CALL INTERFACE                         │
│              (VFS - Virtual Filesystem Switch)               │
└────────────────────────┬────────────────────────────────────┘
                         │  VFS operations
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                 FILESYSTEM LAYER                              │
│         (ext4, XFS, Btrfs, FAT32, NTFS, NFS)                │
└────────────────────────┬────────────────────────────────────┘
                         │  Block I/O requests
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   BLOCK LAYER                                │
│        (I/O scheduler, block device management,             │
│         device mapper, LVM, RAID)                            │
└────────────────────────┬────────────────────────────────────┘
                         │  SCSI/ATA/NVMe commands
                         ▼
┌─────────────────────────────────────────────────────────────┐
│               DEVICE DRIVER LAYER                             │
│          (AHCI, NVMe, SCSI, USB storage)                    │
└────────────────────────┬────────────────────────────────────┘
                         │  Hardware I/O
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                 PHYSICAL STORAGE                              │
│           (HDD, SSD, NVMe, RAID arrays)                     │
└─────────────────────────────────────────────────────────────┘
```

### How Linux Manages Storage

Linux treats nearly everything as a file, including storage devices:

- **Block devices** → `/dev/sda`, `/dev/nvme0n1` (disks, partitions)
- **Character devices** → `/dev/tty`, `/dev/random`
- **Pseudo-filesystems** → `/proc`, `/sys`, `/dev`

The kernel maintains a unified namespace where storage devices appear as files in `/dev/`. The `udev` subsystem dynamically creates device nodes based on hardware detection.

```
┌─────────────────────────────────────────────────────────┐
│              KERNEL STORAGE SUBSYSTEM                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌───────────┐  ┌───────────┐  ┌──────────────────┐   │
│  │   VFS     │  │  Buffer   │  │   Page Cache     │   │
│  │  (switch) │  │  Cache    │  │   (read/write)   │   │
│  └─────┬─────┘  └─────┬─────┘  └────────┬─────────┘   │
│        │              │                  │              │
│        ▼              ▼                  ▼              │
│  ┌─────────────────────────────────────────────────┐   │
│  │              I/O SCHEDULER                       │   │
│  │         (mq-deadline, bfq, none)                │   │
│  └─────────────────────┬───────────────────────────┘   │
│                        │                                │
│  ┌─────────────────────┴───────────────────────────┐   │
│  │           BLOCK DEVICE SUBSYSTEM                 │   │
│  │    (partitioning, LVM, device mapper, MD RAID)  │   │
│  └─────────────────────┬───────────────────────────┘   │
│                        │                                │
│  ┌─────────────────────┴───────────────────────────┐   │
│  │            DEVICE DRIVERS                        │   │
│  │    (AHCI, NVMe, SCSI, USB, virtio)             │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Internal Architecture

### Kernel Storage Components

1. **VFS (Virtual Filesystem)**: Unified interface that allows multiple filesystem types to coexist. See [07-vfs.md](07-vfs.md).

2. **Buffer Cache**: Caches block device data to reduce disk I/O.

3. **Page Cache**: Caches file data in memory pages for faster reads.

4. **I/O Scheduler**: Orders and merges I/O requests for optimal throughput.

5. **Block Layer**: Manages block devices, partitions, and device mapper.

6. **Device Drivers**: Translate generic I/O commands to device-specific operations.

### Memory-to-Disk Flow

```
    Application calls write()
            │
            ▼
    ┌──────────────┐
    │  Page Cache   │ ◄── Data written to memory first (write-back)
    │  (dirty page) │
    └──────┬───────┘
           │
           │ pdflush / writeback threads
           ▼
    ┌──────────────┐
    │  Filesystem   │ ◄── Journal commit, metadata update
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │  I/O Scheduler│ ◄── Request merging, reordering
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │  Block Layer  │ ◄── Sector addressing, bio submission
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │  Device Driver│ ◄── Hardware command translation
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │  Physical Disk│ ◄── Data written to storage media
    └──────────────┘
```

---

## How It Works

### Storage Detection Pipeline

When Linux boots, the storage subsystem initializes in this order:

1. **BIOS/UEFI** → Detects physical disks
2. **Kernel boot** → Loads storage drivers (AHCI, NVMe, SCSI)
3. **Device detection** → SCSI/PCIe enumeration discovers devices
4. **udev** → Creates `/dev/` nodes for detected devices
5. **Partition scanning** → Reads MBR/GPT partition tables
6. **Filesystem mounting** → Mounts root filesystem from `/etc/fstab`
7. **LVM activation** → Scans for LVM physical volumes
8. **Network mounts** → Mounts NFS/CIFS shares

### I/O Request Lifecycle

```
    ┌──────────────────────────────────────────────────┐
    │                 I/O REQUEST LIFECYCLE             │
    ├──────────────────────────────────────────────────┤
    │                                                  │
    │  1. Application issues I/O                       │
    │     └── read(fd, buf, count)                     │
    │                                                  │
    │  2. VFS layer checks page cache                  │
    │     ├── Cache HIT → return data immediately      │
    │     └── Cache MISS → proceed to filesystem       │
    │                                                  │
    │  3. Filesystem translates to block addresses     │
    │     └── Logical block → Physical block mapping   │
    │                                                  │
    │  4. Block layer receives bio request             │
    │     ├── Merges with adjacent requests            │
    │     └── Passes to I/O scheduler                  │
    │                                                  │
    │  5. I/O scheduler reorders for efficiency        │
    │     └── Dispatches to device driver              │
    │                                                  │
    │  6. Device driver issues hardware commands       │
    │     └── DMA transfer to/from device              │
    │                                                  │
    │  7. Interrupt signals completion                 │
    │     ├── Data placed in page cache                │
    │     └── Waiting process woken up                 │
    │                                                  │
    └──────────────────────────────────────────────────┘
```

---

## Important Commands/Tools

### Storage Discovery

```bash
# List all block devices
lsblk
lsblk -f          # Show filesystems and mountpoints
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT

# Identify disk models and types
lsblk -d -o NAME,ROTA,DISC-GRAN,SIZE,MODEL
# ROTA=0 means SSD, ROTA=1 means HDD

# Show disk properties
smartctl -i /dev/sda       # Disk identification
hdparm -I /dev/sda         # Detailed drive info
nvme id-ctrl /dev/nvme0n1  # NVMe controller info
```

### Storage Performance

```bash
# I/O statistics
iostat -xz 1 5             # Extended I/O stats, 1s intervals, 5 samples
iotop -o                    # Show top I/O processes

# Benchmark tools
dd if=/dev/zero of=testfile bs=1M count=1024 oflag=direct
fio --name=test --rw=randread --bs=4k --size=1G --numjobs=4
hdparm -Tt /dev/sda        # Cache and disk read speeds
```

### Kernel Messages

```bash
# Storage-related kernel messages
dmesg | grep -i "sd\|nvme\|scsi\|ahci"
dmesg | grep -i "error\|fail\|timeout"
journalctl -k | grep storage
```

---

## Practical Examples

### Example 1: Identify All Storage Devices

```bash
$ lsblk -f
NAME        FSTYPE LABEL UUID                                 MOUNTPOINT
sda
├─sda1      ext4         a1b2c3d4-e5f6-7890-abcd-ef1234567890 /
├─sda2      swap         12345678-abcd-ef01-2345-6789abcdef01 [SWAP]
└─sda3      xfs          fedcba98-7654-3210-fedc-ba9876543210 /data
sdb
└─sdb1      ext4         11111111-2222-3333-4444-555555555555 /backup
nvme0n1
├─nvme0n1p1 vfat         AAAA-BBBB                            /boot/efi
└─nvme0n1p2 ext4         ccccccdd-dddd-eeee-ffff-000011112222 /
```

### Example 2: Check Storage Hierarchy

```bash
# Determine if device is SSD or HDD
$ lsblk -d -o NAME,ROTA
NAME    ROTA
sda        1    # HDD
sdb        0    # SSD
nvme0n1    0    # NVMe SSD

# Alternative using smartctl
$ smartctl -i /dev/sda | grep Rotation
Rotation Rate:    7200 rpm
```

### Example 3: View Storage Topology

```bash
# Detailed device topology
$ lsblk -t
NAME        ALIGNMENT MIN-IO OPT-IO SIZE  PHY-IO SEC-ERASE ROTA
sda                0    512      0   500G    512       0     1
├─sda1             0    512      0   100G    512       0     1
├─sda2             0    512      0     8G    512       0     1
└─sda3             0    512      0   392G    512       0     1
nvme0n1            0   4096      0   500G   4096       0     0
├─nvme0n1p1        0   4096      0   512M   4096       0     0
└─nvme0n1p2        0   4096      0   499G   4096       0     0
```

---

## Troubleshooting

### Problem: Device Not Detected

```bash
# Check if device appears in kernel
dmesg | tail -20
lspci | grep -i storage

# Rescan SCSI bus (for hot-plugged devices)
echo "- - -" > /sys/class/scsi_host/host0/scan

# Check device mapper
dmsetup ls
```

### Problem: Poor Storage Performance

```bash
# Identify I/O bottlenecks
iostat -xz 1 5
# Look for high await, high %util

# Check for hardware errors
smartctl -a /dev/sda
dmesg | grep -i "error\|fault\|bad"

# Verify I/O scheduler
cat /sys/block/sda/queue/scheduler
# For SSDs, 'none' or 'mq-deadline' often performs best
```

---

## Common Mistakes

1. **Confusing device names with persistent identifiers** — `/dev/sda` can change between boots. Use `/dev/disk/by-uuid/` or `/dev/disk/by-id/` for persistence.

2. **Ignoring SSD alignment** — Partition and filesystem alignment affects SSD performance. Use ` parted` with `optimal` alignment.

3. **Not monitoring SMART data** — Hard drives fail predictably. Check SMART attributes regularly.

4. **Overlooking write cache** — Disabling write cache (`hdparm -W0`) sacrifices performance for safety. Understand the tradeoff.

5. **Mixing RAID levels without understanding** — RAID 0 has no redundancy; RAID 1 has 50% capacity. Plan accordingly.

---

## Key Takeaways

- Storage hierarchy ranges from CPU registers (fastest, most expensive) to tape/network (slowest, cheapest).
- Linux abstracts storage devices as files in `/dev/`, managed by `udev`.
- The storage stack flows: Application → VFS → Filesystem → Block Layer → Driver → Hardware.
- SSDs (NVMe) are significantly faster than SATA SSDs and HDDs.
- Understanding the full storage stack is essential for performance tuning and troubleshooting.
- Always use persistent device identifiers (UUID, WWN) rather than `/dev/sdX` names.

---

## See Also

- [02 - Block Devices](02-block-devices.md) — Device files, major/minor numbers
- [03 - Partitions](03-partitions.md) — MBR/GPT partitioning
- [07 - VFS](07-vfs.md) — Virtual Filesystem Switch
- [08 - Mounting](08-mounting.md) — Mounting filesystems
- `man lsblk`, `man iostat`, `man smartctl`
