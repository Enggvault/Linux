# The /boot Directory — Boot Files

## Overview

`/boot` contains the files needed to boot the Linux system: the kernel image, initial ramdisk, bootloader configuration, and related files. It is typically on a small, separate partition.

```
/boot/
├── vmlinuz             Compressed Linux kernel image
├── initrd.img          Initial RAM disk (initramfs)
├── initrd.img.old      Backup of previous initramfs
├── vmlinuz.old         Backup of previous kernel
├── System.map          Kernel symbol table
├── grub/               GRUB bootloader directory
│   ├── grub.cfg        GRUB configuration
│   ├── grubenv         GRUB environment block
│   └── i386-pc/        GRUB modules
├── config-*            Kernel configuration
├── abi-*               Kernel ABI information
├── memtest86+*         Memory test utility
└── lost+found          Recovery directory
```

## Why This Matters

- **Boot process**: Understanding `/boot` helps troubleshoot boot failures.
- **Kernel management**: New kernels are installed here; old ones should be cleaned up.
- **Recovery**: Boot-related files are essential for system recovery and disaster recovery planning.
- **Partition sizing**: `/boot` needs enough space for multiple kernel versions (typically 512MB-1GB).

## Key Files

### vmlinuz — The Linux Kernel

The compressed, bootable kernel image. The name "vmlinuz" evolved from "vm" (virtual memory) + "linux" + "z" (compressed).

```bash
# List kernel images
ls -lh /boot/vmlinuz*

# Check kernel version
file /boot/vmlinuz-$(uname -r)
# /boot/vmlinuz-5.15.0-76-generic: Linux kernel x86 boot executable bzImage ...

# The running kernel
uname -r
# 5.15.0-76-generic
```

### initrd.img / initramfs — Initial RAM Disk

A compressed archive loaded into RAM at boot. Contains essential drivers and scripts needed to mount the real root filesystem.

```
Purpose of initramfs:
┌──────────────────────────────────────────────────────┐
│  1. Load kernel modules (disk, filesystem drivers)  │
│  2. Detect root filesystem                          │
│  3. Handle LVM, RAID, encryption (LUKS)             │
│  4. Mount the real root filesystem                  │
│  5. Switch root to the real filesystem              │
└──────────────────────────────────────────────────────┘
```

```bash
# View initramfs contents
lsinitramfs /boot/initrd.img-$(uname -r) | head -20

# Extract initramfs (for inspection)
mkdir /tmp/initrd-extract
cd /tmp/initrd-extract
/usr/lib/dracut/skipcpio /boot/initrd.img-$(uname -r) | zcat | cpio -idmv 2>/dev/null

# Regenerate initramfs
sudo update-initramfs -u
# or
sudo dracut -f
```

### System.map — Kernel Symbol Table

Maps kernel function names to addresses. Used for debugging kernel oops and crashes.

```bash
cat /boot/System.map-$(uname -r) | head -10
# ffffffff82000000 T _text
# ffffffff82000000 T startup_64
# ffffffff820001e0 T _stext
```

### Kernel Configuration

```bash
# View kernel build configuration
zcat /boot/config-$(uname -r) | head -30

# Search for a specific config option
zgrep CONFIG_EXT4 /boot/config-$(uname -r)
```

## Bootloader Configuration — GRUB

### GRUB2 Directory Structure

```
/boot/grub/
├── grub.cfg            Main GRUB configuration (auto-generated)
├── grubenv             GRUB environment variables
├── grub.cfg.recent     Recent GRUB config backup
├── i386-pc/            BIOS boot modules
├── x86_64-efi/         UEFI boot modules
└── fonts/              GRUB fonts

/etc/default/grub       User-editable GRUB settings
/etc/grub.d/            Scripts that generate grub.cfg
```

### /etc/default/grub

```bash
# Edit this file to customize GRUB
# Then run: sudo update-grub

GRUB_DEFAULT=0                          # Default menu entry (0-indexed)
GRUB_TIMEOUT=5                          # Seconds to wait
GRUB_DISTRIBUTOR="Ubuntu"
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"  # Default kernel params
GRUB_CMDLINE_LINUX=""                   # Always-applied params
GRUB_DISABLE_OS_PROBER=false            # Show other OSes
GRUB_GFXMODE=1024x768                   # Graphics mode
```

### GRUB Boot Menu

```
GNU GRUB version 2.06

Ubuntu
Advanced options for Ubuntu
Memory test (memtest86+)
Memory test (memtest86+, serial console 115200)
Windows Boot Manager (on /dev/sda1)

Use the ↑ and ↓ keys to select which entry is highlighted.
Press enter to boot the selected OS, 'e' to edit the commands
before booting, or 'c' for a command-line.
```

### Editing GRUB Entry at Boot

```bash
# Press 'e' in GRUB menu to edit. Common parameters:

# Single-user/rescue mode
linux /vmlinuz-... root=... single

# Drop to initramfs shell
linux /vmlinuz-... root=... init=/bin/bash

# Override root filesystem
linux /vmlinuz-... root=/dev/sdb1 ro

# Disable ACPI
linux /vmlinuz-... root=... acpi=off

# Enable serial console
console=ttyS0,115200n8
```

## The Boot Process

```
Boot Sequence:
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  1. BIOS/UEFI Power-On Self Test (POST)                 │
│         |                                                │
│         v                                                │
│  2. BIOS reads MBR / UEFI reads ESP                      │
│         |                                                │
│         v                                                │
│  3. GRUB bootloader loads                                │
│         |                                                │
│         v                                                │
│  4. GRUB reads /boot/grub/grub.cfg                       │
│         |                                                │
│         v                                                │
│  5. GRUB loads vmlinuz (kernel) into memory              │
│         |                                                │
│         v                                                │
│  6. GRUB loads initrd.img (initramfs) into memory        │
│         |                                                │
│         v                                                │
│  7. Kernel starts, extracts initramfs to rootfs          │
│         |                                                │
│         v                                                │
│  8. initramfs loads necessary drivers                    │
│         |                                                │
│         v                                                │
│  9. initramfs mounts real root filesystem                │
│         |                                                │
│         v                                                │
│  10. switch_root to real root, execute /sbin/init        │
│         |                                                │
│         v                                                │
│  11. systemd starts (PID 1)                              │
│         |                                                │
│         v                                                │
│  12. System reaches multi-user.target                    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

## Practical Examples

### Managing Kernels

```bash
# List installed kernels
dpkg --list | grep linux-image
# or
rpm -qa | grep kernel

# Remove old kernels (Ubuntu/Debian)
sudo apt autoremove --purge

# Remove specific kernel
sudo apt remove linux-image-5.15.0-75-generic

# Check available disk space in /boot
df -h /boot
```

### Rebuilding initramfs

```bash
# Ubuntu/Debian
sudo update-initramfs -u

# RHEL/CentOS
sudo dracut -f

# Regenerate for all installed kernels
sudo update-initramfs -u -k all
```

### GRUB Recovery

```bash
# Update GRUB configuration
sudo update-grub          # Debian/Ubuntu
sudo grub2-mkconfig -o /boot/grub2/grub.cfg  # RHEL/CentOS

# Install GRUB to disk
sudo grub-install /dev/sda
# or for UEFI
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi

# If GRUB is broken, boot from live USB and reinstall
sudo mount /dev/sda1 /mnt          # root partition
sudo mount /dev/sda2 /mnt/boot     # boot partition (if separate)
for i in dev dev/pts proc sys run; do
    sudo mount --bind /$i /mnt/$i
done
sudo chroot /mnt
update-grub
grub-install /dev/sda
exit
```

### Viewing Boot Messages

```bash
# Messages from current boot
dmesg | head -50

# Using journalctl
journalctl -b                          # Current boot
journalctl -b -1                       # Previous boot
journalctl --list-boots                # List all recorded boots

# Kernel version at boot
uname -a
cat /proc/version
```

## See Also

- `man grub` — GRUB bootloader documentation
- `man grub-install` — Install GRUB
- `man update-grub` — Update GRUB configuration
- `man initramfs` — Initial RAM filesystem
- Chapter 01: [System Overview](../01-system-overview/)
