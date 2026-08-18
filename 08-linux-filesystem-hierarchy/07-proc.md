# The /proc Directory — Process and Kernel Information

## Overview

`/proc` is a **virtual filesystem** that provides an interface to kernel data structures. It is not stored on disk — it is generated on-the-fly by the kernel at runtime. It contains information about running processes, kernel parameters, hardware, and system status.

```
/proc/
├── [pid]/             Process-specific directories
├── cpuinfo            CPU information
├── meminfo            Memory usage statistics
├── loadavg            System load averages
├── uptime             System uptime
├── version            Kernel version string
├── filesystems        Supported filesystems
├── interrupts         Interrupt statistics
├── io                 I/O statistics
├── net/               Network statistics
├── sys/               Kernel parameters (writable)
├── modules            Loaded kernel modules
├── cmdline            Kernel boot parameters
├── mounts             Current mount points
├── partitions         Disk partition info
├── stat               System-wide statistics
├── diskstats          Disk I/O statistics
├── vm/                Virtual memory statistics
└── buddyinfo          Memory fragmentation info
```

## Why This Matters

- **Process inspection**: Every running process has a directory under `/proc/[pid]/` with its state, memory maps, open files, and more.
- **System monitoring**: Tools like `top`, `ps`, `free`, and `lscpu` read from `/proc`.
- **Kernel tuning**: Writing to `/proc/sys/` files changes kernel parameters at runtime.
- **Troubleshooting**: `/proc` is the first place to look for system information.

## Key Files

### /proc/cpuinfo — CPU Information

```bash
cat /proc/cpuinfo
```

```
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 142
model name      : Intel(R) Core(TM) i7-10700K CPU @ 3.80GHz
stepping        : 5
microcode       : 0xf4
cpu MHz         : 3800.000
cache size      : 12288 KB
physical id     : 0
siblings        : 16
core id         : 0
cpu cores       : 8
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep ...
bogomips        : 7599.99

processor       : 1
...
```

```bash
# Count CPUs
grep -c ^processor /proc/cpuinfo

# Get CPU model
grep "model name" /proc/cpuinfo | head -1

# Check CPU features
grep "flags" /proc/cpuinfo | head -1
```

### /proc/meminfo — Memory Statistics

```bash
cat /proc/meminfo
```

```
MemTotal:       16384000 kB
MemFree:         4096000 kB
MemAvailable:   10240000 kB
Buffers:          512000 kB
Cached:          3072000 kB
SwapCached:        12800 kB
Active:          8192000 kB
Inactive:        4096000 kB
SwapTotal:       8192000 kB
SwapFree:        7168000 kB
Dirty:             12800 kB
Writeback:             0 kB
Shmem:            256000 kB
Slab:             512000 kB
SReclaimable:     384000 kB
SUnreclaim:       128000 kB
```

```bash
# Summary of memory
free -h

# Parse specific values
awk '/^MemTotal/ {print $2}' /proc/meminfo
awk '/^MemAvailable/ {print $2}' /proc/meminfo
```

### /proc/loadavg — Load Averages

```bash
cat /proc/loadavg
# 0.52 0.38 0.29 2/487 12345
#
# Fields:
#   1-minute average load
#   5-minute average load
#   15-minute average load
#   Running processes / Total processes
#   Most recent PID
```

### /proc/uptime

```bash
cat /proc/uptime
# 123456.78 246913.56
#
# Fields:
#   Total uptime in seconds
#   Total idle time in seconds
```

```bash
# Convert to human-readable
uptime_in_days=$(awk '{print int($1/86400)}' /proc/uptime)
echo "Uptime: $uptime_in_days days"
```

### /proc/version

```bash
cat /proc/version
# Linux version 5.15.0-76-generic (buildd@lcy02-amd64-041)
# (gcc (Ubuntu 11.3.0-1ubuntu1~22.04.1) 11.3.0, GNU ld ...)
```

### /proc/filesystems

```bash
cat /proc/filesystems
# nodev   sysfs
# nodev   tmpfs
# nodev   bdev
# nodev   proc
# nodev   cgroup
# nodev   devpts
# nodev   overlay
#        ext3
#        ext2
#        ext4
#        vfat
#        ntfs
#        fuseblk
```

### /proc/modules — Loaded Kernel Modules

```bash
cat /proc/modules
# Alternatively use:
lsmod

# Example output:
# Module                  Size  Used by
# nf_conntrack          139264  6
# overlay                81920  2
# dm_thin_pool          94208  0
```

### /proc/cmdline — Kernel Boot Parameters

```bash
cat /proc/cmdline
# BOOT_IMAGE=/vmlinuz-5.15.0-76-generic root=UUID=1234-5678 ro quiet splash
```

### /proc/mounts — Current Mount Points

```bash
cat /proc/mounts
# Alternatively use:
findmnt
mount
```

## Process Information — /proc/[pid]/

Every running process has a numbered directory containing detailed information.

```
/proc/[pid]/
├── cmdline         Command line arguments
├── environ         Environment variables
├── status          Process status (human-readable)
├── stat            Process status (machine-readable)
├── maps            Memory map
├── smaps           Detailed memory map
├── fd/             Open file descriptors (symlinks)
├── fdinfo/         File descriptor information
├── exe             Symlink to executable
├── cwd             Symlink to current working directory
├── root            Symlink to process root directory
├── comm            Process name
├── exe              Path to executable binary
├── limits          Resource limits
├── io              I/O statistics
├── oom_score       OOM killer score
├── oom_score_adj   OOM killer adjustment
├── ns/             Namespace information
├── cgroup          Cgroup membership
├── stack           Kernel stack trace
├── wchan           Wait channel
├── syscall         System call info
├──mountinfo        Mount namespace info
└── personality      Execution domain
```

### Inspecting a Process

```bash
PID=1234

# Command that started the process
cat /proc/$PID/cmdline | tr '\0' ' '

# Environment variables
cat /proc/$PID/environ | tr '\0' '\n'

# Current working directory
readlink /proc/$PID/cwd

# Executable path
readlink /proc/$PID/exe

# Open file descriptors
ls -la /proc/$PID/fd

# Memory usage
cat /proc/$PID/status | grep -i vm

# Resource limits
cat /proc/$PID/limits

# Process tree
pstree $PID
cat /proc/$PID/status | grep PPid
```

## Practical Examples

### Monitoring System Resources

```bash
# Real-time memory usage
watch -n 1 'free -h'

# Check open files count for a process
ls /proc/$PID/fd | wc -l

# Check process memory map
pmap $PID
cat /proc/$PID/maps

# Find process by open port
ss -tlnp
fuser 80/tcp
```

### Kernel Parameter Tuning via /proc/sys/

```bash
# View a parameter
cat /proc/sys/net/ipv4/ip_forward

# Set a parameter (temporary, lost on reboot)
sudo sysctl -w net.ipv4.ip_forward=1
# Equivalent to:
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward

# Make permanent in /etc/sysctl.conf
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### Useful /proc/sys Paths

```bash
# Network tuning
/proc/sys/net/ipv4/ip_forward          IP forwarding
/proc/sys/net/core/somaxconn           Max socket connections
/proc/sys/net/ipv4/tcp_max_syn_backlog Max SYN backlog
/proc/sys/net/ipv4/tcp_fin_timeout     FIN timeout

# Memory tuning
/proc/sys/vm/swappiness                Swap aggressiveness
/proc/sys/vm/overcommit_memory         Memory overcommit
/proc/sys/vm/dirty_ratio               Dirty page ratio

# Security
/proc/sys/kernel/randomize_va_space    ASLR (2=full)
/proc/sys/net/ipv4/conf/all/rp_filter Reverse path filtering
/proc/sys/net/ipv4/icmp_echo_ignore_broadcasts
```

## See Also

- `man proc` — /proc filesystem documentation
- `man sysctl` — Kernel parameter management
- `man ps` — Process status
- `man top` — Process monitor
- Chapter 09: [System Services](../09-system-services/)
- Chapter 10: [Monitoring and Troubleshooting](../10-monitoring/)
