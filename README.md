![Network diagram](Diagram.png)

# GNS3 Corporate Network Simulation

**Core Objective:** Build and configure a simulated corporate network using GNS3. Practice Linux virtual machine management, networking fundamentals, DHCP, VLAN segmentation, inter-VLAN routing, access control, and packet analysis using Wireshark.

## 🎯 Project Overview

This project involves building a mini-corporate network with three logically separated network segments:

- **VLAN 10 – Users:** Simulates regular employee workstations.
- **VLAN 20 – Servers:** Contains Ubuntu-based server infrastructure.
- **VLAN 99 – Management & SIEM:** Contains the management workstation and Wazuh SIEM for centralized monitoring.

A Cisco C7200 router handles DHCP and inter-VLAN routing, while Open vSwitch handles VLAN segmentation through 802.1Q tagging.

Open vSwitch acts as the central Layer 2 switch, connecting devices across the three VLANs, managing traffic through VLAN assignments, and forwarding tagged traffic over 802.1Q trunk links.


The network is connected to the Internet through GNS3 NAT.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| GNS3 | Network simulation and topology management |
| VMware | Virtual machine hosting |
| Wireshark | Packet capture and network analysis |
| Ubuntu | Linux-based clients and servers |
| Wazuh | SIEM and security monitoring |
| Cisco C7200 | DHCP, routing, and traffic control |
| Open vSwitch | Virtual switching and VLAN tagging |

## 📐 Network Architecture

The network follows a centralized topology, with the router connecting the upstream Internet connection to the internal VLAN infrastructure.

```text
             Internet (GNS3 NAT)
                     |
              [ C7200 Router ]
             - DHCP Server
             - Inter-VLAN Routing
             - Traffic Control
                     |
              [ Open vSwitch ]
             - 802.1Q Trunk
             - VLAN Tagging
                     |
          ┌──────────┼──────────┐
          |          |          |
       VLAN 99    VLAN 20    VLAN 10
      Management  Servers     Users
        & SIEM
          |          |          |
       Ubuntu      Ubuntu     Ubuntu
       Wazuh       Servers    Workstation
```

### Network Components

**1. Cisco C7200 Router**

The router provides:
- DHCP services for the three VLANs.
- Inter-VLAN routing through router subinterfaces.
- Traffic restrictions between network segments.

**2. Open vSwitch**

The virtual switch provides:
- 802.1Q VLAN tagging.
- Trunk connectivity between the router and switch.
- Separation of network traffic into the appropriate VLANs.

**3. VLAN 99 – Management & SIEM**

Contains the Ubuntu management workstation and Wazuh SIEM. This segment is intended for administrative access and security monitoring.

**4. VLAN 20 – Servers**

Contains Ubuntu-based server infrastructure. This segment is intended to host services accessed by authorized devices from other VLANs.

**5. VLAN 10 – Users**

Contains Ubuntu-based user workstations. This segment simulates regular employee devices accessing permitted internal services.

## 🗂️ IP Addressing & VLAN Configuration

Each VLAN has its own subnet, default gateway, and DHCP pool.

| VLAN | Role | Subnet | Default Gateway | Switch Ports | DHCP Pool |
|---|---|---|---|---|---|
| 10 | Users | `192.168.10.0/24` | `192.168.10.1` | `eth1`, `eth2` | `VLAN10_POOL` |
| 20 | Servers | `192.168.20.0/24` | `192.168.20.1` | `eth11`, `eth12` | `VLAN20_POOL` |
| 99 | Management & SIEM | `192.168.99.0/24` | `192.168.99.1` | `eth8`, `eth9` | `VLAN99_POOL` |

### Router Subinterfaces

| Interface | VLAN | Gateway |
|---|---|---|
| `Fa0/0.10` | 10 | `192.168.10.1` |
| `Fa0/0.20` | 20 | `192.168.20.1` |
| `Fa0/0.99` | 99 | `192.168.99.1` |

## 🔐 VLAN Traffic Rules

The router is used to implement traffic restrictions between VLANs, allowing only the specified communication.

| Source → Destination | Port / Protocol | Action |
|---|---|---|
| VLAN 10 → VLAN 20 | TCP 80/443 | ALLOW |
| VLAN 10 → VLAN 20 | TCP 22 | DENY |
| VLAN 10 → VLAN 99 | Any | DENY |
| VLAN 99 → VLAN 20 | TCP 80/443 | ALLOW |
| VLAN 99 → VLAN 20 | TCP 22 | ALLOW |

These rules provide basic network segmentation and restrict access to administrative services.

## 🦈 Wireshark Packet Analysis (In Progress)

Wireshark is used to capture and inspect network traffic to understand how devices communicate across the simulated infrastructure.

Planned packet captures include:

- **DHCP DORA:** Discover, Offer, Request, and Acknowledge.
- **ARP:** Requests and replies used to resolve IP addresses to MAC addresses.
- **TCP Three-Way Handshake:** SYN, SYN-ACK, and ACK packets.
- **ICMP:** Ping and traceroute traffic.
- **802.1Q VLAN Tags:** Inspecting VLAN identifiers on trunk traffic.
- **SSH vs. HTTP:** Comparing encrypted SSH communication with unencrypted HTTP traffic.
- **DNS:** Observing domain name resolution.

## 🔑 SSH Configuration (In Progress)

The management VLAN is intended to provide administrative SSH access to the server VLAN.

Planned configuration:

- Generate SSH key pairs using `ssh-keygen`.
- Add public keys to the servers' `authorized_keys` files.
- Disable password-based SSH authentication.
- Restrict SSH access to VLAN 99.

## 🖼️ Screenshot Explanations

### DHCP_CONFIG.png – Router Interfaces

![Router interfaces](screenshots/DHCP_CONFIG.png)

Output of `show ip int brief`, displaying the router interfaces, IP addresses, interface status, and protocols.

### DHCP_POOLS.png – DHCP Pools

![DHCP pools](screenshots/DHCP_POOLS.png)

Output of `show ip dhcp pool`, showing configured DHCP pools, address availability, and leased addresses.

### ROUTE_TABLES.png – Routing Table

![Routing table](screenshots/ROUTE_TABLES.png)

Output of `show ip route`, displaying connected networks, local routes, and the default route.

### Swtich_Config.png – Open vSwitch Configuration

![Switch configuration](screenshots/Swtich_Config.png)

Output of `ovs-vsctl show`, displaying the configured bridges, switch ports, VLAN assignments, and trunk configuration.

## 🎥 Demonstrations

- **DHCP & VLAN ISOLATION.mp4:** Demonstrates DHCP address assignment across VLANs and network segmentation.
- **Vist Web Server.mp4:** Demonstrates accessing a web server from a separate VLAN, subject to the configured traffic rules.

## 📚 What I Learned

This project provided practical experience with several networking and infrastructure concepts.

### Networking Fundamentals
- 802.1Q VLAN tagging.
- VLAN segmentation and network isolation.
- Subnetting and IP address management.
- DHCP configuration and address allocation.
- Inter-VLAN routing.
- Router-on-a-stick architecture.
- Switch configuration and trunking.

### Infrastructure & Virtualization
- GNS3 network simulation.
- VMware virtual machine management.
- Cisco C7200 router configuration.
- Open vSwitch configuration.
- Ubuntu administration.
- Local network services.
- Virtual network infrastructure.

### Network Security
- Access control and traffic restrictions.
- Network segmentation.
- Restricting administrative access.
- SSH key management.
- Wazuh SIEM fundamentals.
- Monitoring network traffic.

### Packet Analysis
- DHCP DORA exchanges.
- ARP requests and replies.
- TCP handshakes.
- ICMP traffic.
- VLAN-tagged traffic.
- Using Wireshark display filters.

### Troubleshooting & Problem-Solving
- Diagnosing routing and connectivity problems.
- Troubleshooting DHCP and VLAN configurations.
- Resolving virtual machine network issues.
- Understanding how isolation affects local services.
- Researching unfamiliar commands and configurations.
- Developing patience and persistence through extended troubleshooting.

For more detailed documentation, see the files in the `/docs` directory.

## 📖 Additional Documentation

| Document | Description |
|---|---|
| [Troubleshooting](docs/Troubleshooting.md) | Problems encountered throughout development, troubleshooting approaches, and implementation decisions. |
| [What I Learned](docs/What%20I%20learned.md) | Detailed breakdown of the networking, virtualization, infrastructure, and technical skills developed during this project. |



**Project Focus:** Networking Fundamentals • Infrastructure • Virtualization • VLAN Segmentation • Linux Administration • Packet Analysis • Network Security