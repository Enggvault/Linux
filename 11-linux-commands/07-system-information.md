# System Information Commands

## Overview

System information commands provide details about the hardware, kernel, hostname, uptime, and current state of the Linux machine. 

---

## Why This Matters

When logging into an unfamiliar server, your first steps should always be to identify the operating system, the hardware specifications, and the system load. This provides context before you begin troubleshooting, updating, or configuring the machine.

---

## `uname` (Unix Name)

Prints basic information about the operating system and the kernel.

### Syntax
```bash
uname [options]
```

### Common Options
* `-r`: Print the kernel release (version).
* `-m`: Print the machine hardware architecture (e.g., `x86_64` or `aarch64`).
* `-a`: Print all system information.

### Examples
```bash
$ uname -r
6.1.0-18-amd64

$ uname -a
Linux webserver-01 6.1.0-18-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.76-1 x86_64 GNU/Linux
```

---

## `/etc/os-release`

While not a command, reading this file is the modern standard for determining exactly which Linux distribution and version you are running.

### Example
```bash
$ cat /etc/os-release
PRETTY_NAME="Ubuntu 22.04.4 LTS"
NAME="Ubuntu"
VERSION_ID="22.04"
...
```

---

## `hostname` and `hostnamectl`

Manages the system's hostname (the network name of the machine).

### `hostname`
Prints or temporarily sets the system hostname.
```bash
$ hostname
webserver-01
```

### `hostnamectl`
(Available on systems with systemd). Used to view detailed hostname info or set the hostname permanently.
```bash
# View detailed system info
$ hostnamectl

# Set a new hostname permanently
$ sudo hostnamectl set-hostname database-01
```

---

## `uptime`

Tells you how long the system has been running, how many users are currently logged in, and the system load averages.

### Example
```bash
$ uptime
 14:32:01 up 45 days,  2:14,  1 user,  load average: 0.15, 0.08, 0.05
```

### Understanding Load Average
The load average displays three numbers: the 1-minute, 5-minute, and 15-minute averages. It represents the number of processes waiting for CPU time or disk I/O.
* A load of `1.0` on a single-core CPU means the CPU is at exactly 100% capacity.
* A load of `4.0` on a 4-core CPU means the system is at 100% capacity.

---

## `free`

Displays the total amount of free and used physical memory (RAM) and swap memory in the system.

### Common Options
* `-h`: Human-readable format (prints in MB/GB instead of bytes).

### Example
```bash
$ free -h
               total        used        free      shared  buff/cache   available
Mem:            15Gi       2.5Gi       8.0Gi       150Mi       4.5Gi        12Gi
Swap:          2.0Gi          0B       2.0Gi
```
*(Note: "buff/cache" memory is effectively free memory, as Linux will drop caches immediately if an application needs RAM).*

---

## Hardware Information

### `lscpu`
Displays information about the CPU architecture, number of cores, threads, and vendor.
```bash
lscpu
```

### `lsblk` (List Block Devices)
Displays a tree structure of all storage devices, partitions, and their mount points. Very useful before formatting or mounting drives.
```bash
lsblk
```

### `lsusb` and `lspci`
Lists USB devices and PCI buses/devices respectively. Used to verify if hardware (like a graphics card or network adapter) is detected by the kernel.
```bash
lsusb
lspci
```

---

## `dmesg` (Display Message)

Prints the message buffer of the kernel. This is essential for troubleshooting hardware issues, checking boot messages, or seeing why a USB drive wasn't recognized.

### Example
```bash
# View kernel logs
dmesg

# Follow kernel logs in real-time (useful when plugging in new hardware)
dmesg -w

# Search for hardware errors
dmesg | grep -i "error"
```

---

## Key Takeaways

* Check `/etc/os-release` to find out what distribution you are working on.
* `uptime` provides a quick health check via the load averages.
* `free -h` shows memory usage, but remember that the "available" column is more important than the "free" column due to caching.
* Use `lsblk` to understand disk layouts, and `dmesg` to debug hardware/driver issues.
