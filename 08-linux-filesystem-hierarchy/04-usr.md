# The /usr Directory — User Programs and Data

## Overview

`/usr` is the secondary hierarchy in Linux. Despite its name, it does **not** contain user home directories — that's `/home`. The name historically stood for "Unix System Resources." It contains read-only data shared by all users: programs, libraries, documentation, and other architecture-independent data.

```
/usr/
├── bin/       ← User command binaries (non-essential)
├── lib/       ← Libraries for programs in /usr/bin and /usr/sbin
├── lib64/     ← 64-bit libraries (x86_64)
├── local/     ← Locally installed software (manual installs)
├── sbin/      ← System administration binaries
├── share/     ← Architecture-independent data (docs, man pages)
├── src/       ← Source code (kernel headers, etc.)
├── include/   ← C/C++ header files
├── games/     ← Games and educational software
├── libexec/   ← Helper programs
└── X11R6/     ← X Window System (legacy)
```

## Why This Matters

- **Read-only shared data**: `/usr` can be mounted read-only and shared across multiple machines via NFS.
- **Separation of concerns**: OS vendors install to `/usr`; admins install to `/usr/local`; users install to their own directories.
- **Modern merging**: Many distributions now symlink `/bin` → `/usr/bin`, `/sbin` → `/usr/sbin`, `/lib` → `/usr/lib` (the "UsrMerge").

## The UsrMerge

Modern distributions (Fedora 17+, Ubuntu 20.04+, Debian 12+) have merged traditional directories into `/usr`:

```
Traditional Layout              UsrMerge Layout
─────────────────────          ─────────────────────
/bin  (essential bins)    →    /usr/bin  (all bins)
/sbin (essential sys bins)→    /usr/sbin (all sys bins)
/lib  (essential libs)    →    /usr/lib  (all libs)
/lib64 (64-bit libs)      →    /usr/lib64 (all 64-bit libs)
```

```bash
# Check if your system uses UsrMerge
ls -la /bin
# If output shows "/bin -> usr/bin", UsrMerge is active

# Or check
readlink -f /bin
# /usr/bin (UsrMerge) vs /bin (traditional)
```

## Key Subdirectories

### `/usr/bin` — User Commands

Contains the majority of user-accessible programs. This is where most commands live after essential ones (`/bin`).

```
Common programs in /usr/bin:
┌────────────────────┬──────────────────────────────────┐
│  Command           │  Purpose                         │
├────────────────────┼──────────────────────────────────┤
│  gcc               │  GNU C Compiler                  │
│  python3           │  Python interpreter               │
│  vim               │  Text editor                      │
│  git               │  Version control                   │
│  curl              │  HTTP client                       │
│  wget              │  File downloader                   │
│  top / htop        │  Process monitoring                │
│  df                │  Disk space usage                  │
│  du                │  Directory space usage             │
│  find              │  File search                       │
│  grep              │  Text search                       │
│  tar               │  Archive tool                      │
│  ssh               │  Secure shell client               │
└────────────────────┴──────────────────────────────────┘
```

### `/usr/lib` — Libraries

Shared libraries used by programs in `/usr/bin` and `/usr/sbin`.

```bash
# List libraries
ls /usr/lib/

# Find which library a program uses
ldd /usr/bin/python3

# Example output:
#   libpython3.10.so.1.0 => /usr/lib/libpython3.10.so.1.0
#   libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6
```

### `/usr/local` — Locally Installed Software

The recommended location for software you compile or install manually (outside the package manager). This tree is often symlinked to `/opt` or kept separate.

```
/usr/local/
├── bin/      ← Locally compiled binaries
├── etc/      ← Configuration for local installs
├── games/    ← Local games
├── include/  ← C/C++ headers for local builds
├── lib/      ← Libraries for local installs
├── man/      ← Manual pages for local installs
├── sbin/     ← Local system admin binaries
├── share/    ← Architecture-independent data
└── src/      ← Source code for local builds
```

```bash
# Install software to /usr/local
./configure --prefix=/usr/local
make
sudo make install

# This places binaries in /usr/local/bin,
# libraries in /usr/local/lib, etc.

# Verify the install location
which myapp
# /usr/local/bin/myapp
```

### `/usr/share` — Architecture-Independent Data

Contains documentation, man pages, icons, and other data that is the same across all architectures.

```
/usr/share/
├── doc/           ← Documentation packages
├── man/           ← Manual pages
│   ├── man1/      ← User commands (section 1)
│   ├── man2/      ← System calls (section 2)
│   ├── man3/      ← Library functions (section 3)
│   ├── man5/      ← File formats (section 5)
│   ├── man7/      ← Miscellaneous (section 7)
│   └── man8/      ← System admin commands (section 8)
├── info/          ← GNU Info documentation
├── locale/        ← Localization data
├── zoneinfo/      ← Timezone data
├── vim/           ← Vim runtime files
├── bash-completion/ ← Tab completion scripts
└── applications/  ← Desktop entries (.desktop files)
```

```bash
# Search man pages
man -k "network"

# Find timezone data
ls /usr/share/zoneinfo/

# Convert timezone
TZ='America/New_York' date
```

### `/usr/src` — Source Code

```bash
# Kernel source (if installed)
ls /usr/src/linux-headers-*/
ls /usr/src/kernels/

# Install kernel source (Debian/Ubuntu)
sudo apt install linux-source

# Install kernel source (RHEL/CentOS)
sudo yum install kernel-devel
```

### `/usr/include` — Header Files

C/C++ header files needed for compiling software.

```bash
# Common header locations
ls /usr/include/
ls /usr/include/linux/
ls /usr/include/sys/
ls /usr/include/openssl/

# Install development headers (Debian/Ubuntu)
sudo apt install build-essential

# Install development headers (RHEL/CentOS)
sudo yum groupinstall "Development Tools"
```

## Practical Examples

### Finding Where Software is Installed

```bash
# Find the installation prefix of a program
readlink -f $(which python3)

# List all files installed by a package
dpkg -L nginx          # Debian/Ubuntu
rpm -ql httpd          # RHEL/CentOS

# Find which package owns a file
dpkg -S /usr/bin/vim   # Debian/Ubuntu
rpm -qf /usr/bin/vim   # RHEL/CentOS
```

### Checking Library Dependencies

```bash
# List shared library dependencies
ldd /usr/bin/python3

# Find a specific library
ldconfig -p | grep libssl

# Update library cache
sudo ldconfig
```

### Installing Software to /usr/local

```bash
# Example: Installing a tool from source
cd /tmp
wget https://example.com/tool-1.0.tar.gz
tar xzf tool-1.0.tar.gz
cd tool-1.0
./configure --prefix=/usr/local
make -j$(nproc)
sudo make install

# Verify installation
which tool
tool --version
```

### Managing Manual Pages

```bash
# Read a manual page
man ls

# Search man pages by keyword
man -k "firewall"

# Show man page section for a command
whatis passwd
# passwd (1)  - change user password
# passwd (5)  - password file

# Install man pages
sudo apt install man-db manpages manpages-dev
```

## See Also

- `man hier` — Filesystem hierarchy description
- `man ld.so` — Dynamic linker/loader
- `man ldconfig` — Library configuration
- Chapter 05: [Package Management](../05-package-management/)
- Chapter 06: [Compiling Software](../06-compiling-software/)
