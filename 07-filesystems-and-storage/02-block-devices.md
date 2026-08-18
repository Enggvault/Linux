# 02 - Block Devices in Linux

## Overview

Block devices are storage devices that transfer data in fixed-size blocks. In Linux, block devices are represented as special files in `/dev/` and serve as the foundation for all persistent storage. Understanding how block devices work — from device nodes to major/minor numbers — is essential for managing disks, partitions, and logical volumes.

---

## Why This Matters

Every disk, SSD, USB drive, and logical volume appears as a block device in Linux. Without understanding block device concepts, you cannot manage partitions, create filesystems, troubleshoot I/O issues, or configure storage arrays. The block device layer is where hardware meets software.

---

## Core Concepts

### What Is a Block Device?

A block device is a storage interface that reads and writes data in fixed-size blocks (typically 512 bytes or 4096 bytes). Unlike character devices (which stream data byte-by-byte), block devices support random access and can be mounted with a filesystem.

```
┌─────────────────────────────────────────────────────────────┐
│                 BLOCK vs CHARACTER DEVICES                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BLOCK DEVICE                    CHARACTER DEVICE            │
│  (e.g., /dev/sda)                (e.g., /dev/ttyS0)         │
│                                                             │
│  ┌───┬───┬───┬───┬───┐          ┌───────────────────┐      │
│  │ B │ B │ B │ B │ B │          │ byte byte byte ... │      │
│  │ 0 │ 1 │ 2 │ 3 │ 4 │          └───────────────────┘      │
│  └───┴───┴───┴───┴───┘                                     │
│                                                             │
│  • Fixed block size                  • Byte stream           │
│  • Random access                     • Sequential access     │
│  • Can be mounted                    • Cannot be mounted     │
│  • Buffer cache used                 • No caching            │
│  • Seeks supported                   • No seeking            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### /dev/ Entries

Linux represents block devices as files in `/dev/`. These files are created by `udev` (or historically, `devfs`) based on kernel device detection.

```
┌─────────────────────────────────────────────────────────────┐
│                    /dev/ DEVICE NAMING                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  /dev/sda          First SCSI/SATA disk                     │
│  /dev/sda1         First partition on sda                   │
│  /dev/sdb          Second SCSI/SATA disk                    │
│  /dev/sdb2         Second partition on sdb                  │
│                                                             │
│  /dev/nvme0n1      First NVMe namespace (drive 0)           │
│  /dev/nvme0n1p1    First partition on NVMe drive 0          │
│  /dev/nvme1n1      Second NVMe drive                        │
│                                                             │
│  /dev/hda          First PATA/IDE disk (legacy)             │
│  /dev/hda1         First partition on hda                   │
│                                                             │
│  /dev/md0          First software RAID array                │
│  /dev/dm-0         First device-mapper device               │
│  /dev/vg/lv        LVM logical volume                       │
│                                                             │
│  /dev/loop0        First loop device (file-backed)          │
│  /dev/ram0         First RAM disk                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Device Nodes and Major/Minor Numbers

Every device file has a **major number** (identifying the driver) and a **minor number** (identifying the specific device handled by that driver).

```
$ ls -l /dev/sda /dev/sda1 /dev/nvme0n1 /dev/nvme0n1p1
brw-rw---- 1 root disk 8,  0 Mar 10 10:00 /dev/sda
brw-rw---- 1 root disk 8,  1 Mar 10 10:00 /dev/sda1
brw-rw---- 1 root disk 259, 0 Mar 10 10:00 /dev/nvme0n1
brw-rw---- 1 root disk 259, 1 Mar 10 10:00 /dev/nvme0n1p1
```

```
┌─────────────────────────────────────────────────────────────┐
│                MAJOR/MINOR NUMBER MAPPING                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Major 8    → SCSI disk driver (sd*)                        │
│  Major 9    → MD (software RAID)                            │
│  Major 252  → virtio block driver (VMs)                    │
│  Major 253  → device-mapper (LVM, RAID)                    │
│  Major 259  → NVMe, SSD extensions                          │
│                                                             │
│  Minor 0    → Whole disk (e.g., /dev/sda)                  │
│  Minor 1    → First partition (e.g., /dev/sda1)            │
│  Minor 2    → Second partition (e.g., /dev/sda2)           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Device File Types

| Prefix | Type | Description |
|--------|------|-------------|
| `b` | Block | Random-access storage (disks, partitions) |
| `c` | Character | Byte-stream devices (terminals, serial ports) |
| `l` | Symbolic Link | Pointer to another device |
| `p` | Pipe/FIFO | Inter-process communication |

---

## Internal Architecture

### Block Device Layer

```
┌─────────────────────────────────────────────────────────────┐
│                   KERNEL BLOCK DEVICE LAYER                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   USER SPACE                         │   │
│  │  Application → System Call → VFS → Filesystem        │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │                                │
│  ┌─────────────────────────┴───────────────────────────┐   │
│  │              BLOCK DEVICE INTERFACE                   │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │   │
│  │  │ gendisk  │  │ request  │  │  block_device     │  │   │
│  │  │ (disk)   │  │ (I/O)    │  │  (partition)      │  │   │
│  │  └──────────┘  └──────────┘  └──────────────────┘  │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │                                │
│  ┌─────────────────────────┴───────────────────────────┐   │
│  │              I/O SCHEDULER                           │   │
│  │  (mq-deadline / bfq / none / kyber)                 │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │                                │
│  ┌─────────────────────────┴───────────────────────────┐   │
│  │              DEVICE DRIVER                           │   │
│  │  (AHCI / NVMe / SCSI / virtio-blk)                 │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │                                │
│  ┌─────────────────────────┴───────────────────────────┐   │
│  │              PHYSICAL HARDWARE                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Block Device Operations

The kernel provides a set of operations for block devices:

```
┌─────────────────────────────────────────────────────────────┐
│              BLOCK DEVICE OPERATION TABLE                    │
├──────────────────────┬──────────────────────────────────────┤
│ Operation            │ Description                          │
├──────────────────────┼──────────────────────────────────────┤
│ open()               │ Open the block device                │
│ release()            │ Close the block device               │
│ ioctl()              │ Device-specific control commands     │
│ read/write()         │ Direct block I/O                    │
│ bio submission       │ Submit I/O request to driver         │
│ flush                │ Force pending writes to disk         │
│ discard/punch-hole   │ Inform device blocks are unused      │
│ getgeo()             │ Get device geometry (CHS)           │
│ getcapacity()        │ Report device size                  │
└──────────────────────┴──────────────────────────────────────┘
```

---

## How It Works

### Device Detection Flow

```
    ┌──────────────────────────────────────────────────┐
    │           DEVICE DETECTION FLOW                   │
    ├──────────────────────────────────────────────────┤
    │                                                  │
    │  1. Hardware Enumeration                         │
    │     └── PCIe/NVMe/SCSI bus scan at boot          │
    │                                                  │
    │  2. Driver Binding                               │
    │     └── Kernel matches device ID to driver       │
    │         (e.g., AHCI → sd driver for SATA)        │
    │                                                  │
    │  3. Device Registration                          │
    │     └── Driver creates gendisk structure         │
    │         Registers with block layer                │
    │                                                  │
    │  4. Partition Scanning                           │
    │     └── Kernel reads MBR/GPT                     │
    │         Creates partition block devices           │
    │                                                  │
    │  5. udev Event                                   │
    │     └── Kernel sends uevent to udevd             │
    │         udev creates /dev/ node                  │
    │         Applies udev rules                       │
    │                                                  │
    │  6. Device Ready                                 │
    │     └── /dev/sdX available for use               │
    │                                                  │
    └──────────────────────────────────────────────────┘
```

### I/O Request Path

```
    Application: write(fd, data, len)
            │
            ▼
    VFS: Determine block device from inode
            │
            ▼
    Filesystem: Map logical block → physical block
            │
            ▼
    Block Layer: Create bio (block I/O) request
            │
            ▼
    I/O Scheduler: Merge/reorder requests
            │
            ▼
    Driver: Translate to hardware commands (SCSI/ATA/NVMe)
            │
            ▼
    Hardware: DMA transfer, interrupt on completion
```

---

## Important Commands/Tools

### Listing Block Devices

```bash
# Basic listing
lsblk

# Detailed listing with filesystem info
lsblk -f

# Show device properties (SSD vs HDD, size, model)
lsblk -d -o NAME,ROTA,DISC-GRAN,SIZE,MODEL,SERIAL

# Show SCSI devices
lsscsi

# Show all block devices with major/minor
cat /proc/partitions

# Show device mapper devices
dmsetup ls
```

### Device Identification

```bash
# By UUID (persistent across reboots)
ls /dev/disk/by-uuid/
blkid /dev/sda1

# By label
ls /dev/disk/by-label/

# By ID (hardware path)
ls /dev/disk/by-id/

# By path (bus topology)
ls /dev/disk/by-path/
```

### Device Information

```bash
# Detailed device info
smartctl -i /dev/sda          # SMART identification
hdparm -I /dev/sda            # Detailed ATA info
nvme id-ctrl /dev/nvme0n1     # NVMe controller info
nvme list                     # List NVMe devices

# Device capacity and sectors
fdisk -l /dev/sda
blockdev --getsize64 /dev/sda # Size in bytes
blockdev --getss /dev/sda     # Sector size
```

### Creating/Managing Device Nodes

```bash
# Create device node manually (rarely needed with udev)
mknod /dev/mydevice b 8 16   # Block, major 8, minor 16

# Remove device node
rm /dev/mydevice

# Trigger udev event for a device
udevadm trigger --action=add --name-match=/dev/sda

# Monitor udev events
udevadm monitor
```

### Re-scanning Storage

```bash
# Rescan SCSI bus (for hot-plugged devices)
echo "- - -" > /sys/class/scsi_host/host0/scan
echo "- - -" > /sys/class/scsi_host/host1/scan

# Scan all SCSI hosts
for host in /sys/class/scsi_host/host*/scan; do
    echo "- - -" > "$host"
done
```

---

## Practical Examples

### Example 1: Complete Device Discovery

```bash
$ lsblk -f
NAME        FSTYPE LABEL UUID                                 MOUNTPOINT
sda
├─sda1      ext4   root a1b2c3d4-e5f6-7890-abcd-ef1234567890 /
├─sda2      swap        12345678-abcd-ef01-2345-6789abcdef01 [SWAP]
└─sda3      xfs    data fedcba98-7654-3210-fedc-ba9876543210 /data
sdb
└─sdb1      ext4   backup 11111111-2222-3333-4444-555555555555 /backup
nvme0n1
├─nvme0n1p1 vfat         AAAA-BBBB                            /boot/efi
└─nvme0n1p2 ext4         ccccccdd-dddd-eeee-ffff-000011112222 /
```

### Example 2: Identify SSD vs HDD

```bash
$ for dev in sda sdb nvme0n1; do
    rota=$(cat /sys/block/$dev/queue/rotational 2>/dev/null)
    if [ "$rota" = "0" ]; then
        echo "$dev: SSD/NVMe"
    else
        echo "$dev: HDD"
    fi
done
sda: HDD
sdb: SSD/NVMe
nvme0n1: SSD/NVMe
```

### Example 3: Find Device by UUID

```bash
# Get UUID of partition
$ blkid /dev/sda1
/dev/sda1: UUID="a1b2c3d4-e5f6-7890-abcd-ef1234567890" TYPE="ext4"

# Find device for a UUID
$ ls -l /dev/disk/by-uuid/a1b2c3d4-e5f6-7890-abcd-ef1234567890
lrwxrwxrwx 1 root root 10 Mar 10 10:00 ../../sda1

# Use in /etc/fstab
UUID=a1b2c3d4-e5f6-7890-abcd-ef1234567890  /  ext4  defaults  0 1
```

### Example 4: Monitor Device Events

```bash
# In one terminal, monitor events:
$ udevadm monitor --property

# In another terminal, trigger events (e.g., plug USB):
$ echo 1 > /sys/block/sdb/device/delete   # Remove device
$ echo "- - -" > /sys/class/scsi_host/host0/scan  # Re-add
```

---

## Troubleshooting

### Problem: Device Not Appearing in /dev/

```bash
# Check if kernel detected the device
dmesg | grep -i "sd\|nvme\|attached"

# Check udev logs
journalctl -u udevd

# Manually trigger udev
udevadm trigger --action=add

# Verify device exists in sysfs
ls /sys/block/
```

### Problem: Permission Denied on Block Device

```bash
# Check device permissions
ls -la /dev/sda
# Should be: brw-rw---- root disk 8, 0

# Add user to disk group
sudo usermod -aG disk $USER

# Or use udev rule for specific device
echo 'SUBSYSTEM=="block", MODE="0660", GROUP="disk"' | \
    sudo tee /etc/udev/rules.d/99-custom.rules
```

### Problem: Device Name Changes Between Reboots

```bash
# Use persistent identifiers in /etc/fstab
# Instead of /dev/sda1, use:
UUID=$(blkid -s UUID -o value /dev/sda1)
echo "UUID=$UUID  /  ext4  defaults  0 1" | sudo tee -a /etc/fstab

# Or use by-id links
ls /dev/disk/by-id/
```

---

## Common Mistakes

1. **Using `/dev/sdX` names in fstab** — These can change between reboots. Always use UUIDs or `/dev/disk/by-id/`.

2. **Not checking device alignment** — Misaligned partitions on SSDs cause write amplification. Use ` parted` with `optimal` alignment.

3. **Ignoring discard/trim** — SSDs need TRIM to maintain performance. Enable with `discard` mount option or periodic `fstrim`.

4. **Confusing whole-disk and partition device nodes** — `/dev/sda` is the whole disk; `/dev/sda1` is a partition. Operating on the wrong one destroys data.

5. **Not verifying hot-plug events** — USB/SAS devices may not appear without manual SCSI bus rescan.

---

## Key Takeaways

- Block devices transfer data in fixed-size blocks and appear as files in `/dev/`.
- Major numbers identify the driver; minor numbers identify the specific device.
- Use `/dev/disk/by-uuid/` or `/dev/disk/by-id/` for persistent device references.
- `udev` dynamically creates device nodes based on kernel events.
- Always verify device identity before destructive operations (`wipefs`, `dd`, `mkfs`).
- Understand the difference between whole-disk (`/dev/sda`) and partition (`/dev/sda1`) nodes.

---

## See Also

- [01 - Storage Overview](01-storage-overview.md) — Storage hierarchy and stack
- [03 - Partitions](03-partitions.md) — Partitioning MBR/GPT disks
- [05 - Inodes](05-inodes.md) — Inode structure and filesystem internals
- [08 - Mounting](08-mounting.md) — Mounting filesystems
- `man lsblk`, `man blkid`, `man udevadm`
