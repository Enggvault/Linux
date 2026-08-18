# Subnets and Subnet Masks

## Concept

A Subnet (short for Subnetwork) is a logical subdivision of an IP network. A subnet mask (or CIDR notation) is a mathematical filter applied to an IP address that splits it into two distinct parts: the **Network ID** and the **Host ID**.

## Why It Exists

When the Linux kernel needs to send a packet to an IP address, it must make an immediate decision:
* Is this IP address on my local physical network (connected to the same switch)?
* Or is this IP address somewhere else on the internet?

If the destination is local, the kernel uses ARP to find the MAC address and sends it directly. If the destination is remote, the kernel must send the packet to a Router (Gateway). The Subnet Mask is the mathematical rule the kernel uses to answer this exact question.

---

## Internals: How the Subnet Mask Works

An IPv4 address is 32 bits long. A subnet mask is also 32 bits long, consisting of a continuous string of `1`s followed by a continuous string of `0`s.

```text
IP Address:  192.168.1.50   (11000000.10101000.00000001.00110010)
Subnet Mask: 255.255.255.0  (11111111.11111111.11111111.00000000)
```

The kernel performs a bitwise `AND` operation between the IP and the Mask:
* Where the mask has a `1`, the IP address bits define the **Network ID**.
* Where the mask has a `0`, the IP address bits define the **Host ID**.

In the example above:
* The **Network** is `192.168.1.0`.
* The **Host** (this specific machine) is `.50`.

### The Local Delivery Decision
If Server A (`192.168.1.50`) wants to send a packet to Server B (`192.168.1.200`):
1. Server A applies its subnet mask (`255.255.255.0`) to Server B's IP.
2. The resulting Network ID is `192.168.1.0`.
3. Server A compares this to its own Network ID (`192.168.1.0`).
4. Since they match, Server A knows Server B is on the local wire and sends an ARP broadcast.

If Server A wants to reach `8.8.8.8`:
1. Server A applies its mask (`255.255.255.0`) to `8.8.8.8`, resulting in a Network ID of `8.8.8.0`.
2. This does not match `192.168.1.0`.
3. Server A knows the target is external, so it packages the data and sends it to the default Gateway router.

---

## CIDR Notation

Writing out `255.255.255.0` is tedious. Classless Inter-Domain Routing (CIDR) notation simplifies this by just stating the number of `1` bits in the mask.

* `255.0.0.0` = 8 bits of 1s = `/8` (Huge network, 16 million hosts)
* `255.255.0.0` = 16 bits of 1s = `/16` (Medium network, 65,000 hosts)
* `255.255.255.0` = 24 bits of 1s = `/24` (Small network, 254 hosts)

When you run `ip addr show`, Linux displays the IP address and its subnet mask together in CIDR format: `192.168.1.50/24`.

---

## Network Boundaries: Network and Broadcast IPs

Every subnet reserves two IP addresses that cannot be assigned to any machine.

In a `192.168.1.0/24` network:
* **The Network Address (`192.168.1.0`)**: The very first address (all Host bits are `0`). It identifies the network itself in routing tables.
* **The Broadcast Address (`192.168.1.255`)**: The very last address (all Host bits are `1`). A packet sent here is processed by every single machine on the subnet.

This leaves `.1` through `.254` available for assignment to actual interfaces.

---

## Troubleshooting

### "Subnet Mismatch" (The Invisible Server)
* **Scenario**: Server A is `192.168.1.50/24`. Server B is `192.168.1.150/25`.
* **Problem**: A `/25` mask means the network splits at `.128`. 
  * Server A thinks Server B is local (because `/24` encompasses the whole `.0 - .255` range).
  * Server B calculates its network as `.128 - .255`. It looks at Server A (`.50`) and thinks Server A is external. Server B will try to send replies to its Gateway router instead of directly to Server A.
* **Fix**: Ensure all devices on the same physical layer-2 switch have identical subnet masks configured.

---
*See also: [IPv4](04-ipv4.md), [Routing](07-routing.md)*
