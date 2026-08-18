# Firmware Initialization

After the CPU fetches its first instruction, firmware initialization begins. This chapter covers POST, hardware detection, and boot device selection in both BIOS and UEFI environments.

## Overview

```
┌─────────────────────────────────────────────────────┐
│                  FIRMWARE INITIALIZATION             │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. CPU Reset Vector Execution                      │
│         │                                           │
│         ▼                                           │
│  2. Power-On Self-Test (POST)                       │
│         │                                           │
│         ▼                                           │
│  3. Hardware Enumeration                            │
│         │                                           │
│         ▼                                           │
│  4. Memory Training                                 │
│         │                                           │
│         ▼                                           │
│  5. Option ROM Execution                            │
│         │                                           │
│         ▼                                           │
│  6. Boot Device Selection                           │
│         │                                           │
│         ▼                                           │
│  7. Hand off to Bootloader                          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## BIOS vs UEFI Comparison

| Feature | BIOS (Legacy) | UEFI |
|---------|--------------|------|
| First Mode | Real Mode (16-bit) | Protected/Long Mode (32/64-bit) |
| Memory Access | 1 MB limit | Full 64-bit address space |
| Partition Table | MBR only | GPT + MBR (compatibility) |
| Boot Protocol | INT 13h | EFI Boot Services |
| Configuration | CMOS/BIOS Setup | EFI Variables + NVRAM |
| Boot Manager | Boot order in CMOS | Boot entries in NVRAM |
| Secure Boot | Not supported | Supported |

## Power-On Self-Test (POST)

POST verifies that hardware components are functional before attempting to boot.

### POST Sequence

```
POST Start
    │
    ├─▶ CPU self-test
    │       └─ Verify internal registers, instruction set
    │
    ├─▶ Chipset initialization
    │       └─ Northbridge/Southbridge or PCH setup
    │
    ├─▶ Memory detection & training
    │       └─ (See: Memory Training section)
    │
    ├─▶ Video initialization
    │       └─ Display BIOS splash or POST messages
    │
    ├─▶ Keyboard controller test
    │       └─ PS/2 controller self-test
    │
    ├─▶ USB controller enumeration
    │       └─ Detect HID devices, mass storage
    │
    ├─▶ Storage device detection
    │       └─ SATA/NVMe controllers probe drives
    │
    ├─▶ PCI/PCIe bus enumeration
    │       └─ Discover devices, assign BARs
    │
    ├─▶ Option ROM execution
    │       └─ Execute ROM on add-in cards
    │
    └─▶ Summary report
            └─ Beep codes or video error messages
```

### POST Error Codes

| Beep Pattern (AMI BIOS) | Meaning |
|-------------------------|---------|
| 1 long, 2 short | Video error |
| 1 long, 3 short | Video memory error |
| Continuous beeping | Memory failure |
| 5 short beeps | CPU error |

**Note:** Most modern motherboards use LED error codes or on-screen messages instead of beep codes.

### POST Progress Indicators

| Method | Description |
|--------|-------------|
| Beep codes | Audio patterns for critical failures |
| LED codes | Two-digit hex display on motherboard |
| On-screen messages | Text displayed during POST |
| BIOS splash screen | Logo hides POST details (press TAB to reveal) |

## Hardware Detection

### PCI/PCIe Enumeration

```
PCI Bus 0
    │
    ├─▶ Device 0: Host Bridge (Northbridge/PCH)
    │
    ├─▶ Device 2: Integrated GPU (if present)
    │
    ├─▶ Device 0x1F: ISA Bridge (Southbridge/PCH)
    │       ├─ Device 0x1F.2: SATA Controller
    │       ├─ Device 0x1F.3: SMBus Controller
    │       └─ Device 0x1F.5: Ethernet Controller
    │
    └─▶ PCIe Root Ports
            ├─ Port 1: GPU (if discrete)
            ├─ Port 2: NVMe SSD
            └─ Port 3: WiFi adapter
```

### Device Enumeration Process

1. **Bus scan** — Firmware reads vendor/device IDs from all PCI config space registers
2. **BAR assignment** — Memory and I/O regions assigned to each device
3. **IRQ routing** — Interrupt lines configured (INTx, MSI, MSI-X)
4. **Option ROM loading** — Execute firmware from add-in cards (network boot, RAID)

## Memory Training

Memory training is critical for high-speed DDR4/DDR5 operation. The firmware calibrates memory timing parameters.

### What is Memory Training?

| Phase | Purpose |
|-------|---------|
| Write Leveling | Align DQS strobe with clock signal |
| Read Training | Optimize read timing margins |
| Write Training | Optimize write timing margins |
| Early Read Deskew | Compensate for PCB trace length differences |
| Late Read Deskew | Fine-tune read timing |
| Command/Address Training | Ensure stable command delivery |
| Vref Training | Set optimal voltage reference |

### Memory Training Flow

```
┌────────────────────┐
│  SPD/XMP Read      │  Read RAM timings from DIMM
│  (Serial Presence  │  EEPROM via SMBus
│   Detect)          │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│  Basic Timing      │  Apply SPD-provided values
│  Configuration     │  (JEDEC standard or XMP profile)
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│  Training Loop     │  Iterate through timing parameters
│  (Multiple Phases) │  Write leveling → Read → Write → etc.
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│  Validation        │  Run memory pattern tests
│                    │  Verify no errors
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│  Training Complete │  Lock in final timing values
│                    │  Memory available for use
└────────────────────┘
```

**Note:** Memory training can take 1-5 seconds on modern systems. This is often the longest part of POST.

## UEFI Initialization Specifics

### EFI System Tables

UEFI firmware constructs several tables during initialization:

| Table | Purpose |
|-------|---------|
| System Table | Central hub for all EFI services |
| Boot Services Table | Memory, protocol, and device access |
| Runtime Services Table | Persistent services available after OS boots |
| DXE Services Table | Driver execution environment services |

### GPT Partition Layout

```
┌─────────────────────────────────────────────────────────┐
│  Protective MBR (for BIOS compatibility)                │
├─────────────────────────────────────────────────────────┤
│  GPT Header                                            │
├─────────────────────────────────────────────────────────┤
│  EFI System Partition (ESP)                             │
│  • File system: FAT32                                   │
│  • Mount point: /boot/efi                               │
│  • Contains: EFI applications (*.efi)                   │
│  • Minimum size: 100 MB (recommend 512 MB)              │
├─────────────────────────────────────────────────────────┤
│  Linux partitions (ext4, xfs, btrfs, etc.)              │
├─────────────────────────────────────────────────────────┤
│  Backup GPT Header                                      │
└─────────────────────────────────────────────────────────┘
```

### EFI Boot Entries

UEFI stores boot configuration in NVRAM variables:

```bash
# View boot entries (Linux)
efibootmgr -v

# Example output
Boot0001* ubuntu    HD(1,GPT,abc123)/EFI/ubuntu/shimx64.efi
Boot0002* Windows   HD(2,GPT,def456)/EFI/Microsoft/Boot/bootmgfw.efi
Boot0003* EFI Shell PciRoot(0x0)/Pci(0x1F,0x2)/Sata(0x0,0x0,0x0)
```

## Boot Device Selection

### BIOS Boot Order

The firmware checks devices in the order specified in CMOS setup:

```
Boot Order Check:
    │
    ├─▶ 1. USB Device (if bootable)
    │       └─ Read MBR (Sector 0) → Check 0x55AA signature
    │
    ├─▶ 2. NVMe/SATA Drive 0
    │       └─ Read MBR → Check 0x55AA signature
    │
    ├─▶ 3. Network (PXE)
    │       └─ DHCP → TFTP → Download NBP
    │
    └─▶ 4. Next device in list...
            └─ Continue until bootable device found
```

### UEFI Boot Order

UEFI uses boot entries stored in NVRAM:

```bash
# Check current boot order
efibootmgr

# Boot0001* ubuntu
# Boot0002* Windows
# BootOrder: 0001,0002

# Change boot order
efibootmgr -o 0002,0001
```

### BIOS vs UEFI Boot Detection

| Aspect | BIOS (MBR) | UEFI (GPT) |
|--------|-----------|------------|
| Boot sector | MBR (Sector 0) | ESP (FAT32 partition) |
| Boot code | First 440 bytes of disk | EFI binary in ESP |
| Bootloader path | Fixed at disk start | File path in ESP |
| Multi-boot | Chainloading | EFI boot manager |

## Firmware Configuration

### BIOS Setup (CMOS)

Access during POST by pressing key (DEL, F2, F10, ESC — varies by manufacturer).

| Setting | Description |
|---------|-------------|
| Boot Order | Device priority for booting |
| Date/Time | System clock (RTC) |
| Security | Password, TPM, Secure Boot |
| Power Management | Wake-on-LAN, sleep states |
| Hardware Monitoring | Temperature, fan speeds |

### UEFI Configuration

```bash
# Enter UEFI setup (from Linux)
sudo systemctl reboot --firmware-setup

# Or use the key during POST (DEL, F2, F10, ESC)
```

### Secure Boot

Secure Boot validates boot components using cryptographic signatures:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  UEFI        │     │  Shim        │     │  GRUB        │
│  Firmware    │────▶│  (Signed)    │────▶│  (Signed)    │
│              │     │              │     │              │
│  Checks     │     │  Verifies    │     │  Loads       │
│  signature  │     │  GRUB sig    │     │  kernel      │
└──────────────┘     └──────────────┘     └──────────────┘
```

## Next Steps

Once firmware initialization completes and a bootable device is found, execution is handed off to the bootloader — covered in [Bootloaders](03-bootloaders.md).

## See Also

- [Power On](01-power-on.md) — What happens before firmware initialization
- [Bootloaders](03-bootloaders.md) — What firmware hands off to
- [GRUB](04-grub.md) — GRUB bootloader configuration
- [Complete Boot Workflow](08-boot-workflow.md) — End-to-end timeline
