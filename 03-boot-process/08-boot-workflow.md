# Complete Boot Workflow

This chapter provides a comprehensive end-to-end view of the Linux boot process, from power-on to login prompt.

## Complete Boot Timeline

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        COMPLETE BOOT WORKFLOW                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PHASE 1: POWER ON                          ~0 ms                         │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │  1. Power button pressed                                          │     │
│  │  2. PSU signals motherboard (PS_ON#)                             │     │
│  │  3. Voltages stabilize (100-500ms)                               │     │
│  │  4. PSU asserts PWR_OK                                            │     │
│  │  5. CPU released from reset                                      │     │
│  │  6. CPU fetches first instruction at reset vector (0xFFFFFFF0)   │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│         │                                                                   │
│         ▼                                                                   │
│  PHASE 2: FIRMWARE INITIALIZATION              ~0-5s                       │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │  7. BIOS/UEFI POST (Power-On Self-Test)                          │     │
│  │  8. CPU self-test, memory detection                              │     │
│  │  9. Memory training (DDR4/DDR5 calibration)                      │     │
│  │ 10. PCI/PCIe bus enumeration                                     │     │
│  │ 11. Storage device detection (SATA, NVMe, USB)                   │     │
│  │ 12. Option ROM execution                                         │     │
│  │ 13. Boot device selection                                        │     │
│  │     ├─ BIOS: Read MBR, check 0x55AA signature                   │     │
│  │     └─ UEFI: Read ESP, find EFI binary                          │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│         │                                                                   │
│         ▼                                                                   │
│  PHASE 3: BOOTLOADER                          ~0-3s                       │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ 14. GRUB loaded (BIOS: Stage 1 → 1.5 → 2; UEFI: EFI binary)    │     │
│  │ 15. GRUB reads /boot/grub/grub.cfg                               │     │
│  │ 16. Display boot menu                                            │     │
│  │ 17. User selects entry (or timeout expires)                      │     │
│  │ 18. Load kernel (vmlinuz) into memory                            │     │
│  │ 19. Load initramfs into memory                                   │     │
│  │ 20. Set kernel command-line parameters                           │     │
│  │ 21. Jump to kernel entry point                                   │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│         │                                                                   │
│         ▼                                                                   │
│  PHASE 4: KERNEL LOADING                      ~0-2s                       │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ 22. Real mode setup (header.S)                                   │     │
│  │ 23. Detect hardware (E820 memory map, ACPI)                     │     │
│  │ 24. Enable A20 line                                              │     │
│  │ 25. Switch to protected/long mode                                │     │
│  │ 26. Decompress kernel (gzip/zstd/lz4)                            │     │
│  │ 27. Set up page tables                                           │     │
│  │ 28. Jump to start_kernel()                                       │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│         │                                                                   │
│         ▼                                                                   │
│  PHASE 5: KERNEL INITIALIZATION               ~0-1s                       │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ 29. setup_arch() — Architecture setup                            │     │
│  │ 30. mm_init() — Memory management                                │     │
│  │ 31. sched_init() — Scheduler                                     │     │
│  │ 32. init_IRQ() — Interrupt handling                              │     │
│  │ 33. time_init() — Timer                                          │     │
│  │ 34. console_init() — Console output                              │     │
│  │ 35. vfs_caches_init() — Virtual filesystem                       │     │
│  │ 36. proc_root_init() — /proc filesystem                          │     │
│  │ 37. Create PID 1 (kernel_init) and PID 2 (kthreadd)             │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│         │                                                                   │
│         ▼                                                                   │
│  PHASE 6: INITRAMFS                           ~0-1s                       │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ 38. Kernel decompresses initramfs to RAM                         │     │
│  │ 39. Execute /init (PID 1 in initramfs context)                   │     │
│  │ 40. Mount /proc, /sys, /dev                                      │     │
│  │ 41. Load kernel modules (nvme, ext4, lvm, crypt, etc.)           │     │
│  │ 42. Detect root device                                           │     │
│  │ 43. Assemble RAID (if applicable)                                │     │
│  │ 44. Activate LVM volumes (if applicable)                         │     │
│  │ 45. Open LUKS encryption (if applicable)                         │     │
│  │ 46. Mount root filesystem                                        │     │
│  │ 47. pivot_root — Switch to real root                             │     │
│  │ 48. exec /sbin/init                                              │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│         │                                                                   │
│         ▼                                                                   │
│  PHASE 7: PID 1 (systemd)                     ~0-5s                       │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ 49. systemd starts (PID 1)                                       │     │
│  │ 50. Load default.target (multi-user or graphical)                │     │
│  │ 51. Start sysinit.target                                         │     │
│  │ 52. Start basic.target                                          │     │
│  │ 53. Start multi-user.target                                      │     │
│  │     ├─ systemd-journald (logging)                                │     │
│  │     ├─ systemd-udevd (device manager)                            │     │
│  │     ├─ systemd-logind (login manager)                            │     │
│  │     ├─ NetworkManager (networking)                               │     │
│  │     ├─ sshd (remote access)                                      │     │
│  │     └─ ... (other services)                                      │     │
│  │ 54. Start graphical.target (if desktop)                          │     │
│  │ 55. Display login prompt                                         │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│         │                                                                   │
│         ▼                                                                   │
│  PHASE 8: LOGIN                               ~5-30s total               │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ 56. Display manager starts (GDM, SDDM, LightDM)                 │     │
│  │ 57. User authenticates                                           │     │
│  │ 58. User session starts (bash, GNOME, KDE, etc.)                │     │
│  │ 59. System fully operational                                     │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Detailed Boot Sequence Diagram

```
                        POWER
                          │
                          ▼
                    ┌───────────┐
                    │    PSU    │
                    │  Start    │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │    CPU    │
                    │  Reset    │
                    │  Vector   │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │   BIOS/   │
                    │   UEFI    │
                    │   POST    │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │   GRUB    │
                    │  Boot     │
                    │  Menu     │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │  Kernel   │
                    │  Load +   │
                    │ Decompress│
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │  Kernel   │
                    │  Init     │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │ initramfs │
                    │  /init    │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │   Real    │
                    │   Root    │
                    │  Mounted  │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │   PID 1   │
                    │ (systemd) │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │  Services │
                    │   Start   │
                    └─────┬─────┘
                          │
                          ▼
                    ┌───────────┐
                    │  Login    │
                    │  Prompt   │
                    └───────────┘
```

## Boot Time Analysis

### systemd-analyze

```bash
# Overall boot time
systemd-analyze
# Example output:
# Startup finished in 4.235s (kernel) + 8.127s (userspace) = 12.362s

# Service startup times (sorted by duration)
systemd-analyze blame
# Example output:
# 5.123s NetworkManager-wait-online.service
# 2.345s plymouth-quit-wait.service
# 1.234s systemd-journal-flush.service
# 0.876s dev-sda2.device
# ...

# Critical chain (longest path)
systemd-analyze critical-chain
# Example output:
# multi-user.target @5.234s
# └─sshd.service @4.123s +56ms
#   └─network.target @4.067s
#     └─NetworkManager.service @3.456s +312ms
#       └─basic.target @3.234s
#         └─sockets.target @3.212s
#           └─dbus.socket @3.200s

# Generate visual plot
systemd-analyze plot > boot-plot.svg
```

### Measuring with systemd-analyze

```bash
# Compare with previous boot
systemd-analyze compare-previous-boot

# Plot with specific targets
systemd-analyze plot --to-pattern='*.target' > targets.svg

# Analyze security
systemd-analyze security sshd.service
```

## Boot Phases in Detail

### Phase 1: Power On (~0 ms)

```
Action                              Time
─────────────────────────────────────────────
Power button pressed                0 ms
PSU starts                          0-1 ms
Voltages stabilize                100-500 ms
PWR_OK asserted                   100-500 ms
CPU reset de-asserted             100-500 ms
CPU first instruction fetch         ~500 ms
```

### Phase 2: Firmware (~0-5s)

```
Action                              Time
─────────────────────────────────────────────
POST start                          ~500 ms
Memory detection                  0.5-2s
Memory training                    1-5s
PCI enumeration                   0.5-2s
Storage detection                 0.5-1s
Boot device selection               ~100 ms
```

### Phase 3: Bootloader (~0-3s)

```
Action                              Time
─────────────────────────────────────────────
GRUB loaded                        0.1-0.5s
GRUB menu display                 0.1-0.5s
User selection (or timeout)        0-5s (configurable)
Kernel loaded                     0.5-2s
Initramfs loaded                  0.5-2s
Jump to kernel                    ~10 ms
```

### Phase 4: Kernel Loading (~0-2s)

```
Action                              Time
─────────────────────────────────────────────
Real mode setup                    ~10 ms
Hardware detection               0.1-0.5s
Mode switch                      0.1-0.5s
Kernel decompression             0.1-0.5s
Page table setup                   ~10 ms
Jump to start_kernel()             ~1 ms
```

### Phase 5: Kernel Init (~0-1s)

```
Action                              Time
─────────────────────────────────────────────
setup_arch()                     0.1-0.5s
mm_init()                        0.1-0.3s
sched_init()                       ~10 ms
init_IRQ()                         ~10 ms
console_init()                     ~10 ms
vfs_caches_init()                 0.1-0.3s
rest_init() (create PID 1)         ~10 ms
```

### Phase 6: initramfs (~0-1s)

```
Action                              Time
─────────────────────────────────────────────
Decompress initramfs              0.1-0.5s
Execute /init                     0.1-0.5s
Mount virtual filesystems           ~10 ms
Load modules                     0.1-0.5s
Detect root device                 ~50 ms
Mount root filesystem             0.1-1s
pivot_root                          ~10 ms
```

### Phase 7: PID 1 (~0-5s)

```
Action                              Time
─────────────────────────────────────────────
systemd start                      ~50 ms
Load units                       0.1-0.5s
Start sysinit.target             0.5-2s
Start basic.target               0.5-2s
Start multi-user.target          0.5-3s
Start graphical.target           0.5-3s (if desktop)
```

## Boot Troubleshooting

### Slow Boot Diagnosis

```bash
# 1. Check overall boot time
systemd-analyze

# 2. Find slowest services
systemd-analyze blame | head -10

# 3. Check critical chain
systemd-analyze critical-chain

# 4. Check for failed services
systemctl --failed

# 5. Check journal for errors
journalctl -b -p err

# 6. Check specific service
systemctl status <service-name>
journalctl -u <service-name>
```

### Common Boot Issues

| Issue | Symptom | Diagnostic | Fix |
|-------|---------|------------|-----|
| Slow boot | >30s to login | `systemd-analyze blame` | Disable slow services |
| Failed service | Service not running | `systemctl --failed` | Fix config, restart |
| Kernel panic | No boot | Console messages | Fix root= or initramfs |
| GRUB error | No bootloader | GRUB rescue prompt | Reinstall GRUB |
| No display | Black screen | Boot in recovery | Fix Xorg/GPU drivers |

### Boot into Recovery Mode

```bash
# 1. At GRUB menu, select recovery mode
# 2. Or add to kernel command line:
single
# or
systemd.unit=rescue.target
# or
systemd.unit=emergency.target
```

### Emergency Mode

```bash
# Add to kernel command line:
emergency

# Or:
rd.break
```

## Boot Optimization

### Parallel Service Startup

```bash
# systemd starts services in parallel by default
# Check for dependencies that prevent parallelism:
systemd-analyze critical-chain --no-pager

# Reduce dependencies:
systemctl edit <service>
# Add:
[Unit]
After=
Requires=
```

### Disable Slow Services

```bash
# Disable network-wait (if not needed)
sudo systemctl disable NetworkManager-wait-online.service

# Disable plymouth (boot splash)
sudo systemctl disable plymouth-quit-wait.service

# Disable unnecessary services
sudo systemctl disable <service>
```

### Kernel Boot Parameters

```bash
# Speed up boot:
quiet splash loglevel=0    # Reduce console output
notimer_check              # Skip timer checks
nolapic_timer              # Use legacy timer
fastboot                   # Skip some checks

# For SSDs:
libahci.ignore_sss=1       # Ignore staggered spin-up
```

## Boot Order Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                    BOOT ORDER SUMMARY                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. POWER        → PSU → CPU reset vector                      │
│  2. FIRMWARE     → POST → Hardware detection → Boot device      │
│  3. BOOTLOADER   → GRUB → Menu → Load kernel + initramfs       │
│  4. KERNEL       → Decompress → Init subsystems → Create PID 1 │
│  5. INITRAMFS    → /init → Load modules → Mount root            │
│  6. PID 1        → systemd → Start services → Login prompt     │
│                                                                 │
│  Total time: 5-30 seconds (varies by hardware and config)      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Quick Reference

### Boot Commands

| Command | Purpose |
|---------|---------|
| `systemd-analyze` | Show boot time |
| `systemd-analyze blame` | Show slowest services |
| `systemd-analyze critical-chain` | Show dependency chain |
| `journalctl -b` | Show boot journal |
| `journalctl -b -p err` | Show boot errors |
| `systemctl list-units` | Show running units |
| `systemctl --failed` | Show failed units |
| `dmesg` | Kernel messages |
| `lsblk` | Block devices |
| `mount` | Mounted filesystems |

### Boot Paths

| Path | Description |
|------|-------------|
| `/boot/grub/grub.cfg` | GRUB configuration |
| `/etc/default/grub` | GRUB defaults |
| `/boot/vmlinuz-*` | Kernel images |
| `/boot/initrd.img-*` | Initramfs images |
| `/etc/fstab` | Filesystem table |
| `/etc/systemd/` | systemd configuration |
| `/usr/lib/systemd/system/` | systemd unit files |
| `/var/log/boot.log` | Boot log (if enabled) |

### Kernel Command Line Quick Reference

| Parameter | Purpose |
|-----------|---------|
| `root=UUID=xxx` | Root device by UUID |
| `ro` | Read-only root initially |
| `quiet splash` | Quiet boot with splash |
| `nomodeset` | Disable KMS |
| `single` | Single-user mode |
| `init=/bin/bash` | Emergency shell |
| `systemd.unit=rescue.target` | Rescue mode |
| `systemd.unit=emergency.target` | Emergency mode |
| `rd.break` | Break before initramfs pivots |
| `debug` | Enable debug output |

## See Also

- [Power On](01-power-on.md) — Phase 1 in detail
- [Firmware Initialization](02-firmware-initialization.md) — Phase 2 in detail
- [Bootloaders](03-bootloaders.md) — Phase 3 overview
- [GRUB](04-grub.md) — GRUB-specific configuration
- [Linux Kernel Loading](05-linux-kernel-loading.md) — Phase 4-5 in detail
- [initramfs](06-initramfs.md) — Phase 6 in detail
- [PID 1](07-pid-1.md) — Phase 7 in detail
