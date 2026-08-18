# Network Interfaces

## Concept

A network interface is a software or hardware-backed representation of a connection to a network. The Linux kernel uses interfaces as the foundational endpoints for all network communication. You assign IP addresses to *interfaces*, not directly to the machine itself.

## Why It Exists

A server might be connected to a public internet connection, an internal database network, and a virtual container network simultaneously. Interfaces abstract these physical cables and virtual tunnels so the kernel can route traffic between them systematically.

---

## Types of Interfaces

### Physical Interfaces
These map directly to a hardware Network Interface Card (NIC) plugged into the motherboard.
* **`eth0`, `eth1`**: Traditional naming for Ethernet (wired) interfaces.
* **`wlan0`**: Traditional naming for Wireless interfaces.
* **`enp3s0`, `wlp2s0`**: "Predictable Network Interface Names" (used by modern systems like systemd/udev). They reflect the physical location of the hardware on the PCI bus (e.g., Ethernet, PCI bus 3, slot 0).

### Virtual Interfaces
These exist only in software (kernel memory) and are heavily used in modern infrastructure (Docker, VPNs, VMs).
* **`lo` (Loopback)**: A vital interface that routes traffic directly back to the same machine. It is permanently assigned the IP address `127.0.0.1` (localhost).
* **`tun0`, `tap0`**: Tunnel and TAP interfaces used by VPNs (like OpenVPN or WireGuard) to securely route traffic.
* **`docker0`, `veth*`**: Virtual bridges and Ethernet pairs used by container engines to provide network isolation for containers.

---

## Internals: How the Kernel Handles Interfaces

When a network packet arrives at the physical NIC, the hardware interrupts the CPU. The kernel's network device driver reads the packet into memory. The kernel then inspects the packet and determines which logical interface it belongs to.

An interface operates in states:
* **UP / DOWN**: The administrative state (did an admin turn it on?).
* **LOWER_UP**: The physical link state (is the cable actually plugged into a switch?).

---

## Workflow: Bringing an Interface Online

```text
Boot / Hardware Hotplug
      │
      ▼
udev detects the NIC hardware
      │
      ▼
Kernel loads the appropriate device driver
      │
      ▼
udev renames the device to a predictable name (e.g., enp3s0)
      │
      ▼
Network Manager (e.g., NetworkManager, systemd-networkd) detects the interface
      │
      ▼
Network Manager assigns an IP via DHCP or Static config
      │
      ▼
Interface is marked UP and LOWER_UP
      │
      ▼
Kernel updates the Routing Table
```

---

## Commands and Tools

### `ip link`
Displays and modifies the state of all network interfaces at the Data Link layer (Layer 2).

```bash
# Show all interfaces and their link states
ip link show

# Bring an interface UP (requires root)
sudo ip link set eth0 up

# Bring an interface DOWN
sudo ip link set eth0 down
```

### `ip addr` (or `ip a`)
Displays the IP addresses assigned to the interfaces (Layer 3).

```bash
# Show IPs for all interfaces
ip addr show

# Show IPs for a specific interface
ip addr show eth0
```

---

## Troubleshooting

### "Destination Host Unreachable"
* **Check**: Is the interface actually UP and physically connected?
* **Workflow**: Run `ip link show`. Look for `state UP` and `LOWER_UP`. If you see `state DOWN`, the interface was turned off. If you see `state UP` but `NO-CARRIER`, the cable is unplugged or the switch port is dead.

### "Connection Refused" to Localhost
* **Check**: Is the loopback interface running?
* **Workflow**: If the `lo` interface is somehow brought down, internal processes cannot communicate. Run `ip link show lo` and ensure it is UP.

---
*See also: [IPv4](04-ipv4.md), [MAC Addresses](03-mac-address.md)*
