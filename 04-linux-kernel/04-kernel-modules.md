# Kernel Modules

Kernel modules are pieces of code that can be loaded and unloaded into the kernel at runtime, extending its functionality without requiring a reboot or recompilation.

---

## What Are Kernel Modules?

Kernel modules (also called **Loadable Kernel Modules** or **LKM**) allow the kernel to be extended dynamically. Instead of compiling every feature into the kernel image, modules are compiled separately and loaded on demand.

### Benefits

| Benefit | Description |
|---|---|
| **Modularity** | Only load what you need; reduce kernel memory footprint |
| **Rapid development** | Test code without rebooting |
| **Vendor independence** | Hardware vendors ship modules without mainline inclusion |
| **On-demand loading** | Load drivers only when hardware is detected |
| **Easy updates** | Update a module without rebuilding the entire kernel |

### Module Types

| Type | Description | Examples |
|---|---|---|
| **Device Drivers** | Interface with hardware | `e1000e`, `iwlwifi`, `usb-storage` |
| **Filesystem** | Filesystem implementations | `ntfs3`, `cifs`, `nfs` |
| **Network Protocol** | Network filters, tunnelling | `nf_conntrack`, `vxlan`, `wireguard` |
| **System Feature** | Kernel features (seccomp, audit) | `kvm`, `kvm_intel`, `fuse` |

---

## Module Files: `.ko` Files

Modules are compiled into `.ko` (kernel object) files:

```bash
# Find a module
$ find /lib/modules/$(uname -r) -name "*.ko"
/lib/modules/6.6.52-generic/kernel/drivers/net/ethernet/intel/e1000e/e1000e.ko
/lib/modules/6.6.52-generic/kernel/fs/ext4/ext4.ko
/lib/modules/6.6.52-generic/kernel/net/wireless/cfg80211.ko
```

### File Structure

```
/lib/modules/$(uname -r)/
├── kernel/
│   ├── drivers/
│   │   ├── net/
│   │   ├── usb/
│   │   ├── gpu/
│   │   └── ...
│   ├── fs/
│   ├── net/
│   └── ...
├── modules.alias          # Device name → module mapping
├── modules.alias.bin      # Binary form of modules.alias
├── modules.dep            # Module dependency information
├── modules.dep.bin        # Binary form
├── modules.description    # Human-readable module descriptions
├── modules.devname         # Device name mappings
├── modules.softdep        # Soft dependency declarations
├── modules.symbols        # Exported symbol table
└── modules.symbols.bin    # Binary form
```

### Module Metadata

```bash
# View module information
$ modinfo /lib/modules/$(uname -r)/kernel/drivers/net/ethernet/intel/e1000e/e1000e.ko
filename:       /lib/modules/6.6.52-generic/kernel/drivers/net/ethernet/intel/e1000e/e1000e.ko
license:        GPL v2
description:    Intel(R) PRO/1000 Network Driver
author:         Intel Corporation, <linux.nics@intel.com>
srcversion:     1A6F9A0B4C2D3E4F5G6H7I8
alias:          pci:v00008086d000015B8sv*sd*bc02sc00i00
alias:          pci:v00008086d00001557sv*sd*bc02sc00i00
depends:        ptp
retpoline:      Y
name:           e1000e
vermagic:       6.6.52-generic SMP preempt mod_unload
```

---

## Module Management Commands

### `insmod` — Install Module (Direct)

```bash
# Load a module directly by file path (no dependency resolution)
$ sudo insmod /lib/modules/$(uname -r)/kernel/drivers/net/ethernet/intel/e1000e/e1000e.ko

# With parameters
$ sudo insmod /path/to/module.ko param1=value1 param2=value2
```

| Feature | Details |
|---|---|
| **Dependency resolution** | None — loads only the specified module |
| **Module path** | Must provide full path to `.ko` file |
| **Use case** | Debugging, manual loading |

### `rmmod` — Remove Module

```bash
# Remove a module by name
$ sudo rmmod e1000e

# Force removal (dangerous)
$ sudo rmmod -f e1000e
```

### `lsmod` — List Loaded Modules

```bash
$ lsmod
Module                  Size  Used by
nls_iso8859_1          16384  0
usb_storage            81920  0
hid_generic            16384  0
usbhid                 65536  0
hid                   139264  2 usbhid,hid_generic
e1000e                290816  0
cfg80211              987136  1 iwlwifi
iwlwifi               393216  0
```

| Column | Meaning |
|---|---|
| **Module** | Module name |
| **Size** | Memory used (bytes) |
| **Used by** | Modules that depend on this one (reference count) |

### `modprobe` — Intelligent Module Loading

```bash
# Load module and its dependencies
$ sudo modprobe e1000e

# Remove module and unused dependencies
$ sudo modprobe -r e1000e

# Show what would be done (dry run)
$ modprobe --show-depends e1000e
```

---

## `modprobe` vs `insmod`

| Feature | `modprobe` | `insmod` |
|---|---|---|
| **Dependency handling** | Resolves and loads all dependencies | No dependency resolution |
| **Module path** | Uses module name (searches `/lib/modules/`) | Requires full path to `.ko` file |
| **Module alias** | Supports aliases | Does not resolve aliases |
| **Blacklist** | Respects blacklist configuration | Ignores blacklist |
| **Auto-remove** | Can remove unused dependencies | Removes only specified module |
| **Use case** | Production, normal operations | Debugging, special cases |

### Example Workflow

```bash
# Using insmod (must load dependencies first)
$ sudo insmod /lib/modules/$(uname -r)/kernel/drivers/net/wireless/cfg80211.ko
$ sudo insmod /lib/modules/$(uname -r)/kernel/drivers/net/wireless/iwlwifi.ko

# Using modprobe (loads everything automatically)
$ sudo modprobe iwlwifi    # Automatically loads cfg80211 first
```

---

## Module Parameters

Modules can accept parameters at load time to configure behavior.

### Listing Available Parameters

```bash
# View parameters for a specific module
$ modinfo -p e1000e
parm:           IntMode:Change Interrupt Mode (0 [MSI], 1 [MSI-X], 2 [legacy]) (int)
parm:           RxQueues:Number of receive queues (0-4) (int)
parm:           TxQueues:Number of transmit queues (0-4) (int)
parm:           InterruptMode:Change Interrupt Mode (0 [MSI], 1 [MSI-X], 2 [legacy]) (int)

# View currently set parameters
$ cat /sys/module/e1000e/parameters/
IntMode  RxQueues  TxQueues
```

### Setting Parameters

```bash
# At load time
$ sudo modprobe e1000e IntMode=1 TxQueues=2

# Via modprobe config
$ echo "options e1000e IntMode=1 TxQueues=2" | sudo tee /etc/modprobe.d/e1000e.conf

# Runtime (for parameters that support it)
$ echo 1 | sudo tee /sys/module/e1000e/parameters/IntMode
```

### Defining Parameters in Module Code

```c
#include <linux/module.h>
#include <linux/moduleparam.h>

static int max_devices = 4;
module_param(max_devices, int, 0644);
MODULE_PARM_DESC(max_devices, "Maximum number of devices to support");

static char *driver_name = "mydriver";
module_param(driver_name, charp, 0644);
MODULE_PARM_DESC(driver_name, "Name of the driver");

static int rates[] = {100, 200, 400};
module_param_array(rates, int, NULL, 0644);
MODULE_PARM_DESC(rates, "Array of supported data rates");
```

---

## Module Blacklisting

Blacklisting prevents a module from loading automatically at boot.

### Methods

```bash
# Method 1: Create blacklist file
$ echo "blacklist nouveau" | sudo tee /etc/modprobe.d/blacklist-nouveau.conf

# Method 2: Use install directive to prevent loading entirely
$ echo "install nouveau /bin/false" | sudo tee /etc/modprobe.d/blacklist-nouveau.conf

# Method 3: Blacklist + alias override
$ cat <<EOF | sudo tee /etc/modprobe.d/blacklist-nouveau.conf
blacklist nouveau
options nouveau modeset=0
alias nouveau off
EOF
```

### Common Blacklists

| Module | Reason |
|---|---|
| `nouveau` | Conflicts with proprietary NVIDIA driver |
| `floppy` | No floppy drive; reduces boot noise |
| `snd_pcsp` | PC speaker audio; not needed |
| `cramfs` | Legacy filesystem; security hardening |
| `freevxfs` | Filesystem; security hardening |
| `hfs`, `hfsplus` | Apple filesystems; not needed on Linux-only systems |

### Verify Blacklist

```bash
# Check if a module is blacklisted
$ grep -r "blacklist nouveau" /etc/modprobe.d/
/etc/modprobe.d/blacklist-nouveau.conf:blacklist nouveau

# Verify module is not loaded
$ lsmod | grep nouveau
(no output)

# Check module info
$ modinfo nouveau | grep "alias"
alias:          pci:v000010DEd0000*sv*sd*bc03sc02i00*
```

---

## Module Auto-Loading

The kernel can automatically load modules when hardware or resources are needed.

### Trigger Methods

| Trigger | Mechanism | Description |
|---|---|---|
| **Hardware detection** | `modules.alias` | udev triggers module load on device event |
| **Block devices** | `modules.dep` | Requested when mounting filesystems |
| **Network** | `modules.dep` | Protocol modules loaded on socket creation |
| **System calls** | `modules.dep` | Missing syscall support triggers module load |
| **Manual** | `/sbin/modprobe` | Invoked by udev, systemd, or scripts |

### udev and Module Loading

```bash
# udev rules that trigger module loading
$ udevadm info --query=property /dev/sda
ID_VENDOR_ID=0bc2
ID_MODEL=Portable
ID DRIVE LUN ID=0
...

# udev triggers modprobe for matching modules
$ cat /lib/udev/rules.d/80-drivers.rules
# ... kernel events trigger modprobe calls
```

### Module Loading at Boot

```bash
# Modules loaded at boot (in /etc/modules or /etc/modules-load.d/)
$ cat /etc/modules-load.d/custom.conf
# Load custom modules at boot
i2c-dev
vfio-pci

# systemd-modules-load service
$ systemctl status systemd-modules-load
```

### Module Loading via systemd

```bash
# systemd can load modules on demand
$ systemd-modules-load.service

# Check loaded modules
$ systemctl status systemd-modules-load

# View module load failures
$ journalctl -u systemd-modules-load
```

---

## Module Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                    MODULE LIFECYCLE                           │
│                                                               │
│  ┌──────────┐    modprobe/insmod                             │
│  │  Module   │──────────────────────► LOADED                 │
│  │  (.ko)    │                        │                      │
│  └──────────┘                        │                      │
│                                      │                      │
│                          init_module() │                      │
│                          (module_init) │                      │
│                                      │                      │
│                                      ▼                      │
│                              ┌──────────────┐               │
│                              │   Running     │               │
│                              │  (Registered) │               │
│                              └──────┬───────┘               │
│                                     │                        │
│                          exit_module() │                      │
│                          (module_exit) │                      │
│                                     │                        │
│              rmmod/modprobe -r      │                        │
│                                     ▼                        │
│                              ┌──────────────┐               │
│                              │   Unloaded    │               │
│                              └──────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

### Key Module Macros

```c
#include <linux/module.h>
#include <linux/init.h>

static int __init my_init(void)
{
    /* Called when module is loaded */
    pr_info("Module loaded\n");
    return 0;  /* 0 = success, negative = error */
}

static void __exit my_exit(void)
{
    /* Called when module is unloaded */
    pr_info("Module unloaded\n");
}

module_init(my_init);    /* Register init function */
module_exit(my_exit);    /* Register exit function */

MODULE_LICENSE("GPL v2");
MODULE_AUTHOR("Author Name");
MODULE_DESCRIPTION("Description of the module");
MODULE_VERSION("1.0");
```

### Reference Counting

Modules track their usage via reference counts:

```bash
# Check module reference count
$ cat /sys/module/e1000e/refcnt
1

# Module cannot be removed when refcnt > 0
$ sudo rmmod e1000e
rmmod: ERROR: Module e1000e is in use
```

---

## Module Signing and Security

### Module Signature Verification

```bash
# Check if kernel enforces module signature verification
$ cat /proc/config.gz | gunzip | grep MODULE_SIG
CONFIG_MODULE_SIG=y
CONFIG_MODULE_SIG_FORCE=y
CONFIG_MODULE_SIG_ALL=y

# Modules must be signed to load on signed kernels
$ modinfo e1000e | grep signer
signer:         Build time configured key
sig_id:         PKCS#7
```

### Secure Boot and Module Signing

| Feature | Description |
|---|---|
| **CONFIG_MODULE_SIG** | Enable module signing |
| **CONFIG_MODULE_SIG_FORCE** | Only load signed modules |
| **CONFIG_MODULE_SIG_ALL** | Sign all modules during build |
| **MOK (Machine Owner Key)** | Custom key for unsigned modules on Secure Boot |

---

## Common Module Operations

```bash
# Find module for a device
$ modinfo --field author e1000e
Intel Corporation, <linux.nics@intel.com>

# Find which module handles a device
$ lspci -k | grep -A2 "Ethernet"
02:00.0 Ethernet controller: Intel Corporation Ethernet Connection I219-V
        Subsystem: Dell Ethernet Connection I219-V
        Kernel driver in use: e1000e
        Kernel modules: e1000e

# Find module for a USB device
$ lsusb -t
/:  Bus 02.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/4p, 5000M

# Check module dependencies
$ modprobe --show-depends iwlwifi
insmod /lib/modules/6.6.52-generic/kernel/drivers/net/wireless/cfg80211.ko
insmod /lib/modules/6.6.52-generic/kernel/net/wireless/lib80211.ko
insmod /lib/modules/6.6.52-generic/kernel/drivers/net/wireless/iwlwifi.ko

# Extract module from running kernel
$ cat /proc/kcore > /tmp/kcore  # (not recommended)

# View loaded module count
$ lsmod | wc -l
52
```

---

## Related Topics

| Topic | Chapter |
|---|---|
| Kernel overview | [Kernel Overview](01-kernel-overview.md) |
| Kernel space | [Kernel Space](02-kernel-space.md) |
| Kernel subsystems | [Kernel Subsystems](03-kernel-subsystems.md) |
| System calls | [System Calls](05-system-calls.md) |
| Device management | [Device Management](../16-device-management/) |
| Kernel compilation | [Compilation and Build System](../20-compilation-and-build-system/) |
| Kernel security | [Linux Security](../17-linux-security/) |
| Package management | [Package Management](../18-package-management/) |
