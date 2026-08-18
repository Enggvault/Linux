# 03 - Partitions

## Overview

Partitions divide a physical disk into separate, logically independent sections. Each partition can hold a different filesystem, operating system, or serve as swap space. Linux supports two partition table standards — MBR (legacy) and GPT (modern) — and provides tools like `fdisk`, `gdisk`, and `parted` for partition management.

---

## Why This Matters

Partitioning allows you to organize data, separate OS from user data, enable multi-boot configurations, and manage disk space efficiently. Incorrect partitioning can lead to data loss, boot failures, or wasted disk space. Understanding MBR vs GPT limitations, partition alignment, and proper workflows is critical for system administration.

---

## Core Concepts

### Partition Table Overview

```
┌─────────────────────────────────────────────────────────────┐
│              MBR vs GPT COMPARISON                           │
├──────────────────────┬──────────────────────────────────────┤
│ Feature              │ MBR                  │ GPT            │
├──────────────────────┼──────────────────────┼────────────────┤
│ Max Disk Size        │ 2 TB                 │ 8 ZB (practical: 9.4 ZB) │
│ Max Partitions       │ 4 primary            │ 128 (Windows: 128) │
│                      │ (+ 3 extended)       │                │
│ Partition Entry Size │ 16 bytes             │ 128 bytes      │
│ Entry Location       │ Sector 1 (512 bytes) │ Header + backup│
│ CRC32 Checksum       │ No                   │ Yes            │
│ Backup Partition Tbl │ No                   │ Yes (at end)   │
│ Boot BIOS Support    │ Yes                  │ Yes (CSM)      │
│ Boot UEFI Support    │ No (native)          │ Yes (native)   │
│ Sector Size          │ 512 bytes            │ 512 or 4096    │
└──────────────────────┴──────────────────────┴────────────────┘
```

### MBR Partition Layout

```
┌─────────────────────────────────────────────────────────────┐
│                    MBR DISK LAYOUT                           │
│                    (Max 2 TB, 4 primary partitions)          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Sector 0          Sectors 1-2047         Sectors 2048+     │
│  ┌──────────┐      ┌──────────────┐      ┌──────────────┐ │
│  │   MBR    │      │   Reserved   │      │  Partitions  │ │
│  │ 446 bytes│      │  (padding)   │      │  (4 × 16B    │ │
│  │  Bootstrap│      │              │      │   entries)    │ │
│  │          │      │              │      │              │ │
│  │ Partition│      │              │      │ ┌──────────┐ │ │
│  │  Table   │      │              │      │ │ Primary  │ │ │
│  │ 64 bytes │      │              │      │ │ Part 1   │ │ │
│  │ (4 × 16B)│      │              │      │ ├──────────┤ │ │
│  │          │      │              │      │ │ Primary  │ │ │
│  │ Boot Sig │      │              │      │ │ Part 2   │ │ │
│  │ 0xAA55   │      │              │      │ ├──────────┤ │ │
│  └──────────┘      └──────────────┘      │ │ Extended │ │ │
│                                           │ │ Part 3   │ │ │
│  Partition Table Entry (16 bytes):       │ │ ┌──────┐ │ │ │
│  ┌─────┬─────┬─────┬─────┬──────┐       │ │ │Log 1 │ │ │ │
│  │Boot │Start│End  │Type │Start │       │ │ ├──────┤ │ │ │
│  │Flag │ CHS │ CHS │     │ LBA  │       │ │ │Log 2 │ │ │ │
│  └─────┴─────┴─────┴─────┴──────┘       │ │ └──────┘ │ │
│                                           │ └──────────┘ │
│  Type Codes:                              ├──────────────┤
│  0x83 = Linux                             │   Unused     │
│  0x82 = Linux swap                        └──────────────┘
│  0x07 = NTFS
│  0x05 = Extended
│  0xEE = GPT protective
│  0xEF = EFI System Partition
└─────────────────────────────────────────────────────────────┘
```

### GPT Partition Layout

```
┌─────────────────────────────────────────────────────────────┐
│                    GPT DISK LAYOUT                           │
│                    (Unlimited size, 128+ partitions)         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────┐  ┌────────────┐  ┌────────────────────┐   │
│  │ Protective │  │   GPT      │  │                    │   │
│  │   MBR      │  │  Header    │  │  Partition Entry   │   │
│  │ (Sector 0) │  │ (Sector 1) │  │  Array             │   │
│  │            │  │            │  │  (Sectors 2-33)    │   │
│  │ 446 bytes  │  │ 92 bytes   │  │                    │   │
│  │ bootstrap  │  │ Signature  │  │ ┌──────────────┐  │   │
│  │            │  │ UUID       │  │ │ Entry 1      │  │   │
│  │ GPT table  │  │ Header CRC │  │ │ 128 bytes    │  │   │
│  │ 0xEE       │  │ Reserved   │  │ │ Name, Start, │  │   │
│  │            │  │ My LBA     │  │ │ End, Type,   │  │   │
│  │            │  │ Alt LBA    │  │ │ GUID, Attrs  │  │   │
│  │            │  │ First/Last │  │ └──────────────┘  │   │
│  │            │  │ usable LBA │  │ ┌──────────────┐  │   │
│  │            │  │ Part. cnt  │  │ │ Entry 2      │  │   │
│  │            │  │ Part. CRC  │  │ │ 128 bytes    │  │   │
│  │            │  │            │  │ └──────────────┘  │   │
│  │            │  │            │  │      ...           │   │
│  └────────────┘  └────────────┘  └────────────────────┘   │
│                                                             │
│  ┌────────────────────────────────────────────────────┐    │
│  │                    PARTITION SPACE                   │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐           │    │
│  │  │ Part 1   │ │ Part 2   │ │ Part 3   │  ...      │    │
│  │  │ ESP      │ │ Linux    │ │ Swap     │           │    │
│  │  │ (EFI)    │ │          │ │          │           │    │
│  │  └──────────┘ └──────────┘ └──────────┘           │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Backup GPT Header + Partition Entry Array          │    │
│  │  (Last 33 sectors of disk)                          │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Common Partition Layouts

```
┌─────────────────────────────────────────────────────────────┐
│           RECOMMENDED LINUX PARTITION SCHEMES                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Simple Desktop (1 disk):                                   │
│  ┌──────┬────────────────────┬─────────┐                   │
│  │ ESP  │     /              │  swap   │                   │
│  │512MB │    (ext4/xfs)      │  4-8GB  │                   │
│  └──────┴────────────────────┴─────────┘                   │
│                                                             │
│  Server (1 disk):                                           │
│  ┌──────┬─────┬──────────────┬─────────┬──────────┐       │
│  │ ESP  │ /   │     /var     │   /home │   swap   │       │
│  │512MB │ 20G │     50G      │   100G  │   8G     │       │
│  └──────┴─────┴──────────────┴─────────┴──────────┘       │
│                                                             │
│  Dual Boot (1 disk):                                        │
│  ┌──────┬───────────────┬──────────────┬─────────┐         │
│  │ ESP  │  Windows C:   │  Linux /     │  swap   │         │
│  │512MB │   200GB NTFS  │  200GB ext4  │  8GB    │         │
│  └──────┴───────────────┴──────────────┴─────────┘         │
│                                                             │
│  LVM (flexible):                                            │
│  ┌──────┬─────────────────────────────────────────┐       │
│  │ ESP  │  LVM Physical Volume                    │       │
│  │512MB │  ┌────┬──────┬──────┬──────────────┐   │       │
│  │      │  │swap│  /   │ /var │  /home       │   │       │
│  │      │  │8GB │ 20G  │ 50G  │   (rest)     │   │       │
│  │      │  └────┴──────┴──────┴──────────────┘   │       │
│  └──────┴─────────────────────────────────────────┘       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Internal Architecture

### Partition Detection Flow

```
    ┌──────────────────────────────────────────────────┐
    │           PARTITION DETECTION FLOW                │
    ├──────────────────────────────────────────────────┤
    │                                                  │
    │  1. Kernel detects disk via driver               │
    │     └── SCSI/NVMe/AHCI driver loads              │
    │                                                  │
    │  2. Block device registered                      │
    │     └── /dev/sda created by udev                │
    │                                                  │
    │  3. Partition scanning initiated                 │
    │     └── Kernel reads sector 0 (MBR) or           │
    │         sectors 1-33 (GPT)                       │
    │                                                  │
    │  4. Partition table parsed                       │
    │     ├── MBR: 4-byte entries at offset 446       │
    │     └── GPT: 128-byte entries, CRC32 validated  │
    │                                                  │
    │  5. Partition block devices created              │
    │     └── /dev/sda1, /dev/sda2, etc.              │
    │                                                  │
    │  6. Kernel notifies userspace                    │
    │     └── udev creates device nodes                │
    │                                                  │
    └──────────────────────────────────────────────────┘
```

### Partition Alignment

```
┌─────────────────────────────────────────────────────────────┐
│                PARTITION ALIGNMENT                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  WRONG (Misaligned):                                        │
│  ┌────────────────────────────────────────────────────┐    │
│  │ SSD Physical Page:    [     4K     ][     4K     ] │    │
│  │ Partition starts:     ↑ offset 512                 │    │
│  │ I/O spans 2 pages:   [███]  [███]  → WRITE AMPL.  │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  CORRECT (Aligned at 1M boundary):                          │
│  ┌────────────────────────────────────────────────────┐    │
│  │ SSD Physical Page:    [     4K     ][     4K     ] │    │
│  │ Partition starts:     ↑ offset 0 (1M boundary)     │    │
│  │ I/O fits in 1 page:  [████████]  → NO AMPLIFICATION│    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  Rule: Start partitions at 1M (2048 sectors) boundaries    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## How It Works

### MBR Partitioning Workflow

```
    fdisk /dev/sda
        │
        ├── Command: g  (create GPT) or o  (create MBR)
        │
        ├── Command: n  (new partition)
        │   ├── Partition number: 1
        │   ├── First sector: 2048 (default, 1M aligned)
        │   └── Last sector: +100G (or default for rest)
        │
        ├── Command: t  (change partition type)
        │   └── Type: 83 (Linux) or 82 (Linux swap)
        │
        ├── Command: w  (write table and exit)
        │
        └── Partprobe: Notify kernel of changes
            └── partprobe /dev/sda
```

### GPT Partitioning Workflow

```
    gdisk /dev/sda  OR  parted /dev/sda
        │
        ├── Create new GPT table (if needed)
        │
        ├── Create partitions:
        │   ├── EFI System Partition: 512M, type EF00
        │   ├── Linux root: 100G, type 8300
        │   ├── Linux swap: 8G, type 8200
        │   └── Linux data: remaining, type 8300
        │
        ├── Write changes
        │
        └── partprobe /dev/sda
```

---

## Important Commands/Tools

### fdisk (MBR/GPT)

```bash
# Interactive partition tool
sudo fdisk /dev/sda

# Common commands:
#   m  - Help
#   p  - Print partition table
#   n  - New partition
#   d  - Delete partition
#   t  - Change partition type
#   w  - Write and exit
#   q  - Quit without saving

# Non-interactive listing
sudo fdisk -l /dev/sda
sudo fdisk -l /dev/sda1  # Show partition info
```

### gdisk (GPT-specific)

```bash
# Interactive GPT partition tool
sudo gdisk /dev/sda

# Common commands:
#   p  - Print partition table
#   n  - New partition
#   d  - Delete partition
#   t  - Change partition type
#   w  - Write and exit
#   v  - Verify disk

# Non-interactive verification
sudo gdisk -v /dev/sda
```

### parted (Both MBR and GPT)

```bash
# Interactive mode
sudo parted /dev/sda

# Print partition table
(parted) print

# Create GPT partition table
(parted) mklabel gpt

# Create partition (ext4, 100GB)
(parted) mkpart primary ext4 1MiB 101GiB

# Create aligned partition
(parted) mkpart primary ext4 1MiB 100%

# Resize partition
(parted) resizepart 1 200GiB

# Delete partition
(parted) rm 1

# Non-interactive commands
sudo parted /dev/sda print
sudo parted /dev/sda mklabel gpt
sudo parted /dev/sda mkpart ESP fat32 1MiB 513MiB
```

### sfdisk (Scriptable)

```bash
# Dump partition table (for backup)
sudo sfdisk -d /dev/sda > sda_partitions.txt

# Restore partition table
sudo sfdisk /dev/sda < sda_partitions.txt

# Scripted partitioning
echo ',500M,EFI' | sudo sfdisk /dev/sda
echo ',100G,L' | sudo sfdisk -N 1 /dev/sda
```

### Partition Utilities

```bash
# Notify kernel of partition changes
sudo partprobe /dev/sda
sudo partprobe  # All devices

# Verify partition alignment
sudo parted /dev/sda align-check optimal 1

# Get partition info
sudo blkid /dev/sda1
lsblk /dev/sda
```

---

## Practical Examples

### Example 1: Create GPT Partition Table with fdisk

```bash
$ sudo fdisk /dev/sdb

Command (m for help): g
Created a new GPT disklabel (GUID: xxxxxxxx).

Command (m for help): n
Partition number (1-128, default 1): 1
First sector (2048-..., default 2048):
Last sector (2048-..., default ...): +512M

Created a new partition 1 of type 'Linux filesystem' and of size 512 MiB.

Command (m for help): t
Selected partition 1
Hex code (type L to list all codes): 1
Changed type of partition 'Linux filesystem' to 'EFI System'.

Command (m for help): n
Partition number (2-128, default 2): 2
First sector (...-..., default ...): 
Last sector (...-..., default ...): +100G

Created a new partition 2 of type 'Linux filesystem' and of size 100 GiB.

Command (m for help): w
The partition table has been altered.
```

### Example 2: Create Partitions with parted

```bash
$ sudo parted /dev/sdc
GNU Parted 3.6

(parted) mklabel gpt

(parted) mkpart ESP fat32 1MiB 513MiB
(parted) set 1 esp on

(parted) mkpart primary ext4 513MiB 100GiB

(parted) mkpart primary linux-swap 100GiB 108GiB

(parted) print
Model: ATA ...
Disk /dev/sdc: 500GB
Sector size (logical/physical): 512B/4096B
Partition Table: gpt
Number  Start   End     Size    Type     File system  Flags
 1      1049kB  538MB   537MB   fat32    fat32        esp
 2      538MB   107GB   107GB   ext4     ext4
 3      107GB   115GB   8590MB  primary  linux-swap
```

### Example 3: Backup and Restore Partition Table

```bash
# Backup
$ sudo sfdisk -d /dev/sda > /backup/sda_partitions.dump

# Restore (DANGEROUS - verify first!)
$ sudo sfdisk /dev/sda < /backup/sda_partitions.dump
```

### Example 4: Automated Partitioning Script

```bash
#!/bin/bash
# partition-disk.sh - Automated GPT partitioning
DISK="/dev/sdb"

# Create GPT table
sudo parted -s $DISK mklabel gpt

# Create partitions
sudo parted -s $DISK mkpart ESP fat32 1MiB 513MiB
sudo parted -s $DISK set 1 esp on
sudo parted -s $DISK mkpart primary ext4 513MiB 100%
sudo parted -s $DISK mkpart primary linux-swap 100% 100%

# Notify kernel
sudo partprobe $DISK

# Format partitions
sudo mkfs.fat -F32 ${DISK}1
sudo mkfs.ext4 ${DISK}2
sudo mkswap ${DISK}3

echo "Partitioning complete!"
lsblk $DISK
```

---

## Troubleshooting

### Problem: Device in Use (Partition Cannot Be Modified)

```bash
# Check what's using the device
sudo lsof /dev/sda1
sudo fuser -mv /dev/sda1

# Unmount if mounted
sudo umount /dev/sda1

# Deactivate swap
sudo swapoff /dev/sda1

# Remove from LVM if applicable
sudo vgremove -f myvg
```

### Problem: Kernel Not Recognizing New Partitions

```bash
# Force kernel to re-read partition table
sudo partprobe /dev/sda
sudo partprobe  # All devices

# If still not working, use hdparm
sudo hdparm -z /dev/sda

# Check kernel messages
dmesg | tail -20
```

### Problem: GPT Protective MBR Conflicts

```bash
# If disk has protective MBR from GPT but you want MBR
$ sudo fdisk /dev/sda
Command: o  # Creates new MBR label, overwriting GPT protective

# Or use gdisk to convert
$ sudo gdisk /dev/sda
Command: w  # Will ask to destroy GPT data
```

---

## Common Mistakes

1. **Not aligning partitions** — Use 1MiB alignment for SSDs. `parted` with `optimal` alignment handles this automatically.

2. **Confusing MBR and GPT tools** — Use `fdisk`/`sfdisk` for MBR, `gdisk`/`sgdisk` for GPT. `parted` handles both.

3. **Forgetting to run partprobe** — After partitioning, the kernel may not detect changes until you run `partprobe`.

4. **Overwriting existing data** — Always verify device names. `mkfs` on the wrong partition destroys data.

5. **Not backing up partition tables** — Use `sfdisk -d` to dump partition tables before major changes.

6. **Creating too many primary MBR partitions** — MBR limits to 4 primary partitions. Use extended partitions for more.

---

## Key Takeaways

- MBR supports disks up to 2 TB with 4 primary partitions; GPT supports unlimited size with 128+ partitions.
- Always align partitions at 1 MiB boundaries for optimal SSD performance.
- Use `fdisk` for MBR, `gdisk` for GPT, or `parted` for both.
- Create GPT with `parted mklabel gpt` before partitioning new disks.
- Run `partprobe` after partitioning to notify the kernel.
- Back up partition tables with `sfdisk -d` before major changes.

---

## See Also

- [02 - Block Devices](02-block-devices.md) — Device files and major/minor numbers
- [04 - Filesystem Concepts](04-filesystem-concept.md) — Filesystem types and features
- [08 - Mounting](08-mounting.md) — Mounting filesystems
- [09 - ext4](09-ext4.md), [10 - XFS](10-xfs.md), [11 - Btrfs](11-btrfs.md)
- `man fdisk`, `man gdisk`, `man parted`
