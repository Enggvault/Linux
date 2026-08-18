# Domain Name System (DNS)

## Concept

The Domain Name System (DNS) is the phonebook of the internet. It translates human-readable domain names (e.g., `www.google.com`) into the machine-readable IP addresses (e.g., `142.250.190.46`) that the IP routing layer requires to deliver packets. 

## Why It Exists

IP addresses are difficult for humans to memorize and change frequently when servers migrate or scale. DNS provides an abstraction layer. If an application needs to talk to a database, you configure it to connect to `db.internal.example.com`. If the database server's IP changes, you update the DNS record, and the application instantly adapts without requiring code changes or restarts.

---

## Architecture: The DNS Hierarchy

DNS is a globally distributed, hierarchical database. No single server knows every domain in the world.

1. **Root Name Servers (`.`)**: The top of the tree. They know where the Top-Level Domain (TLD) servers are.
2. **TLD Servers (`.com`, `.net`, `.org`)**: They know which specific nameservers are responsible for individual domains (like `google.com`).
3. **Authoritative Name Servers**: The servers owned by the domain administrator (e.g., AWS Route53 or Cloudflare). These hold the actual IP address records.

---

## Internals: The Resolution Workflow in Linux

When you type `curl https://example.com`, how does the Linux kernel figure out the IP?

### 1. The `nsswitch.conf` Check
The application calls a standard library function like `getaddrinfo()`. This function reads `/etc/nsswitch.conf` (Name Service Switch), which dictates the order of operations for lookups.
Usually, it says: `hosts: files dns`.
* This means: "Check local files first, then query DNS."

### 2. The `/etc/hosts` Check
Linux first checks `/etc/hosts`. This is a local, hard-coded override file. If `example.com` is listed here, Linux uses that IP immediately and stops. (This is highly useful for local testing).

### 3. The `resolv.conf` Query
If not found locally, Linux reads `/etc/resolv.conf` to find the IP address of its designated **DNS Resolver** (usually provided by the ISP or local network via DHCP).

```bash
# Example /etc/resolv.conf
nameserver 8.8.8.8
nameserver 1.1.1.1
```

### 4. The Network Query
The kernel sends a UDP packet to `8.8.8.8` on Port `53`, asking "What is the IP for example.com?". The resolver fetches the answer and returns it.

---

## Common DNS Record Types

When managing DNS, you create specific records on your Authoritative Server:

* **A Record**: Maps a domain to an **IPv4** address.
* **AAAA Record**: Maps a domain to an **IPv6** address.
* **CNAME Record**: An alias. Maps a domain to *another domain name* (e.g., `blog.example.com` -> `example.com`).
* **MX Record**: Mail Exchange. Dictates which servers handle email for the domain.
* **TXT Record**: Text strings, commonly used for domain verification and anti-spam protocols (SPF, DKIM).

---

## Commands and Tools

### `dig` (Domain Information Groper)
The ultimate DNS troubleshooting tool. It directly queries nameservers, bypassing local `/etc/hosts` overrides, to show you the raw DNS data.

```bash
# Get the A record for a domain
$ dig example.com

# Get the MX records
$ dig MX example.com

# Query a specific nameserver (e.g., Cloudflare's 1.1.1.1) to bypass local caching
$ dig @1.1.1.1 example.com
```

### `systemd-resolved`
On modern Linux distributions (like Ubuntu), `/etc/resolv.conf` often points to `127.0.0.53`. This is a local DNS caching stub resolver managed by systemd.

To view the actual upstream DNS servers being used:
```bash
resolvectl status
```

---

## Troubleshooting

### "Could not resolve host"
* **Cause**: DNS resolution failed entirely.
* **Workflow**: 
  1. Ping an IP directly (e.g., `ping 8.8.8.8`). If it succeeds, your internet is working, but your DNS is broken.
  2. Check `/etc/resolv.conf`. Are there valid `nameserver` entries?
  3. Run `dig @8.8.8.8 google.com`. If this works, your local DNS server is malfunctioning.

### Caching and Propagation Issues
When you change a DNS record, it doesn't update globally instantly. Intermediate resolvers (like ISPs) cache records according to their **TTL (Time to Live)**.
If you update a record but Linux is still connecting to the old IP, the old IP might be cached locally.
* **Fix**: If using systemd-resolved, flush the cache: `sudo resolvectl flush-caches`. Otherwise, you must wait for the TTL to expire.

---
*See also: [IPv4](04-ipv4.md), [UDP](10-udp.md)*
