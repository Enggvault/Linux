# Power On

When you press the power button, a carefully orchestrated sequence of electrical and logical events begins. This chapter covers what happens from the moment power is applied until the CPU executes its first instruction.

## Electrical Sequence

```
┌──────────┐    ┌──────────┐    ┌──────────────┐    ┌────────┐
│  Power    │───▶│   PSU    │───▶│  Motherboard │───▶│  CPU   │
│  Button   │    │          │    │              │    │        │
└──────────┘    │  ATX     │    │  Power       │    │ RESET  │
                │  Spec    │    │  Regulators  │    │ Vector │
                │  Compliant│    │              │    │        │
                └──────────┘    └──────────────┘    └────────┘
```

### Step 1: Power Button Press

The power button connects to the motherboard's front panel header. It does **not** directly supply power to components. Instead, it sends a signal to the power supply unit (PSU).

### Step 2: PSU Wake-Up

| Signal | Description |
|--------|-------------|
| `PS_ON#` (Pin 16) | Active-low signal; pulling low turns PSU on |
| `PWR_OK` (Pin 8) | PSU asserts when voltages stabilize (100-500ms) |
| `+5V_SB` (Pin 9) | Standby voltage always present when PSU is plugged in |

The PSU performs internal self-tests and begins supplying stable voltages:

- **+3.3V** — Chipset, RAM (DDR4/DDR5)
- **+5V** — USB, SATA, some peripherals
- **+12V** — CPU VRM, fans, drives
- **-12V** — Legacy serial ports (rarely used)

### Step 3: Power Good Signal

Once voltages stabilize within spec (typically 100-500ms), the PSU asserts the `PWR_OK` (Power Good) signal. The motherboard chipset holds the CPU in **reset** until this signal is received.

```
Timeline:
─────────────────────────────────────────────────────────▶
│                                                     │
▼ Button   ▼ PSU On    ▼ Voltages    ▼ PWR_OK    ▼ CPU Released
Press      Signal      Stabilize     Asserted     from Reset
           Sent                     (100-500ms)
```

### Step 4: CPU Reset Vector

When the reset signal is de-asserted, the CPU begins execution at a **hardcoded memory address** known as the **reset vector**.

| Architecture | Reset Vector Address |
|-------------|---------------------|
| x86 (BIOS) | `0xFFFFFFF0` (real mode, mapped to `0xF000:FFF0`) |
| x86_64 (UEFI) | `0xFFFFFFF0` (still mapped, but operates in 64-bit) |
| ARM | `0x00000000` (typically, varies by SoC) |

### Step 5: First Instruction Fetch

The CPU fetches its first instruction from the reset vector. At this address, a **JMP instruction** is typically located, which redirects execution to the actual firmware (BIOS/UEFI) initialization code.

```
CPU Reset
    │
    ▼
┌──────────────────────────┐
│  0xFFFFFFF0              │  ← Reset vector (x86)
│  JMP FAR 0xF000:E05B    │  ← Jump to BIOS entry point
└──────────────────────────┘
    │
    ▼
┌──────────────────────────┐
│  BIOS/UEFI Firmware      │
│  POST begins...          │
│  (See Chapter: Firmware  │
│   Initialization)        │
└──────────────────────────┘
```

## Memory Map at Reset (x86 BIOS)

```
0xFFFFFFFF ┌────────────────────┐
           │   BIOS ROM         │  Memory-mapped firmware
0xFFFE0000 ├────────────────────┤
           │   (gap)            │
0x000FFFFF └────────────────────┘
0x000F0000 ┌────────────────────┐
           │   BIOS Shadow RAM  │  Copied to RAM for speed
0x000C0000 ├────────────────────┤
           │   Video ROM /      │  Option ROMs
           │   Option ROMs      │
0x000A0000 ├────────────────────┤
           │   Video RAM        │
0x0009FC00 ├────────────────────┤
           │   EBDA             │  Extended BIOS Data Area
0x0009FFFF └────────────────────┘
```

## UEFI Differences

In UEFI systems, the reset vector is the same, but the execution path differs:

1. CPU starts at `0xFFFFFFF0`
2. Jumps to UEFI firmware entry point
3. Firmware initializes in **Protected Mode** or **Long Mode** (not real mode)
4. No legacy 1MB memory limitation
5. Firmware reads the **GPT** partition table for EFI System Partition (ESP)

## Key Concepts

- **PSU signaling** is the bridge between physical power and logical execution
- The **reset vector** is the first point of CPU code execution
- Firmware (BIOS/UEFI) takes over immediately after the first JMP instruction
- The entire process from button press to first instruction takes **< 1 second**

## Next Steps

After the CPU executes its first instruction, firmware initialization begins — covered in [Firmware Initialization](02-firmware-initialization.md).

## See Also

- [Firmware Initialization](02-firmware-initialization.md) — POST and hardware detection
- [Complete Boot Workflow](08-boot-workflow.md) — End-to-end timeline
