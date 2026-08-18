# initramfs

The initial ramdisk (initramfs) is a temporary root filesystem loaded into memory by the kernel. This chapter covers why it exists, how it works, and how to manage it.

## What is initramfs?

```
┌─────────────────────────────────────────────────────────┐
│                    INITRAMFS                             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  A compressed archive (cpio format) containing:         │
│  • Minimal set of userspace utilities                  │
│  • Kernel modules needed for boot                      │
│  • Scripts for root filesystem setup                   │
│                                                         │
│  Loaded by bootloader → decompressed by kernel →        │
│  executed as /init → mounts real root →                 │
│  pivots to real root → exec /sbin/init                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Why is initramfs Needed?

The kernel may not have built-in drivers for:
- The root filesystem (ext4, xfs, btrfs)
- Storage controllers (NVMe, SCSI, RAID)
- LVM logical volumes
- Software/hardware RAID
- Encrypted filesystems (LUKS)
- Network filesystems (NFS, iSCSI)

### Without initramfs

```
Kernel boots
    │
    ├─▶ Trying to mount root...
    │
    ├─▶ ERROR: No driver for NVMe controller
    │   ERROR: No driver for ext4 filesystem
    │
    └─▶ Kernel panic: Unable to mount root fs
```

### With initramfs

```
Kernel boots
    │
    ├─▶ Decompresses initramfs to RAM
    │
    ├─▶ Executes /init (in initramfs)
    │       │
    │       ├─▶ Loads nvme kernel module
    │       ├─▶ Loads ext4 kernel module
    │       ├─▶ Assembles LVM volumes
    │       ├─▶ Opens LUKS encryption
    │       ├─▶ Mounts root filesystem
    │       └─▶ pivot_root → switch to real root
    │
    └─▶ Kernel mounts real root → exec /sbin/init
```

## initramfs vs initrd

| Feature | initrd (old) | initramfs (current) |
|---------|-------------|---------------------|
| Format | Block device image | cpio archive |
| Mounting | Mounted as block device | Unpacked to RAM |
| Size | Fixed (padded) | Compressed (efficient) |
| Complexity | Higher | Lower |
| Current usage | Deprecated | Standard |

## initramfs Contents

### Typical Structure

```
/init                    ← Main script (executed by kernel)
/bin/                    ← Busybox or kexec tools
/sbin/                   ← Modprobe, switch_root, lvm, cryptsetup
/lib/                    ← Kernel modules
/lib/modules/            ← Module tree
/etc/                    ← Configuration files
/etc/fstab               ← Filesystem table
/etc/modules             ← Modules to load
/dev/                    ← Device nodes
/proc/                   ← Proc filesystem (mounted by /init)
/sys/                    ← Sysfs (mounted by /init)
/run/                    ← Runtime directory
/usr/                    ← Userspace binaries (sometimes)
```

### Key Files in initramfs

| File | Purpose |
|------|---------|
| `/init` | Main initialization script |
| `/sbin/init` | → Points to real /sbin/init |
| `/etc/fstab` | Filesystem configuration |
| `/etc/modules` | Modules to load at boot |
| `/etc/crypttab` | Encrypted device configuration |
| `/lib/modules/*/kernel/` | Kernel modules |

## initramfs Generators

### Comparison

| Generator | Distribution | Config File | Module System |
|-----------|-------------|-------------|---------------|
| dracut | RHEL, Fedora, SUSE | /etc/dracut.conf.d/ | Modular |
| mkinitramfs | Debian, Ubuntu | /etc/initramfs-tools/ | Hook-based |
| mkinitcpio | Arch Linux, Manjaro | /etc/mkinitcpio.conf | Hook-based |
| busybox-based | Custom/embedded | Custom scripts | Minimal |

### dracut (RHEL/Fedora)

```bash
# Generate initramfs
sudo dracut --force

# Regenerate for specific kernel
sudo dracut --force /boot/initramfs-$(uname -r).img $(uname -r)

# Include specific modules
sudo dracut --add "lvm crypt" --force

# List modules
dracut --list-modules

# Verbose output
sudo dracut -v --force
```

**Configuration:** `/etc/dracut.conf.d/`

```bash
# /etc/dracut.conf.d/custom.conf
add_dracutmodules+=" lvm crypt nfs "
omit_dracutmodules+=" plymouth "
compress="zstd"
hostonly="yes"
```

### mkinitramfs (Debian/Ubuntu)

```bash
# Generate initramfs
sudo update-initramfs -u

# Generate for all installed kernels
sudo update-initramfs -u -k all

# Create new initramfs
sudo update-initramfs -c

# Show verbose output
sudo update-initramfs -v -u
```

**Configuration:** `/etc/initramfs-tools/`

```bash
# /etc/initramfs-tools/initramfs.conf
MODULES=most          # most, dep, or busybox
BUSYBOX=auto          # auto, y, or n
COMPRESS=gzip         # gzip, xz, zstd, lz4
DEVICE=
NFSROOT=auto
```

**Hooks:** `/etc/initramfs-tools/hooks/` and `/etc/initramfs-tools/scripts/`

### mkinitcpio (Arch Linux)

```bash
# Generate initramfs
sudo mkinitcpio -P

# Generate for specific kernel
sudo mkinitcpio -p linux

# Generate with specific presets
sudo mkinitcpio -p linux-hardened
```

**Configuration:** `/etc/mkinitcpio.conf`

```bash
# /etc/mkinitcpio.conf
MODULES=(ext4 vfat)
BINARIES=(/usr/bin/btrfs)
FILES=()
HOOKS=(base udev autodetect modconf block filesystems keyboard fsck)

# Compress with zstd
COMPRESSION="zstd"
```

## dracut Modules

### Module List

| Module | Purpose |
|--------|---------|
| `base` | Basic initramfs functionality |
| `systemd` | Systemd-based initramfs |
| `lvm` | LVM volume management |
| `crypt` | LUKS encryption support |
| `iscsi` | iSCSI boot support |
| `nfs` | NFS root filesystem |
| `cifs` | CIFS/SMB root filesystem |
| `mdraid` | Software RAID assembly |
| `plymouth` | Boot splash screen |
| `network` | Network configuration |
| `dm` | Device mapper support |
| `kernel-modules` | Include common modules |
| `kernel-modules-extra` | Include extra modules |

### Module Selection

```bash
# List available modules
dracut --list-modules

# Add specific modules
sudo dracut --add "lvm crypt mdraid" --force

# Remove modules
sudo dracut --omit "plymouth" --force

# Host-only mode (only what this system needs)
sudo dracut --hostonly --force

# Include firmware
sudo dracut --firmware --force
```

## Switching to Real Root

### pivot_root Process

```
┌─────────────────────────────────────────────────────────┐
│  Switching Root Process                                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. /init runs (in initramfs)                          │
│         │                                               │
│         ├─▶ Mount /proc, /sys, /dev                    │
│         ├─▶ Load kernel modules                        │
│         ├─▶ Assemble RAID / LVM / LUKS                 │
│         ├─▶ Detect root device                         │
│         │                                               │
│         ▼                                               │
│  2. Mount real root filesystem                         │
│         │    mount /dev/mapper/vg0-root /mnt           │
│         │                                               │
│         ▼                                               │
│  3. Move initramfs mounts to /mnt                     │
│         │    mount --move /dev /mnt/dev                │
│         │    mount --move /proc /mnt/proc              │
│         │    mount --move /sys /mnt/sys                │
│         │                                               │
│         ▼                                               │
│  4. pivot_root /mnt /mnt/initramfs                    │
│         │    (real root becomes /, initramfs becomes   │
│         │     /initramfs)                              │
│         │                                               │
│         ▼                                               │
│  5. Unmount /initramfs                                │
│         │    umount -l /initramfs                      │
│         │                                               │
│         ▼                                               │
│  6. exec /sbin/init                                   │
│         └─▶ systemd / sysvinit / other init           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### pivot_root vs chroot

| Feature | pivot_root | chroot |
|---------|-----------|--------|
| Changes root? | Yes | Yes |
| Old root accessible? | Yes (as subdirectory) | No (trapped in new root) |
| Used in initramfs? | Yes | No |
| Permanent? | Yes (for boot) | No |

### /init Script (simplified)

```bash
#!/bin/sh
# initramfs /init (simplified)

# Mount virtual filesystems
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev

# Load modules
modprobe nvme
modprobe ext4

# Wait for devices
udevadm settle

# Activate LVM
lvm vgchange -ay

# Open LUKS
cryptsetup open /dev/sda2 root

# Mount root
mount /dev/mapper/vg0-root /mnt

# Switch root
exec switch_root /mnt /sbin/init
```

## Building Custom initramfs

### Manual Creation

```bash
# Create directory structure
mkdir -p initramfs/{bin,sbin,etc,lib,proc,sys,dev}

# Add busybox
cp /usr/bin/busybox initramfs/bin/
cd initramfs/bin
for cmd in sh mount umount pivot_root switch_root; do
    ln -s busybox $cmd
done

# Create /init
cat > initramfs/init << 'EOF'
#!/bin/sh
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev

exec /sbin/switch_root /mnt /sbin/init
EOF

chmod +x initramfs/init

# Create archive
cd initramfs
find . -print0 | cpio --null -ov --format=newc | gzip -9 > /boot/custom-initramfs.img
```

### Using dracut for Custom initramfs

```bash
# Create custom initramfs with specific modules
sudo dracut --force \
    --add "lvm crypt" \
    --omit "plymouth" \
    --hostonly \
    /boot/custom-initramfs.img

# Or modify existing initramfs
sudo dracut --force \
    --include /path/to/custom-script /etc/init.d/custom \
    --add "custom" \
    /boot/initramfs-custom.img
```

## Debugging initramfs

### Boot to initramfs Shell

```bash
# At GRUB menu, edit entry and add:
rd.break
# or
break=premount
```

### Inside initramfs Shell

```bash
# Check modules
lsmod

# Load missing module
modprobe nvme

# Check devices
lsblk

# Check LVM
lvm vgdisplay
lvm lvs

# Check encrypted devices
cryptsetup status

# Manually mount root
mount /dev/sda2 /mnt

# Continue boot
exit
```

### Dracut Debug Mode

```bash
# Generate debug initramfs
sudo dracut --force --debug --verbose

# Or add debug to kernel command line
rd.shell rd.debug
```

### Checking initramfs Contents

```bash
# List contents
lsinitramfs /boot/initrd.img-$(uname -r) | head -50

# Extract initramfs
mkdir /tmp/initramfs
cd /tmp/initramfs
/usr/lib/dracut/skipcpio /boot/initrd.img-$(uname -r) | \
    zcat | cpio -idmv --no-absolute-filenames

# Check for specific module
lsinitramfs /boot/initrd.img-$(uname -r) | grep nvme
```

## Common initramfs Issues

| Problem | Symptom | Fix |
|---------|---------|-----|
| Missing root driver | "Unable to mount root fs" | Rebuild with correct module |
| Missing LUKS module | Cannot unlock encrypted root | Add `crypt` module |
| Missing LVM module | Cannot find logical volume | Add `lvm` module |
| Corrupt initramfs | "Failed to execute /init" | Rebuild from live USB |
| Wrong root device | Kernel panic | Check `root=` parameter |

## Rebuilding initramfs from Live USB

```bash
# Boot from live USB
sudo mount /dev/sda2 /mnt           # Root partition
sudo mount /dev/sda1 /mnt/boot/efi  # EFI partition (UEFI)
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys

sudo chroot /mnt

# Rebuild initramfs
# For Debian/Ubuntu:
sudo update-initramfs -u

# For RHEL/Fedora:
sudo dracut --force --regenerate-all

# Exit and reboot
exit
sudo umount -R /mnt
sudo reboot
```

## Next Steps

After initramfs mounts the real root filesystem, the kernel executes the first userspace process — covered in [PID 1](07-pid-1.md).

## See Also

- [Linux Kernel Loading](05-linux-kernel-loading.md) — How the kernel loads
- [PID 1](07-pid-1.md) — What initramfs hands off to
- [GRUB](04-grub.md) — Kernel command line parameters
- [Complete Boot Workflow](08-boot-workflow.md) — End-to-end timeline
