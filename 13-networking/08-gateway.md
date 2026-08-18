# Default Gateway

## Concept

The Default Gateway is a specific type of routing rule. It defines the IP address of the router that the Linux machine should use when it needs to send a packet to a destination, but has no specific routing information for that destination in its routing table.

## Why It Exists

A Linux server cannot possibly hold the routing paths for all 4 billion public IPv4 addresses; that requires massive enterprise BGP routers. Instead, the server relies on a simple delegation model: "If the destination is on my local subnet, I handle it. If it is anywhere else in the world, I hand it to the Gateway and let the Gateway figure it out." 

Without a Default Gateway, a server can only communicate with devices on its exact local network switch. It cannot access the Internet.

---

## Internals: The `0.0.0.0/0` Route

In the kernel routing table, the Default Gateway is represented by the destination `default` or `0.0.0.0/0`. 

Because of the Longest Prefix Match rule (discussed in the Routing chapter), `0.0.0.0/0` (a mask length of zero) is the absolute least-specific match possible. It acts as the ultimate fallback. If a packet matches absolutely no other specific subnet rules, it hits the `0.0.0.0/0` rule and is forwarded.

### The Gateway Hand-off Workflow

```text
App wants to curl http://8.8.8.8
      │
      ▼
Kernel checks routing table.
Matches 0.0.0.0/0 (Default Route).
Rule states: "via 192.168.1.1 dev eth0"
      │
      ▼
Kernel realizes it needs to send the packet to the Gateway (192.168.1.1).
      │
      ▼
Kernel uses ARP to find the MAC address of the Gateway.
      │
      ▼
Kernel encapsulates the IP Packet (Destination IP: 8.8.8.8) 
inside an Ethernet Frame (Destination MAC: Gateway's MAC).
      │
      ▼
Packet is sent out eth0.
      │
      ▼
Gateway receives the frame, removes the MAC wrapper, 
reads the Destination IP (8.8.8.8), and routes it to the ISP.
```
*(Notice that the IP packet's destination remains 8.8.8.8 the entire time. Only the Layer-2 MAC address points to the Gateway).*

---

## Commands and Configuration

### Viewing the Gateway
The gateway is visible at the top of the `ip route` output.

```bash
$ ip route show
default via 192.168.1.1 dev eth0 proto dhcp metric 100 
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.50
```

### Temporarily Adding/Changing a Gateway
If you lose internet access because the gateway is missing, you can add it manually (requires root).
```bash
sudo ip route add default via 192.168.1.1
```

*(Note: Just like any manual `ip route` command, this vanishes upon reboot).*

---

## Troubleshooting

### Multiple Default Gateways
A massive source of networking headaches on servers with two network cards (e.g., a public NIC and a private NIC) is receiving two default gateways via DHCP.

If the routing table has two `default` entries:
```text
default via 203.0.113.1 dev eth0 metric 100
default via 10.0.0.1 dev eth1 metric 100
```
The kernel will use the one with the lowest metric. If both metrics are the same, the behavior is unpredictable (often round-robin), leading to dropped connections as packets leave the wrong interface. 
* **Fix**: Ensure only the public-facing interface receives a default gateway. The private network interface should only receive static routes for internal subnets, not a `default` route.

### Pinging the Gateway
If you cannot reach the internet (e.g., `ping 8.8.8.8` fails), your first diagnostic step should be pinging the gateway.
1. `ip route` -> identify gateway is `192.168.1.1`.
2. `ping 192.168.1.1`.
3. If the ping succeeds, your local network is fine; the ISP or router is broken. If the ping fails, your local cable, switch, or IP configuration is broken.

---
*See also: [Routing](07-routing.md), [IPv4](04-ipv4.md)*
