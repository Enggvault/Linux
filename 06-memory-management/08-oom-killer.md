# 08 - OOM Killer

## Out of Memory Killer

The OOM (Out of Memory) Killer is the kernel's last-resort mechanism to recover
from extreme memory exhaustion. When the system cannot allocate memory and all
reclamation efforts fail, the OOM Killer selects and terminates processes to free
RAM.

```
Memory Exhaustion Timeline:

1. Normal operation:      RAM usage within limits
2. Memory pressure:       Reclaim begins (page cache eviction, swap)
3. Memory exhaustion:     All reclamation exhausted, allocations fail
4. OOM Killer activates:  Selects and kills a process
5. Recovery:              Freed memory allows system to continue
```

## When OOM Killer Activates

The OOM Killer triggers under these conditions:

```
Condition 1: Global OOM
  - System-wide memory exhausted
  - All swap used
  - Page cache fully reclaimed
  - No more memory to allocate
  - Kernel cannot fulfill any allocation

Condition 2: cgroup OOM
  - cgroup memory limit reached
  - Processes within cgroup cannot allocate more
  - cgroup OOM killer (cgroup-level) activates

Condition 3: Allocation failure
  - __alloc_pages() fails after all reclaim attempts
  - out_of_memory() called from page allocator
  - OOM killer selects and kills a victim

+-----------------------------------------------------+
|                  OOM Activation Flow                 |
+-----------------------------------------------------+
|                                                      |
|  Allocation fails                                    |
|       |                                              |
|       v                                              |
|  Try to reclaim:                                     |
|  - Shrink page cache                                 |
|  - Swap out pages                                    |
|  - Reclaim slab (dentry/inode cache)                 |
|  - Compact memory                                    |
|       |                                              |
|       v                                              |
|  All reclaim failed? --no--> retry                   |
|       |                                              |
|      yes                                             |
|       |                                              |
|       v                                              |
|  OOM Killer: select victim process                   |
|       |                                              |
|       v                                              |
|  Send SIGKILL to victim                              |
|       |                                              |
|       v                                              |
|  Process terminated, memory freed                    |
+-----------------------------------------------------+
```

### OOM Killer Messages in dmesg

```bash
# View OOM messages
dmesg | grep -i "out of memory\|oom\|killed process"

# Example OOM message:
# [12345.678901] Out of memory: Killed process 12345 (my_program) total-vm:2048000kB,
#               anon-rss:1536000kB, file-rss:0kB, shmem-rss:0kB, UID:1000
#               pgtables:3200kB oom_score_adj:0

# Watch for OOM in real-time
dmesg -w | grep -i oom
```

### OOM Message Fields

| Field | Description |
|-------|-------------|
| `total-vm` | Virtual memory size of killed process |
| `anon-rss` | Anonymous resident set size (actual physical memory used) |
| `file-rss` | File-backed resident set size |
| `shmem-rss` | Shared memory resident set size |
| `UID` | User ID of the process |
| `pgtables` | Page table memory used |
| `oom_score_adj` | OOM score adjustment at time of kill |

## oom_score

Every process has an OOM score that determines its likelihood of being killed.
Higher score = more likely to be killed.

```bash
# View OOM score for a process
cat /proc/<pid>/oom_score

# View all processes sorted by OOM score
for pid in /proc/[0-9]*/oom_score; do
    echo "$(cat $pid) $(cat $(dirname $pid)/comm)"
done | sort -rn | head -20

# Or using ps
ps -eo pid,comm,oom_score --sort=-oom_score | head -20
```

### OOM Score Calculation

```
oom_score formula (simplified):
  score = (RSS + page tables + swap) * 1000 / total RAM

Factors that increase oom_score:
- Large RSS (resident set size)
- Large virtual memory usage
- High swap usage
- Running as root (slightly higher)
- Recently allocated memory

Factors that decrease oom_score:
- Low memory usage
- Recently active (to some degree)
- Kernel threads (usually exempt)
- Processes with oom_score_adj < 0
```

### OOM Score Range

| Score | Meaning |
|-------|---------|
| 0 | Never killed (kernel threads, oom_score_adj = -1000) |
| 1-999 | Relative kill priority |
| 1000+ | Maximum kill priority (oom_score_adj = 1000) |

## oom_score_adj

`oom_score_adj` allows users to adjust a process's OOM kill priority.

```bash
# View current oom_score_adj
cat /proc/<pid>/oom_score_adj

# Range: -1000 to +1000
# -1000: never OOM killed
# +1000: always killed first

# Protect a critical process (never kill)
echo -1000 > /proc/<pid>/oom_score_adj

# Make a process more likely to be killed
echo 500 > /proc/<pid>/oom_score_adj

# Reset to default
echo 0 > /proc/<pid>/oom_score_adj
```

### Setting oom_score_adj Persistently

```bash
# For systemd services, use OOMScoreAdjust in service file:
# /etc/systemd/system/my-critical.service
[Service]
OOMScoreAdjust=-900
ExecStart=/usr/bin/my_critical_daemon

# Or via systemd-run:
systemd-run --unit=critical-daemon --scope -p OOMScoreAdjust=-900 /usr/bin/critical

# For non-systemd, set in process code:
echo -900 > /proc/$$/oom_score_adj

# Or use cgroups (see below)
```

### Practical oom_score_adj Values

| Value | Use Case |
|-------|----------|
| -1000 | System-critical (init, sshd, kernel threads) |
| -900 | Important services (database, web server) |
| -500 | Moderately important (application servers) |
| 0 | Default (user processes) |
| 500 | Less important (batch jobs, dev tools) |
| 1000 | Kill first (test processes, non-essential) |

## Protecting Processes

### Method 1: oom_score_adj

```bash
# Direct protection (as shown above)
echo -1000 > /proc/<pid>/oom_score_adj
```

### Method 2: systemd OOMPolicy

```ini
# /etc/systemd/system/my-service.service
[Service]
# Options: continue, stop, kill
OOMPolicy=stop
OOMScoreAdjust=-500

# OOMPolicy controls systemd's response when the service is OOM killed:
# continue: restart the service
# stop: stop the service and don't restart
# kill: kill the service (default)
```

### Method 3: cgroups (see below)

```bash
# cgroups provide both limits and OOM protection
# See cgroups section below
```

### Disabling OOM Killer (NOT Recommended)

```bash
# Disable OOM killer entirely
echo 1 > /proc/sys/vm/oom_kill_allocating_task

# Or:
sysctl -w vm.oom_kill_allocating_task=1

# WARNING: This can cause complete system hang
# Only use if you understand the implications
# Better approach: set proper oom_score_adj and cgroup limits
```

## cgroups Memory Limits

Control groups (cgroups) provide per-group memory limits. When a cgroup hits
its limit, the cgroup OOM killer activates.

### cgroup v2

```bash
# Create a cgroup with memory limit
sudo mkdir /sys/fs/cgroup/mygroup
echo 1G > /sys/fs/cgroup/mygroup/memory.max

# Add a process to the cgroup
echo <pid> > /sys/fs/cgroup/mygroup/cgroup.procs

# View cgroup memory usage
cat /sys/fs/cgroup/mygroup/memory.current
cat /sys/fs/cgroup/mygroup/memory.max
cat /sys/fs/cgroup/mygroup/memory.stat

# Set OOM kill behavior
echo 1 > /sys/fs/cgroup/mygroup/memory.oom.group  # kill entire cgroup
```

### cgroup v1 (legacy)

```bash
# Create cgroup with memory limit
sudo mkdir /sys/fs/cgroup/memory/mygroup
echo 1G > /sys/fs/cgroup/memory/mygroup/memory.limit_in_bytes

# Add process
echo <pid> > /sys/fs/cgroup/memory/mygroup/tasks

# View usage
cat /sys/fs/cgroup/memory/mygroup/memory.usage_in_bytes
cat /sys/fs/cgroup/memory/mygroup/memory.max_usage_in_bytes
```

### cgroup OOM Behavior

```
cgroup OOM Flow:

Process in cgroup
    |
    v
Memory allocation
    |
    v
cgroup limit reached? --no--> allocation succeeds
    |
   yes
    |
    v
cgroup OOM killer activates
    |
    +--memory.oom.group=0: kill highest oom_score in group
    |
    +--memory.oom.group=1: kill all processes in group

+----------------------------------------------+
| cgroup: mygroup (limit: 1 GB)                |
|                                              |
|  Process A (oom_score=500)  <-- killed       |
|  Process B (oom_score=100)                  |
|  Process C (oom_score=300)                  |
+----------------------------------------------+
```

## dmesg OOM Messages

### Interpreting OOM Output

```bash
# Full OOM message example:
dmesg | grep -A 20 "Out of memory"
```

```
[43210.123456] Out of memory: Killed process 12345 (java) total-vm:8192000kB,
              anon-rss:4096000kB, file-rss:128000kB, shmem-rss:0kB,
              UID:1000 pgtables:8192kB oom_score_adj:0

Breakdown:
- Process name: java
- PID: 12345
- Total virtual memory: 8 GB
- Anonymous RSS: 4 GB (actual physical memory)
- File RSS: 128 MB
- Shared memory RSS: 0
- User: 1000
- Page tables: 8 MB
- OOM score adjustment: 0 (default)
```

### OOM Kill Statistics

```bash
# Count OOM kills
dmesg | grep -c "Killed process"

# OOM kills by process name
dmesg | grep "Killed process" | awk '{print $(NF-5)}' | sort | uniq -c | sort -rn

# OOM kills over time
dmesg | grep "Killed process" | awk '{print $1}' | head -20

# Check if any OOM events exist
dmesg | grep -i "out of memory" | wc -l
```

### OOM vs OOM Reaper

```
Modern Linux (4.6+) uses OOM reaper:

1. OOM killer selects victim
2. Sends SIGKILL to victim
3. OOM reaper immediately reclaims victim's memory
   (doesn't wait for process to exit)
4. System recovers faster

Without OOM reaper:
  SIGKILL sent -> wait for process to exit -> memory freed (slow)
  
With OOM reaper:
  SIGKILL sent -> reaper reclaims memory immediately -> faster recovery
```

## EarlyOOM Alternative

EarlyOOM is a userspace daemon that kills processes before the kernel OOM
killer activates. It provides earlier and more predictable OOM handling.

```bash
# Install EarlyOOM
# Debian/Ubuntu:
sudo apt install earlyoom

# Fedora/RHEL:
sudo dnf install earlyoom

# Arch:
sudo pacman -S earlyoom

# Enable and start
sudo systemctl enable --now earlyoom

# Check status
sudo systemctl status earlyoom
```

### EarlyOOM Configuration

```bash
# Check EarlyOOM settings
earlyoom --help

# Key options:
# -m PERCENT   : minimum free memory percentage (default: 10)
# -s PERCENT   : minimum free swap percentage (default: 10)
# -M SIZE      : minimum free memory in bytes/KiB/MiB/GiB
# -S SIZE      : minimum free swap in bytes/KiB/MiB/GiB
# -p           : prefer killing process with higher oom_score
# -n           : dry run (log only, don't kill)

# Run with custom thresholds
earlyoom -m 5 -s 5  # kill when 5% RAM or 5% swap free
```

### EarlyOOM vs Kernel OOM

| Feature | EarlyOOM | Kernel OOM |
|---------|----------|------------|
| Timing | Before system hangs | After system is exhausted |
| Configurability | High (command-line options) | Limited (sysctl) |
| Predictability | More predictable | Less predictable |
| Latency | Can kill before OOM | Only after OOM |
| Overhead | Minimal userspace daemon | Kernel code path |
| Logging | syslog/journal | dmesg |

## OOM Prevention Best Practices

```
1. Set appropriate cgroup memory limits
   - Prevent runaway processes
   - Allow controlled OOM at cgroup level

2. Tune swappiness
   - vm.swappiness=1 for servers
   - Prevents excessive swapping

3. Monitor memory usage
   - Track /proc/meminfo trends
   - Alert on high memory usage
   - Use prometheus/grafana for monitoring

4. Set oom_score_adj
   - Protect critical services
   - Deprioritize batch jobs

5. Use EarlyOOM
   - More predictable than kernel OOM
   - Configurable thresholds

6. Size systems appropriately
   - RAM should fit working set
   - Leave headroom for spikes
   - Consider growth projections
```

## See Also

- [01-memory-overview.md](01-memory-overview.md) - Memory overview and /proc/meminfo
- [06-page-cache.md](06-page-cache.md) - Page cache and reclaim
- [07-swap.md](07-swap.md) - Swap mechanism
- [09-memory-workflow.md](09-memory-workflow.md) - Complete memory lifecycle
