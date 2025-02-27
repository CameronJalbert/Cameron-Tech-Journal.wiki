# Networking Guide

## Table of Contents

- [Parsing IP Headers](#parsing-ip-headers)
- [Subnet Masking and Valid Host Ranges](#subnet-masking-and-valid-host-ranges)
- [Subnet Design](#subnet-design)
- [DHCP](#dhcp)
  - [Protocol and Packet Exchange](#protocol-and-packet-exchange)
  - [Service Design Considerations](#service-design-considerations)
  - [General Configuration](#general-configuration)
- [Hierarchical Internetworking Model](#hierarchical-internetworking-model)
  - [Access (Edge) Layer](#access-edge-layer)
  - [Distribution Layer](#distribution-layer)
  - [Core Layer](#core-layer)
  - [Border Layer](#border-layer)
  - [Devices Used at Different Layers](#devices-used-at-different-layers)
- [Network Address Translation (NAT)](#network-address-translation-nat)
  - [Definition](#definition)
  - [Why Use NAT](#why-use-nat)
  - [IP Masquerading](#ip-masquerading)
  - [Types of NAT](#types-of-nat)

---

## Parsing IP Headers

### IP Header Fields

An IPv4 header contains several fields that help in routing and delivering packets:

```
0                   1                   2                   3   
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1  
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+  
|Version|  IHL  |Type of Service|          Total Length         |  
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+  
|         Identification        |Flags|      Fragment Offset    |  
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+  
|  Time to Live |    Protocol   |         Header Checksum       |  
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+  
|                       Source Address                          |  
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+  
|                    Destination Address                       |  
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+  
|                    Options                    |    Padding    |  
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Key Fields
- **Version**: IPv4 (4) or IPv6 (6).
- **IHL (Internet Header Length)**: Length of header in 32-bit words.
- **Type of Service (TOS)**: Defines priority.
- **Total Length**: Total size of packet (header + data).
- **Protocol**: Defines transport protocol (e.g., TCP, UDP).
- **Source & Destination Address**: IP addresses of sender and receiver.

To analyze IP headers in Linux:
```bash
sudo tcpdump -v -n -i eth0
```

---

## Subnet Masking and Valid Host Ranges

A subnet mask determines the network and host portions of an IP address.

### Example:
- **IP Address**: `192.168.1.10`
- **Subnet Mask**: `255.255.255.0`
- **Network**: `192.168.1.0`
- **Valid Host Range**: `192.168.1.1 - 192.168.1.254`
- **Broadcast Address**: `192.168.1.255`

To calculate subnet details:
```bash
ipcalc 192.168.1.10/24
```

---

## Subnet Design

Subnetting is used to divide a network into smaller segments.

### Example Subnetting Scheme:
| Subnet | Network | Subnet Mask | First Host | Last Host | Broadcast |
|--------|-----------|--------------|------------|-----------|-------------|
| 1 | 192.168.1.0 | 255.255.255.128 | 192.168.1.1 | 192.168.1.126 | 192.168.1.127 |
| 2 | 192.168.1.128 | 255.255.255.128 | 192.168.1.129 | 192.168.1.254 | 192.168.1.255 |

---

## DHCP

### Protocol and Packet Exchange
DHCP follows a 4-step process:
1. **Discover** (Client -> Broadcast)
2. **Offer** (Server -> Client)
3. **Request** (Client -> Server)
4. **Acknowledge** (Server -> Client)

### Service Design Considerations
- Lease duration must be optimized.
- Reservation of static IPs.
- Load balancing across multiple DHCP servers.

### General Configuration
To configure DHCP on a Linux server:
```bash
sudo nano /etc/dhcp/dhcpd.conf
```
Example entry:
```conf
subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.100 192.168.1.200;
    option routers 192.168.1.1;
    option domain-name-servers 8.8.8.8;
}
```
Restart DHCP service:
```bash
sudo systemctl restart isc-dhcp-server
```

---

## Hierarchical Internetworking Model

### Access (Edge) Layer
- Connects end devices (PCs, phones, IoT).
- Switches are common devices used.

### Distribution Layer
- Aggregates multiple access layer switches.
- Routers and Layer 3 switches operate here.

### Core Layer
- High-speed backbone of the network.
- Redundant links for fault tolerance.

### Border Layer
- Gateway to external networks.
- Firewalls and edge routers placed here.

---

## Network Address Translation (NAT)

### Definition
NAT translates private IP addresses to public IPs.

### Why Use NAT?
- Conserves IPv4 addresses.
- Hides internal network structure.

### IP Masquerading
A technique where many private IPs share one public IP.

### Types of NAT
- **Static NAT**: One-to-one mapping.
- **Dynamic NAT**: Pool of public IPs.
- **PAT (Port Address Translation)**: Many-to-one mapping.

To enable NAT on Linux:
```bash
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

