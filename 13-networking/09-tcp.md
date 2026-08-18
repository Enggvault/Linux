# Transmission Control Protocol (TCP)

## Concept

Transmission Control Protocol (TCP) is a Layer 4 (Transport) protocol. If IP (Internet Protocol) provides the raw delivery of packets across the globe, TCP provides the **reliability**. It ensures that data sent from a client arrives at the server completely intact, in the exact original order, without missing any pieces, and at a speed the receiver can handle.

## Why It Exists

IP packets traversing the internet are frequently lost, dropped by overloaded routers, or arrive out of order. If a web browser is downloading an image and a packet goes missing, the image would be corrupt. TCP abstracts this chaos. To the user-space application (like Nginx or a browser), TCP makes the chaotic internet feel like a pristine, continuous, two-way pipe of data.

---

## Architecture: The TCP Segment

While IP wraps data in an "IP Packet," TCP wraps data in a "TCP Segment" (which is then placed *inside* the IP Packet).

The TCP header contains several vital fields:
* **Source & Destination Ports**: Identifies the specific application processes.
* **Sequence Number**: Marks the exact byte order of this data chunk.
* **Acknowledgment Number**: Tells the sender, "I have successfully received everything up to this sequence number."
* **Flags**: 1-bit indicators controlling the connection state (SYN, ACK, FIN, RST).

---

## Internals: How TCP Guarantees Reliability

TCP achieves reliability through three mechanisms:

1. **Connection-Oriented (Stateful)**: TCP requires a formal connection to be established before any data is sent.
2. **Acknowledgments and Retransmissions**: Every time a machine receives a TCP segment, it replies with an ACK. If the sender does not receive an ACK within a short timeout, it assumes the packet was lost and resends it.
3. **Flow Control & Windowing**: The receiver constantly tells the sender how much buffer memory it has available. If the receiver is overwhelmed, it tells the sender to slow down.

---

## Workflow: The TCP Lifecycle

### 1. Connection Establishment: The 3-Way Handshake
Before sending HTTP data, the client and server must synchronize.

```text
Client (Browser)                           Server (Nginx)
      │                                          │
      ├── 1. SYN ───────────────────────────────►│  (Client: "I want to connect. My seq is X.")
      │                                          │
      │◄── 2. SYN-ACK ───────────────────────────┤  (Server: "I acknowledge X. My seq is Y.")
      │                                          │
      ├── 3. ACK ───────────────────────────────►│  (Client: "I acknowledge Y.")
      │                                          │
      =          CONNECTION ESTABLISHED          =
```

### 2. Data Transfer
The client sends an HTTP GET request. The server replies with HTML. Every segment is sequenced and acknowledged.

### 3. Connection Termination: The 4-Way Teardown
TCP connections are bidirectional. Both sides must individually close their half of the connection.

```text
      ├── 1. FIN ───────────────────────────────►│  (Client: "I am done sending.")
      │                                          │
      │◄── 2. ACK ───────────────────────────┤  (Server: "Acknowledged. You are closed.")
      │                                          │
      │◄── 3. FIN ───────────────────────────┤  (Server: "I am also done sending.")
      │                                          │
      ├── 4. ACK ───────────────────────────────►│  (Client: "Acknowledged. Fully closed.")
```

---

## The RST Flag (Connection Reset)

If a client attempts to initiate a TCP connection (sends a SYN) to a port where **no application is listening**, the server's kernel will immediately reply with an **RST** (Reset) packet. This tells the client "Connection Refused." This is a rapid failure, distinct from a firewall silently dropping the packet (which causes a timeout).

---

## Troubleshooting

### High CPU / Slow Network (Retransmissions)
If a network cable is faulty or a router is congested, packets drop. TCP handles this by retransmitting the packets. The application won't fail, but it will be extremely slow. You can use tools like `tcpdump` or Wireshark to observe high rates of TCP Retransmissions.

### "Connection Refused"
* **Meaning**: The packet reached the server, but the server kernel sent an RST.
* **Cause**: Nginx/SSH crashed and isn't listening on the port, or the server is bound to `127.0.0.1` instead of its public IP.

### "Connection Timed Out"
* **Meaning**: The client sent the SYN, but received absolutely no reply.
* **Cause**: A firewall dropped the packet, or the routing table is wrong.

---
*See also: [UDP](10-udp.md), [Ports](11-ports.md), [Sockets](12-sockets.md)*
