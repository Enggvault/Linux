# Routing

## Concept

Routing is the process by which the Linux kernel determines the path a network packet must take to reach its destination. While subnets determine if a destination is local, routing determines exactly *which* network interface and *which* next-hop router should be used to send the data.

## Why It Exists

A standard web server might have a public IP interface facing the internet, and a private IP interface facing a backend database cluster. When the server generates a packet, it cannot blindly throw it onto any network cable. The routing table serves as a map, telling the kernel: "For traffic destined for the database, use `eth1`. For everything else, use `eth0`."

---

## Internals: The Kernel Routing Table

Every time an application attempts to send a packet, the kernel intercepts it and performs a lookup in the **Routing Table** (stored in memory). 

The routing table consists of rules. Each rule contains:
1. **Destination**: A network range (e.g., `10.0.0.0/8`).
2. **Gateway**: The IP address of the router that knows how to handle this traffic. (If blank/0.0.0.0, the traffic is sent directly on the local link).
3. **Interface**: The physical or virtual NIC to send the packet out of (e.g., `eth0`).
4. **Metric**: The cost or priority of the route. Lower numbers win.

### The Longest Prefix Match Rule
If multiple rules match a destination IP, the kernel always chooses the rule with the most specific match (the longest subnet mask).

Example: If sending a packet to `10.5.5.5`:
* Rule A: Destination `10.0.0.0/8` (Matches)
* Rule B: Destination `10.5.0.0/16` (Matches - More specific)
* Rule C: Destination `10.5.5.0/24` (Matches - Most specific)
The kernel will choose Rule C.

---

## Viewing the Routing Table

Use the `ip route show` command to view the kernel's routing table.

```bash
$ ip route show
default via 192.168.1.1 dev eth0 proto dhcp metric 100 
10.5.5.0/24 dev eth1 proto kernel scope link src 10.5.5.10 
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.50
```

### Breakdown of the output
* **Line 3 (`192.168.1.0/24`)**: This rule is created automatically when the interface receives its IP. It tells the kernel that any traffic for the `192.168.1.X` network can be sent directly out of `eth0` without needing a router (`scope link`).
* **Line 2 (`10.5.5.0/24`)**: Another automatic rule for a second interface (`eth1`).
* **Line 1 (`default`)**: The Default Route (Gateway). If the destination IP does not match line 2 or line 3, send the packet to the router at `192.168.1.1` via `eth0`.

---

## Modifying Routes

While routes are usually managed automatically by DHCP or network configuration managers (like NetworkManager or systemd-networkd), you can manipulate the kernel table manually for testing.

### Adding a Static Route
If you want to reach a specific corporate subnet (`172.16.0.0/16`) via a specific VPN gateway (`10.5.5.1`):
```bash
sudo ip route add 172.16.0.0/16 via 10.5.5.1 dev eth1
```

### Deleting a Route
```bash
sudo ip route del 172.16.0.0/16
```

*(Note: Manual `ip route` changes are stored in RAM and vanish upon reboot. Persistent routes must be configured in your distribution's network configuration files).*

---

## Troubleshooting

### "No route to host"
* **Cause**: The kernel evaluated the packet's destination IP against the routing table, found no matching subnet rule, and found no Default Route. The kernel immediately drops the packet and returns this error to the application.
* **Fix**: Ensure your interface has a default gateway configured, or that a static route exists for the target network.

### Asymmetric Routing
* **Cause**: A packet travels from Server A to Server B via Router 1, but Server B replies via Router 2. Many stateful firewalls will drop the reply because they didn't see the initial connection.
* **Fix**: This happens on servers with multiple interfaces (multi-homed). Ensure the routing table metrics strongly prefer one path, or implement Policy Based Routing (PBR) to ensure traffic leaves the same interface it arrived on.

---
*See also: [Subnets](06-subnets.md), [Gateway](08-gateway.md)*
