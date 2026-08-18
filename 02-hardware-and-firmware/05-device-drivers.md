# Device Drivers

Device drivers are kernel modules that translate between the kernel's generic interface and specific hardware. They handle initialization, data transfer, interrupt handling, and power management for devices.

## What Are Device Drivers?

```
┌──────────────────────────────────────────────────┐
│                  User Space                       │
│  ┌──────────────────────────────────────────┐    │
│  │          Applications                     │    │
│  │   (cat, dd, ip, aplay, Xorg, etc.)       │    │
│  └────────────────┬─────────────────────────┘    │
├───────────────────┼──────────────────────────────┤
│                  Kernel Space                     │
│  ┌────────────────▼─────────────────────────┐    │
│  │       System Call Interface               │    │
│  │  (open, read, write, ioctl, mmap)        │    │
│  └────────────────┬─────────────────────────┘    │
│  ┌────────────────▼─────────────────────────┐    │
│  │       Subsystem Layer                     │    │
│  │  (VFS, Network Stack, Block I/O)         │    │
│  └────────────────┬─────────────────────────┘    │
│  ┌────────────────▼─────────────────────────┐    │
│  │       Device Driver                       │    │
│  │  ┌────────────┐  ┌────────────────────┐  │    │
│  │  │ Init/Exit  │  │ Interrupt Handler  │  │    │
│  │  │ Functions  │  │                    │  │    │
│  │  └────────────┘  └────────────────────┘  │    │
│  │  ┌────────────┐  ┌────────────────────┐  │    │
│  │  │ Read/Write │  │ DMA Management     │  │    │
│  │  │ Operations │  │                    │  │    │
│  │  └────────────┘  └────────────────────┘  │    │
│  └────────────────┬─────────────────────────┘    │
├───────────────────┼──────────────────────────────┤
│  ┌────────────────▼─────────────────────────┐    │
│  │         Hardware                          │    │
│  │  (NIC, GPU, Storage, Sound, etc.)        │    │
│  └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────┘
```

### Key Responsibilities

| Responsibility | Description |
|----------------|-------------|
| **Initialization** | Configure hardware registers during loading |
| **Interrupt handling** | Respond to hardware events (IRQs, MSI-X) |
| **Data transfer** | Move data between device and memory (PIO, DMA) |
| **Error handling** | Detect and recover from hardware errors |
| **Power management** | Suspend/resume device states |
| **Resource management** | Allocate IRQs, memory regions, DMA channels |

## Driver Types

### Character Drivers

- Interface to **character devices** (byte-stream, no buffering)
- Handle `open()`, `read()`, `write()`, `ioctl()`, `close()`
- Examples: serial ports, terminals, input devices, `/dev/null`

```c
/* Simplified character driver structure */
static int mychar_open(struct inode *inode, struct file *file) { return 0; }
static ssize_t mychar_read(struct file *file, char __user *buf, size_t count, loff_t *pos) { return count; }
static ssize_t mychar_write(struct file *file, const char __user *buf, size_t count, loff_t *pos) { return count; }
static long mychar_ioctl(struct file *file, unsigned int cmd, unsigned long arg) { return 0; }
static int mychar_release(struct inode *inode, struct file *file) { return 0; }

static const struct file_operations mychar_fops = {
    .owner   = THIS_MODULE,
    .open    = mychar_open,
    .read    = mychar_read,
    .write   = mychar_write,
    .ioctl   = mychar_ioctl,
    .release = mychar_release,
};
```

### Block Drivers

- Interface to **block devices** (fixed-size blocks, buffer cache)
- Handle block I/O requests through request queues
- Examples: hard drives, SSDs, loop devices

```c
/* Simplified block driver structure */
static blk_status_t myblock_queue_rq(struct blk_mq_hw_ctx *hctx, const struct blk_mq_queue_data *bd) {
    struct request *req = bd->rq;
    // Process the block I/O request
    return BLK_STS_OK;
}

static const struct blk_mq_ops myblock_mq_ops = {
    .queue_rq = myblock_queue_rq,
};
```

### Network Drivers

- Interface to **network interfaces** (packets, frames)
- Handle `sk_buff` (socket buffer) transmit/receive
- Examples: Ethernet, Wi-Fi, virtual network devices

```c
/* Simplified network driver structure */
static int mynet_open(struct net_device *dev) { return 0; }
static int mynet_stop(struct net_device *dev) { return 0; }
static netdev_tx_t mynet_xmit(struct sk_buff *skb, struct net_device *dev) {
    // Transmit packet
    return NETDEV_TX_OK;
}

static const struct net_device_ops mynet_ops = {
    .ndo_open       = mynet_open,
    .ndo_stop       = mynet_stop,
    .ndo_start_xmit = mynet_xmit,
};
```

### Driver Type Comparison

| Type | Device File | Kernel Interface | I/O Model | Example |
|------|-------------|-----------------|-----------|---------|
| Character | `/dev/ttyS0`, `/dev/input/mouse0` | `file_operations` | Byte stream | Serial port |
| Block | `/dev/sda`, `/dev/nvme0n1` | `block_device_operations`, `blk_mq_ops` | Block I/O | Hard drive |
| Network | N/A (uses sockets) | `net_device_ops` | Packet-based | Ethernet NIC |

## Kernel Modules

### What Is a Kernel Module?

A **kernel module** is a piece of code that can be loaded/unloaded into the kernel at runtime without rebooting. Most drivers are implemented as kernel modules.

### Module Lifecycle

```
Module Load Process
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│ insmod /     │────►│ Module Init  │────►│  Module      │
│ modprobe     │     │ Function     │     │  Running     │
│              │     │ (init)       │     │              │
└─────────────┘     └──────────────┘     └──────┬───────┘
                                                │
┌─────────────┐     ┌──────────────┐     ┌──────▼───────┐
│ rmmod /      │◄────│ Module Exit  │◄────│  Unload      │
│ modprobe -r  │     │ Function     │     │  Requested   │
│              │     │ (cleanup)    │     │              │
└─────────────┘     └──────────────┘     └──────────────┘
```

### Module Commands

```bash
# List loaded modules
lsmod

# Load a module
sudo insmod /path/to/module.ko

# Remove a module
sudo rmmod module_name

# Load module with dependencies
sudo modprobe module_name

# Remove module and its dependencies
sudo modprobe -r module_name

# Get module information
modinfo module_name

# Show module dependencies
modprobe --show-depends module_name
```

### lsmod Output

```bash
$ lsmod
Module                  Size  Used by
nf_conntrack          172032  3 nf_nat,nf_conntrack_netlink,xt_conntrack
nft_counter            16384  2
xt_addrtype            16384  2
br_netfilter           28672  0
bridge                311296  1 br_netfilter
stp                    16384  1 bridge
llc                    16384  2 stp,bridge
overlay               147456  0
snd_hda_intel         102400  3
snd_hda_codec         167936  1 snd_hda_intel
snd_intel_dspcfg       24576  1 snd_hda_intel
soundwire_core         81920  1 snd_intel_dspcfg
i915                 3448832  6
```

| Column | Description |
|--------|-------------|
| Module | Kernel module name |
| Size | Memory used (bytes) |
| Used by | Other modules that depend on this one |

### modinfo Output

```bash
$ modinfo i915
filename:       /lib/modules/6.8.0/kernel/drivers/gpu/drm/i915/i915.ko
license:        GPL and additional rights
description:    Intel Graphics
author:         Intel Corporation
srcversion:     ...
alias:          pci:v00008086d00009A49sv*sd*bc03sc*i*
depends:        drm,drm_kms_helper,video,ttm,i2c-algo-bit
softdep pre:    i2c-i801
intree:         Y
name:           i915
vermagic:       6.8.0 SMP mod_unload
```

| Field | Description |
|-------|-------------|
| filename | Path to module file |
| license | Module license (GPL, MIT, etc.) |
| depends | Other modules required |
| alias | PCI/vendor-device ID aliases |
| vermagic | Kernel version and configuration |
|intree | Whether module is in mainline kernel |

## How Linux Loads Drivers

### Boot-Time Loading

```
Boot Process Driver Loading
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Initramfs   │───►│  Load needed │───►│  Mount root  │
│  (early init)│    │  drivers     │    │  filesystem  │
└──────────────┘    └──────────────┘    └──────┬───────┘
                                               │
┌──────────────┐    ┌──────────────┐    ┌──────▼───────┐
│  Systemd /   │◄───│  Load        │◄───│  Kernel      │
│  rc scripts  │    │  remaining   │    │  detects HW  │
│              │    │  modules     │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
```

### Automatic Loading Methods

| Method | Mechanism |
|--------|-----------|
| **Module alias** | `modprobe` loads modules based on device ID aliases |
| **udev rules** | Rules trigger `modprobe` when specific devices appear |
| **initramfs** | Early modules loaded from initial ramdisk |
| **depmod** | Generates `modules.dep` mapping aliases to modules |
| **modalias** | `/sys/devices/.../modalias` exposes PCI/USB IDs |

```bash
# Generate module dependency database
sudo depmod -a

# View module aliases
modprobe --show-depends i915

# View modalias for a device
cat /sys/bus/pci/devices/0000:00:02.0/modalias

# Auto-load on PCI device detection
echo "i915" | sudo tee /etc/modules-load.d/i915.conf
```

### /etc/modules-load.d/

```bash
# List modules to load at boot
cat /etc/modules-load.d/*.conf
# Example content:
# i915
# kvm
# kvm_intel
```

### /etc/modprobe.d/

```bash
# Module options
cat /etc/modprobe.d/*.conf
# Example:
# options i915 enable_fbc=1
# blacklist nouveau
# install nouveau /bin/false
```

## Module Parameters

```bash
# List parameters for a module
lsmod | head -1 && modinfo i915 | grep parm

# Set parameter at load time
sudo modprobe i915 enable_fbc=1

# Set parameter permanently
echo "options i915 enable_fbc=1" | sudo tee /etc/modprobe.d/i915.conf

# View current parameter value
cat /sys/module/i915/parameters/enable_fbc
```

## Driver Source in the Kernel Tree

The Linux kernel source tree organizes drivers by subsystem:

```
drivers/
├── block/          # Block device drivers
├── char/           # Character device drivers
├── gpu/            # Graphics drivers (i915, amdgpu, nouveau)
├── hwmon/          # Hardware monitoring (sensors)
├── i2c/            # I2C bus drivers
├── infiniband/     # InfiniBand/RDMA
├── input/          # Input devices (keyboard, mouse, touchscreen)
├── interconnect/   # Interconnect (NoC) drivers
├── irqchip/        # Interrupt controller drivers
├── isdn/           # ISDN drivers
├── lightnvm/       # Open-Channel SSD
├── md/             # Multiple devices (RAID)
├── media/          # Video capture and DVB
├── memory/         # Memory controller drivers
├── mfd/            # Multi-function devices
├── misc/           # Miscellaneous drivers
├── mtd/            # Memory Technology Devices (flash)
├── net/            # Network device drivers
├── nvme/           # NVMe drivers
├── OF/             # Open Firmware (Device Tree) helpers
├── parport/        # Parallel port
├── pci/            # PCI subsystem
├── pcmcia/         # PCMCIA
├──/perf/           # Performance monitoring
├── phy/            # PHY (physical layer) drivers
├── platform/       # Platform-specific drivers
├── pnp/            # Plug and Play
├── power/          # Power management
├── rapidio/        # RapidIO
├── regulator/      # Voltage regulators
├── reset/          # Reset controllers
├── rpmsg/          # Remote processor messaging
├── rtc/            # Real-time clock
├── scsi/           # SCSI subsystem
├── soc/            # SoC (System on Chip) drivers
├── soundwire/      # SoundWire
├── ssb/            # Sonics Silicon Backplane
├── staging/        # Drivers not yet ready for mainline
├── target/         # SCSI target
├── thermal/        # Thermal management
├── uio/            # Userspace I/O
├── usb/            # USB subsystem
├── vdso/           # Virtual Dynamic Shared Object
├── vfio/           # Virtual Function I/O
├── video/          # Framebuffer and display
└── xen/            # Xen hypervisor drivers
```

## /sys and /proc for Driver Info

```bash
# View driver binding for a PCI device
lspci -k

# View sysfs driver info
ls /sys/bus/pci/devices/0000:00:02.0/driver
readlink /sys/bus/pci/devices/0000:00:02.0/driver

# View device attributes
ls /sys/bus/pci/devices/0000:00:02.0/

# View loaded driver versions
lsmod | sort

# Kernel log (driver messages)
dmesg | grep -i "driver\|loaded\|probe"
```

## Kernel Module Compilation

```bash
# From kernel source tree
make M=drivers/net/ethernet/intel/e1000e modules

# Install modules
sudo make modules_install

# From external source
make -C /lib/modules/$(uname -r)/build M=$(pwd) modules

# Sign module for Secure Boot (see 08-secure-boot.md)
sudo /usr/lib/linux-kbuild-$(uname -r | cut -d. -f1-2)/scripts/sign-file \
    sha256 /var/lib/shim-signed/mok/MOK.priv \
    /var/lib/shim-signed/mok/MOK.der \
    module.ko
```

## Related Topics

- [Devices](04-devices.md) — Device files and major/minor numbers
- [CPU](01-cpu.md) — CPU architecture drivers use
- [Secure Boot](08-secure-boot.md) — Module signing requirements
- [BIOS](06-bios.md) — Firmware driver initialization
- [UEFI](07-uefi.md) — UEFI driver model
