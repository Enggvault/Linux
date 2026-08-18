# MAC Addresses

## Concept

A Media Access Control (MAC) address is a unique, 48-bit hardware identifier burned into a Network Interface Card (NIC) at the time of manufacture. Unlike an IP address, which changes depending on the network you connect to, the MAC address is permanently tied to the physical hardware.

## Why It Exists

While IP addresses dictate how to route traffic across the global Internet, **IP addresses do not move data across physical cables**. Once a packet reaches your local network (e.g., your home router or office switch), the router must send the physical electrical signals to a specific port. The MAC address is what Ethernet switches use to deliver data on the local Layer 2 network segment.

---

## Architecture and Format

A MAC address consists of 6 pairs of hexadecimal digits (48 bits total), typically separated by colons.

```text
00:1A:2B:3C:4D:5E
```

### Organizationally Unique Identifier (OUI)
The first 3 bytes (`00:1A:2B`) are the OUI. The IEEE assigns these prefixes to hardware manufacturers. By looking up the OUI, you can determine if a network card was manufactured by Intel, Cisco, Apple, etc.

### Network Interface Controller Specific
The last 3 bytes (`3C:4D:5E`) are assigned sequentially by the manufacturer, ensuring that no two network cards in the world have the same MAC address (theoretically).

---

## Internals: Address Resolution Protocol (ARP)

Because applications communicate using IP addresses, but switches communicate using MAC addresses, Linux must constantly translate between the two. It does this using ARP (Address Resolution Protocol) on IPv4 networks.

### ARP Workflow

```text
Server A (192.168.1.10) wants to send data to Server B (192.168.1.20)
      │
      ▼
Server A checks its local ARP Cache: "Do I know the MAC for .20?"
      │
      ├── Yes ──► Send Ethernet frame directly
      │
      └── No ───► Initiate ARP Broadcast
                    │
                    ▼
Server A shouts to the entire local network (MAC: FF:FF:FF:FF:FF:FF):
"Who has 192.168.1.20? Tell 192.168.1.10!"
                    │
                    ▼
All devices receive it. Server B recognizes its IP.
                    │
                    ▼
Server B replies directly to Server A:
"I have 192.168.1.20, and my MAC is AA:BB:CC:DD:EE:FF."
                    │
                    ▼
Server A saves this to its ARP Cache in kernel memory.
                    │
                    ▼
Server A transmits the Ethernet frame.
```

---

## Commands and Tools

### Viewing MAC Addresses
The `ip link` command shows the hardware address (represented as `link/ether`) for all interfaces.

```bash
$ ip link show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:12:34:56 brd ff:ff:ff:ff:ff:ff
```

### Viewing the ARP Cache
The kernel maintains a cache of IP-to-MAC mappings to avoid broadcasting ARP requests for every single packet.

```bash
# Modern iproute2 command
$ ip neighbor show
192.168.1.1 dev eth0 lladdr 52:54:00:aa:bb:cc REACHABLE

# Legacy command
$ arp -a
```

---

## MAC Spoofing

While MAC addresses are permanently burned into the hardware ROM, the Linux kernel reads this address into RAM during boot and uses the RAM copy for communication. Because of this, it is trivial to instruct the kernel to use a different MAC address temporarily. This is called "MAC spoofing."

It is legitimately used for privacy (randomizing MAC addresses on public Wi-Fi to prevent tracking) or for High Availability clustering (where a standby server takes over the MAC address of a failed primary server).

```bash
# Example of temporarily changing a MAC address (requires root)
ip link set dev eth0 down
ip link set dev eth0 address 00:11:22:33:44:55
ip link set dev eth0 up
```

---

## Troubleshooting

### IP Address Conflict (Duplicate IP)
* **Symptom**: Network connectivity drops randomly or is extremely slow.
* **Cause**: Two machines on the local network have been assigned the same IP address. Both machines reply to ARP requests for that IP. The switch gets confused about which MAC address to send the traffic to, constantly flipping between the two.
* **Fix**: Run `ip neighbor` or a packet sniffer (`tcpdump arp`) to identify the conflicting MAC addresses and track down the offending hardware.

---
*See also: [Network Interfaces](02-network-interfaces.md), [IPv4](04-ipv4.md)*
