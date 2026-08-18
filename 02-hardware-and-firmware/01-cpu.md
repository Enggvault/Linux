# CPU (Central Processing Unit)

The CPU is the primary component that executes instructions. Understanding CPU architecture is essential for kernel tuning, performance analysis, and hardware selection.

## CPU Architectures

### x86 (32-bit)

The original Intel architecture, now legacy but still supported.

| Feature | Details |
|---------|---------|
| Word size | 32 bits |
| Address space | 4 GB maximum |
| Registers | EAX, EBX, ECX, EDX, ESI, EDI, EBP, ESP, EIP |
| Modes | Real mode, Protected mode |
| Example CPUs | Intel Pentium, AMD Athlon (32-bit) |

### x86_64 (64-bit / AMD64 / Intel 64)

The dominant architecture for desktops and servers.

| Feature | Details |
|---------|---------|
| Word size | 64 bits |
| Address space | 2^48 bytes (256 TB) typical, up to 2^64 theoretical |
| Additional registers | R8–R15, XMM8–XMM15 |
| Modes | Real, Protected, Long mode (compat + 64-bit) |
| Example CPUs | Intel Core i-series, AMD Ryzen/EPYC |

### ARM (Advanced RISC Machine)

RISC architecture dominant in mobile, embedded, and increasingly servers.

| Feature | Details |
|---------|---------|
| Word size | 32-bit (ARMv7), 64-bit (ARMv8-A+) |
| Design philosophy | RISC — simple instructions, low power |
| Register count | 16 (ARMv7), 31 general-purpose (ARMv8 AArch64) |
| Variants | Cortex-A (application), Cortex-R (real-time), Cortex-M (microcontroller) |
| Example CPUs | Qualcomm Snapdragon, Apple M-series, AWS Graviton |

### RISC-V

Open-source ISA gaining traction in embedded and custom silicon.

| Feature | Details |
|---------|---------|
| ISA type | Open standard, royalty-free |
| Base integer width | RV32I, RV64I, RV128I |
| Extensions | M (multiply), A (atomic), F/D (floating-point), C (compressed) |
| Custom instructions | Allowed by design |
| Example CPUs | SiFive U-series, StarFive JH7110 |

## CPU Cores and Threads

```
┌─────────────────────────────────────────────────────────────┐
│                        Physical CPU                         │
│  ┌──────────────────┐    ┌──────────────────┐              │
│  │     Core 0       │    │     Core 1       │              │
│  │  ┌────────────┐  │    │  ┌────────────┐  │              │
│  │  │ Thread 0   │  │    │  │ Thread 2   │  │              │
│  │  └────────────┘  │    │  └────────────┘  │              │
│  │  ┌────────────┐  │    │  ┌────────────┐  │              │
│  │  │ Thread 1   │  │    │  │ Thread 3   │  │              │
│  │  └────────────┘  │    │  └────────────┘  │              │
│  └──────────────────┘    └──────────────────┘              │
│  ┌──────────────────────────────────────────┐              │
│  │         Shared L3 Cache                  │              │
│  └──────────────────────────────────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

- **Physical core**: An independent processing unit with its own ALU, FPU, and control logic.
- **Logical thread (SMT/Hyper-Threading)**: Multiple execution contexts per core sharing execution units.
- A 4-core / 8-thread CPU appears as 8 CPUs to the kernel.

## CPU Cache Hierarchy

| Level | Size (typical) | Latency | Scope | Technology |
|-------|---------------|---------|-------|------------|
| L1 | 32–128 KB | ~1–4 cycles | Per core | SRAM |
| L2 | 256 KB–1 MB | ~4–12 cycles | Per core | SRAM |
| L3 | 2–64 MB | ~20–50 cycles | Shared across cores | SRAM |

```
Fast ◄─────────────────────────────────────────────► Slow
Small                                              Large

  ┌──────┐    ┌──────┐    ┌────────────┐    ┌──────────┐
  │ L1   │───►│ L2   │───►│    L3      │───►│   RAM    │
  │(SRAM)│    │(SRAM)│    │  (SRAM)    │    │ (DRAM)   │
  └──────┘    └──────┘    └────────────┘    └──────────┘
   ~32KB      ~512KB       ~8MB             ~16-64GB
```

The kernel uses cache-aware scheduling and memory allocation to minimize cache misses. Tools like `perf` and `cachegrind` profile cache behavior.

## CPU Modes

### Real Mode

- 16-bit mode, original 8086 behavior
- Direct access to all memory (no protection)
- 1 MB addressable memory (20-bit address bus)
- Used during early boot before switching to protected mode

### Protected Mode

- 32-bit mode introduced with 80286/80386
- Memory protection via segment descriptors and GDT/LDT
- 4 GB addressable memory
- Ring 0 (kernel) / Ring 3 (user) privilege levels
- Paging support for virtual memory

### Long Mode (x86_64)

```
Long Mode
├── Compatibility Mode
│   └── Runs 32-bit protected mode applications
└── 64-bit Mode (AMD64)
    ├── 64-bit instructions
    ├── 64-bit addressing
    ├── Flat memory model
    └── Larger register set
```

The Linux kernel boots in protected mode, switches to long mode, and runs in 64-bit ring 0.

## Registers

### General-Purpose Registers (x86_64)

| Register | Lower 32 | Lower 16 | Purpose |
|----------|----------|----------|---------|
| RAX | EAX | AX | Accumulator / return value |
| RBX | EBX | BX | Base pointer (callee-saved) |
| RCX | ECX | CX | Counter |
| RDX | EDX | DX | Data / I/O |
| RSI | ESI | SI | Source index for string ops |
| RDI | EDI | DI | Destination index for string ops |
| RBP | EBP | BP | Stack frame base pointer |
| RSP | ESP | SP | Stack pointer |
| R8–R15 | R8D–R15D | R8W–R15W | General purpose (64-bit only) |

### Special-Purpose Registers

| Register | Purpose |
|----------|---------|
| RIP | Instruction pointer |
| RFLAGS | Status flags (CF, ZF, SF, OF, IF, etc.) |
| CS, DS, ES, FS, GS, SS | Segment registers |
| CR0, CR2, CR3, CR4 | Control registers (CR3 = page table base) |
| MSR | Model-Specific Registers (APIC, performance counters) |

### SIMD Registers

| Type | Width | Count | Usage |
|------|-------|-------|-------|
| MMX | 64-bit | 8 | Legacy SIMD |
| SSE | 128-bit | 16 | Streaming SIMD Extensions |
| AVX | 256-bit | 16 | Advanced Vector Extensions |
| AVX-512 | 512-bit | 32 | Advanced Vector Extensions 512 |
| NEON (ARM) | 128-bit | 32 | ARM SIMD |

## How Linux Uses the CPU

### CPU Scheduling

The kernel schedules processes/threads across available cores using the **Completely Fair Scheduler (CFS)** in Linux. Key concepts:

- **Time slices**: Each task gets a proportional share of CPU time
- **Nice values**: -20 (highest priority) to +19 (lowest priority)
- **Real-time policies**: `SCHED_FIFO`, `SCHED_RR`
- **CPU affinity**: Pinning tasks to specific cores via `taskset` or `sched_setaffinity()`
- **cgroups**: Control group CPU isolation (see [Process Management](../04-process-management/))

### Kernel-Space vs User-Space

```
┌─────────────────────────────────────────────┐
│              User Space (Ring 3)             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Process │ │ Process │ │ Process │       │
│  └────┬────┘ └────┬────┘ └────┬────┘       │
│───────┼───────────┼───────────┼─────────────│
│       │  System Calls (INT 0x80 / SYSCALL)  │
├───────┼───────────┼───────────┼─────────────┤
│              Kernel Space (Ring 0)          │
│  ┌─────────────────────────────────────┐    │
│  │        Linux Kernel                 │    │
│  │  Scheduler │ Memory │ Drivers       │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

- **SYSCALL/INT 0x80**: Transition from user to kernel mode
- **Context switches**: Saving/restoring register state when switching processes
- **Interrupt handling**: CPU interrupts kernel for hardware events (see [Device Drivers](05-device-drivers.md))

### Symmetric Multiprocessing (SMP)

- All CPUs share the same physical memory
- Kernel can run on any CPU
- Requires locking mechanisms (spinlocks, RCU) to prevent races
- `/sys/devices/system/cpu/online` shows active CPUs

## /proc/cpuinfo

Provides detailed CPU information:

```bash
$ cat /proc/cpuinfo
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 142
model name      : Intel(R) Core(TM) i7-8550U CPU @ 1.80GHz
stepping        : 10
microcode       : 0xca
cpu MHz         : 1800.000
cache size      : 8192 KB
physical id     : 0
siblings        : 8
core id         : 0
cpu cores       : 4
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 22
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr ...
bogomips        : 3984.00
clflush size    : 64
cache_alignment : 64
address sizes   : 39 bits physical, 48 bits virtual
power management:
```

### Key Fields

| Field | Meaning |
|-------|---------|
| `processor` | Logical CPU number (0-indexed) |
| `vendor_id` | CPU manufacturer (GenuineIntel, AuthenticAMD) |
| `model name` | Human-readable CPU model |
| `cpu cores` | Physical cores per socket |
| `siblings` | Logical CPUs (cores × threads) |
| `flags` | Feature flags (sse, avx, vmx, etc.) |
| `bogomips` | Crude CPU speed benchmark |
| `cache size` | L2 or L3 cache size |

### Useful Commands

```bash
# Count logical CPUs
nproc

# Count physical cores
lscpu | grep "Core(s) per socket"

# CPU architecture details
lscpu

# Detailed flag listing
lscpu | grep Flags

# Check for specific features
grep -o 'avx2' /proc/cpuinfo | head -1

# CPU topology
ls /sys/devices/system/cpu/cpu0/topology/
```

## Reading CPU Architecture Information

```bash
# Architecture
uname -m        # x86_64, aarch64, riscv64, etc.

# Detailed hardware info
lshw -class processor

# CPU frequency scaling
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq

# NUMA topology
numactl --hardware

# CPU vulnerability mitigations
cat /proc/cpuinfo | grep vulnerability
# Or
grep . /sys/devices/system/cpu/vulnerabilities/*
```

## CPU Power Management

| Feature | Description |
|---------|-------------|
| **C-states** | Idle states (C0=active, C1=halt, C6=deep sleep) |
| **P-states** | Performance states (DVFS — frequency scaling) |
| **Turbo Boost** | Dynamic frequency boost above base clock |
| **CPUIDLE** | Kernel idle state management framework |
| **ACPI** | Advanced Configuration and Power Interface (see [BIOS](06-bios.md)) |

```bash
# View available C-states
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/name

# View current frequency
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq

# Set performance governor
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

## CPU Virtualization

| Technology | Vendor | Kernel Module | Description |
|------------|--------|---------------|-------------|
| VT-x | Intel | `kvm_intel` | Hardware virtualization extensions |
| AMD-V | AMD | `kvm_amd` | AMD hardware virtualization |
| VT-d / AMD-Vi | Both | `kvm` | I/O virtualization (IOMMU) |
| ARM VHE | ARM | `kvm` | Virtualization Host Extensions |

```bash
# Check if virtualization is supported
grep -E 'vmx|svm' /proc/cpuinfo

# KVM module status
lsmod | grep kvm
```

## Related Topics

- [BIOS](06-bios.md) — Firmware initialization before Linux
- [UEFI](07-uefi.md) — Modern firmware interface
- [Device Drivers](05-device-drivers.md) — How kernel interfaces with hardware
- [Process Management](../04-process-management/) — Scheduling and process control
