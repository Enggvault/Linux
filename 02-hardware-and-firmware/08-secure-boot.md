# Secure Boot

Secure Boot is a UEFI security feature that cryptographically verifies the integrity of boot components, preventing unauthorized code (bootkits, rootkits) from loading during the boot process.

## What Is Secure Boot?

| Property | Details |
|----------|---------|
| Standard | Part of UEFI Specification 2.3.1+ |
| Purpose | Prevent unauthorized/malicious boot code |
| Mechanism | Cryptographic signature verification |
| Key trust chain | Platform Key → KEK → Signature Database |
| Default | Enabled on most modern systems |
| Microsoft requirement | Required for Windows 11 certification |

## Key Hierarchy

```
Trust Chain
┌──────────────────────────────────────────────────┐
│              Platform Key (PK)                    │
│     Owner: Hardware manufacturer or user          │
│     Purpose: Trusts KEK entries                   │
│     Scope: System-level (UEFI firmware)           │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────┐
│         Key Exchange Key (KEK)                    │
│     Owner: OS vendor (Microsoft, Linux distro)   │
│     Purpose: Trusts signature database entries    │
│     Scope: OS-level                              │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────┐
│          Signature Database (db)                  │
│     Owner: Defined by KEK holders                │
│     Purpose: Trusts individual bootloaders/drivers│
│     Scope: Boot component level                  │
│                                                  │
│  ┌────────────────────┐  ┌────────────────────┐  │
│  │ Microsoft UEFI CA  │  │  Linux distro keys  │  │
│  │ (shim, GRUB, etc.) │  │  (kernel, modules) │  │
│  └────────────────────┘  └────────────────────┘  │
└──────────────────────────────────────────────────┘
```

### Key Types

| Key | Full Name | Purpose | Who Sets It |
|-----|-----------|---------|-------------|
| **PK** | Platform Key | Establishes trust root for firmware | Manufacturer or user |
| **KEK** | Key Exchange Key | Authorizes signature database updates | OS vendor or user |
| **db** | Signature Database | Lists trusted bootloaders and drivers | KEK holders |
| **dbx** | Forbidden Signatures | Blocklist of revoked signatures | KEK holders |

### Key Storage Locations

| Storage | Description |
|---------|-------------|
| NVRAM variables | Stored in UEFI firmware flash (persistent) |
| TPM | Trusted Platform Module (optional hardware) |
| Firmware ROM | Some keys may be burned into hardware |

## How Secure Boot Works

```
Secure Boot Verification Chain
┌─────────────────────────────────────────────────────┐
│  UEFI Firmware                                       │
│  ┌─────────────────────────────────────────────┐    │
│  │  1. Verify boot loader signature against db  │    │
│  │     - Check certificate chain                │    │
│  │     - Verify SHA-256 hash                    │    │
│  │     - Reject if not trusted                  │    │
│  └──────────────────┬──────────────────────────┘    │
│                     │                                │
│  ┌──────────────────▼──────────────────────────┐    │
│  │  2. Boot loader loads kernel                 │    │
│  │     - GRUB verifies kernel signature         │    │
│  │     - Kernel verifies initramfs signature    │    │
│  └──────────────────┬──────────────────────────┘    │
│                     │                                │
│  ┌──────────────────▼──────────────────────────┐    │
│  │  3. Kernel verifies module signatures        │    │
│  │     - Module signature checked at load time  │    │
│  │     - Only signed modules load by default    │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

### Verification Steps

1. **Firmware → Boot loader**: UEFI firmware checks boot loader against `db`
2. **Boot loader → Kernel**: GRUB/systemd-boot verifies kernel image
3. **Kernel → Modules**: Linux kernel verifies module signatures at load time
4. **Optional**: dm-verity for filesystem integrity

## Signing Bootloaders

### Using a Linux Distribution Key

Most distributions ship signed bootloaders through the **shim** bootloader.

```
UEFI Firmware Trust Chain (Linux)
┌─────────────────────────────────────┐
│  db: Contains Microsoft UEFI CA     │
│  └─► Trusts shim signed by Microsoft│
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  shimx64.efi                        │
│  - Signed by Microsoft UEFI CA      │
│  - Contains distribution key        │
│  └─► Trusts GRUB signed by distro   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  grubx64.efi                        │
│  - Signed by distribution key       │
│  - Contains MOK list                │
│  └─► Trusts kernel signed by distro │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  vmlinuz (Linux kernel)             │
│  - Signed by distribution key       │
│  └─► Trusts modules signed by distro│
└─────────────────────────────────────┘
```

### Custom Signing with MOK (Machine Owner Key)

For custom kernels or third-party modules, use a Machine Owner Key.

#### Step 1: Generate a MOK Key Pair

```bash
# Generate private key and certificate
openssl req -new -x509 -newkey rsa:2048 \
    -keyout MOK.priv -outform DER \
    -out MOK.der -nodes \
    -days 36500 \
    -subj "/CN=My Custom Signing Key/"

# Secure the private key
chmod 600 MOK.priv
```

#### Step 2: Enroll MOK During Boot

```bash
# Enroll the key
sudo mokutil --import MOK.der
# You will be prompted to create a one-time password

# Reboot and follow MokManager prompts:
# 1. Select "Enroll MOK"
# 2. Select "Continue"
# 3. Select "Yes"
# 4. Enter the password you created
# 5. Reboot
```

#### Step 3: Sign a Module

```bash
# Sign a kernel module
sudo /usr/lib/linux-kbuild-$(uname -r | cut -d. -f1-2)/scripts/sign-file \
    sha256 \
    MOK.priv \
    MOK.der \
    /path/to/module.ko

# Verify signature
modinfo module_name | grep signer
# signer:     My Custom Signing Key
```

#### Step 4: Sign a Kernel

```bash
# Sign a custom kernel
sudo /usr/lib/linux-kbuild-$(uname -r | cut -d. -f1-2)/scripts/sign-file \
    sha256 \
    MOK.priv \
    MOK.der \
    /boot/vmlinuz-custom
```

### MOK Management

```bash
# List enrolled MOK keys
mokutil --list-enrolled

# List keys pending enrollment
mokutil --list-new

# Check if Secure Boot is enabled
mokutil --sb-state

# Remove a MOK key (requires reboot + MokManager)
mokutil --delete MOK.der

# Disable validation (WARNING: insecure)
sudo mokutil --disable-validation
```

## Common Issues with Linux and Secure Boot

### Issue: Kernel Module Rejected

```
"module verification failed: signature and/or required key missing"
```

**Solution:**
```bash
# Option 1: Sign the module with MOK
sudo /usr/lib/linux-kbuild-$(uname -r | cut -d. -f1-2)/scripts/sign-file \
    sha256 MOK.priv MOK.der /path/to/module.ko

# Option 2: Disable module signature checking (not recommended)
# Add to kernel command line in /etc/default/grub:
# module.sig_enforce=0
sudo update-grub
```

### Issue: Custom Kernel Won't Boot

**Solution:** Sign the kernel with your MOK key (see above).

### Issue: NVIDIA Driver Won't Load

```bash
# NVIDIA modules need to be signed for Secure Boot
# Most package managers handle this automatically
# For manual builds:
sudo /usr/lib/linux-kbuild-$(uname -r | cut -d. -f1-2)/scripts/sign-file \
    sha256 MOK.priv MOK.der nvidia.ko
```

### Issue: VirtualBox/VMware Module Rejected

```bash
# Rebuild and sign the module
sudo dkms autoinstall
# Or sign manually:
sudo /usr/lib/linux-kbuild-$(uname -r | cut -d. -f1-2)/scripts/sign-file \
    sha256 MOK.priv MOK.der /lib/modules/$(uname -r)/kernel/misc/vboxdrv.ko
```

### Issue: Dual-Boot Windows Overwrites Boot Entry

```bash
# After Windows Update, GRUB may be missing from BootOrder
# Fix: Re-add GRUB boot entry
sudo efibootmgr --create --disk /dev/sda --part 1 \
    --loader /EFI/debian/grubx64.efi \
    --label "GRUB" --unicode
```

## How to Enable/Disable Secure Boot

### From Firmware Setup

1. Reboot and enter BIOS/UEFI setup (Del, F2, F10 — see [BIOS](06-bios.md))
2. Navigate to **Security** or **Boot** tab
3. Find **Secure Boot** option
4. Enable or Disable
5. Save and exit

### From Linux

```bash
# Check current state
mokutil --sb-state
# SecureBoot enabled
# -or-
# SecureBoot disabled

# Check via firmware variable
cat /sys/firmware/efi/fw_platform_size
# 64 = 64-bit UEFI (Secure Boot capable)

# View Secure Boot variable
efivar -p -n db
efivar -p -n SecureBoot

# Cannot disable from Linux — must use firmware setup
```

### Disable Secure Boot (Temporarily)

```bash
# Some systems allow disabling from Linux
# Check if mokutil supports it
mokutil --disable-validation
# Follow prompts, then reboot
```

## Secure Boot in Enterprise Environments

| Feature | Description |
|---------|-------------|
| **Remote attestation** | TPM + Secure Boot verify system integrity remotely |
| **Measured boot** | TPM PCR values record boot measurements |
| **PreBoot authentication** | Full disk encryption key release via TPM |
| **Firmware update verification** | UEFI capsule updates are signed |
| **dBIOS/Edge T boot** | Hardware-rooted trust chain |

## Tools Reference

| Tool | Purpose |
|------|---------|
| `mokutil` | MOK key management from Linux |
| `sbsign` | Sign EFI binaries (from `sbsigntool` package) |
| `sbverify` | Verify signatures on EFI binaries |
| `efivar` | Read/write UEFI NVRAM variables |
| `efibootmgr` | Manage UEFI boot entries |
| `fwupd` | Firmware update daemon |
| `tpm2-tools` | TPM 2.0 management |

```bash
# Install tools (Debian/Ubuntu)
sudo apt install sbsigntool mokutil efivar efibootmgr

# Install tools (Fedora/RHEL)
sudo dnf install sbsigntools mokutil efivar efibootmgr
```

## Secure Boot Configuration Summary

| Component | Signed By | Verified By |
|-----------|-----------|-------------|
| UEFI firmware | Manufacturer | Platform root of trust |
| Shim (`shimx64.efi`) | Microsoft UEFI CA | UEFI firmware |
| GRUB (`grubx64.efi`) | Distribution key | Shim |
| Linux kernel | Distribution key | GRUB |
| Kernel modules | Distribution key | Kernel |
| Custom kernel | User's MOK key | GRUB + MokManager |
| Custom modules | User's MOK key | Kernel |
| Firmware updates | Vendor key | UEFI firmware |

## Related Topics

- [UEFI](07-uefi.md) — UEFI firmware interface and NVRAM
- [BIOS](06-bios.md) — Legacy firmware (no Secure Boot)
- [Device Drivers](05-device-drivers.md) — Module signing and loading
- [CPU](01-cpu.md) — CPU features supporting Secure Boot (SME, SEV)
