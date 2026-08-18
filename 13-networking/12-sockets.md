# Sockets

## Concept

A socket is the software endpoint of a two-way communication link. If IP addresses and ports define *where* the data should go on the network, a socket is the actual file descriptor *inside the Linux kernel* that a user-space application reads from and writes to. 

## Why It Exists

Applications (like a web browser or a database) do not know how to craft Ethernet frames or TCP segments. They rely on the operating system. The socket API is the abstraction layer that allows an application to say: "Kernel, open a connection to 8.8.8.8 on port 443, and send this text." The kernel handles all the complex networking protocols underneath.

---

## Architecture: "Everything is a File"

In Linux, a socket is treated exactly like a file. 

When an application creates a socket, the kernel gives the application a **File Descriptor (FD)** (e.g., FD number 6). The application can then use standard system calls—`read()`, `write()`, and `close()`—on that File Descriptor. 

If the FD points to a text file on a hard drive, the kernel writes the data to the disk. If the FD points to a network socket, the kernel packages the data into TCP segments and sends it out the network card. The application code barely has to change.

---

## Types of Sockets

### 1. Network Sockets (Internet Domain)
Used for communicating across networks.
* **Stream Sockets (`SOCK_STREAM`)**: Backed by TCP. Provide reliable, two-way, sequenced data streams.
* **Datagram Sockets (`SOCK_DGRAM`)**: Backed by UDP. Provide connectionless, unreliable message delivery.

### 2. Unix Domain Sockets (IPC)
Used exclusively for local Inter-Process Communication (IPC) on the same machine. 
They bypass the entire TCP/IP network stack, making them extremely fast and secure. Instead of binding to an IP and Port, a Unix Domain Socket binds to a literal file path on the filesystem (e.g., `/var/run/docker.sock` or `/tmp/mysql.sock`).

If two processes on the same server need to talk (e.g., Nginx talking to PHP-FPM), using a Unix socket is always faster than communicating over localhost `127.0.0.1:9000`.

---

## Workflow: The Socket Lifecycle (TCP Server)

To understand how a server accepts connections, you must understand the four primary socket system calls:

```text
Application Space                         Kernel Space
      │                                         │
      ├── 1. socket() ─────────────────────────►│  (Create an endpoint)
      │                                         │
      ├── 2. bind() ───────────────────────────►│  (Attach socket to IP 0.0.0.0, Port 80)
      │                                         │
      ├── 3. listen() ─────────────────────────►│  (Mark socket as passive, ready to receive)
      │                                         │
      ├── 4. accept() ─────────────────────────►│  (Block and wait for a client)
      │                                         │
      =             Client connects via TCP     =
      │                                         │
      │◄── (Returns NEW Socket FD for client) ──┤  (The original socket keeps listening)
      │                                         │
      ├── 5. read() / write() ─────────────────►│  (Talk to the specific client)
      │                                         │
      ├── 6. close() ──────────────────────────►│  (Disconnect client)
```

> [!NOTE]
> Notice the `accept()` step. When a client connects, the kernel doesn't give the data to the listening socket. It creates a **brand new** socket file descriptor exclusively for that specific client connection, allowing the original listening socket to instantly go back to accepting more clients.

---

## Commands and Tools

### Inspecting Sockets with `ss` or `lsof`
You can see the relationship between processes and sockets using `lsof` (List Open Files).

```bash
# Show which process is holding port 80
$ sudo lsof -i :80
COMMAND  PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
nginx   1234   root    6u  IPv4  12345      0t0  TCP *:http (LISTEN)

# Or using ss (Socket Statistics)
$ sudo ss -tulpn | grep :80
```
*(Notice the `FD 6u`. This means Nginx is using File Descriptor 6 for this socket, and 'u' means it is open for both reading and writing).*

---

## Troubleshooting

### "Too many open files"
* **Cause**: Because every active network connection requires a dedicated socket, and every socket consumes one File Descriptor, a heavily loaded server (like a web proxy) can hit the Linux kernel limit for open files.
* **Fix**: You must increase the `ulimit -n` (nofile) limits in the system configuration (`/etc/security/limits.conf` or systemd service files) to allow the process to open more sockets.

---
*See also: [File Descriptors](../05-process-management/08-file-descriptors.md), [TCP](09-tcp.md)*
