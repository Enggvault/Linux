# Storage

Storage devices provide persistent data retention. Linux abstracts storage through a layered stack, presenting block devices that can be partitioned, formatted, and mounted.

## Storage Technologies

### HDD (Hard Disk Drive)

| Property | Details |
|----------|---------|
| Mechanism | Magnetic platters + spinning heads |
| Speed | 5400–15000 RPM |
| Latency | ~5–10 ms (seek time) |
| Throughput | 100–250 MB/s (sequential) |
| Capacity | 500 GB – 20+ TB |
| Interface | SATA, SAS |
| Use case | Bulk storage, archives, NAS |

### SSD (Solid State Drive)

| Property | Details |
|----------|---------|
| Mechanism | NAND flash cells + controller |
| Latency | ~0.05–0.1 ms |
| Throughput | 500–550 MB/s (SATA), 3500–7000 MB/s (NVMe) |
| Capacity | 120 GB – 8+ TB |
| Endurance | TBW (Terabytes Written) rating |
| Interface | SATA, M.2, U.2 |
| Use case | OS drive, databases, high-performance workloads |

### NVMe (Non-Volatile Memory Express)

| Feature | Details |
|---------|---------|
| Protocol | Designed specifically for flash storage |
| Interface | PCIe (x4 typical) |
| Queue depth | Up to 64K queues × 64K entries |
| Latency | ~10–20 μs (vs ~100 μs for SATA) |
| Throughput | Up to 7 GB/s (PCIe Gen4 x4) |
| Form factors | M.2, U.2, PCIe add-in card |
| Device node | `/dev/nvme0n1` |

```
NVMe Queue Structure
┌──────────────────────────────────────────────────┐
│                    CPU                            │
│  ┌────────────┐       ┌────────────┐             │
│  │  Admin     │       │  I/O       │             │
│  │  Queue     │       │  Queues    │             │
│  │  (1 per    │       │  (per CPU) │             │
│  │  controller)│       │            │             │
│  └─────┬──────┘       └─────┬──────┘             │
└────────┼────────────────────┼────────────────────┘
         │                    │
         ▼                    ▼
┌──────────────────────────────────────────────────┐
│               NVMe Controller                    │
│  ┌──────────────┐  ┌──────────────────────┐      │
│  │ Admin Queue  │  │  I/O Queue 0..N      │      │
│  │   Handler    │  │    Handlers          │      │
│  └──────────────┘  └──────────────────────┘      │
└──────────────────────────────────────────────────┘
```

### SATA vs SCSI vs NVMe Comparison

| Feature | SATA | SAS | NVMe |
|---------|------|-----|------|
| Protocol | AHCI | SCSI | NVMe |
| Interface | SATA cable | SAS cable | PCIe direct |
| Max speed | 6 Gb/s | 12–24 Gb/s | 32 Gb/s (Gen4) |
| Queue depth | 32 commands | 256+ | 64K × 64K |
| Latency | ~100 μs | ~80 μs | ~10–20 μs |
| Hot-plug | Yes | Yes | Yes |
| Typical use | Consumer HDD/SSD | Enterprise | Consumer/Enterprise SSD |

## Block Devices

A **block device** is a storage device that transfers data in fixed-size blocks (typically 512 bytes or 4 KB). The kernel interacts with block devices through a standardized interface.

```
Storage Stack (Linux)
┌─────────────────────────────────────────────┐
│              User Space                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  Applications (dd, fsck, mount, etc.)   │  │
│  └──────────┘  └──────────┘  └──────────┘  │
├─────────────────────────────────────────────┤
│              VFS Layer                       │
│  (Virtual File System — unified namespace)  │
├─────────────────────────────────────────────┤
│         Filesystem Layer                     │
│  ┌────────┐┌──────┐┌──────┐┌──────┐        │
│  │ ext4   ││ xfs  ││btrfs ││fat32 │        │
│  └────────┘└──────┘└──────┘└──────┘        │
├─────────────────────────────────────────────┤
│         Block I/O Layer                      │
│  (I/O schedulers: mq-deadline, kyber, bfq) │
│  (BIOS merge, reorder, throttle)            │
├─────────────────────────────────────────────┤
│         Device Drivers                       │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐      │
│  │ SATA │ │ NVMe │ │ SCSI │ │ USB  │      │
│  └──────┘ └──────┘ └──────┘ └──────┘      │
├─────────────────────────────────────────────┤
│         Hardware                             │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐      │
│  │ HDD  │ │ SSD  │ │ NVMe │ │ USB  │      │
│  └──────┘ └──────┘ └──────┘ └──────┘      │
└─────────────────────────────────────────────┘
```

## How Linux Sees Storage

### Device Naming Conventions

| Pattern | Type | Description |
|---------|------|-------------|
| `/dev/sd*` | SCSI/SATA/USB | `sda`, `sdb`, `sdc` — SCSI disk (legacy naming for SATA too) |
| `/dev/nvme*` | NVMe | `nvme0n1` — controller 0, namespace 1 |
| `/dev/hd*` | IDE/PATA | Legacy: `hda`, `hdb` (rarely seen on modern systems) |
| `/dev/vd*` | Virtio | `vda`, `vdb` — virtual disks in KVM/QEMU |
| `/dev/mapper/*` | LVM/device-mapper | Logical volume names |

### Device Naming Breakdown

**SCSI/SATA (`/dev/sda1`)**:
```
/dev/sd  a  1
│        │  └── Partition number
│        └───── Device letter (a=first, b=second, ...)
└────────────── SCSI disk prefix
```

**NVMe (`/dev/nvme0n1p2`)**:
```
/dev/nvme  0  n  1  p  2
│           │     │     └── Partition number
│           │     └─────── Namespace (usually 1)
│           └───────────── Controller number
└───────────────────────── NVMe prefix
```

## Common Storage Commands

```bash
# List all block devices with details
lsblk

# List block devices with filesystem info
lsblk -f

# Detailed device information
sudo blkid

# Partition table
sudo fdisk -l

# Device statistics
iostat -xz 1 5

# SMART data
sudo smartctl -a /dev/sda

# Mount/unmount
sudo mount /dev/sda1 /mnt
sudo umount /mnt
```

## lsblk Output Example

```bash
$ lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 238.5G  0 disk
├─sda1   8:1    0   512M  0 part /boot/efi
├─sda2   8:2    0    50G  0 part /
└─sda3   8:3    0 188.5G  0 part /home
sdb      8:16   0   1.8T  0 disk
└─sdb1   8:17   0   1.8T  0 part /data
nvme0n1 259:0   0 465.8G  0 disk
├─nvme0n1p1 259:1 0   512M  0 part /boot/efi
└─nvme0n1p2 259:2 0 465.3G  0 part /
```

| Column | Description |
|--------|-------------|
| `NAME` | Device name |
| `MAJ:MIN` | Major:minor device numbers (see [Devices](04-devices.md)) |
| `RM` | Removable (0=no, 1=yes) |
| `SIZE` | Device capacity |
| `RO` | Read-only |
| `TYPE` | Device type (disk, part, lvm, etc.) |
| `MOUNTPOINTS` | Where the device is mounted |

## Partition Tables

### MBR (Master Boot Record)

| Property | Details |
|----------|---------|
| Location | First 512 bytes of disk |
| Partition limit | 4 primary, or 3 primary + 1 extended |
| Max disk size | 2 TB |
| Boot code | 446 bytes |
| Used by | Legacy BIOS (see [BIOS](06-bios.md)) |

### GPT (GUID Partition Table)

| Property | Details |
|----------|---------|
| Location | Beginning and end of disk (backup) |
| Partition limit | 128 partitions (Windows), unlimited (Linux) |
| Max disk size | 8 ZB (2^64 512-byte sectors) |
| Partition type | GUID (Globally Unique Identifier) |
| Used by | UEFI (see [UEFI](07-uefi.md)) |

```bash
# Create GPT partition table
sudo parted /dev/sdb mklabel gpt

# Create partition
sudo parted /dev/sdb mkpart primary ext4 0% 100%

# View partition table
sudo parted /dev/sdb print
```

## Filesystem Types

| Filesystem | Max Size | Max Files | Features | Use Case |
|------------|----------|-----------|----------|----------|
| ext4 | 1 EB | 4 billion | Journaling, extents, delayed alloc | General Linux |
| XFS | 8 EB | nearly unlimited | Journaling, parallel alloc, reflink | Large files, databases |
| Btrfs | 16 EB | nearly unlimited | Snapshots, subvolumes, RAID, compression | Flexible storage |
| ZFS | 256 ZB | 2^48 | Checksumming, RAID, snapshots, dedup | Data integrity |
| FAT32 | 32 GB | ~260K | No permissions, widely compatible | USB, EFI partition |
| NTFS | 256 TB | 4 billion | ACLs, encryption, compression | Windows compat |
| exFAT | 128 PB | nearly unlimited | No journaling, large file support | Removable media |

```bash
# Format a partition
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.xfs /dev/sdb1

# Check filesystem
sudo e2fsck -f /dev/sdb1
sudo xfs_repair /dev/sdb1
```

## I/O Schedulers

| Scheduler | Description |
|-----------|-------------|
| `mq-deadline` | Read/write deadlines; good default for most devices |
| `bfq` | Budget Fair Queueing; good for interactive/desktop workloads |
| `kyber` | Lightweight; good for fast NVMe devices |
| `none` | No scheduling; direct dispatch; best for fast NVMe |

```bash
# View current scheduler
cat /sys/block/sda/queue/scheduler

# Change scheduler
echo mq-deadline | sudo tee /sys/block/sda/queue/scheduler

# View I/O statistics
cat /proc/diskstats
iostat -xz 1
```

## Device-Mapper and LVM

### LVM (Logical Volume Manager)

```
Physical Disks          Volume Groups           Logical Volumes
┌──────────┐    ┌──────────────────────┐    ┌──────────────┐
│ /dev/sda │───►│                      │───►│ /dev/vg0/root│
│ 100 GB   │    │      vg0             │    │ 50 GB ext4   │
└──────────┘    │                      │    ├──────────────┤
┌──────────┐    │  Total: 300 GB       │───►│ /dev/vg0/home│
│ /dev/sdb │───►│  Free:  50 GB        │    │ 200 GB xfs   │
│ 200 GB   │    │                      │    ├──────────────┤
└──────────┘    └──────────────────────┘───►│ /dev/vg0/swap│
                                            │ 4 GB swap    │
                                            └──────────────┘
```

```bash
# Create physical volume
sudo pvcreate /dev/sdb

# Create volume group
sudo vgcreate vg0 /dev/sdb

# Create logical volume
sudo lvcreate -L 50G -n root vg0

# Extend a logical volume
sudo lvextend -L +10G /dev/vg0/root
sudo resize2fs /dev/vg0/root  # For ext4
```

## Disk Health Monitoring

```bash
# View SMART data
sudo smartctl -a /dev/sda

# Run short self-test
sudo smartctl -t short /dev/sda

# Check NVMe health
sudo nvme smart-log /dev/nvme0

# Monitor disk usage
df -h
df -i  # Inode usage
du -sh /var/*
ncdu /  # Interactive disk usage
```

## Related Topics

- [CPU](01-cpu.md) — CPU processes data from storage
- [Memory](02-memory.md) — Memory vs storage hierarchy
- [Devices](04-devices.md) — Block device files and device numbers
- [Device Drivers](05-device-drivers.md) — How storage drivers work
- [BIOS](06-bios.md) — Legacy boot from storage
- [UEFI](07-uefi.md) — Modern boot process and GPT
