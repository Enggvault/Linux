# Storage Workflow

## Overview

The storage workflow describes the journey of data from an application's request to its physical realization on a storage medium. It illustrates how the various layers of the Linux storage stack—from the Virtual File System (VFS) down to the block device drivers—cooperate to read and write data.

---

## Why This Matters

Understanding the complete storage pipeline is crucial for performance tuning, troubleshooting I/O bottlenecks, and comprehending how caching and filesystems interact. When a process "hangs" on disk I/O, knowing this workflow helps identify whether the issue is in the filesystem, the cache, the block layer, or the hardware itself.

---

## The Linux Storage Stack

The storage stack is divided into several layers. When an application reads or writes a file, the request travels vertically through these layers.

```text
       USER SPACE
┌──────────────────────┐
│     Application      │  (e.g., database, text editor)
└──────────┬───────────┘
           │ System Calls (read, write, open)
           ▼
       KERNEL SPACE
┌──────────────────────┐
│ Virtual File System  │  (VFS - Common Interface)
└──────────┬───────────┘
           │ Filesystem Operations
           ▼
┌──────────────────────┐
│ Specific Filesystem  │  (e.g., ext4, XFS, Btrfs, FAT)
└──────────┬───────────┘
           │ Block Mapping & Page Cache
           ▼
┌──────────────────────┐
│     Page Cache       │  (Memory buffering for fast I/O)
└──────────┬───────────┘
           │ Block I/O Requests (BIOs)
           ▼
┌──────────────────────┐
│    Block Layer       │  (I/O Scheduler, Volume Managers like LVM)
└──────────┬───────────┘
           │ Hardware-Specific Commands
           ▼
┌──────────────────────┐
│   Device Drivers     │  (e.g., NVMe, SATA, SCSI)
└──────────┬───────────┘
           │ Physical Signals
           ▼
        HARDWARE
┌──────────────────────┐
│   Storage Device     │  (SSD, HDD, USB Drive)
└──────────────────────┘
```

---

## Step-by-Step Workflow: Writing a File

### 1. Application Request (User Space)
An application wants to save data. It calls the `write()` system call, passing the file descriptor, a pointer to the data, and the length.

### 2. Virtual File System (VFS)
The kernel intercepts the system call and routes it to the VFS. The VFS abstracts the underlying filesystem. It looks up the file descriptor to find which specific filesystem (e.g., ext4) the file belongs to and calls the appropriate write function for that filesystem.

### 3. Specific Filesystem and Page Cache
The specific filesystem (like ext4) receives the write request. 
Instead of writing directly to the disk, Linux uses **Buffered I/O** by default:
* The filesystem locates the appropriate blocks in the file.
* It writes the data into the **Page Cache** (in RAM).
* The pages in RAM are marked as **"dirty"** (modified but not yet saved to disk).
* The `write()` system call returns to the application quickly, creating the illusion of a fast write.

### 4. Flushing to Disk (Writeback)
Later, a kernel thread (like `kworker` or `pdflush`) wakes up to flush the dirty pages to disk, or the application explicitly calls `fsync()`.
* The filesystem translates the file offsets into physical block numbers on the disk.
* It packages these into Block I/O (BIO) structures and sends them to the Block Layer.

### 5. Block Layer and I/O Scheduling
The Block Layer receives the BIOs.
* **Volume Management**: If LVM or RAID is used, the block layer maps logical blocks to the actual physical devices.
* **I/O Scheduler**: The scheduler (e.g., `mq-deadline`, `bfq`, `none`) reorders and merges requests to optimize performance. For an SSD, the `none` scheduler might just pass requests through, while for an HDD, the scheduler groups requests to minimize disk head movement.

### 6. Device Driver
The scheduled requests are handed to the specific device driver (e.g., the NVMe driver for an M.2 SSD). The driver translates the kernel's block requests into the specific hardware protocol (like NVMe commands) and sends them over the hardware bus (PCIe).

### 7. Hardware Execution
The storage device's firmware receives the commands, maps them internally (e.g., via the Flash Translation Layer in an SSD), and physically writes the electrons to the flash memory cells or magnetic platters. It then sends an interrupt back to the CPU to confirm completion.

---

## Step-by-Step Workflow: Reading a File

The read process is similar but optimized heavily for caching:

1. **Request**: The application calls `read()`.
2. **VFS & Cache Check**: The VFS asks the filesystem for the data. The kernel first checks the **Page Cache**.
3. **Cache Hit (Fast)**: If the data is already in RAM, it is copied directly to the application. No disk access occurs.
4. **Cache Miss (Slow)**: If the data is not in RAM, the filesystem generates a BIO request.
5. **Block Layer & Driver**: The request goes through the I/O scheduler and device driver.
6. **Hardware Read**: The disk retrieves the data.
7. **Cache Population**: The data is copied into the Page Cache for future reads, and then passed up to the application.
8. **Read-Ahead**: The kernel anticipates future reads and preemptively fetches the next blocks of the file into the cache.

---

## Direct I/O Bypass

Applications that manage their own caching (like large databases such as PostgreSQL or Oracle) often use **Direct I/O** (by passing the `O_DIRECT` flag when opening the file). 

This bypasses the Page Cache entirely. Data flows directly from user-space memory to the Block Layer, ensuring predictable latency and preventing double-caching.

---

## Troubleshooting Storage Workflows

* **High Wait (wa) in `top`**: Indicates processes are sleeping while waiting for the Block Layer or Hardware to complete requests.
* **Large "buff/cache" in `free -h`**: This is normal and good! It means the Page Cache is actively buffering I/O.
* **`iostat`**: Used to monitor the Block Layer, showing requests per second and device utilization.
* **Dirty Pages**: Monitored via `cat /proc/meminfo | grep Dirty`. If this number is huge, a lot of data is waiting to be flushed to disk.

---

## Key Takeaways

* Storage in Linux is heavily layered, allowing common applications to write data without knowing if the disk is an NVMe SSD, an LVM array, or an NFS share.
* **RAM is Disk**: By default, Linux uses unused RAM as a Page Cache. Writes are buffered ("dirty pages") and reads are cached, making I/O exponentially faster.
* The Block Layer manages the queuing and scheduling of requests before they hit the physical hardware.
