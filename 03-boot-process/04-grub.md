# GRUB

GRUB (GRand Unified Bootloader) is the most widely used bootloader for Linux systems. This chapter covers GRUB Legacy vs GRUB 2, configuration, and management.

## GRUB Legacy vs GRUB 2

| Feature | GRUB Legacy (0.9x) | GRUB 2 (1.9x+) |
|---------|--------------------|-----------------| 
| Config format | menu.lst / grub.conf | grub.cfg (generated) |
| Scripting | Minimal | Full bash-like scripting |
| Filesystems | Limited | ext2/3/4, xfs, btrfs, zfs, etc. |
| Partitions | MBR only | MBR + GPT |
| Themes | No | Yes |
| Resize partition | No | Yes |
| LVM/RAID | Limited | Full support |
| Current status | Deprecated | Actively maintained |

## GRUB 2 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    GRUB 2 ARCHITECTURE                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐│
│  │  grub-install│    │  grub-      │    │  grub-      ││
│  │             │    │  mkconfig   │    │  setup      ││
│  │  Installs   │    │  Generates  │    │  Installs   ││
│  │  GRUB to    │    │  grub.cfg   │    │  boot       ││
│  │  disk/MBR   │    │  from       │    │  records    ││
│  │             │    │  templates  │    │             ││
│  └─────────────┘    └─────────────┘    └─────────────┘│
│         │                 │                 │          │
│         ▼                 ▼                 ▼          │
│  ┌─────────────────────────────────────────────────┐   │
│  │                  GRUB Core Image                 │   │
│  │  • Stage 1.5 (post-MBR gap or EFI binary)      │   │
│  │  • Filesystem drivers                          │   │
│  │  • Command interpreter                          │   │
│  │  • Boot menu                                    │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Configuration Files

### File Hierarchy

```
/etc/default/grub              ← User-editable defaults
        │
        ▼
/etc/grub.d/                   ← Scripts that generate grub.cfg
├── 00_header                  ← Sets defaults from /etc/default/grub
├── 10_linux                   ← Detects installed Linux kernels
├── 20_linux_xen               ← Xen hypervisor entries
├── 30_os-prober               ← Detects other OSes (Windows, etc.)
├── 40_custom                  ← User custom entries
└── 41_custom                  ← User custom entries (additional)
        │
        ▼
/boot/grub/grub.cfg            ← Generated (DO NOT EDIT DIRECTLY)
```

### /etc/default/grub

```bash
# /etc/default/grub

# GRUB boot menu timeout (seconds)
GRUB_TIMEOUT=5

# Hidden menu (set to empty string for visible menu)
GRUB_TIMEOUT_STYLE=menu

# Default boot entry
GRUB_DEFAULT=0

# Kernel command-line options passed to all entries
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

# Kernel command-line options for recovery mode
GRUB_CMDLINE_LINUX=""

# Enable/disable os-prober (multi-boot detection)
GRUB_DISABLE_OS_PROBER=false

# Console output settings
GRUB_TERMINAL="console"
# GRUB_TERMINAL_INPUT="console"
# GRUB_TERMINAL_OUTPUT="gfxterm"

# GRUB theme
GRUB_THEME="/boot/grub/themes/deepin/theme.txt"

# Generate Recovery mode menu entries
GRUB_DISABLE_RECOVERY=false

# Quiet boot (suppress kernel messages)
# GRUB_CMDLINE_LINUX_DEFAULT="quiet"
```

### /boot/grub/grub.cfg Structure

```bash
# /boot/grub/grub.cfg — AUTO-GENERATED, DO NOT EDIT

# Set root partition
set root='(hd0,gpt2)'

# Load modules
insmod part_gpt
insmod ext2
insmod gzio

# Boot menu timeout
set timeout=5

# Set default menu entry
set default=0

# Menu entry for Ubuntu
menuentry 'Ubuntu' --class ubuntu --class gnu-linux --class gnu --class os {
    linux /boot/vmlinuz-5.15.0-48-generic root=UUID=xxxx-xxxx ro quiet splash
    initrd /boot/initrd.img-5.15.0-48-generic
}

# Recovery mode entry
menuentry 'Ubuntu, with Linux 5.15.0-48-generic (recovery mode)' --class ubuntu --class gnu-linux --class gnu --class os {
    linux /boot/vmlinuz-5.15.0-48-generic root=UUID=xxxx-xxxx ro recovery nomodeset
    initrd /boot/initrd.img-5.15.0-48-generic
}

# Windows entry (if os-prober enabled)
menuentry 'Windows 10' --class windows --class os {
    insmod part_gpt
    insmod fat
    set root='(hd0,gpt1)'
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}
```

### Key grub.cfg Directives

| Directive | Description |
|-----------|-------------|
| `set root='(hd0,gpt2)'` | Set boot partition |
| `linux /path/to/vmlinuz` | Load kernel with parameters |
| `initrd /path/to/initrd.img` | Load initial ramdisk |
| `insmod module` | Load a GRUB module |
| `set timeout=N` | Menu timeout in seconds |
| `set default=N` | Default menu entry (0-indexed) |
| `menuentry "Name" {}` | Define a boot entry |
| `search --fs-uuid --set root XXXX` | Find partition by UUID |

## GRUB Installation

### BIOS Installation

```bash
# Install GRUB to MBR of first disk
sudo grub-install /dev/sda

# Install with specific options
sudo grub-install --target=i386-pc \
    --boot-directory=/boot \
    --recheck \
    /dev/sda

# Verify installation
sudo grub-install --verify /dev/sda
```

### UEFI Installation

```bash
# Install GRUB for UEFI
sudo grub-install --target=x86_64-efi \
    --efi-directory=/boot/efi \
    --bootloader-id=GRUB \
    --recheck

# Install with Secure Boot support
sudo grub-install --target=x86_64-efi \
    --efi-directory=/boot/efi \
    --bootloader-id=GRUB \
    --uefi-secure-boot
```

### What grub-install Does

```
grub-install /dev/sda
    │
    ├─▶ Copies GRUB core image to post-MBR gap (BIOS)
    │   or EFI binary to ESP (UEFI)
    │
    ├─▶ Embeds Stage 1.5 in post-MBR gap
    │
    ├─▶ Installs GRUB modules to /boot/grub/
    │
    └─▶ Updates MBR (BIOS) or EFI variables (UEFI)
```

## Updating GRUB Configuration

### Debian/Ubuntu

```bash
# Regenerate /boot/grub/grub.cfg
sudo update-grub

# Equivalent to:
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### RHEL/Fedora

```bash
# Regenerate /boot/grub2/grub.cfg
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# For UEFI systems
sudo grub2-mkconfig -o /boot/efi/EFI/fedora/grub.cfg
```

### What update-grub Does

```
update-grub
    │
    ├─▶ Runs scripts in /etc/grub.d/
    │
    ├─▶ 00_header — Reads /etc/default/grub
    │
    ├─▶ 10_linux — Scans /boot for installed kernels
    │       └─ Creates menu entries for each kernel
    │
    ├─▶ 30_os-prober — Detects other operating systems
    │       └─ Creates entries for Windows, other Linux, etc.
    │
    └─▶ Output → /boot/grub/grub.cfg
```

## GRUB Menu

### Boot Menu

```
┌─────────────────────────────────────────────────────────┐
│  GNU GRUB  version 2.06                                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  *Ubuntu                                                │
│   Ubuntu, with Linux 5.15.0-48-generic                 │
│   Ubuntu, with Linux 5.15.0-48-generic (recovery mode) │
│   Ubuntu, with Linux 5.15.0-46-generic                 │
│   Windows 10 (on /dev/sda1)                            │
│                                                         │
│                                                         │
│  Use the ↑ and ↓ keys to select which entry is         │
│  highlighted. Press enter to boot the selected OS,      │
│  'e' to edit the commands before booting, or 'c' for   │
│  a command-line.                                        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### GRUB Menu Key Bindings

| Key | Action |
|-----|--------|
| ↑/↓ | Navigate menu entries |
| Enter | Boot selected entry |
| `e` | Edit boot commands before booting |
| `c` | Enter GRUB command line |
| `o` | Add new entry in command line |
| `d` | Remove entry in command line |
| `Esc` | Return to menu from command line |
| `Ctrl+c` | Enter command line |
| `Ctrl+x` | Boot with edited commands |

### Editing Boot Commands

```
menuentry 'Ubuntu' --class ubuntu --class gnu-linux --class gnu --class os {
    set gfxpayload=keep
    linux /boot/vmlinuz-5.15.0-48-generic root=UUID=xxxx-xxxx ro quiet splash
    initrd /boot/initrd.img-5.15.0-48-generic
}
```

**Common edits:**

| Edit | Purpose |
|------|---------|
| Remove `quiet splash` | Show kernel boot messages |
| Add `nomodeset` | Disable kernel mode setting (GPU issues) |
| Add `single` or `1` | Boot to single-user/rescue mode |
| Add `init=/bin/bash` | Boot to emergency shell |

## Recovery Mode

GRUB automatically creates recovery mode entries for installed kernels.

### Recovery Entry Structure

```bash
menuentry 'Ubuntu, with Linux 5.15.0-48-generic (recovery mode)' {
    linux /boot/vmlinuz-5.15.0-48-generic root=UUID=xxxx-xxxx ro recovery nomodeset
    initrd /boot/initrd.img-5.15.0-48-generic
}
```

### Recovery Mode Menu

```
┌─────────────────────────────────────────────────────────┐
│  Recovery Mode Menu                                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  clean       - Try to free up space on disks           │
│  dpkg        - Repair broken packages                  │
│  fsck        - Check all file systems                  │
│  failsafe    - Run in failsafe graphical mode          │
│  firewire    - Kill Firewire drivers                   │
│  fsck        - Check file systems                      │
│  grub        - Update GRUB boot loader                 │
│  memtest     - Run memtest                             │
│  network     - Enable networking                       │
│  openssh     - Install openssh server                  │
│  root        - Drop to root shell prompt               │
│  systemd     - Boot into systemd target                │
│  syslog      - Review system logs                      │
│  xfix        - Restore X configuration                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## GRUB Command Line

Access with `c` from the GRUB menu.

### Useful Commands

```bash
# List available partitions
ls

# List files in a partition
ls (hd0,gpt2)/boot/

# Set root partition
set root=(hd0,gpt2)

# Load a kernel manually
linux /boot/vmlinuz-5.15.0-48-generic root=/dev/sda2 ro

# Load initrd
initrd /boot/initrd.img-5.15.0-48-generic

# Boot
boot

# Search by UUID
search --fs-uuid --set root xxxx-xxxx-xxxx-xxxx

# Display variables
set
insmod ls
```

### GRUB Shell vs Linux Shell

| Feature | GRUB Shell | Linux Shell |
|---------|-----------|-------------|
| Accessed via | `c` key in GRUB menu | Terminal after boot |
| Filesystem access | Limited (GRUB modules) | Full |
| Kernel loaded? | No | Yes |
| Purpose | Debugging, manual boot | Normal operation |

## Common Problems and Fixes

### GRUB Rescue Mode

```
error: unknown filesystem
grub rescue>
```

**Causes:** GRUB cannot find its configuration file
**Fix:**

```bash
# From GRUB rescue shell
set root=(hd0,gpt2)
set prefix=(hd0,gpt2)/boot/grub
insmod normal
normal
```

### GRUB Not Installed

```bash
# Boot from live USB, then:
sudo mount /dev/sda2 /mnt          # Root partition
sudo mount /dev/sda1 /mnt/boot/efi # EFI partition (UEFI only)
sudo grub-install --root-directory=/mnt /dev/sda
sudo update-grub --root-directory=/mnt
```

### Broken GRUB After Windows Update

Windows can overwrite the EFI boot entry:

```bash
# Boot from live USB
efibootmgr -v                           # Check boot order
sudo efibootmgr -o 0001,0002            # Fix boot order
# OR
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --removable
```

## Managing GRUB with efibootmgr

```bash
# List boot entries
efibootmgr -v

# Example output:
Boot0001* ubuntu    HD(1,GPT,abc123,0x800,0x100000)/EFI/ubuntu/shimx64.efi
Boot0002* Windows   HD(2,GPT,def456,0x80000,0x100000)/EFI/Microsoft/Boot/bootmgfw.efi

# Change boot order
sudo efibootmgr -o 0001,0002

# Set next boot (one-time)
sudo efibootmgr -n 0002

# Delete boot entry
sudo efibootmgr -b 0002 -B

# Create boot entry
sudo efibootmgr -c -d /dev/sda -p 1 -L "MyLinux" -l '\EFI\mylinux\grubx64.efi'
```

## Next Steps

With GRUB configured, the next step is kernel loading — covered in [Linux Kernel Loading](05-linux-kernel-loading.md).

## See Also

- [Bootloaders](03-bootloaders.md) — Overview of all bootloaders
- [Linux Kernel Loading](05-linux-kernel-loading.md) — What GRUB hands off to
- [initramfs](06-initramfs.md) — Initial ramdisk contents
- [Complete Boot Workflow](08-boot-workflow.md) — End-to-end timeline
