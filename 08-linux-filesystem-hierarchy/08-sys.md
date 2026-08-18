# The /sys Directory — Sysfs Virtual Filesystem

## Overview

`/sys` (sysfs) is a **virtual filesystem** that exports information about kernel objects, device drivers, and hardware to user space. It provides a structured view of the device model, complementing `/proc` which focuses on processes and kernel parameters.

```
/sys/
├── block/          Block devices (disks, partitions)
├── bus/            Bus types (pci, usb, scsi, etc.)
├── class/          Device classes (net, disk, tty, etc.)
├── devices/        Full device tree
├── firmware/       Firmware interfaces (ACPI, DMI)
├── fs/             Filesystem information
├── kernel/         Kernel objects and parameters
├── module/         Loaded kernel modules
├── power/          System power management
└── hypervisor/     Hypervisor information (VMs)
```

## Why This Matters

- **Device management**: udev uses sysfs to create device nodes in `/dev`.
- **Hardware discovery**: Provides structured information about all connected hardware.
- **Device configuration**: Many device parameters can be tuned through sysfs files.
- **Hotplug events**: sysfs interfaces with uevent for device hotplug notifications.

## Sysfs Directory Structure

### /sys/devices — Complete Device Tree

The actual hardware hierarchy as seen by the kernel.

```
/sys/devices/
├── system/                System-wide devices
│   ├── cpu/               CPU cores
│   │   ├── cpu0/
│   │   ├── cpu1/
│   │   └── cpufreq/       CPU frequency scaling
│   ├── memory/            Memory banks
│   └── node/              NUMA nodes
├── pci0000:00/            PCI bus
│   ├── 0000:00:00.0       Host bridge
│   ├── 0000:00:01.0       VGA controller
│   ├── 0000:00:1f.2       SATA controller
│   └── 0000:00:1f.3       Audio device
├── platform/              Platform devices
└── virtual/               Virtual devices
    ├── net/
    └── misc/
```

```bash
# List all PCI devices
lspci

# Alternative via sysfs
find /sys/bus/pci/devices -maxdepth 1 -type l

# Read PCI device info
cat /sys/bus/pci/devices/0000:00:00.0/vendor
cat /sys/bus/pci/devices/0000:00:00.0/device
```

### /sys/class — Device Classes

Groups devices by functionality rather than bus type.

```
/sys/class/
├── block/          Block devices (disks)
│   ├── sda/
│   ├── sdb/
│   └── loop0/
├── net/            Network interfaces
│   ├── eth0/
│   ├── eth1/
│   └── lo/
├── tty/            Terminal devices
├── input/          Input devices (mice, keyboards)
├── drm/            Direct Rendering Manager (GPU)
├── usb/            USB devices
├── scsi_host/      SCSI host adapters
├── hwmon/          Hardware monitoring sensors
├── power_supply/   Batteries and power supplies
├── thermal/        Thermal zones and cooling devices
└── leds/           LED devices
```

```bash
# List network interfaces via sysfs
ls /sys/class/net/

# Read network interface stats
cat /sys/class/net/eth0/statistics/rx_bytes
cat /sys/class/net/eth0/statistics/tx_bytes

# Get MAC address
cat /sys/class/net/eth0/address

# Get link speed (1000 = 1 Gbps)
cat /sys/class/net/eth0/speed

# Check if interface is up (1=up, 0=down)
cat /sys/class/net/eth0/operstate
```

### /sys/block — Block Devices

Information about disks, partitions, and storage devices.

```bash
# List block devices
ls /sys/block/
# sda  sdb  loop0  nvme0n1

# Read disk size in 512-byte sectors
cat /sys/block/sda/size

# Read disk model
cat /sys/block/sda/device/model

# Check queue settings
cat /sys/block/sda/queue/scheduler
cat /sys/block/sda/queue/nr_requests
cat /sys/block/sda/queue/read_ahead_kb

# Partition information
ls /sys/block/sda/
ls /sys/block/sda/sda1/

# Read partition size
cat /sys/block/sda/sda1/size
```

### /sys/bus — Bus Types

Devices organized by bus type.

```
/sys/bus/
├── pci/               PCI bus
│   ├── devices/       PCI device symlinks
│   └── drivers/       PCI drivers
├── usb/               USB bus
│   ├── devices/       USB device symlinks
│   └── drivers/       USB drivers
├── scsi/              SCSI bus
├── ide/               IDE bus (legacy)
├── i2c/               I2C bus
├── spi/               SPI bus
├── platform/          Platform bus
└── virtio/            VirtIO bus (VMs)
```

```bash
# List USB devices
ls /sys/bus/usb/devices/

# Check which driver handles a USB device
cat /sys/bus/usb/devices/1-1/driver/module/drivers/*/description

# Bind a device to a driver
echo "driver_name" | sudo tee /sys/bus/pci/devices/0000:00:02.0/driver_override
echo "0000:00:02.0" | sudo tee /sys/bus/pci/drivers/<driver>/bind
```

## Practical Examples

### CPU Information and Tuning

```bash
# Number of CPU cores
ls /sys/devices/system/cpu/ | grep "cpu[0-9]" | wc -l

# CPU frequency scaling
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
# powersave, performance, ondemand, schedutil

# Set governor (temporary)
echo performance | sudo tee /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# Read current frequency (kHz)
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq

# CPU temperature (if supported)
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

### Network Interface Configuration

```bash
# Bring interface up/down
echo 1 | sudo tee /sys/class/net/eth0/operstate   # up
echo 0 | sudo tee /sys/class/net/eth0/operstate   # down

# Change MAC address
sudo ip link set eth0 down
echo "aa:bb:cc:dd:ee:ff" | sudo tee /sys/class/net/eth0/address
sudo ip link set eth0 up

# Check driver
readlink /sys/class/net/eth0/device/driver

# View interface statistics
cat /sys/class/net/eth0/statistics/rx_packets
cat /sys/class/net/eth0/statistics/tx_packets
cat /sys/class/net/eth0/statistics/rx_errors
cat /sys/class/net/eth0/statistics/tx_errors
```

### Power Management

```bash
# Check battery status
cat /sys/class/power_supply/BAT0/status
cat /sys/class/power_supply/BAT0/capacity

# Check AC adapter
cat /sys/class/power_supply/AC/online

# Suspend to RAM
echo mem | sudo tee /sys/power/state

# Check wake-on-LAN
cat /sys/class/net/eth0/device/power/wakeup
```

### Hardware Monitoring (Sensors)

```bash
# List available sensors
ls /sys/class/hwmon/

# Read temperatures
cat /sys/class/hwmon/hwmon0/temp1_input
# Temperature in millidegrees Celsius (e.g., 45000 = 45C)

# Read fan speeds
cat /sys/class/hwmon/hwmon0/fan1_input

# Read voltages
cat /sys/class/hwmon/hwmon0/in0_input
# Voltage in millivolts

# Better to use lm-sensors package
sudo apt install lm-sensors
sensors
```

## Uevent Mechanism

When devices are added or removed, the kernel sends uevent notifications.

```bash
# Monitor uevents in real-time
udevadm monitor --udev

# Trigger a uevent for a device
echo add | sudo tee /sys/block/sda/device/uevent

# View uevent data
cat /sys/block/sda/device/uevent
# GENDEV=3
# PHYSDEVPATH=/devices/pci0000:00/0000:00:1f.2/ata1/host0/target0:0:0/0:0:0:0
# PHYSDEVBUS=ata
# PHYSDEVDRIVER=sd
```

## Differences: /proc vs /sys

```
/proc vs /sys Comparison:
┌──────────────────┬──────────────────────┬──────────────────────┐
│  Feature         │  /proc               │  /sys                │
├──────────────────┼──────────────────────┼──────────────────────┤
│  Focus           │  Processes, kernel    │  Hardware, devices   │
│  Filesystem type │  procfs               │  sysfs               │
│  Primary users   │  Process tools (ps)   │  Device tools (udev) │
│  Structure       │  Flat with [pid]/     │  Hierarchical tree   │
│  Writable params │  /proc/sys/           │  Various device files│
│  Device info     │  Limited              │  Comprehensive       │
│  Created by      │  Kernel               │  Kernel              │
│  Mounted at      │  /proc                │  /sys                │
└──────────────────┴──────────────────────┴──────────────────────┘
```

## See Also

- `man sysfs` — Sysfs filesystem documentation
- `man udev` — Device manager
- `lspci`, `lsusb`, `lsblk` — Hardware listing tools
- `man hwmon` — Hardware monitoring
- Chapter 06: [Devices and Device Management](../06-devices/)
