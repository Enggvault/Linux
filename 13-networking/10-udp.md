# User Datagram Protocol (UDP)

## Concept

User Datagram Protocol (UDP) is the alternative Layer 4 (Transport) protocol to TCP. UDP prioritizes **speed and efficiency** over reliability. It is a "connectionless" protocol, meaning it simply fires data packets at a destination without establishing a connection, checking if the destination is online, or guaranteeing that the packets arrive in order (or at all).

## Why It Exists

While TCP's reliability is essential for web pages and file transfers, the overhead of the 3-way handshake, acknowledgments, and retransmissions makes it unsuitable for real-time applications.

If you are on a live VoIP call or playing a fast-paced multiplayer game, and a packet containing 10 milliseconds of audio is lost, retransmitting it a half-second later is useless—that moment in the conversation has already passed. It is better to just drop the audio frame and keep moving forward. UDP enables this raw, high-speed streaming.

---

## Architecture: The UDP Datagram

Compared to the complex TCP Segment header, the UDP header is incredibly lean. It contains only four fields:

1. **Source Port**
2. **Destination Port**
3. **Length** (Total size of the datagram)
4. **Checksum** (Basic error checking to ensure the packet isn't corrupted)

Because there are no Sequence Numbers or Acknowledgment fields, UDP cannot track packet order or guarantee delivery.

---

## Workflow: Sending UDP Data

The workflow is radically simpler than TCP.

```text
Client Application                                Server Application
      │                                                  │
      ├── Datagram 1 (e.g., DNS Query) ─────────────────►│
      │                                                  │
      │◄── Datagram 2 (e.g., DNS Response) ──────────────┤
      │                                                  │
```

There is no SYN, no ACK, and no FIN. The kernel simply slaps the UDP header onto the application data, packages it into an IP packet, and transmits it immediately.

---

## Common UDP Use Cases

Because the protocol lacks inherent reliability, applications that use UDP must either not care about dropped packets, or implement their own custom reliability logic at the Application layer.

* **DNS (Domain Name System)**: A DNS lookup requires a single tiny question and a single tiny answer. The TCP 3-way handshake would triple the latency. UDP is perfect for this.
* **DHCP (Dynamic Host Configuration Protocol)**: Used by devices to request an IP address when joining a network.
* **Streaming Media & VoIP**: Video conferencing and internet radio.
* **NTP (Network Time Protocol)**: Synchronizing system clocks.
* **VPNs (WireGuard / OpenVPN)**: Modern VPNs encapsulate TCP traffic inside UDP tunnels to avoid the performance nightmare of "TCP Meltdown" (TCP inside TCP).

---

## Troubleshooting UDP

Troubleshooting UDP is notoriously difficult because of its stateless nature.

### Connection Refused (ICMP Destination Unreachable)
If you send a UDP packet to a port where no application is listening, the server kernel cannot send a TCP RST (because it's not TCP). Instead, the server kernel may send an **ICMP Port Unreachable** message back to the sender. However, many firewalls block ICMP, meaning the sender receives absolutely no feedback.

### How to Test UDP Ports
Standard network tools like `telnet` or `curl` use TCP. To test a UDP port, you must use a tool that specifically supports it, like `nc` (Netcat).

```bash
# -u flag specifies UDP. -z is Zero-I/O (just test, don't send data)
$ nc -uzv 192.168.1.50 53
Connection to 192.168.1.50 53 port [udp/domain] succeeded!
```

### Packet Loss
If a network is congested, UDP packets are the first to be dropped by routers. Because there is no acknowledgment mechanism in UDP, neither the sender's nor the receiver's kernel knows the packets were dropped. You must rely on the Application layer's logs to detect dropped UDP traffic.

---
*See also: [TCP](09-tcp.md), [Ports](11-ports.md), [Sockets](12-sockets.md)*
