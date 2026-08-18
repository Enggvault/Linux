# Network Commands

## Overview

Network commands allow you to configure interfaces, test connectivity, resolve domain names, and inspect open ports. Because Linux dominates the server market, robust networking tools are critical for troubleshooting web applications, firewalls, and routing issues.

---

## Why This Matters

When a web server is unreachable, the problem could be at multiple layers: the network interface might be down, the DNS might be failing to resolve, a firewall might be dropping packets, or the web service itself might have crashed. These commands help you pinpoint exactly where the failure is occurring.

---

## Deprecated vs. Modern Commands

Historically, Linux used the `net-tools` package (`ifconfig`, `route`, `netstat`). These are now considered obsolete. Modern Linux distributions use the `iproute2` package (`ip`, `ss`).

| Legacy Command | Modern Equivalent | Purpose |
| :--- | :--- | :--- |
| `ifconfig` | `ip addr` | View/Configure IP addresses |
| `route` | `ip route` | View/Configure routing tables |
| `netstat` | `ss` | View network sockets/connections |

---

## `ip`

The most powerful command for network configuration. It replaces `ifconfig` and `route`.

### Examples
```bash
# Show IP addresses for all interfaces
ip addr show

# Show the routing table (useful to find the Default Gateway)
ip route show

# Bring an interface up or down
sudo ip link set eth0 up
sudo ip link set eth0 down
```

---

## `ping`

Tests basic connectivity between your machine and another host by sending ICMP ECHO_REQUEST packets.

### Syntax
```bash
ping [options] destination
```

### Examples
```bash
# Ping a domain (tests DNS resolution AND connectivity)
ping google.com

# Ping an IP address (tests only connectivity)
ping 8.8.8.8

# Send exactly 4 pings and stop (useful for scripts)
ping -c 4 8.8.8.8
```

---

## `ss` (Socket Statistics)

Dumps socket statistics. It is used to find out which ports are open on your machine and what processes are listening on them.

### Common Options
* `-t`: Show TCP sockets.
* `-u`: Show UDP sockets.
* `-l`: Show listening sockets.
* `-n`: Do not resolve service names (show port numbers instead of names like "http").
* `-p`: Show the process using the socket (requires root).

### Examples
```bash
# Show all open, listening TCP ports with process IDs
sudo ss -tulpn

# Check if anything is listening on port 80 (HTTP)
sudo ss -tulpn | grep :80
```

---

## `curl` and `wget`

Tools to transfer data from or to a server, commonly used for HTTP/HTTPS requests.

### `curl`
Excels at making API requests, inspecting HTTP headers, and streaming data to standard output.
```bash
# Download a webpage and print HTML to screen
curl https://example.com

# View only the HTTP headers (useful for debugging redirects or cache headers)
curl -I https://example.com

# Download a file and save it with its remote name
curl -O https://example.com/file.zip
```

### `wget`
Excels at reliable file downloads, recursive directory downloading, and handling connections that drop.
```bash
# Download a file
wget https://example.com/file.zip
```

---

## DNS Resolution: `dig` and `host`

Used to query DNS servers to resolve hostnames to IP addresses or vice versa.

### `host`
Simple, human-readable DNS lookups.
```bash
$ host google.com
google.com has address 142.250.190.46
```

### `dig` (Domain Information Groper)
Provides comprehensive, detailed DNS records. Highly useful for diagnosing DNS propagation issues.
```bash
# Query the A record (IPv4 address)
dig google.com

# Query the MX records (Mail servers)
dig MX google.com

# Query a specific DNS server directly (bypassing local cache)
dig @8.8.8.8 google.com
```

---

## `nc` (Netcat)

Often called the "Swiss army knife" of networking. It can read and write data across network connections using TCP or UDP.

### Examples
```bash
# Test if a specific port is open on a remote server (Zero-I/O mode)
nc -zv 192.168.1.50 22

# Create a simple listening server on port 8080 (for testing)
nc -l -p 8080
```

---

## Key Takeaways

* Learn the `ip` command suite; `ifconfig` is dead.
* Use `ping` to verify layer 3 connectivity.
* Use `sudo ss -tulpn` to verify if your server application is actually listening on the correct port.
* Use `curl -I` to debug web server headers without downloading the whole page.
* Use `nc -zv` to verify if a firewall is blocking a specific port.
