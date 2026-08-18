# Other Filesystems

## Overview

While ext4, XFS, and Btrfs are the primary filesystems for general Linux usage, Linux supports a vast array of other filesystems for specific use cases, compatibility, and specialized storage needs. These include legacy filesystems, network filesystems, flash-optimized filesystems, and those meant for interoperability with other operating systems.

---

## Why This Matters

A Linux system does not exist in isolation. You will often need to read a USB drive formatted on Windows, connect to a NAS over the network, or mount an ISO file. Understanding the variety of filesystems supported by Linux allows administrators to manage heterogeneous environments and optimize storage for unique hardware like embedded flash memory.

---

## Network Filesystems

Network filesystems allow remote storage to be mounted and accessed as if it were local.

### NFS (Network File System)
* **Purpose**: Sharing files across Unix/Linux systems over a network.
* **Key Features**: Native Linux permissions, high performance for Linux-to-Linux sharing.
* **Common Use**: Server clusters, centralized home directories, shared application data.

### SMB/CIFS (Samba)
* **Purpose**: File sharing compatible with Microsoft Windows.
* **Key Features**: Supports Windows ACLs, Active Directory integration.
* **Common Use**: NAS devices, sharing files with Windows desktops, mixed OS environments.

---

## Interoperability Filesystems

These filesystems are primarily used to read/write media formatted by Windows or macOS.

### FAT32 (vfat)
* **Purpose**: Universal compatibility.
* **Key Features**: Extremely widespread support across all OSs, cameras, and embedded devices.
* **Limitations**: Maximum file size is 4GB, no journaling, no granular permissions.
* **Common Use**: UEFI boot partitions (ESP), older USB drives, SD cards.

### exFAT
* **Purpose**: Modern flash storage for cross-platform use.
* **Key Features**: Removes the 4GB file limit of FAT32, optimized for flash media.
* **Common Use**: Large USB flash drives, SDXC cards, external hard drives shared between Windows, macOS, and Linux.

### NTFS
* **Purpose**: Microsoft Windows default filesystem.
* **Key Features**: Journaling, large file support, Windows ACLs.
* **Support in Linux**: Fully supported for read/write via the `ntfs-3g` driver and the newer kernel-level `ntfs3` driver.
* **Common Use**: Dual-boot systems, external hard drives.

---

## Flash and Embedded Filesystems

Standard filesystems can cause excessive wear on raw flash memory (like those in routers or IoT devices) because they assume a block storage layer (like an SSD controller) handles wear-leveling. Embedded filesystems manage raw flash directly.

### F2FS (Flash-Friendly File System)
* **Purpose**: Optimized for NAND flash memory based storage devices.
* **Key Features**: Log-structured filesystem approach, reduces write amplification, increases lifespan of flash media.
* **Common Use**: Android smartphones, SD cards, eMMC storage on single-board computers.

### JFFS2 / UBIFS
* **Purpose**: Filesystems for raw, unmanaged flash memory.
* **Key Features**: Handles wear-leveling and bad block management in software.
* **Common Use**: Embedded Linux devices, IoT routers, set-top boxes.

---

## Specialty and In-Memory Filesystems

### tmpfs
* **Purpose**: Temporary file storage in RAM.
* **Key Features**: Extremely fast, contents are lost on reboot. It dynamically grows and shrinks in RAM (and swap if needed).
* **Common Use**: `/tmp`, `/run`, `/dev/shm` to store temporary session data, sockets, and lock files.

### ISO 9660 / UDF
* **Purpose**: Optical media filesystems.
* **Key Features**: Read-only (ISO 9660) or packet-writing (UDF) for CDs, DVDs, and Blu-Rays.
* **Common Use**: OS installation media, mounting ISO image files via loopback (`mount -o loop`).

### ZFS
* **Purpose**: Advanced enterprise storage.
* **Key Features**: Combined volume manager and filesystem, data integrity verification (checksums), snapshots, replication.
* **Status in Linux**: Native port via the OpenZFS project, but not included directly in the mainline kernel due to licensing (CDDL vs. GPL). Widely supported on Ubuntu and specialized storage distros like TrueNAS SCALE.

---

## Important Commands / Tools

* **`mount -t [type] [device] [dir]`**: Mount a specific filesystem type (e.g., `mount -t vfat /dev/sdb1 /mnt/usb`).
* **`mkfs.vfat` / `mkfs.exfat`**: Format a device with FAT filesystems.
* **`fsck.fat`**: Check and repair FAT filesystems.

---

## Practical Examples

**Mounting a Windows NTFS drive:**
```bash
sudo mount -t ntfs3 /dev/nvme0n1p3 /mnt/windows
```

**Creating a temporary RAM disk:**
```bash
sudo mount -t tmpfs -o size=1G tmpfs /mnt/ramdisk
```

**Formatting a USB stick for maximum compatibility (exFAT):**
```bash
sudo mkfs.exfat /dev/sdb1
```

---

## Key Takeaways

* While ext4/XFS are standard for the Linux root, you must use interop filesystems like FAT32 or exFAT for removable media that interacts with Windows or Macs.
* Network filesystems (NFS/SMB) treat network shares as local directories.
* Special in-memory filesystems like `tmpfs` speed up temporary file access and reduce disk I/O.
* ZFS offers enterprise-grade features but exists outside the standard kernel tree due to licensing.
