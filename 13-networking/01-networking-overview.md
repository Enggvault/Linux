# Linux Networking Overview

## Concept

Networking in Linux is the comprehensive implementation of the TCP/IP network stack within the kernel. It governs how processes on a local machine encode, transmit, receive, and decode streams of data to communicate with other devices across Local Area Networks (LANs) or the global Internet.

## Why It Exists

A server without a network connection is an isolated calculator. The entire purpose of modern Linux infrastructure—whether acting as a web server, a database backend, or a container host—is to provide services over a network. Understanding the Linux network stack is a mandatory prerequisite for troubleshooting unresponsive applications, configuring firewalls, and managing cloud deployments.

---

## Architecture: The Linux Network Stack

Linux implements the standard OSI/TCP/IP network models directly within the kernel space. Data traveling from a user application to a physical network cable passes through multiple abstraction layers.

```text
                           USER SPACE
                           │
                    Web Browser (Application)
                           │
      ┌────────────────────┼────────────────────┐
      │                    ▼                    │
      │             Sockets Layer               │
      │                    │                    │
      │                    ▼                    │
      │        Transport Layer (TCP/UDP)        │  KERNEL SPACE
      │                    │                    │
      │                    ▼                    │
      │          Network Layer (IPv4/IPv6)      │
      │                    │                    │
      │                    ▼                    │
      │       Data Link Layer (Ethernet/MAC)    │
      │                    │                    │
      │                    ▼                    │
      │           Network Device Driver         │
      └────────────────────┼────────────────────┘
                           │
                           ▼
                 Network Interface Card (Hardware)
```

1. **Sockets**: The API that user-space applications use to talk to the kernel network stack.
2. **Transport (TCP/UDP)**: Ensures data arrives reliably and in order (TCP), or just sends it quickly (UDP). It multiplexes data using **Ports**.
3. **Network (IP)**: Handles logical addressing (IP addresses) and **Routing** packets between different networks.
4. **Data Link (Ethernet)**: Handles physical addressing (MAC addresses) on the local network segment.
5. **Drivers**: The kernel modules that translate standard kernel network requests into electrical signals for the specific hardware Network Interface Card (NIC).

---

## The Network Request Workflow

When a Linux process (like `curl https://google.com`) makes a network request, the following simplified lifecycle occurs:

```text
Application Request
      │
      ▼
DNS Resolution (Translates google.com to an IP address)
      │
      ▼
Socket Creation (Application requests an endpoint from the kernel)
      │
      ▼
Routing Decision (Kernel checks Routing Table: How do I reach this IP?)
      │
      ▼
ARP Lookup (If local, what is the MAC address? If remote, what is the Gateway's MAC?)
      │
      ▼
TCP Handshake (SYN, SYN-ACK, ACK)
      │
      ▼
Data Encapsulation (Data -> TCP Segment -> IP Packet -> Ethernet Frame)
      │
      ▼
Transmission via Network Driver to the NIC
```

---

## Core Networking Concepts

To master Linux networking, you must understand how the kernel manages these five components (detailed in subsequent chapters):

1. **Interfaces**: The virtual or physical "doors" traffic flows through (e.g., `eth0`, `lo`, `wlan0`).
2. **IP Addresses**: The logical identifier for an interface (e.g., `192.168.1.50`).
3. **Routing Tables**: The kernel's map determining which interface should be used to reach a specific destination.
4. **Sockets and Ports**: The mechanism binding an IP address to a specific running process (e.g., Nginx listening on port 80).
5. **DNS**: The system that translates human-readable domain names into IP addresses.

---
*See also: [Kernel Architecture](../04-linux-kernel/01-kernel-overview.md), [Linux Sockets](12-sockets.md)*
