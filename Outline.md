Phase 1: "Small Corporate Network from Scratch"

Goal: Build a mini company network in GNS3 with separate departments, a firewall, DHCP, and a server. Then test it, attack-scan it, and capture its traffic.

Free tooling note

Real Cisco IOS images aren't free, so use these instead. They teach the same concepts and employers care about the concepts:

VyOS (router), Open vSwitch (VLAN switch), OPNsense (firewall)

Ubuntu/Alpine Docker or VM (servers and clients), Kali (Nmap/Wireshark)

Your own Windows PC (or a free Windows evaluation VM) for the Windows commands

Topology

Internet (GNS3 Cloud/NAT)

&#x20;       |

&#x20;  OPNsense Firewall ---- DMZ (Web server, 10.0.30.0/24)

&#x20;       |

&#x20;  VyOS Router (inter-VLAN routing + DHCP)

&#x20;       |

&#x20;  Open vSwitch (802.1Q trunk)

&#x20;   /      |       \\

VLAN 10  VLAN 20  VLAN 99

Users    Servers  Management



Build stages

Setup: Install GNS3 + GNS3 VM, import the appliances, and learn the interface.

Switching: Create 3 VLANs, set access and trunk ports, and verify isolation between VLANs.

Routing: Configure router-on-a-stick so VLANs can talk, with static routes and a default route.

DHCP: Run a DHCP server per VLAN, then check leases and reservations.

Firewall: Set up NAT, a DMZ, and rules (e.g. Users can reach the web server, nobody reaches Management, the Internet reaches only the DMZ).

Services: Set up SSH on the Linux server with key-based login and disable password login.

Testing: Use ping, traceroute, ipconfig/ip a, arp, nslookup, netstat/ss, and tracert to troubleshoot.

Security scanning: Run Nmap against the DMZ and server before and after firewall rules and compare results.

Packet analysis: Capture in Wireshark on GNS3 links to see the DHCP DORA exchange, ARP, the TCP 3-way handshake, ICMP, and encrypted SSH vs. cleartext HTTP.

Documentation: Put diagrams, an IP/VLAN table, configs, screenshots, and a "problems I hit and how I fixed them" section on GitHub.

What you'll learn

OSI/TCP-IP models mapped to real traffic you capture

VLANs, trunking, and 802.1Q tagging

IP addressing, subnetting, and default gateways

Routing basics and inter-VLAN routing

DHCP and ARP behavior

Firewall rules, NAT, and DMZ design

Windows and Linux networking commands

SSH and key-based auth

Nmap scanning and interpreting port states

Wireshark filters and reading handshakes

Network documentation and troubleshooting methodology

Free resources

Jeremy's IT Lab (YouTube): full free CCNA course, the best fundamentals source

Professor Messer (YouTube): free Network+ videos covering OSI, ports, and protocols

GNS3 documentation and GNS3 Marketplace appliances (gns3.com)

VyOS, OPNsense, and Open vSwitch docs (official sites)

The Nmap Network Scanning book (free online at nmap.org/book)

Wireshark User Guide and Chris Greer (YouTube) for packet analysis

Linux Journey (linuxjourney.com) for Linux basics

Cisco Networking Academy free intro courses ("Networking Basics")

TryHackMe free rooms on Nmap, Wireshark, and networking fundamentals





