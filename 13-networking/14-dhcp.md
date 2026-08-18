# Dynamic Host Configuration Protocol (DHCP)

## Concept

DHCP is an application-layer protocol (using UDP) that automates the assignment of IP addresses, subnet masks, default gateways, and DNS servers to devices joining a network. 

## Why It Exists

If a network administrator had to manually configure `/etc/network/interfaces` on every single laptop, phone, and virtual machine with a unique static IP address, managing a network would be impossible. DHCP allows a device to plug into a switch (or connect to Wi-Fi) and instantly request all the configuration data it needs to communicate on the network without human intervention.

---

## Internals: The DORA Workflow

When a Linux machine brings a network interface `UP` and is configured to use DHCP, a DHCP Client daemon (like `dhclient`, `NetworkManager`, or `systemd-networkd`) begins a four-step process known as DORA.

### 1. Discover
The client has no IP address and doesn't know where the DHCP server is. It sends a UDP broadcast packet to the entire local network (Destination IP: `255.255.255.255`, Destination Port: `67`).
* *"Hello, my MAC address is AA:BB:CC. Is there a DHCP server here?"*

### 2. Offer
Any DHCP server that hears the broadcast looks at its pool of available IP addresses. It reserves an IP and sends a unicast UDP packet back to the client's MAC address (Port `68`).
* *"I am a DHCP server. I can offer you 192.168.1.50 for the next 24 hours."*

### 3. Request
The client receives the offer. (If it receives multiple offers from different servers, it usually accepts the first one). It broadcasts a formal request to accept the offer.
* *"I accept the offer of 192.168.1.50 from DHCP Server X."*

### 4. Acknowledge (ACK)
The DHCP server commits the IP to its database (binding it to the client's MAC address) and sends an ACK containing all the "options" (Subnet Mask, Gateway Router IP, and DNS Server IPs).
* *"Confirmed. Here is your Subnet Mask, Gateway, and DNS servers."*

---

## The DHCP Lease

DHCP addresses are not permanent; they are "leased" for a specific duration (e.g., 24 hours). 
* **Renewal (T1)**: When the lease is 50% expired, the Linux DHCP client silently contacts the DHCP server directly via unicast to ask for an extension.
* **Release**: When the machine shuts down, the client may send a `DHCPRELEASE` message, telling the server to put the IP back into the available pool.

---

## Configuration and Commands

### Releasing and Renewing (dhclient)
If your IP address is malfunctioning, or you changed networks, you can force the daemon to restart the DORA process.

```bash
# Release the current IP address
sudo dhclient -r eth0

# Request a new IP address
sudo dhclient -v eth0
```

### Static IPs vs. DHCP
On production Linux servers, DHCP is often avoided. Servers are usually given **Static IPs** so their addresses never unexpectedly change, breaking DNS records or firewall rules.

However, in modern Cloud environments (AWS, GCP), servers *do* use DHCP. The Cloud provider's hypervisor manages the DHCP server and uses "DHCP Reservations" (tying a specific IP to a specific MAC address) to ensure the server always gets the exact same IP, combining the automation of DHCP with the stability of a static IP.

---

## Troubleshooting

### Missing IP Address
* **Symptom**: You run `ip a` and the interface has no `inet` (IPv4) address assigned.
* **Cause 1**: The interface is administratively DOWN (`ip link set eth0 up`).
* **Cause 2**: The DHCP client daemon is not running.
* **Cause 3**: There is no DHCP server on the local network segment.
* **Diagnostic**: Run `sudo dhclient -v eth0` to watch the DORA process in the terminal. If it sends `DHCPDISCOVER` packets repeatedly but gets no `DHCPOFFER`, the server is offline or unreachable.

### APIPA (169.254.x.x)
* **Symptom**: Your interface has an IP starting with `169.254`.
* **Cause**: This is Automatic Private IP Addressing. If a Linux machine tries DHCP and fails to reach a server, it will often assign itself a random IP in the `169.254.0.0/16` range. It allows local communication, but indicates a total failure of the DHCP process. No internet routing is possible.

---
*See also: [MAC Addresses](03-mac-address.md), [IPv4](04-ipv4.md)*
