# Linux Kernel Loading

This chapter covers how the bootloader loads the Linux kernel into memory, decompresses it, and hands off control to the kernel.

## Kernel Image Files

### vmlinuz

The compressed Linux kernel image.

```
/boot/vmlinuz-5.15.0-48-generic
    │
    ├─▶ ELF executable (compressed)
    ├─▶ Typically 5-10 MB compressed, 100+ MB uncompressed
    ├─▶ Built from kernel source via `make bzImage`
    └─▶ Located in arch/x86/boot/bzImage after build
```

### vmlinux

The uncompressed kernel image (for debugging).

```
/boot/vmlinux-5.15.0-48-generic  (if present)
    │
    ├─▶ Uncompressed ELF binary
    ├─▶ 100-300 MB (not used for booting)
    ├─▶ Used with GDB for kernel debugging
    └─▶ Created by `make vmlinux`
```

### Image Files Comparison

| File | Compressed | Used for Boot | Size | Purpose |
|------|-----------|---------------|------|---------|
| `vmlinuz` | Yes (gzip/zstd) | Yes | ~5-10 MB | Boot image |
| `vmlinux` | No | No | ~100-300 MB | Debug symbols |
| `vmlinux.bin` | No | No | ~100 MB | Raw binary |
| `bzImage` | Yes | Yes | ~5-10 MB | x86 boot image |

## Bootloader to Kernel

### BIOS Boot Sequence

```
GRUB Stage 2
    │
    ├─▶ Reads /boot/grub/grub.cfg
    │
    ├─▶ Loads vmlinuz into memory at load address
    │       (typically 0x100000 or 0x1000000)
    │
    ├─▶ Loads initrd/initramfs into memory
    │
    ├─▶ Constructs boot parameters (zero page)
    │       └─ At physical address 0x00000000
    │
    ├─▶ Sets up registers:
    │       EAX = 0x0
    │       EBX = pointer to boot_params
    │       EIP = entry point of kernel
    │
    └─▶ Jumps to kernel entry point
            └─ arch/x86/boot/header.S (startup_32)
```

### UEFI Boot Sequence

```
GRUB EFI Binary
    │
    ├─▶ Uses EFI Boot Services to load vmlinuz
    │
    ├─▶ Allocates memory for kernel
    │
    ├─▶ Loads initramfs
    │
    ├─▶ Calls kernel's EFI entry point
    │       └─ EFI Handover Protocol or direct jump
    │
    └─▶ Kernel runs in EFI context initially
            └─ Transitions to standard boot path
```

## Kernel Command Line

The kernel command line is a string of parameters passed from the bootloader to the kernel.

### Common Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `root=` | Root filesystem device | `root=/dev/sda2`, `root=UUID=xxxx` |
| `ro` | Mount root read-only initially | `ro` |
| `rw` | Mount root read-write | `rw` |
| `quiet` | Suppress most kernel messages | `quiet` |
| `splash` | Show splash screen | `splash` |
| `nomodeset` | Disable kernel mode setting | `nomodeset` |
| `single` / `1` | Boot to single-user mode | `single` |
| `init=` | Specify init process | `init=/bin/bash` |
| `console=` | Serial/console output | `console=ttyS0,115200` |
| `mem=` | Limit available memory | `mem=4G` |
| `maxcpus=` | Limit CPU cores | `maxcpus=2` |
| `nokaslr` | Disable kernel ASLR | `nokaslr` |
| `debug` | Enable debug output | `debug` |
| `systemd.unit=` | Target to boot into | `systemd.unit=rescue.target` |

### Root Device Specifications

```bash
# By device path
root=/dev/sda2

# By UUID (recommended)
root=UUID=12345678-abcd-efgh-ijkl-123456789012

# By LABEL
root=LABEL=ubuntu

# By LVM path
root=/dev/mapper/vg0-root

# By NVMe
root=/dev/nvme0n1p2

# For live USB
root=/dev/sdb1
```

### Sample GRUB Entry

```bash
menuentry 'Ubuntu' {
    linux /boot/vmlinuz-5.15.0-48-generic \
        root=UUID=12345678-abcd-efgh-ijkl-123456789012 \
        ro \
        quiet \
        splash \
        vt.global_cursor_default=0
    initrd /boot/initrd.img-5.15.0-48-generic
}
```

## Kernel Decompression

The compressed kernel must be decompressed before execution.

### Decompression Flow

```
┌─────────────────────────────────────────────────────────┐
│  Kernel Decompression Sequence                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. Bootloader loads compressed kernel (vmlinuz)        │
│         │                                               │
│         ▼                                               │
│  2. Real mode code (header.S) executes                  │
│         │                                               │
│         ▼                                               │
│  3. Detect compression type                             │
│         │                                               │
│         ├─▶ gzip   → built-in gunzip                   │
│         ├─▶ bzip2  → built-in bunzip2                  │
│         ├─▶ lzma   → built-in unlzma                   │
│         ├─▶ xz     → built-in unxz                     │
│         ├─▶ lz4    → built-in unlz4                    │
│         └─▶ zstd   → built-in unzstd                   │
│         │                                               │
│         ▼                                               │
│  4. Decompress kernel to high memory                    │
│         │    (typically 16MB+)                          │
│         ▼                                               │
│  5. Jump to decompressed kernel entry                   │
│         └─ arch/x86/boot/compressed/head_64.S          │
│            (startup_32)                                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Decompressor Sizes

| Compression | Typical Size (vmlinuz) | Uncompressed | Decompression Speed |
|------------|----------------------|-------------|-------------------|
| gzip | ~6 MB | ~120 MB | Fast |
| zstd | ~5 MB | ~120 MB | Very Fast |
| lz4 | ~7 MB | ~120 MB | Fastest |
| xz | ~4 MB | ~120 MB | Slow |

## Early Boot Stages

### BIOS/UEFI to Kernel Handoff

```
┌─────────────────────────────────────────────────────────┐
│                  KERNEL STARTUP                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────────────────────────────────────┐       │
│  │  arch/x86/boot/header.S                     │       │
│  │  • Real mode entry point                    │       │
│  │  • Setup segment                            │       │
│  │  • Boot parameters                          │       │
│  └──────────────────────┬──────────────────────┘       │
│                         │                               │
│                         ▼                               │
│  ┌─────────────────────────────────────────────┐       │
│  │  arch/x86/boot/main.c                       │       │
│  │  • Copy boot parameters                      │       │
│  │  • Detect hardware                          │       │
│  │  • Set up video                             │       │
│  │  • Enable A20 line                          │       │
│  └──────────────────────┬──────────────────────┘       │
│                         │                               │
│                         ▼                               │
│  ┌─────────────────────────────────────────────┐       │
│  │  arch/x86/boot/compressed/head_64.S         │       │
│  │  • Switch to protected/long mode            │       │
│  │  • Set up page tables                      │       │
│  │  • Decompress kernel                        │       │
│  │  • Jump to start_kernel()                   │       │
│  └──────────────────────┬──────────────────────┘       │
│                         │                               │
│                         ▼                               │
│  ┌─────────────────────────────────────────────┐       │
│  │  init/main.c:start_kernel()                 │       │
│  │  • Initialize all subsystems                 │       │
│  │  • Mount root filesystem                    │       │
│  │  • Execute /init (from initramfs)           │       │
│  └─────────────────────────────────────────────┘       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### start_kernel() Initialization

```
start_kernel()
    │
    ├─▶ setup_arch()           — Architecture-specific setup
    ├─▶ mm_init()              — Memory management init
    ├─▶ sched_init()           — Scheduler init
    ├─▶ init_IRQ()             — Interrupt handling
    ├─▶ time_init()            — Timer initialization
    ├─▶ console_init()         — Console/serial setup
    ├─▶ vfs_caches_init()      — Virtual filesystem
    ├─▶ signals_init()         — Signal handling
    ├─▶ proc_root_init()       — /proc filesystem
    ├─▶ rest_init()            — Create init process (PID 1)
    │       │
    │       ├─▶ kernel_thread(kernel_init)  → PID 1
    │       └─▶ kernel_thread(kthreadd)     → PID 2
    │
    └─▶ The kernel is now running
```

## Early Console

The kernel outputs messages during boot to help with debugging.

### Console Output

```bash
# View boot messages after boot
dmesg

# View specific subsystem
dmesg | grep -i usb
dmesg | grep -i error

# Follow boot messages (on serial console)
sudo dmesg -w
```

### Console Configuration

```bash
# Kernel command line for serial console
console=ttyS0,115200n8

# Multiple consoles (last one is primary)
console=tty0 console=ttyS0,115200n8

# Disable all console output
quiet loglevel=0
```

### Boot Messages Example

```
[    0.000000] Linux version 5.15.0-48-generic (buildd@lcy02-amd64-038)
[    0.000000] Command line: BOOT_IMAGE=/boot/vmlinuz root=UUID=xxxx ro quiet
[    0.000000] BIOS-provided physical RAM map:
[    0.000000] BIOS-e820: [mem 0x0000000000000000-0x000000000009fbff] usable
[    0.000000] NX (Execute Disable) protection: active
[    0.000000] SMBIOS 3.3.0 present
[    0.000000] DMI: QEMU Standard PC, BIOS 1.14.0-1
[    0.000000] tsc: Fast TSC calibration using PIT
[    0.000000] e820: update [mem 0x00000000-0x00000fff] usable ==> reserved
[    0.000000] e820: remove [mem 0x000a0000-0x000fffff] usable
[    0.000000] ACPI: RSDP 0x00000000000F0490 000024 (v02 BOCHS )
[    0.000000] ACPI: XSDT 0x00000000BFFFE1B9 00003C (v01 BOCHS  BXPCFACP 00000001)
```

## Kernel Configuration

### /proc/cmdline

Shows the current kernel command line:

```bash
cat /proc/cmdline
# BOOT_IMAGE=/boot/vmlinuz-5.15.0-48-generic root=UUID=xxxx ro quiet splash
```

### /proc/version

Shows kernel version:

```bash
cat /proc/version
# Linux version 5.15.0-48-generic (buildd@lcy02-amd64-038)
```

### /sys/kernel/

```bash
# Kernel parameters
ls /sys/kernel/

# Boot time info
cat /sys/kernel/boot_params/boot_time_ns

# Kernel command line via sysfs
cat /sys/cmdline
```

## Common Boot Issues

### Kernel Panic

```
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
```

**Causes:**
- Wrong `root=` parameter
- Root filesystem not available
- Missing drivers in kernel

**Fix:**
```bash
# At GRUB menu, edit entry and add:
init=/bin/bash

# Or boot to recovery mode
single
```

### Stuck at "Loading Initial Ramdisk"

**Causes:**
- Corrupt initramfs
- Missing filesystem drivers

**Fix:**
```bash
# From live USB
sudo mount /dev/sda2 /mnt
sudo chroot /mnt
sudo update-initramfs -u
```

### Kernel RCU Stall

```
rcu: INFO: rcu_preempt detected stalls on CPUs/tasks
```

**Causes:**
- Kernel bug, driver issue, or hardware problem

**Fix:**
```bash
# Boot with:
rcu_nocbs=1-$(nproc) rcutree.kthread_prio=11
```

## Next Steps

After the kernel decompresses and initializes, it needs to mount the root filesystem — covered in [initramfs](06-initramfs.md).

## See Also

- [Bootloaders](03-bootloaders.md) — What loads the kernel
- [GRUB](04-grub.md) — GRUB configuration (kernel parameters)
- [initramfs](06-initramfs.md) — Initial ramdisk for root filesystem
- [PID 1](07-pid-1.md) — First process after kernel init
- [Complete Boot Workflow](08-boot-workflow.md) — End-to-end timeline
