# BIOS (Basic Input/Output System)

BIOS is the legacy firmware interface that initializes hardware and boots the operating system. It has been largely replaced by UEFI on modern systems but remains relevant for legacy hardware and compatibility.

## What Is BIOS?

| Property | Details |
|----------|---------|
| Full name | Basic Input/Output System |
| Location | ROM/EEPROM chip on motherboard |
| Size | Typically 16 KB – 256 KB |
| Purpose | Hardware initialization, POST, boot loading |
| Interface | 16-bit real mode, INT software interrupts |
| Configuration | CMOS settings stored in battery-backed SRAM |
| Standard | IBM PC/AT compatible (de facto) |

## Legacy BIOS Boot Process

```
Power On
    │
    ▼
┌──────────────────────────┐
│  1. CPU Reset             │
│  - CS = 0xFFFF           │
│  - IP = 0x0000           │
│  - First instruction at  │
│    0xFFFF0 (reset vector)│
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  2. BIOS POST            │
│  - Memory test           │
│  - PCI enumeration       │
│  - Device detection      │
│  - Keyboard/Video init   │
│  - Beep codes on errors  │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  3. BIOS Bootstrap       │
│  - Search boot devices   │
│  - Read MBR (first 512B) │
│  - Jump to 0x7C00        │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  4. MBR Boot Loader      │
│  - Stage 1 (GRUB stage1) │
│  - Loads Stage 1.5/2     │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  5. Boot Loader           │
│  - Shows boot menu       │
│  - Loads kernel + initrd │
│  - Passes parameters     │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  6. Linux Kernel         │
│  - Decompresses          │
│  - Detects hardware      │
│  - Mounts rootfs         │
│  - Starts init/systemd   │
└──────────────────────────┘
```

## POST (Power-On Self-Test)

The POST verifies hardware is functional before attempting to boot.

### POST Steps

| Step | Description | Error Indication |
|------|-------------|-----------------|
| CPU test | Verify CPU instructions work | No beep (fatal) |
| Memory test | Check RAM integrity | Beep patterns |
| Video init | Initialize display adapter | Beep patterns |
| PCI scan | Enumerate PCI buses | Beep patterns |
| Keyboard | Check keyboard controller | Error messages |
| Storage | Detect SATA/IDE devices | Error messages |
| USB | Initialize USB controllers | — |
| CMOS check | Verify CMOS settings | "CMOS checksum error" |

### Beep Code Examples

| Pattern | Meaning (typical) |
|---------|-------------------|
| 1 short beep | POST passed |
| 2 short beeps | Parity error |
| 1 long, 2 short | Video error |
| 1 long, 3 short | Video error (alternate) |
| Continuous beeps | RAM or motherboard failure |
| No beep | CPU or power supply failure |

> Beep codes vary by BIOS vendor (AMI, Award, Phoenix). Check manufacturer documentation.

## Interrupt Handlers

BIOS provides software interrupt services (INT) for legacy I/O.

### Key BIOS Interrupts

| INT | AH | Function | Description |
|-----|------|----------|-------------|
| 0x10 | — | Video Services | Set video mode, scroll, write chars |
| 0x13 | 0x02 | Read Sectors | Read disk sectors (CHS) |
| 0x13 | 0x03 | Write Sectors | Write disk sectors (CHS) |
| 0x13 | 0x41 | Get Drive Params | Get disk geometry |
| 0x13 | 0x42 | Extended Read | Read using LBA (EDD) |
| 0x14 | — | Serial I/O | COM port services |
| 0x15 | 0x88 | Memory Size | Get extended memory size |
| 0x15 | 0xE801 | Memory Map | Get memory map (for kernel) |
| 0x16 | — | Keyboard | Read keystroke |
| 0x19 | — | Reboot | Reboot system |
| 0x1A | — | RTC | Real-time clock services |

### Legacy BIOS Call Example

```nasm
; Read disk sector using INT 0x13 (CHS mode)
mov ah, 0x02        ; Read sectors function
mov al, 1           ; Number of sectors to read
mov ch, 0           ; Cylinder number
mov cl, 2           ; Sector number (1-indexed, sector 1 is MBR)
mov dh, 0           ; Head number
mov dl, 0x80        ; Drive number (0x80 = first HDD)
mov bx, 0x7E00      ; Buffer address (ES:BX)
int 0x13            ; Call BIOS
jc disk_error       ; Jump if carry flag set (error)
```

## MBR (Master Boot Record)

The MBR is the first 512 bytes of a disk, used by BIOS-based booting.

```
MBR Layout (512 bytes)
┌──────────────────────────────────────────────────┐
│  Bootstrap Code (446 bytes)                      │
│  ┌────────────────────────────────────────────┐  │
│  │  Boot loader code (GRUB stage1, etc.)      │  │
│  └────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────┤
│  Partition Table Entry 1 (16 bytes)              │
│  ┌─────┬──────┬────────┬─────────┬──────┐       │
│  │Boot │ CHS  │  Type  │   LBA   │ Size │       │
│  └─────┴──────┴────────┴─────────┴──────┘       │
├──────────────────────────────────────────────────┤
│  Partition Table Entry 2 (16 bytes)              │
├──────────────────────────────────────────────────┤
│  Partition Table Entry 3 (16 bytes)              │
├──────────────────────────────────────────────────┤
│  Partition Table Entry 4 (16 bytes)              │
├──────────────────────────────────────────────────┤
│  Boot Signature (2 bytes)                        │
│  0x55AA                                          │
└──────────────────────────────────────────────────┘
```

### Partition Table Entry Format

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 1 | Boot flag | 0x80 = active/bootable, 0x00 = inactive |
| 1 | 3 | CHS | Starting address (Head, Sector, Cylinder) |
| 4 | 1 | Type | Partition type (0x83=Linux, 0x82=swap, 0x07=NTFS) |
| 5 | 3 | CHS | Ending address |
| 8 | 4 | LBA | Starting LBA sector |
| 12 | 4 | Sectors | Total sectors |

## BIOS Settings (CMOS Setup)

### Common BIOS Settings

| Category | Settings |
|----------|----------|
| **Boot Order** | Priority of boot devices (HDD, USB, PXE) |
| **CPU** | Clock multiplier, turbo boost, virtualization (VT-x/AMD-V) |
| **Memory** | XMP profiles, timing, frequency |
| **SATA** | AHCI / IDE / RAID mode |
| **Security** | Supervisor password, boot password |
| **Power** | Wake-on-LAN, power-on after failure |
| **Peripherals** | USB, audio, serial/parallel ports |
| **Virtualization** | Intel VT-x / AMD-V enable/disable |

### Entering BIOS Setup

| BIOS Vendor | Key |
|-------------|-----|
| AMI/Aptio | Del or F2 |
| Award | Del or F1 |
| Phoenix | F2 or F10 |
| Dell | F2 |
| HP | F10 or Esc |
| Lenovo | F1 or F2 |
| ASRock | Del or F2 |
| Gigabyte | Del |
| MSI | Del |

```bash
# Enter BIOS from Linux (requires systemd)
sudo systemctl reboot --firmware-setup

# View BIOS info from Linux
sudo dmidecode -t bios
```

## Limitations of BIOS

| Limitation | Description |
|------------|-------------|
| **16-bit mode** | Runs in real mode, limited to 1 MB addressable |
| **2 TB disk limit** | MBR cannot address beyond 2 TB |
| **4 partition limit** | MBR supports only 4 primary partitions |
| **No network boot** | Limited PXE support without add-on ROMs |
| **No secure boot** | No cryptographic verification of boot code |
| **No standard API** | Vendor-specific extensions and limitations |
| **Slow initialization** | Sequential hardware detection |
| **No GUI** | Text-based setup interface (mostly) |
| **Legacy I/O** | INT-based I/O, limited modern hardware support |
| **No runtime services** | Provides no OS services after boot |

## Transition to UEFI

| Feature | BIOS | UEFI (see [07-uefi.md](07-uefi.md)) |
|---------|------|--------------------------------------|
| Boot mode | 16-bit real mode | 32/64-bit protected mode |
| Boot device | MBR (512 bytes) | GPT (unlimited partitions) |
| Max disk | 2 TB | 8 ZB |
| Partition limit | 4 primary | 128+ |
| Secure boot | No | Yes (see [08-secure-boot.md](08-secure-boot.md)) |
| Network boot | Limited PXE | Standardized HTTP/PXE |
| Boot loader | Fixed location | File system aware |
| Configuration | CMOS battery | NVRAM variables |
| Initialization | Sequential | Parallel, faster |
| Driver model | Option ROMs | UEFI drivers |

### BIOS Compatibility in UEFI

Most UEFI systems include a **Compatibility Support Module (CSM)** or **Legacy Boot** option to boot legacy BIOS-based systems. This is being phased out.

```bash
# Check if system is booted in BIOS or UEFI mode
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "BIOS"

# Check BIOS mode from systemd
bootctl status
```

## Common BIOS Issues and Solutions

| Issue | Solution |
|-------|----------|
| "CMOS checksum error" | Replace CMOS battery (CR2032) |
| "No bootable device" | Check boot order, disk connection |
| "Hardware failure" beep codes | Check component seating, run diagnostics |
| Boot loop | Reset BIOS to defaults (jumper or button) |
| VT-x/AMD-V disabled | Enable in BIOS CPU settings |
| AHCI/RAID mode issues | Set correct SATA mode before OS install |
| XMP not applied | Enable XMP profile for RAM speed |

## Related Topics

- [UEFI](07-uefi.md) — Modern replacement for BIOS
- [Secure Boot](08-secure-boot.md) — Boot verification
- [CPU](01-cpu.md) — CPU modes initialized by firmware
- [Storage](03-storage.md) — MBR partition table and disk layout
- [Device Drivers](05-device-drivers.md) — Option ROM drivers loaded by BIOS
