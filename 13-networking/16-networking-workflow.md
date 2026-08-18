# Complete Networking Workflow

## Concept

The Complete Networking Workflow ties together interfaces, MAC addresses, IPv4/IPv6, subnets, routing, DNS, TCP/UDP, and sockets. It illustrates the exact, chronological sequence of events the Linux kernel executes when a user-space application attempts to communicate across the internet.

## Why It Exists

Networking is often taught as isolated layers (the OSI model), but the Linux kernel processes these layers as a unified, continuous pipeline. When diagnosing a complex outage (e.g., "Why is curl failing in my Docker container?"), you must trace this exact pipeline step-by-step. If you know the workflow, you know exactly which tool (`dig`, `ip route`, `arp`, `tcpdump`) to use at each point of failure.

---

## The Workflow: `curl https://example.com`

Imagine you sit at a Linux terminal and execute `curl https://example.com`. Here is the complete lifecycle of that request.

### Phase 1: Application Setup and DNS
1. **Application Request**: The `curl` binary needs to connect to `example.com` on port `443` (HTTPS uses TCP).
2. **Name Resolution**: `curl` calls the libc `getaddrinfo()` function.
   * The kernel checks `/etc/hosts` for `example.com`. (Not found).
   * The kernel checks `/etc/resolv.conf` and finds a DNS server (`8.8.8.8`).
   * The kernel creates a **UDP Socket**, packages a DNS query, and sends it to `8.8.8.8:53`.
   * The DNS server replies: `example.com is 93.184.216.34`.

### Phase 2: Socket and Routing
3. **Socket Creation**: `curl` asks the kernel to create a **TCP Socket**. The kernel provides a File Descriptor.
4. **Routing Decision**: The kernel looks at the destination IP (`93.184.216.34`) and checks the Routing Table (`ip route`).
   * It does not match the local subnet (`192.168.1.0/24`).
   * It falls back to the Default Gateway (`0.0.0.0/0 via 192.168.1.1 dev eth0`).
   * The kernel now knows the packet must leave via `eth0`, and its immediate physical destination is `192.168.1.1`.

### Phase 3: Layer 2 Resolution (ARP)
5. **ARP Lookup**: The kernel checks its ARP Cache (`ip neighbor`). "Do I have the MAC address for my Gateway, `192.168.1.1`?"
   * If yes: It retrieves the MAC (e.g., `AA:BB:CC:DD:EE:FF`).
   * If no: It broadcasts an ARP request on `eth0`. The Gateway replies with its MAC.

### Phase 4: Encapsulation and TCP Handshake
6. **Encapsulation**: The kernel constructs the first packet of the TCP 3-way handshake (the SYN packet).
   * **TCP Header**: Source Port (e.g., `51234`), Destination Port (`443`), Flag (`SYN`).
   * **IPv4 Header**: Source IP (`192.168.1.50`), Destination IP (`93.184.216.34`).
   * **Ethernet Header**: Source MAC (`My_NIC_MAC`), Destination MAC (`Gateway_MAC`).
7. **Transmission**: The driver pushes the electrical signals out the NIC.

### Phase 5: The Global Journey
8. **Hop 1 (The Gateway)**: The router receives the Ethernet frame, strips the MAC header, sees the IP `93.184.216.34`, checks its own massive BGP routing table, adds a new MAC header pointing to the ISP's router, and forwards it.
9. **Internet Transit**: The packet traverses 10-15 routers across the country. Each router decrements the TTL by 1.

### Phase 6: Destination and Return
10. **Server Arrival**: The packet reaches the `example.com` server.
11. **Decapsulation**: The server kernel strips the Ethernet header, strips the IP header, and reads the TCP header. "Ah, Port 443."
12. **Socket Delivery**: The kernel finds the Nginx process listening on socket 443 and hands it the SYN packet.
13. **SYN-ACK**: Nginx replies with a SYN-ACK, which traverses the internet back to your machine.
14. **ACK**: Your kernel sends the final ACK. The connection is established.

### Phase 7: Data Transfer
15. `curl` writes the HTTP `GET /` request into its File Descriptor.
16. The kernel encrypts it (TLS), slices it into TCP segments, and transmits them.
17. Nginx receives it, generates the HTML, and sends it back.
18. `curl` reads the HTML from its File Descriptor and prints it to your terminal screen.
19. `curl` calls `close()`, initiating the TCP 4-way teardown.

---

## The Troubleshooting Matrix

When a network request fails, you follow this exact workflow backwards using specific commands.

| Failure Point | Symptom | Diagnostic Command |
| :--- | :--- | :--- |
| **DNS (Phase 1)** | `Could not resolve host` | `dig example.com` |
| **Routing (Phase 2)** | `Network is unreachable` | `ip route show` |
| **ARP (Phase 3)** | `Destination Host Unreachable` | `ip neighbor show` |
| **Transit (Phase 5)** | `Connection timed out` | `mtr 93.184.216.34` |
| **Port / App (Phase 6)** | `Connection refused` | Server side: `ss -tulpn` |
| **Firewall / TCP** | `Connection timed out` | Client side: `nc -zv 93.184.216.34 443`<br>Server side: `tcpdump port 443` |
