# The /dev Directory — Device Files

## Overview

`/dev` contains **device nodes** — special files that represent hardware devices, pseudo-devices, and virtual devices. In Linux, "everything is a file," and `/dev` is where that philosophy is most visible. These files provide an interface between user-space programs and kernel device drivers.

```
/dev/
├── null          Discard device (bit bucket)
├── zero          Infinite source of zero bytes
├── random        Pseudo-random number generator
├── urandom       Fast pseudo-random number generator
├── tty           Current terminal
├── console       System console
├── ptmx          Pseudo-terminal master
├── sda           First SCSI/SATA disk
├── sda1          First partition on first disk
├── sr0           CD-ROM/DVD drive
├── loop0         Loop device (mounted ISOs, etc.)
├── nvme0n1       NVMe drive
├── video0        Video capture device
├── input/        Input devices (mice, keyboards)
├── snd/          Sound devices
└── dri/          Direct Rendering Infrastructure
```

## Why This Matters

- **Device access**: Programs access hardware through these files using standard I/O operations (read, write, ioctl).
- **Pseudo-devices**: Many `/dev` files provide useful system functions (discarding output, generating random data).
- **udev**: The kernel and udev dynamically create and remove device nodes as hardware appears and disappears.
- **Permissions**: Device file permissions control who can access hardware.

## Device File Types

### Character Devices (c)

Stream-oriented devices that transfer data one byte at a time. Accessed with character-oriented I/O.

```
Character Devices:
┌────────────┬────────────────────────────────────┐
│  Device    │  Purpose                           │
├────────────┼────────────────────────────────────┤
│  /dev/tty  │  Current terminal                  │
│  /dev/null │  Discards all input                │
│  /dev/zero │  Produces infinite zeros           │
│  /dev/random│ Entropy pool (slow)               │
│  /dev/urandom│ Pseudo-random (fast)             │
│  /dev/ttyS0│  Serial port (COM1)               │
│  /dev/input│  Input event devices               │
│  /dev/dri/ │  Graphics/rendering devices        │
└────────────┴────────────────────────────────────┘
```

### Block Devices (b)

Block-oriented devices that transfer data in fixed-size blocks. Used for storage.

```
Block Devices:
┌──────────────┬──────────────────────────────────┐
│  Device      │  Purpose                         │
├──────────────┼──────────────────────────────────┤
│  /dev/sda    │  First SCSI/SATA disk            │
│  /dev/sda1   │  First partition on sda          │
│  /dev/sdb    │  Second disk                     │
│  /dev/nvme0n1│  First NVMe drive                │
│  /dev/nvme0n1p1 │ First partition on NVMe       │
│  /dev/sr0    │  CD-ROM / DVD drive              │
│  /dev/loop0  │  Loop device (file-backed)       │
│  /dev/dm-0   │  Device-mapper (LVM, LUKS)       │
│  /dev/md0    │  Software RAID array             │
└──────────────┴──────────────────────────────────┘
```

## Important Pseudo-Devices

### /dev/null — The Bit Bucket

Discards all data written to it. Returns EOF on read. Used to suppress output.

```bash
# Discard stdout
command > /dev/null

# Discard both stdout and stderr
command > /dev/null 2>&1

# Check if a command succeeds (suppress all output)
command > /dev/null 2>&1 && echo "Success" || echo "Failed"

# File info
ls -la /dev/null
# crw-rw-rw- 1 root root 1, 3 ... /dev/null
```

### /dev/zero — Infinite Zeros

Produces an infinite stream of null bytes (0x00) on read. Useful for creating files of specific size.

```bash
# Create a 1GB file filled with zeros
dd if=/dev/zero of=testfile bs=1M count=1024

# Create a 2GB swap file
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048
sudo mkswap /swapfile
sudo chmod 600 /swapfile
sudo swapon /swapfile

# Overwrite a disk securely
sudo dd if=/dev/zero of=/dev/sdb bs=1M
```

### /dev/random and /dev/urandom — Random Data

Both provide random data. `/dev/random` blocks when entropy is low; `/dev/urandom` never blocks.

```bash
# Generate 32 bytes of random data
head -c 32 /dev/urandom | xxd

# Generate a random password
head -c 32 /dev/urandom | base64 | head -c 20; echo

# Create a random file
head -c 1000000 /dev/urandom > randomfile.bin

# Check available entropy
cat /proc/sys/kernel/random/entropy_avail
```

### /dev/tty — Current Terminal

Provides access to the controlling terminal of the current process.

```bash
# Write directly to terminal (bypasses redirection)
echo "This goes to terminal" > /dev/tty

# Check terminal type
stty -a < /dev/tty
```

### /dev/console — System Console

The system console device. Typically connected to the kernel message output.

```bash
# View kernel messages on console
sudo dmesg > /dev/console 2>&1
```

## Disk Device Naming

```
SCSI/SATA/NVMe Device Naming Convention:
┌──────────────────────────────────────────────────────┐
│                                                      │
│  /dev/sd[a-z][1-127]    SCSI/SATA/USB disks         │
│  /dev/nvme[0-9]n[1-9]p[1-127]  NVMe drives         │
│  /dev/hd[a-z]           IDE/PATA disks (legacy)      │
│  /dev/vd[a-z]           Virtio disks (VMs)          │
│  /dev/xvd[a-z]          Xen virtual disks            │
│  /dev/md[0-9]           Software RAID                │
│  /dev/dm-[0-9]          Device-mapper (LVM, LUKS)    │
│  /dev/loop[0-9]         Loop devices                 │
│  /dev/sr[0-9]           Optical drives               │
│  /dev/ram[0-9]          RAM disks                    │
│                                                      │
│  Partition numbering:                                │
│    /dev/sda    Whole disk                           │
│    /dev/sda1   First partition                      │
│    /dev/sda2   Second partition                     │
│    /dev/sda5   First extended partition (logical)    │
│                                                      │
└──────────────────────────────────────────────────────┘
```

```bash
# List all block devices
lsblk

# Example output:
# NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
# sda      8:0    0    50G  0 disk
# ├─sda1   8:1    0     1G  0 part /boot
# ├─sda2   8:2    0    19G  0 part /
# └─sda3   8:3    0    30G  0 part /home
# sr0     11:0    1  1024M  0 rom

# Get detailed device info
sudo fdisk -l /dev/sda
sudo blkid /dev/sda
```

## Practical Examples

### Creating and Using Loop Devices

```bash
# Create a 1GB file
dd if=/dev/zero of=disk.img bs=1M count=1024

# Set up a loop device
sudo losetup -f disk.img
# Output: /dev/loop0

# Format the loop device
sudo mkfs.ext4 /dev/loop0

# Mount it
mkdir /mnt/loop
sudo mount /dev/loop0 /mnt/loop

# Detach when done
sudo umount /mnt/loop
sudo losetup -d /dev/loop0
```

### Creating Device Nodes (Manual)

```bash
# Create a character device node manually
sudo mknod /dev/mychar c 200 0

# Create a block device node
sudo mknod /dev/myblock b 252 0

# Check device major/minor numbers
ls -la /dev/sda
# brw-rw---- 1 root disk 8, 0 ... /dev/sda
# Major: 8, Minor: 0

# View device info
cat /sys/block/sda/dev
# 8:0
```

### udev Rules

```bash
# /etc/udev/rules.d/99-custom.rules

# Create a symlink for a USB device by vendor/product ID
SUBSYSTEM=="usb", ATTR{idVendor}=="1234", ATTR{idProduct}=="5678", SYMLINK+="mydevice"

# Set permissions on a serial port
SUBSYSTEM=="tty", ATTRS{product}=="USB Serial", MODE="0666"

# Name network interfaces consistently
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="aa:bb:cc:dd:ee:ff", NAME="eth0"

# Reload udev rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

### Monitoring Device Events

```bash
# Monitor device hotplug events in real-time
udevadm monitor

# Get device attributes
udevadm info --query=all --name=/dev/sda

# Test a udev rule
udevadm test --action=add /sys/block/sda
```

## See Also

- `man mknod` — Create device nodes
- `man udev` — Device manager
- `man losetup` — Loop device setup
- `man lsblk` — List block devices
- Chapter 05: [Storage and Filesystems](../05-storage-and-filesystems/)
