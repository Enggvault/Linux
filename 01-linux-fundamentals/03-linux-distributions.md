# Chapter 3: Linux Distributions

## Overview

A **Linux distribution** (distro) is a complete operating system built around the Linux kernel, combining it with userland tools, a package manager, an init system, and often a desktop environment into a coherent, installable system.

---

## What Makes a Distribution

Every distribution bundles these core components:

```
┌─────────────────────────────────────────────────┐
│              Linux Distribution                  │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │         Desktop Environment               │  │
│  │      GNOME, KDE Plasma, XFCE              │  │
│  ├────────────────────────────────────────────┤  │
│  │         Default Applications              │  │
│  │    Browser, Terminal, Text Editor          │  │
│  ├────────────────────────────────────────────┤  │
│  │         Package Manager                   │  │
│  │      apt, dnf, pacman, zypper             │  │
│  ├────────────────────────────────────────────┤  │
│  │         Init System                       │  │
│  │        systemd, OpenRC, runit             │  │
│  ├────────────────────────────────────────────┤  │
│  │         GNU Coreutils + Shell             │  │
│  │       bash, coreutils, findutils          │  │
│  ├────────────────────────────────────────────┤  │
│  │         Linux Kernel                      │  │
│  │      (custom-patched or vanilla)          │  │
│  ├────────────────────────────────────────────┤  │
│  │         Bootloader                        │  │
│  │          GRUB, systemd-boot               │  │
│  └────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

---

## Distribution Families

### Family Tree

```
                        ┌──────────────┐
                        │   Slackware  │
                        │   (1993)     │
                        └──────┬───────┘
                               │
                    ┌──────────┴──────────┐
                    ▼                     ▼
              ┌──────────┐          ┌──────────┐
              │  SUSE    │          │  Slackware│
              │  (SLES/  │          │  derivatives│
              │  openSUSE)│         │          │
              └──────────┘          └──────────┘

                        ┌──────────────┐
                        │    Debian    │
                        │   (1993)     │
                        └──────┬───────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
   ┌─────────────┐     ┌─────────────┐      ┌─────────────┐
   │   Ubuntu    │     │   Debian    │      │   Devuan    │
   │  (2004)     │     │  (stable/   │      │  (no systemd)│
   └──────┬──────┘     │   testing)  │      └─────────────┘
          │             └─────────────┘
   ┌──────┴──────┐
   ▼             ▼
┌───────┐  ┌──────────┐
│ Linux │  │  Kubuntu │
│ Mint  │  │  Xubuntu │
│ Pop!_OS│ │  ...     │
└───────┘  └──────────┘

                        ┌──────────────┐
                        │   Red Hat    │
                        │   (1994)     │
                        └──────┬───────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
   ┌─────────────┐     ┌─────────────┐      ┌─────────────┐
   │  Fedora     │     │    CentOS   │      │   Oracle    │
   │  (2003)     │     │  (2004-2021)│      │   Linux     │
   └──────┬──────┘     └──────┬──────┘      └─────────────┘
          │                    │
          │              ┌─────┴──────┐
          │              ▼            ▼
          │        ┌──────────┐ ┌──────────┐
          │        │  Rocky   │ │  AlmaLinux│
          │        │  Linux   │ │          │
          │        └──────────┘ └──────────┘
          ▼
   ┌─────────────┐
   │    RHEL     │
   │  (2002)     │
   └─────────────┘

                        ┌──────────────┐
                        │    Arch      │
                        │   (2002)     │
                        └──────┬───────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
   ┌─────────────┐     ┌─────────────┐      ┌─────────────┐
   │   Manjaro   │     │   Endeavour │      │   Garuda    │
   │  (2011)     │     │   OS        │      │   Linux     │
   └─────────────┘     └─────────────┘      └─────────────┘
```

---

## Component Comparison

### Package Managers

| Package Manager | Distro Family | Format | Command Example |
|----------------|---------------|--------|-----------------|
| **apt** / dpkg | Debian, Ubuntu | `.deb` | `apt install vim` |
| **dnf** / rpm | Fedora, RHEL | `.rpm` | `dnf install vim` |
| **pacman** | Arch, Manjaro | `.pkg.tar.zst` | `pacman -S vim` |
| **zypper** / rpm | openSUSE | `.rpm` | `zypper install vim` |
| **xbps** | Void Linux | `.xbps` | `xbps-install vim` |
| **apk** | Alpine | `.apk` | `apk add vim` |
| **portage** | Gentoo | ebuild | `emerge vim` |

### Init Systems

| Init System | Used By | Philosophy |
|-------------|---------|------------|
| **systemd** | Debian, Ubuntu, Fedora, RHEL, Arch, SUSE | Parallel startup, service management, logging |
| **OpenRC** | Gentoo, Alpine, Devuan | Shell-based, modular, BSD-style |
| **runit** | Void Linux, Artix | Simple, fast, process supervision |
| **sysvinit** | Devuan (legacy), Slackware | Traditional Unix init scripts |
| **s6** | Some container images | Extremely minimal process supervision |

---

## Comparison Table: Popular Distributions

| Distro | Package Manager | Init System | Target User | Release Model |
|--------|----------------|-------------|-------------|---------------|
| **Debian Stable** | apt/dpkg | systemd | Server, advanced desktop | Point release (2-3 yr) |
| **Ubuntu LTS** | apt/dpkg | systemd | Desktop, server | LTS every 2 years |
| **Ubuntu Latest** | apt/dpkg | systemd | Desktop, developer | Rolling (6-month) |
| **Fedora** | dnf/rpm | systemd | Developer, desktop | Time-based (6-month) |
| **RHEL** | dnf/rpm | systemd | Enterprise server | Point release (10 yr) |
| **Rocky Linux** | dnf/rpm | systemd | Enterprise server | 1:1 RHEL rebuild |
| **AlmaLinux** | dnf/rpm | systemd | Enterprise server | 1:1 RHEL rebuild |
| **openSUSE Leap** | zypper/rpm | systemd | Desktop, server | Annual (SUSE-synced) |
| **Arch Linux** | pacman | systemd | Advanced users | Rolling release |
| **Manjaro** | pacman | systemd | Intermediate users | Rolling (delayed) |
| **Linux Mint** | apt/dpkg | systemd | Desktop (beginners) | Point release (6 mo) |
| **Gentoo** | portage | OpenRC | Advanced users | Source-based rolling |
| **Alpine Linux** | apk | OpenRC | Containers, embedded | Point release (6 mo) |
| **Void Linux** | xbps | runit | Advanced users | Rolling release |
| **NixOS** | nix | systemd | Reproducible builds | 6-month channels |

---

## Release Models Explained

### Fixed/Point Release

```
v1.0 ─────────────────── v1.1 ─────────────────── v1.2
  │                         │                         │
  └── security patches ─────┘── security patches ─────┘
```

- **Examples**: Debian Stable, RHEL, Ubuntu LTS
- **Pros**: Stability, predictable, tested
- **Cons**: Older packages, backporting required

### Rolling Release

```
2024.01 → 2024.02 → 2024.03 → 2024.04 → ... (continuous)
```

- **Examples**: Arch, openSUSE Tumbleweed, Void
- **Pros**: Latest software, no major upgrades
- **Cons**: Potential breakage, requires attention

### Time-Based Release

```
v39 ──(6 mo)──▶ v40 ──(6 mo)──▶ v41 ──(6 mo)──▶ v42
```

- **Examples**: Fedora, Ubuntu non-LTS
- **Pros**: Predictable cadence, balance of new and stable
- **Cons**: Frequent upgrades required

---

## Choosing a Distribution

### Decision Tree

```
Need enterprise support?
├── Yes → RHEL, SLES, Ubuntu Pro
└── No
    │
    ├── New to Linux?
    │   ├── Yes → Ubuntu, Linux Mint, Fedora
    │   └── No
    │       │
    │       ├── Want latest packages?
    │       │   ├── Yes → Arch, openSUSE Tumbleweed, Void
    │       │   └── No → Debian Stable, Rocky Linux, AlmaLinux
    │       │
    │       ├── Running containers?
    │       │   ├── Yes → Alpine, Ubuntu Server, Flatcar
    │       │   └── No → continue below
    │       │
    │       └── Want to learn deeply?
    │           ├── Yes → Gentoo, Arch, LFS
    │           └── No → Fedora, openSUSE Leap
```

---

## Distribution Maintenance Teams

A distribution is not just software — it is a **project** with maintainers, infrastructure, and governance:

| Component | Responsibility |
|-----------|---------------|
| **Maintainers** | Package updates, security patches |
| **Release Managers** | Freeze timelines, ISO creation |
| **Security Team** | CVE tracking, rapid patches |
| **Documentation** | Wikis, man pages, guides |
| **Infrastructure** | Mirror networks, build servers, CI/CD |
| **Governance** | Project direction, contributor policies |

---

## See Also

- [01-linux-fundamentals/02-linux-vs-gnu-linux.md](02-linux-vs-gnu-linux.md) — GNU tools that distributions bundle
- [01-linux-fundamentals/04-linux-architecture.md](04-linux-architecture.md) — The architecture underlying all distributions
- [01-linux-fundamentals/05-user-space-vs-kernel-space.md](05-user-space-vs-kernel-space.md) — Where distribution components execute
