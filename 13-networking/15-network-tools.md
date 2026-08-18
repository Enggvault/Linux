# Advanced Network Tools

## Concept

While basic commands like `ping`, `ip`, and `ss` are sufficient for daily administration, diagnosing complex network issues—such as dropped packets, routing loops, firewall rules, or DNS poisoning—requires advanced diagnostic tools. These tools allow administrators to inspect the exact path a packet takes and the literal bytes flowing across the wire.

## Why It Exists

When an application fails to connect to a database, the error message "Connection Timeout" is completely opaque. Is the database offline? Is the local router misconfigured? Is an intermediate firewall dropping the packets? Advanced network tools peel back the layers of the TCP/IP stack to reveal exactly where and why the failure occurred.

---

## 1. `traceroute` and `mtr`

### `traceroute`
Used to map the exact sequence of routers (the "hops") a packet traverses to reach its destination. 

Internally, it exploits the IP **TTL (Time to Live)** field. It sends a packet with TTL=1. The first router receives it, decrements the TTL to 0, drops the packet, and replies with an ICMP "Time Exceeded" error. `traceroute` records that router's IP. It then sends a packet with TTL=2 to find the second router, and so on, until it reaches the destination.

```bash
$ traceroute google.com
 1  192.168.1.1 (192.168.1.1)  1.123 ms
 2  10.0.0.1 (10.0.0.1)  15.432 ms
 ...
 8  142.250.190.46 (142.250.190.46)  24.111 ms
```

### `mtr` (My Traceroute)
`mtr` combines `ping` and `traceroute` into a real-time, dynamic dashboard. It continuously sends packets to every hop along the route, calculating packet loss and average latency per router. It is the absolute best tool for identifying which specific router is causing lag or dropping packets.

```bash
# Run mtr dynamically (requires root for raw sockets)
sudo mtr google.com
```

---

## 2. `tcpdump`

`tcpdump` is the premier command-line packet sniffer. It captures the raw Ethernet frames arriving at or leaving an interface.

> [!IMPORTANT]
> `tcpdump` requires root privileges because it places the network interface into "Promiscuous Mode," allowing it to read packets destined for other applications or machines.

### Syntax and Filters
Because a server might process thousands of packets per second, running raw `tcpdump` will flood your terminal. You must use filters (Berkeley Packet Filters - BPF).

```bash
# Capture traffic ONLY on port 80 (HTTP)
sudo tcpdump -i eth0 port 80

# Capture traffic ONLY going to or from a specific IP
sudo tcpdump -i eth0 host 10.5.5.50

# Capture only ICMP (ping) packets
sudo tcpdump -i eth0 icmp

# Save the capture to a file to open later in Wireshark
sudo tcpdump -i eth0 -w capture.pcap port 443
```

---

## 3. `iptables` and `nftables`

These are the user-space tools used to configure the Linux kernel's built-in firewall (Netfilter).

* **`iptables`**: The legacy standard. Still heavily used and understood by most administrators.
* **`nftables`**: The modern replacement, offering better performance and syntax.

### `iptables` Concepts
`iptables` organizes rules into **Chains** (INPUT, FORWARD, OUTPUT) within **Tables** (filter, nat, mangle).
When a packet arrives, it traverses the chains. If a rule matches, a **Target** (ACCEPT, DROP, REJECT) is executed.

```bash
# List all current firewall rules
sudo iptables -L -n -v

# Block all incoming traffic from a malicious IP
sudo iptables -A INPUT -s 203.0.113.50 -j DROP

# Allow incoming SSH connections (Port 22)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

### DROP vs REJECT
* **DROP**: The kernel silently discards the packet. The sender receives no notification. This causes the sender's TCP stack to hang until it times out. Best for dealing with malicious attackers.
* **REJECT**: The kernel actively replies with an ICMP "Port Unreachable" or TCP RST. The sender's connection fails instantly. Best for internal networks to prevent applications from hanging.

---

## Key Takeaways

* Use `mtr` when a connection is slow or unstable to pinpoint the failing router.
* Use `tcpdump` when you need absolute proof that a packet arrived at the server. If `tcpdump` sees the packet, but the application doesn't respond, the issue is local (firewall or application config).
* Understand the difference between dropping a packet (silence) and rejecting it (active refusal).
