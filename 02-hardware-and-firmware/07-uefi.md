# UEFI (Unified Extensible Firmware Interface)

UEFI is the modern firmware interface replacing legacy BIOS. It provides a standardized environment for pre-OS initialization and runtime services, enabling secure boot, GPT partitioning, and faster startup.

## What Is UEFI?

| Property | Details |
|----------|---------|
| Full name | Unified Extensible Firmware Interface |
| Standard | UEFI Specification (uefi.org) |
| Location | Flash ROM on motherboard |
| Modes | 32-bit and 64-bit |
| Boot mode | Protected/long mode (not 16-bit real) |
| Config storage | NVRAM variables (not CMOS battery) |
| First implementation | Intel EFI (1998), standardized as UEFI (2005) |

## UEFI vs BIOS

| Feature | Legacy BIOS | UEFI |
|---------|-------------|------|
| CPU mode | 16-bit real mode | 32/64-bit protected mode |
| Boot device | MBR (first sector) | GPT (partition GUIDs) |
| Max disk size | 2 TB | 8 ZB (2^64 512-byte sectors) |
| Partition limit | 4 primary | 128 (Windows), effectively unlimited (Linux) |
| Boot loader | Fixed sector location | File on EFI System Partition |
| Secure Boot | Not available | Built-in cryptographic verification |
| Network boot | Limited PXE | Standardized HTTP boot, IPv6 |
| Configuration | CMOS battery-backed | NVRAM variables |
| Driver model | Option ROM (16-bit) | UEFI drivers (native) |
| Hardware init | Sequential | Parallel |
| Runtime services | None after boot | ACPI table updates, variable access |
| GUI | Minimal text | Graphical setup available |

## GPT Partition Table

GPT (GUID Partition Table) is the partitioning standard used by UEFI.

### GPT Layout

```
GPT Disk Layout
┌─────────────────────────────────────────────────────┐
│  LBA 0    │ Protective MBR (compatibility)          │
├───────────┼─────────────────────────────────────────┤
│  LBA 1    │ GPT Header                             │
│           │  - Signature "EFI PART"                │
│           │  - Partition table LBA                 │
│           │  - Number of entries                   │
│           │  - Header CRC32                        │
├───────────┼─────────────────────────────────────────┤
│  LBA 2–33 │ Primary Partition Entry Array           │
│           │  (128 entries × 128 bytes each)        │
├───────────┼─────────────────────────────────────────┤
│           │   Partition 1                           │
│           │   Partition 2                           │
│           │   ...                                   │
│           │   Partition 128                         │
├───────────┼─────────────────────────────────────────┤
│  Last LBA │ Backup GPT Header                      │
│  (N-33..N)│  (Mirror of primary header + entries)  │
└───────────┴─────────────────────────────────────────┘
```

### GPT Partition Entry

| Field | Size | Description |
|-------|------|-------------|
| Partition Type GUID | 16 bytes | Identifies partition type |
| Unique Partition GUID | 16 bytes | Unique identifier |
| Starting LBA | 8 bytes | First sector |
| Ending LBA | 8 bytes | Last sector |
| Attributes | 8 bytes | Flags (boot, hidden, etc.) |
| Partition Name | 72 bytes | Human-readable name (UTF-16) |

### Common GPT Partition Type GUIDs

| GUID | Type |
|------|------|
| `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` | EFI System Partition |
| `0FC63DAF-8483-4772-8E79-3D69D8477DE4` | Linux filesystem |
| `0657FD6D-A4AB-43C4-84E5-0933C84B4F4F` | Linux swap |
| `EBD0A0A2-B9E5-4433-87C0-68B6B72699C7` | Microsoft Basic Data |
| `E3C9E316-0B5C-4DB8-817D-F92DF00215AE` | Microsoft Reserved |

```bash
# View GPT partition table
sudo gdisk -l /dev/sda
sudo parted /dev/sda print

# Convert MBR to GPT (WARNING: data loss risk)
sudo sgdisk --mbrtogpt /dev/sdb
```

## EFI System Partition (ESP)

The ESP is a small FAT32 partition required for UEFI booting.

| Property | Details |
|----------|---------|
| Filesystem | FAT32 (required by UEFI spec) |
| Typical size | 100 MB – 1 GB |
| Mount point | Usually `/boot/efi` |
| Contents | Boot loaders, kernel images, EFI shell, firmware updates |
| Partition type GUID | `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` |

### ESP Directory Structure

```
/boot/efi/
├── EFI/
│   ├── BOOT/
│   │   ├── BOOTX64.EFI          # Default boot fallback
│   │   └── BOOTAA64.EFI         # ARM64 default
│   ├── debian/
│   │   └── grubx64.efi          # Distribution-specific
│   ├── ubuntu/
│   │   └── grubx64.efi
│   ├── fedora/
│   │   └── grubx64.efi
│   ├── centos/
│   │   └── grubx64.efi
│   ├── shimx64.efi               # Shim bootloader (Secure Boot)
│   ├── grubx64.efi               # GRUB EFI binary
│   └── linux/
│       └── vmlinuz-6.8.0         # Optional kernel in ESP
└── System/
    └── Current.plist              # Apple/macOS (dual-boot)
```

```bash
# Mount ESP
sudo mount /dev/sda1 /boot/efi

# View ESP contents
ls -la /boot/efi/EFI/

# List EFI boot entries
efibootmgr -v

# Add boot entry
sudo efibootmgr --create --disk /dev/sda --part 1 \
    --loader /EFI/debian/grubx64.efi \
    --label "Debian" --unicode

# Remove boot entry
sudo efibootmgr --delete-bootnum --bootnum 0003
```

## UEFI Boot Process

```
Power On
    │
    ▼
┌──────────────────────────┐
│  1. SEC (Security Phase) │
│  - CPU initialization    │
│  - Cache setup           │
│  - Trust transfer        │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  2. PEI (Pre-EFI Init)   │
│  - Memory discovery      │
│  - CPU/Chipset init      │
│  - Load DXE dispatcher   │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  3. DXE (Driver Exec.)   │
│  - Load UEFI drivers     │
│  - Discover devices      │
│  - Initialize protocols  │
│  - Find boot devices     │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  4. BDS (Boot Selection) │
│  - Process BootOrder     │
│  - Load boot loader      │
│  - Secure Boot verify    │
│  - Start OS loader       │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  5. TSL (OS Loader)      │
│  - Boot loader runs      │
│  - Loads kernel + initrd │
│  - Handoff to OS         │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  6. RT (Runtime)         │
│  - UEFI provides runtime │
│  - ACPI table updates    │
│  - Variable access       │
│  - Timer services        │
└──────────────────────────┘
```

### Boot Selection

```bash
# View boot order
efibootmgr
# BootCurrent: 0002
# BootOrder: 0002,0001,0003
# Boot0001* USB Drive    USB(0x80,0x0)
# Boot0002* debian      HD(1,GPT,uuid,...)/EFI/debian/grubx64.efi
# Boot0003* Windows Boot Manager  HD(2,GPT,uuid,...)/EFI/Microsoft/Boot/bootmgfw.efi

# View detailed entries
efibootmgr -v

# Change boot order
sudo efibootmgr -o 0002,0001,0003

# Set one-time boot override
sudo efibootmgr -n 0001

# Boot from USB temporarily
sudo efibootmgr -n 0001
```

## UEFI Variables

UEFI stores configuration in NVRAM variables accessible at runtime.

### Variable Types

| Variable | Purpose |
|----------|---------|
| `Boot000N` | Boot entries (N = hex number) |
| `BootOrder` | Ordered list of boot entry numbers |
| `BootCurrent` | Which boot entry was used |
| `BootNext` | One-time boot override |
| `PlatformLang` | UI language preference |
| `SecureBoot` | Secure Boot state (0=disabled, 1=enabled) |
| `PK` | Platform Key (owner identity) |
| `KEK` | Key Exchange Key (signature database) |
| `db` | Authorized signatures database |
| `dbx` | Forbidden signatures database |

```bash
# List all UEFI variables
efivar -l

# Read a variable
efivar -p -n BootOrder

# Set a variable (careful!)
sudo efivar -w -n BootOrder -d "0002,0001"

# Delete a boot entry
sudo efivar -w -n Boot0003 -d ""
```

## UEFI Applications and Drivers

### EFI Applications

| Application | Description |
|-------------|-------------|
| `grubx64.efi` | GRUB boot loader |
| `shimx64.efi` | Shim bootloader for Secure Boot |
| `fwupx64.efi` | Firmware update agent |
| `memtest86x64.efi` | Memory testing |
| `shellx64.efi` | UEFI Shell |
| `systemd-bootx64.efi` | systemd-boot loader |

### UEFI Shell Commands

```bash
# Boot into UEFI Shell (from firmware menu)

# List filesystems
map

# Browse files
ls FS0:\EFI\

# Run EFI application
FS0:\EFI\debian\grubx64.efi

# View NVRAM variables
dumpinfo

# Edit variables
set BootOrder = 0002,0001
```

## Firmware Update Methods

| Method | Tool | Description |
|--------|------|-------------|
| UEFI Capsule Update | `fwupd` | Vendor-approved firmware packages |
| Manufacturer tool | Dell, HP, Lenovo utilities | OS-specific update tools |
| Manual flash | `flashrom`, `afuwingi` | Direct ROM programming (risky) |
| UEFI Shell | `flash.nsh` | Manufacturer-provided shell scripts |

```bash
# fwupd (Linux vendor firmware daemon)
sudo fwupdmgr get-updates
sudo fwupdmgr update
sudo fwupdmgr get-devices

# View firmware version
sudo dmidecode -t bios
sudo fwupdmgr get-updates
```

## UEFI Boot Loader Installation

```bash
# GRUB installation for UEFI
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB

# systemd-boot installation
sudo bootctl install

# Refind (alternative boot manager)
sudo refind-install
```

## Compatibility

### BIOS Compatibility in UEFI

- **CSM (Compatibility Support Module)**: Legacy BIOS emulation in UEFI
- Being phased out by Microsoft requirement for Windows 11+
- Disable CSM for pure UEFI + Secure Boot

### Detecting Boot Mode

```bash
# Check current boot mode
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "BIOS"

# systemd-boot status
bootctl status
```

## Common UEFI Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| "No bootable device" | Boot entry missing or wrong | Re-create with `efibootmgr` |
| Secure Boot rejects Linux | Unsigned bootloader | Use shim or sign GRUB (see [08-secure-boot.md](08-secure-boot.md)) |
| Boot entry lost after update | Firmware reset | Re-add entry or reinstall GRUB |
| Dual-boot: Windows overwrites GRUB | Windows Update | Use `efibootmgr` to restore GRUB |
| NVRAM full | Too many boot entries | Delete old entries with `efibootmgr -b XXXX -B` |
| Slow boot | CSM enabled, legacy compat | Disable CSM in firmware settings |

## Related Topics

- [BIOS](06-bios.md) — Legacy firmware interface being replaced
- [Secure Boot](08-secure-boot.md) — Boot verification in UEFI
- [Storage](03-storage.md) — GPT partition table format
- [Device Drivers](05-device-drivers.md) — UEFI driver model
- [CPU](01-cpu.md) — CPU modes used during UEFI boot
