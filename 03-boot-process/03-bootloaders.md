# Bootloaders

A bootloader is the bridge between firmware and the operating system kernel. This chapter covers what bootloaders do, their types, and common implementations.

## What Does a Bootloader Do?

```
┌─────────────────────────────────────────────────────────┐
│                    BOOTLOADER                           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. Load kernel image into memory                      │
│  2. Load initial ramdisk (initramfs)                   │
│  3. Pass kernel command-line parameters                │
│  4. Transfer control to kernel                         │
│                                                         │
│  Optional:                                              │
│  • Provide boot menu for OS selection                  │
│  • Support multiple kernels / recovery modes           │
│  • Verify kernel signature (Secure Boot)              │
│  • Support network boot (PXE/TFTP)                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## BIOS vs UEFI Boot Process

### BIOS (Legacy) Boot

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  BIOS        │     │  MBR         │     │  Bootloader  │
│  INT 19h     │────▶│  (446 bytes) │────▶│  in memory   │
│              │     │  Stage 1     │     │  Stage 1.5   │
│  Reads first │     │              │     │  Stage 2     │
│  sector of   │     │  Jumps to    │     │              │
│  boot disk   │     │  bootloader  │     │  Loads       │
└──────────────┘     └──────────────┘     │  kernel      │
                                          └──────────────┘
```

### UEFI Boot

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  UEFI        │     │  EFI         │     │  Bootloader  │
│  Firmware    │────▶│  System      │────▶│  (*.efi)     │
│              │     │  Partition   │     │              │
│  Reads EFI   │     │  (FAT32)     │     │  Full        │
│  variables   │     │              │     │  featured    │
│  for boot    │     │  Contains    │     │  application │
│  entry       │     │  EFI apps    │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
```

## MBR Structure (BIOS)

```
┌─────────────────────────────────────────────┐
│  Master Boot Record (Sector 0, 512 bytes)   │
├─────────────┬───────────────────┬───────────┤
│  Bootstrap  │  Partition Table  │  Signature│
│  Code       │  (64 bytes)       │  0x55AA   │
│  (446 bytes)│                   │  (2 bytes)│
├─────────────┴───────────────────┴───────────┤
│  Byte 0-445:   Bootloader code              │
│  Byte 446-509: Partition entries (4x16)     │
│  Byte 510-511: Boot signature (0x55AA)      │
└─────────────────────────────────────────────┘
```

### Partition Entry Format (16 bytes each)

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 1 | Boot Flag | 0x80 = active, 0x00 = inactive |
| 1-3 | 3 | CHS Address | First sector (CHS format) |
| 4 | 1 | Partition Type | 0x83 = Linux, 0x82 = swap |
| 5-7 | 3 | CHS Address | Last sector (CHS format) |
| 8-11 | 4 | LBA Address | First sector (LBA) |
| 12-15 | 4 | Sector Count | Total sectors |

## Bootloader Stages

### Multi-Stage Bootloaders (BIOS)

```
Stage 1 (MBR)
│  446 bytes
│  • Loaded by BIOS
│  • Cannot access filesystem
│  • Jumps to Stage 1.5
│
├──▶ Stage 1.5 (Post-MBR gap, ~1MB)
│    │  Embedded in space between MBR and first partition
│    │  • Contains minimal filesystem drivers
│    │  • Can read /boot/grub directory
│    │  • Loads Stage 2
│    │
│    └──▶ Stage 2 (/boot/grub/)
│         │  Full bootloader
│         │  • Boot menu
│         │  • Kernel loading
│         │  • Command-line editing
│         │
│         └──▶ Linux Kernel
```

### UEFI Boot (Single Stage)

```
UEFI Firmware
│  Loads EFI binary directly from ESP
│
└──▶ EFI Application (e.g., grubx64.efi)
     │  Single executable
     │  • Full filesystem access via EFI protocols
     │  • Boot menu
     │  • Kernel loading
     │
     └──▶ Linux Kernel
```

## Chainloading

Chainloading allows one bootloader to invoke another, useful for multi-boot systems.

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  GRUB        │────▶│  Windows     │────▶│  Windows     │
│  (Primary)   │     │  Boot        │     │  Kernel      │
│              │     │  Manager     │     │              │
│  Menu entry: │     │  (bootmgfw)  │     │  winload.exe │
│  "Windows"   │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
```

### BIOS Chainloading

```bash
# GRUB menu entry for Windows (BIOS)
menuentry "Windows 10" {
    insmod part_msdos
    insmod ntfs
    set root='(hd0,msdos1)'
    chainloader +1
}
```

### UEFI Chainloading

```bash
# GRUB menu entry for Windows (UEFI)
menuentry "Windows 10" {
    insmod part_gpt
    insmod fat
    insmod chain
    set root='(hd0,gpt1)'
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}
```

## Common Bootloaders

### Comparison

| Bootloader | BIOS Support | UEFI Support | Configuration | Notes |
|-----------|-------------|-------------|---------------|-------|
| GRUB 2 | Yes | Yes | grub.cfg | Most common Linux bootloader |
| systemd-boot | No | Yes | loader.conf | Simple, fast, systemd-integrated |
| LILO | Yes | No | lilo.conf | Legacy, rarely used |
| Syslinux | Yes | No | syslinux.cfg | Lightweight, USB/disk boot |
| rEFInd | No | Yes | refind.conf | Auto-detects OSes |
| BURG | Yes | No | burg.cfg | GRUB fork, themed menus |
| ZFSBootMenu | Yes | Yes | Native ZFS | ZFS-aware booting |

### GRUB 2

The most widely used Linux bootloader.

```bash
# Install GRUB (BIOS)
sudo grub-install /dev/sda

# Install GRUB (UEFI)
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi

# Update configuration
sudo update-grub        # Debian/Ubuntu
sudo grub2-mkconfig -o /boot/grub2/grub.cfg   # RHEL/Fedora
```

**Pros:** Feature-rich, supports nearly every filesystem and OS
**Cons:** Complex configuration, slower boot

### systemd-boot (sd-boot)

A simple, lightweight bootloader included with systemd.

```bash
# Install systemd-boot
sudo bootctl install

# Configuration directory
/etc/loader/entries/
```

**Configuration example:**
```
# /etc/loader/entries/arch.conf
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=UUID=xxxx-xxxx rw
```

**Pros:** Simple configuration, fast boot, integrated with systemd
**Cons:** UEFI only, fewer features than GRUB

### Syslinux

A lightweight bootloader for BIOS systems.

```bash
# Install syslinux
sudo syslinux --install /dev/sda1
sudo dd if=/usr/lib/syslinux/bios/mbr.bin of=/dev/sda
```

**Configuration:**
```
# /boot/syslinux/syslinux.cfg
DEFAULT linux
PROMPT 1
TIMEOUT 50

LABEL linux
    LINUX /vmlinuz-linux
    INITRD /initramfs-linux.img
    APPEND root=UUID=xxxx-xxxx rw
```

**Pros:** Simple, fast, good for USB boot
**Cons:** BIOS only, limited features

### LILO

The original Linux bootloader, now largely replaced by GRUB.

```bash
# Configure and install
sudo lilo
```

**Configuration:**
```
# /etc/lilo.conf
boot=/dev/sda
prompt
timeout=50
default=Linux

image=/boot/vmlinuz-linux
    label=Linux
    root=/dev/sda1
    read-only
```

**Pros:** Historically important
**Cons:** No longer maintained, limited UEFI support

## Multiboot

Multiboot standard allows a single bootloader to load any compliant OS kernel.

### Multiboot Specification

```
┌─────────────────────────────────────────────────┐
│  Multiboot Header (in kernel image)             │
├─────────────────────────────────────────────────┤
│  Magic:    0x1BADB002                           │
│  Flags:    Feature request bitmask              │
│  Checksum: -(magic + flags) mod 2^32           │
├─────────────────────────────────────────────────┤
│  Optional fields (if flags set):                │
│  • Memory info                                  │
│  • A.out header                                 │
│  • ELF header                                   │
│  • Boot drive number                            │
│  • Command line                                 │
└─────────────────────────────────────────────────┘
```

### GRUB Multiboot Entry

```bash
# Load a Multiboot-compliant kernel
menuentry "Custom OS" {
    multiboot /boot/custom-kernel
    module /boot/custom-initrd
}
```

## Network Boot (PXE)

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │────▶│  DHCP    │────▶│  TFTP    │────▶│  Kernel  │
│  (PXE)   │     │  Server  │     │  Server  │     │  Booted  │
│          │     │          │     │          │     │          │
│  Sends   │     │ Returns  │     │ Serves   │     │          │
│  DHCP    │     │ IP +     │     │ NBP file │     │          │
│  discover│     │ bootfile │     │          │     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
```

### PXE Boot Sequence

1. Client sends DHCP Discover with PXE options
2. DHCP Server responds with IP and boot file path (`pxelinux.0`)
3. Client downloads boot file via TFTP
4. Boot file loads kernel and initramfs
5. System boots normally

## Boot Menu

Most bootloaders provide a menu for selecting boot options:

```
┌─────────────────────────────────────────────────────────┐
│  GRUB 2 Boot Menu                                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Ubuntu                                                │
│  Ubuntu (recovery mode)                                 │
│  Advanced options for Ubuntu                            │
│  Windows 10 (on /dev/sda2)                             │
│  UEFI Firmware Settings                                 │
│                                                         │
│  Use the ↑ and ↓ keys to select which entry is         │
│  highlighted. Press enter to boot the selected OS,      │
│  'e' to edit the commands before booting, or 'c' for   │
│  a command-line.                                        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Next Steps

For detailed GRUB configuration, see [GRUB](04-grub.md). For how the bootloader loads the kernel, see [Linux Kernel Loading](05-linux-kernel-loading.md).

## See Also

- [Firmware Initialization](02-firmware-initialization.md) — What hands off to the bootloader
- [GRUB](04-grub.md) — GRUB-specific configuration
- [Linux Kernel Loading](05-linux-kernel-loading.md) — What the bootloader hands off to
- [Complete Boot Workflow](08-boot-workflow.md) — End-to-end timeline
