# 07 - Swap

## What Is Swap

Swap is the mechanism that extends physical RAM by moving inactive memory pages
to a dedicated area on disk (swap space). When RAM is full, the kernel selects
least-recently-used pages and writes them to swap, freeing physical frames for
active use.

```
Without Swap:
  RAM full --> OOM Killer activates --> processes killed

With Swap:
  RAM full --> inactive pages written to swap (disk) --> RAM freed
               --> active processes continue running
               --> swapped pages restored on access (swap-in)
```

### How Swap Works

```
Normal operation (all pages in RAM):
+--------+--------+--------+--------+
| Page A | Page B | Page C | Page D |  (RAM)
+--------+--------+--------+--------+

Under memory pressure:
1. Kernel selects Page C and Page D as least-recently-used
2. Writes them to swap partition on disk

+--------+--------+
| Page A | Page B |  (RAM - freed pages)
+--------+--------+

Swap Partition (Disk):
+--------+--------+
| Page C | Page D |  (on disk, compressed or raw)
+--------+--------+

3. Process accesses Page C -> page fault -> swap-in (slow: ~ms)
4. Kernel selects another page to evict if needed
```

## Swap Partitions vs Swap Files

### Swap Partition

```
Dedicated disk partition used exclusively for swap:

Disk Layout:
+----------+----------+----------+-------------------+
| Boot     | Root FS  | Swap     | Other partitions  |
| (MBR/    | (ext4)   | (swap)   | (xfs, etc.)       |
|  GPT)    |          |          |                   |
+----------+----------+----------+-------------------+

Advantages:
- No filesystem overhead
- Slightly faster (direct block access)
- No fragmentation
- Predictable performance

Disadvantages:
- Fixed size (requires repartitioning to resize)
- Wastes disk space when not in use
- Cannot be moved or easily resized
```

### Swap File

```
Regular file on a filesystem used as swap:

Filesystem:
+--------+--------+--------+--------+
| File A | swap   | File B | File C |
|        | file   |        |        |
+--------+--------+--------+--------+

Advantages:
- Easy to create/remove/resize
- No repartitioning needed
- Can be on any filesystem
- Can be moved or compressed

Disadvantages:
- Filesystem overhead
- May fragment on non-contiguous allocation
- Some filesystems require special handling
- Slightly slower than partition
```

### Creating Swap

```bash
# === Swap Partition ===
# 1. Create partition (using fdisk, parted, or gdisk)
# 2. Set partition type to Linux swap (type 82)
# 3. Format as swap
sudo mkswap /dev/sda2

# 4. Enable swap
sudo swapon /dev/sda2

# === Swap File ===
# 1. Create file
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048   # 2 GB
# Or more efficiently:
sudo fallocate -l 2G /swapfile    # not supported on all filesystems
# Use dd if fallocate not available or filesystem doesn't support it

# 2. Set permissions (must be root-only readable)
sudo chmod 600 /swapfile

# 3. Format as swap
sudo mkswap /swapfile

# 4. Enable swap
sudo swapon /swapfile

# 5. Make permanent in /etc/fstab:
# /swapfile  none  swap  sw  0  0
# Or for partition:
# /dev/sda2  none  swap  sw  0  0
```

### Managing Swap

```bash
# Show current swap status
swapon --show
# NAME       TYPE      SIZE  USED  PRIO
# /dev/sda2  partition 2G    512M  -2
# /swapfile  file      1G    100M  -3

# Disable swap
sudo swapoff /dev/sda2
sudo swapoff /swapfile

# Remove swap file
sudo swapoff /swapfile
sudo rm /swapfile

# Prioritize swap devices (lower number = higher priority)
sudo swapon -p 10 /dev/sda2     # priority 10
sudo swapon -p 5 /swapfile      # priority 5

# View swap priority
cat /proc/swaps
# Filename                Type       Size   Used  Priority
# /dev/sda2               partition  2G     512M  -2
# /swapfile               file       1G     100M  -3
```

## Swappiness

Swappiness controls how aggressively the kernel moves pages to swap.

```
/proc/sys/vm/swappiness

Range: 0 - 200 (default: 60)
- 0:  Only swap when absolutely necessary (avoid swap unless critical)
- 1:  Minimum swappiness (aggressive file cache reclaim before swap)
- 60: Default (balanced between file cache and anonymous pages)
- 100: Even swap and file cache reclaim rates
- 200: Aggressive swapping (for special workloads)
```

### How Swappiness Affects Reclaim

```
Reclaim decision:

swappiness = 0 (default in some distros):
  File cache reclaim: 100%
  Anonymous (swap) reclaim: 0% (almost never swap)

swappiness = 60 (default):
  File cache reclaim: ~60%
  Anonymous (swap) reclaim: ~40%

swappiness = 100:
  File cache reclaim: ~50%
  Anonymous (swap) reclaim: ~50%
```

### Setting Swappiness

```bash
# View current swappiness
cat /proc/sys/vm/swappiness

# Temporary change (lost on reboot)
sudo sysctl -w vm.swappiness=10

# Permanent change
echo "vm.swappiness=10" | sudo tee -a /etc/sysctl.conf

# Or in /etc/sysctl.d/99-custom.conf:
# vm.swappiness = 10

# Database server (minimize swapping):
sysctl -w vm.swappiness=1

# Desktop system (balanced):
sysctl -w vm.swappiness=60

# Container/VM host (allow some swap):
sysctl -w vm.swappiness=30
```

## zswap and zram

### zswap

zswap is a compressed write-back cache for swap pages. When a page is swapped
out, zswap compresses it and stores it in a dynamically allocated RAM-based
memory pool.

```
Traditional Swap:
  Page --> Disk (slow, uncompressed)

zswap:
  Page --> Compress --> Store in RAM pool (fast, compressed)
                       |
                       +--> If pool full, write to disk swap

Benefits:
- Reduces disk I/O for swap
- Compression ratio 2:1 to 3:1 typical
- Faster than disk access
- Reduces SSD wear
```

```bash
# Enable zswap (kernel parameter)
# Add to /etc/default/grub:
# GRUB_CMDLINE_LINUX="zswap.enabled=1"

# Check zswap status
cat /sys/module/zswap/parameters/enabled
cat /sys/kernel/debug/zswap/

# zswap pool allocator
cat /sys/module/zswap/parameters/zpool
# zpool allocator (zbud or z3fold)

# zswap stats
cat /sys/kernel/debug/zswap/
# same_page_reclaims, pool_limit_rejects, etc.
```

### zram

zram creates a compressed block device in RAM that can be used as swap.
Unlike zswap (which is a cache layer), zram is a full block device.

```
zram Architecture:

Application
    |
    v
Swap subsystem
    |
    v
+--------------------+
|   zram device      |  <-- Compressed block device in RAM
|   (e.g., /dev/zram0)|
|                    |
| Compressed pages   |
| stored in RAM      |
+--------------------+

Benefits:
- No disk I/O needed for swap
- Much faster than disk-based swap
- Reduces wear on SSDs
- Configurable compression algorithms
```

```bash
# Setup zram (using zramctl)
sudo modprobe zram
sudo zramctl /dev/zram0 --algorithm lz4 --size 4G
sudo mkswap /dev/zram0
sudo swapon -p 100 /dev/zram0

# Or using systemd-zram-setup (on systemd-based systems)
# Usually configured via /etc/systemd/zram-generator.conf

# Check zram status
zramctl
# NAME       ALGORITHM DISKSIZE  DATA COMPR  TOTAL STREAMS MOUNTPOINT
# /dev/zram0 lz4            4G   2G  680M  700M       4

# Compression algorithms available
cat /sys/block/zram0/comp_algorithm
# lz4 lz4hc lzo lzo-rle zstd

# Change algorithm
echo lz4 > /sys/block/zram0/comp_algorithm
```

### zswap vs zram

| Feature | zswap | zram |
|---------|-------|------|
| Type | Cache layer (write-back) | Block device |
| Backend | Needs real swap device | Standalone (no backend needed) |
| Compression | Compresses before writing to disk | Compresses all swapped pages |
| Disk needed | Yes (fallback to disk) | No (RAM only) |
| Use case | Reducing disk I/O | Diskless swap, containers |
| Configuration | Kernel parameter | zramctl / systemd setup |
| Overhead | Lower (only compresses overflow) | Higher (all pages compressed) |

## When Swap Is Used

```
Swap is used in these scenarios:

1. Memory Pressure
   RAM full + new allocation needed
   --> Kernel reclaims pages via pageout
   --> Selected pages written to swap

2. Memory Overcommit
   Process allocated more than RAM allows
   --> Inactive pages swapped out
   --> Active pages stay in RAM

3. hibernation (suspend-to-disk)
   Entire system state written to swap
   --> Requires swap >= RAM size

4. Compressed swap (zram/zswap)
   Used even when RAM not full
   --> Compressed pages stored in RAM swap

5. Explicit mlock/MADV_DONTNEED
   Rare: specific page management
```

### Swap Activity Monitoring

```bash
# Swap usage summary
free -h

# Real-time swap I/O
vmstat 1
# si (swap-in):  pages read from swap per second
# so (swap-out): pages written to swap per second

# Per-process swap usage
cat /proc/<pid>/status | grep -i swap

# Swap activity counters
cat /proc/vmstat | grep pswp
# pswpin:  pages swapped in (total)
# pswpout: pages swapped out (total)

# Per-device swap I/O
iostat -x 1

# Detailed swap stats
cat /proc/vmstat | grep -E "pswp|pageoutrun|allocstall"
```

## Performance Implications

```
Memory Access Latency Comparison:
+------------------+-------------------+
| Access Type      | Latency           |
+------------------+-------------------+
| CPU Cache (L1)   | ~1 ns             |
| CPU Cache (L2)   | ~3-10 ns          |
| RAM              | ~50-100 ns        |
| SSD Swap         | ~100 us (0.1 ms)  |
| HDD Swap         | ~5-10 ms          |
| zram Swap        | ~1-5 us           |
| zswap (cached)   | ~1-10 us          |
+------------------+-------------------+

Swap on SSD: 1000x slower than RAM
Swap on HDD: 100,000x slower than RAM
```

### Performance Recommendations

```
Rule of thumb:
- RAM < 4 GB:  Consider 2-4 GB swap
- RAM 4-16 GB: 1-2 GB swap is sufficient
- RAM > 16 GB: 1-2 GB for hibernation support, or none for pure servers

Low-latency applications:
- Set swappiness=1
- Use zram instead of disk swap
- Or disable swap entirely (if RAM is sufficient)

Database servers:
- Set swappiness=1
- Ensure enough RAM for working set
- Monitor swap I/O with vmstat

Containers/VMs:
- Enable zram for memory efficiency
- Set swappiness=30-60
- Use cgroup memory limits (see [08-oom-killer.md](08-oom-killer.md))
```

## See Also

- [01-memory-overview.md](01-memory-overview.md) - Memory overview and statistics
- [06-page-cache.md](06-page-cache.md) - Page cache and dirty pages
- [08-oom-killer.md](08-oom-killer.md) - Out of memory killer
- [09-memory-workflow.md](09-memory-workflow.md) - Complete memory lifecycle
