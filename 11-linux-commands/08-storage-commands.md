# Storage Commands

## Overview

Storage commands are used to manage disks, partitions, filesystems, and monitor disk usage. They allow administrators to provision new drives, check for low disk space, and analyze what is consuming space.

---

## Why This Matters

Running out of disk space is a leading cause of application crashes and database corruption. Knowing how to quickly check disk usage, mount a new volume, or format a partition is a mandatory skill for maintaining healthy Linux systems.

---

## `df` (Disk Free)

Displays the amount of available and used disk space on all mounted filesystems.

### Syntax
```bash
df [options]
```

### Common Options
* `-h`: Human-readable format (e.g., uses GB/MB instead of 1K blocks).
* `-T`: Print the filesystem type (ext4, tmpfs, etc.).

### Examples
```bash
# Check disk space on all mounts
df -h

# Check space and filesystem types
df -hT
```
*(Tip: Always check the `Use%` column. If the root `/` filesystem is at 100%, the system will likely become unresponsive).*

---

## `du` (Disk Usage)

Estimates file and directory space usage. While `df` looks at the entire filesystem, `du` is used to drill down into specific directories to find out *what* is taking up the space.

### Syntax
```bash
du [options] [directory]
```

### Common Options
* `-h`: Human-readable format.
* `-s`: Summarize (display only the grand total for the specified directory, not every subfolder).
* `-c`: Produce a grand total at the end.

### Examples
```bash
# Get the total size of the /var/log directory
du -sh /var/log

# Find the largest subdirectories in the current directory
du -sh * | sort -hr | head -n 5
```

---

## `mount` and `umount`

Mounts (attaches) and unmounts (detaches) filesystems to the main Linux directory tree.

### `mount`
Used to attach a storage device to a directory (the mount point).
```bash
# List all currently mounted filesystems
mount

# Mount a specific partition to /mnt/data
sudo mount /dev/sdb1 /mnt/data

# Mount an ISO file
sudo mount -o loop ubuntu.iso /mnt/iso
```

### `umount`
Detaches a mounted filesystem. *Note the spelling: it is `umount`, not `unmount`.*
```bash
# Unmount a device by its mount point
sudo umount /mnt/data
```
*(If you get a "target is busy" error, it means a process has a file open on that drive. Use the `lsof` command to find the process).*

---

## `fdisk` and `parted`

Tools for managing disk partition tables.

### `fdisk`
A traditional, interactive menu-driven tool for managing MBR (DOS) and GPT partition tables.
```bash
# List all partitions on all disks
sudo fdisk -l

# Enter interactive mode to partition /dev/sdb
sudo fdisk /dev/sdb
```

### `parted`
A newer partitioning program, specifically better suited for large disks (>2TB) using GPT, and scriptable for automation.
```bash
sudo parted /dev/sdb
```

---

## `mkfs` (Make Filesystem)

Formats a partition with a specific filesystem (like ext4, xfs, or vfat). **This wipes all data on the partition.**

### Syntax
```bash
sudo mkfs.[type] /dev/[device]
```

### Examples
```bash
# Format /dev/sdb1 as ext4
sudo mkfs.ext4 /dev/sdb1

# Format a USB drive as FAT32 for Windows compatibility
sudo mkfs.vfat /dev/sdc1
```

---

## `lsblk` and `blkid`

Tools to identify block devices.

### `lsblk`
Lists block devices in a visual tree, showing the relationship between raw disks, partitions, and LVM logical volumes.
```bash
$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   50G  0 disk 
├─sda1   8:1    0    1M  0 part 
└─sda2   8:2    0   50G  0 part /
```

### `blkid`
Prints the UUID (Universally Unique Identifier) and filesystem type of block devices. The UUID is required when configuring `/etc/fstab` for permanent mounts.
```bash
$ sudo blkid /dev/sda2
/dev/sda2: UUID="5f82a9...c4" BLOCK_SIZE="4096" TYPE="ext4"
```

---

## Key Takeaways

* Use `df -h` to see if a disk is full.
* Use `du -sh *` to figure out *which folder* is consuming all the space.
* The lifecycle of a new disk is: Partition (`fdisk`) → Format (`mkfs`) → Attach (`mount`).
* Always use `umount` before physically removing a USB drive to ensure cached data is written to the disk.
