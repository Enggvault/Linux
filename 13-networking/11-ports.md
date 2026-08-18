# Ports

## Concept

A port is a 16-bit logical construct used by the Transport Layer (TCP and UDP) to identify specific processes running on a single machine. If an IP address identifies the entire server, the port identifies a specific application running *on* that server.

## Why It Exists

A single Linux server typically runs many services simultaneously: an SSH daemon for remote administration, an Nginx web server for hosting sites, and a PostgreSQL database. When a network packet arrives at the server, the kernel needs to know which application should receive the data. Ports provide this multiplexing capability.

---

## Architecture and Numbering

A port is represented by a 16-bit unsigned integer, meaning ports range from **0 to 65,535**.

They are divided into three standard ranges by the IANA (Internet Assigned Numbers Authority):

### 1. Well-Known Ports (0 - 1023)
Reserved for fundamental system services. **Important security rule:** On Linux, binding an application to a port below 1024 requires **root privileges** (or the specific `CAP_NET_BIND_SERVICE` capability).
* `22`: SSH (Secure Shell)
* `53`: DNS (Domain Name System - uses both TCP and UDP)
* `80`: HTTP (Unencrypted Web Traffic)
* `443`: HTTPS (Encrypted Web Traffic)

### 2. Registered Ports (1024 - 49151)
Used by specific applications and vendor services. User-space applications can bind to these without root privileges.
* `3306`: MySQL Database
* `5432`: PostgreSQL Database
* `8080` / `8443`: Alternative Web Ports (often used by Tomcat or Node.js)

### 3. Ephemeral (Dynamic) Ports (49152 - 65535)
Used temporarily by client applications. When you run `curl https://google.com`, curl connects to Google's port 443, but curl needs its *own* local port to receive the reply. The kernel automatically assigns a random ephemeral port (e.g., 51234) for the duration of the connection.

---

## Workflow: Application Port Binding

```text
Nginx Process Starts
      │
      ▼
Calls bind() syscall requesting Port 80
      │
      ▼
Kernel checks privileges (Is process root?) -> Yes
      │
      ▼
Kernel checks availability (Is another app using 80?) -> No
      │
      ▼
Kernel maps Port 80 to the Nginx process ID (PID)
      │
      ▼
Nginx calls listen()
      │
      ▼
When packets arrive with "Destination Port 80", 
the Kernel hands the payload to Nginx.
```

---

## Commands and Tools

### Checking Open/Listening Ports
To see which applications are listening on which ports, use `ss` (Socket Statistics) or `netstat`.

```bash
# -t (TCP), -u (UDP), -l (Listening), -p (Process), -n (Numeric ports)
$ sudo ss -tulpn
Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       128      0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=845,fd=3))
tcp    LISTEN  0       511      0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1234,fd=6))
```

### Port Scanning (Testing from the outside)
To check if a server's port is reachable through firewalls, you can use `nc` (Netcat) or `nmap`.

```bash
# Check if google.com's port 443 is open
$ nc -zv google.com 443
Connection to google.com 443 port [tcp/https] succeeded!
```

---

## Troubleshooting

### "Address already in use" (EADDRINUSE)
* **Cause**: You tried to start an application (like Apache), but another application (like Nginx) is already bound to that port. Two processes cannot listen on the same IP:Port combination simultaneously.
* **Fix**: Run `sudo ss -tulpn | grep :80` to identify the PID of the offending process, then either reconfigure it or kill it.

### "Permission denied" on bind
* **Cause**: You tried to start a Node.js or Python web server on port 80 as a standard user.
* **Fix**: Either run the application as root (not recommended), use a reverse proxy (like Nginx on 80 forwarding to Node on 8080), or grant the binary capabilities: `sudo setcap cap_net_bind_service=+ep /usr/bin/node`.

---
*See also: [TCP](09-tcp.md), [Sockets](12-sockets.md)*
