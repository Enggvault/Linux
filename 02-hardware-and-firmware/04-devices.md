# Devices

Linux models all hardware as files. Device files in `/dev` provide user-space programs a standardized interface to interact with hardware through system calls.

## Device Files in /dev

### Character vs Block Devices

| Property | Character Device | Block Device |
|----------|-----------------|--------------|
| Transfer | Byte stream, one at a time | Fixed-size blocks (512B, 4KB) |
| Buffering | None (direct) | Kernel I/O buffer |
| Random access | No (sequential typically) | Yes |
| Device file | `ls -l` shows `c` | `ls -l` shows `b` |
| Examples | Keyboard, mouse, serial port, terminal | Hard drives, SSDs, partitions, loop devices |
| System call | `read()`, `write()` | `read()`, `write()`, `ioctl()` |

```bash
# View device files
ls -la /dev/sda /dev/tty0 /dev/null
# brw-rw---- 1 root disk 8,  0 Jan  1 00:00 /dev/sda
# crw------- 1 root root 4,  0 Jan  1 00:00 /dev/tty0
# crw-rw-rw- 1 root root 1,  3 Jan  1 00:00 /dev/null
```

## Device Numbers

Every device file has a **major number** (identifies the driver) and a **minor number** (identifies the specific device controlled by that driver).

```
Device Number Format
┌─────────────┬─────────────┐
│ Major Number │ Minor Number │
│  (driver)   │  (device)    │
│   12 bits   │   20 bits   │
└─────────────┴─────────────┘
```

```bash
# View major:minor numbers
ls -la /dev/sda /dev/sda1 /dev/null /dev/tty0
# brw-rw---- 1 root disk  8,  0  /dev/sda
# brw-rw---- 1 root disk  8,  1  /dev/sda1
# crw-rw-rw- 1 root root  1,  3  /dev/null
# crw------- 1 root root  4,  0  /dev/tty0

# View device number allocations
cat /proc/devices
```

### Major Number Assignments

| Major | Device Type |
|-------|-------------|
| 1 | Memory devices (`/dev/null`, `/dev/zero`, `/dev/random`) |
| 4 | TTY devices (`/dev/tty*`) |
| 7 | Loop devices (`/dev/loop*`) |
| 8 | SCSI disks (`/dev/sd*`) |
| 9 | RAID controllers |
| 11 | CD-ROM (`/dev/sr0`) |
| 29 | Framebuffer (`/dev/fb0`) |
| 253 | Device-mapper (`/dev/mapper/*`) |
| 259 | NVMe (`/dev/nvme*`) |

```bash
# View all registered device numbers
cat /proc/devices

# View device-mapper devices
dmsetup ls
```

## Common Device Files

### /dev/null, /dev/zero, /dev/random, /dev/urandom

| Device | Type | Read | Write |
|--------|------|------|-------|
| `/dev/null` | char | EOF | Discards data |
| `/dev/zero` | char | endless zeros | Discards data |
| `/dev/random` | char | entropy pool (blocks if low) | Seed pool |
| `/dev/urandom` | char | pseudo-random (never blocks) | Seed pool |

```bash
# Discard output
command > /dev/null

# Discard both stdout and stderr
command > /dev/null 2>&1

# Generate random data
dd if=/dev/urandom of=keys.bin bs=1024 count=4

# Read random bytes
cat /dev/urandom | head -c 32 | xxd
```

### /dev/tty*, /dev/pts/*

| Device | Description |
|--------|-------------|
| `/dev/tty0` | Current virtual console |
| `/dev/tty1`–`/dev/tty63` | Virtual console terminals |
| `/dev/ttyS0`–`/dev/ttyS31` | Serial ports (UART) |
| `/dev/ttyUSB0` | USB serial adapter |
| `/dev/pts/0` | Pseudo-terminal slave (SSH, tmux) |

### /dev/sd*, /dev/nvme*, /dev/vd*

```bash
# List all SCSI/SATA/NVMe devices
ls /dev/sd* /dev/nvme* 2>/dev/null

# View specific partition
ls -la /dev/sda*

# Removable devices
lsblk -o NAME,TYPE,SIZE,MOUNTPOINT,RM
```

### Other Important Device Files

| Device | Description |
|--------|-------------|
| `/dev/loop*` | Loop devices (mount ISO images, file-based block devices) |
| `/dev/ram*` | RAM disk devices |
| `/dev/sg0` | SCSI generic device |
| `/dev/bsg0` | Block SCSI generic |
| `/dev/mapper/*` | LVM and device-mapper logical volumes |
| `/dev/dm-*` | Device-mapper minor numbers |
| `/dev/input/*` | Input devices (mouse, keyboard) |
| `/dev/snd/*` | Sound cards |
| `/dev/video*` | Video capture devices |
| `/dev/fb0` | Framebuffer display |
| `/dev/dri/*` | Direct Rendering Infrastructure (GPU) |
| `/dev/net/tun` | TUN/TAP virtual networking |

## Device Tree

The **Device Tree** (DT) is a data structure describing hardware for the kernel, commonly used on ARM and RISC-V platforms. It decouples hardware descriptions from kernel source code.

```
Device Tree Structure (DTS)
/ {
    model = "Raspberry Pi 4";
    compatible = "brcm,bcm2711";

    cpus {
        #address-cells = <1>;
        #size-cells = <0>;
        cpu0: cpu@0 {
            device_type = "cpu";
            compatible = "arm,cortex-a72";
            clock-frequency = <1500000000>;
        };
    };

    memory {
        reg = <0x0 0x40000000>;
    };

    serial@7e201000 {
        compatible = "brcm,bcm2835-pl011";
        reg = <0x7e201000 0x200>;
        interrupts = <2 25>;
        clock-frequency = <48000000>;
    };

    sdhci@7e300000 {
        compatible = "brcm,bcm2835-sdhci";
        reg = <0x7e300000 0xb0>;
    };
};
```

### Device Tree Files

| File Type | Extension | Description |
|-----------|-----------|-------------|
| Source | `.dts` | Human-readable hardware description |
| Compiled | `.dtb` | Binary format loaded by bootloader |
| Include | `.dtsi` | Shared definitions included in `.dts` |
| Overlay | `.dtbo` | Runtime overlays for modifying base DT |

```bash
# View Device Tree on supported systems
ls /sys/firmware/devicetree/base/

# View specific device node
ls /sys/firmware/devicetree/base/soc/

# Compile device tree
dtc -I dts -O dtb -o output.dtb input.dts

# Apply overlay (Raspberry Pi)
dtoverlay myoverlay.dtbo
```

## Hardware Discovery Commands

### lspci — PCI Devices

```bash
$ lspci
00:00.0 Host bridge: Intel Corporation 8th Gen Core Processor Host Bridge/DRAM Registers
00:02.0 VGA compatible controller: Intel Corporation UHD Graphics 620
00:14.0 USB controller: Intel Corporation 100 Series/C230 Series Chipset Family USB 3.0
00:1f.0 ISA bridge: Intel Corporation 100 Series/C230 Series Chipset Family LPC Controller
00:1f.2 Memory controller: Intel Corporation 100 Series/C230 Series Chipset Family Power Management
00:1f.3 Audio device: Intel Corporation 100 Series/C230 Series Chipset Family HD Audio
00:1f.4 SMBus: Intel Corporation 100 Series/C230 Series Chipset Family SMBus
02:00.0 Network controller: Intel Corporation Wireless 9260 [802.11ac]
```

```bash
# Detailed output
lspci -v

# Show kernel drivers in use
lspci -k

# Show numeric IDs
lspci -n

# Filter by class
lspci -d ::0300  # VGA controllers

# Show tree view
lspci -tv

# Show specific device
lspci -s 00:02.0 -v
```

### lsusb — USB Devices

```bash
$ lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 003: ID 8087:0a2b Intel Corp. Bluetooth wireless interface
Bus 001 Device 002: ID 046d:c077 Logitech, Inc. M105 Optical Mouse
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

```bash
# Detailed output
lsusb -v

# Show only device IDs
lsusb -d 046d:  # All Logitech devices

# Show by bus
lsusb -s 001:

# Tree view
lsusb -t
```

### lshw — Hardware List

```bash
# Show all hardware
sudo lshw

# Show specific classes
sudo lshw -class memory    # RAM info
sudo lshw -class disk      # Storage devices
sudo lshw -class network   # Network interfaces
sudo lshw -class display   # GPU

# Short output
sudo lshw -short

# HTML output
sudo lshw -html > hwinfo.html
```

### Other Discovery Tools

```bash
# Kernel ring buffer (hardware detection messages)
dmesg | tail -50

# Show loaded modules
lsmod

# Hardware summary
inxi -F   # If inxi is installed

# dmidecode (requires root)
sudo dmidecode -t memory   # Memory details
sudo dmidecode -t system   # System info
sudo dmidecode -t bios     # BIOS info
```

## /dev Filesystem (devtmpfs)

The kernel automatically populates `/dev` with device files as hardware is detected. This is managed by `devtmpfs` (or `udev`/`systemd-udevd` for additional rules).

```bash
# Mount point
mount | grep devtmpfs
# devtmpfs on /dev type devtmpfs (rw,nosuid,...)

# udev rules directory
ls /etc/udev/rules.d/
ls /usr/lib/udev/rules.d/

# Trigger udev event
sudo udevadm trigger

# Monitor udev events
udevadm monitor

# Query device info
udevadm info -a -n /dev/sda
```

### Creating Device Files Manually

```bash
# mknod — create a device file
sudo mknod /dev/mydevice c 253 0   # char device, major 253, minor 0
sudo mknod /dev/myblock b 8 16      # block device, major 8, minor 16

# Set permissions
sudo chmod 666 /dev/mydevice
```

## Related Topics

- [Storage](03-storage.md) — Block device types and filesystems
- [Device Drivers](05-device-drivers.md) — How drivers manage devices
- [BIOS](06-bios.md) — Firmware device enumeration
- [UEFI](07-uefi.md) — UEFI device protocols
