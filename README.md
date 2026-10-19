# Phase 1: Small Corporate Network from Scratch

> **Core Objective:** Practice Windows and Linux VM management, essential networking commands, file and application management, `tcpdump`, and custom test scripting on a simulated GNS3 network topology.

---

## 🎯 Project Goal
Build a mini-corporate network in GNS3 complete with isolated departments, a firewall, DHCP services, and a DMZ web server. Once deployed, test connectivity, run security scans (Nmap), and analyze network frame captures (Wireshark).

---

## 🛠️ Free Tooling & Appliance Notes
Real Cisco IOS images require paid licenses; the following open-source and free tools cover the exact same architectural concepts and industry standards:

* **Router:** VyOS
* **VLAN Switch:** Open vSwitch
* **Firewall:** OPNsense
* **Servers & Clients:** Ubuntu / Alpine Docker containers or VMs
* **Security & Analysis:** Kali Linux (Nmap, Wireshark, `tcpdump`)
* **Windows Workstations:** Local Windows Host PC or a free Windows Evaluation VM

---

## 📐 Network Topology

```text
                  Internet (GNS3 Cloud/NAT)
                              |
                    [ OPNsense Firewall ] ------ DMZ (Web Server: 10.0.30.0/24)
                              |
                    [ VyOS Router ] (Inter-VLAN Routing + DHCP)
                              |
                  [ Open vSwitch ] (802.1Q Trunk)
                   /          |          \
             VLAN 10       VLAN 20       VLAN 99
             (Users)      (Servers)    (Management)                                                                                                                           
```                                                                                                                                                                           
                                                                                                                                                                              
---

## 🚀 Build Stages

1. **Setup & Infrastructure**
   * Install GNS3 and GNS3 VM.
   * Import all required appliances and familiarize yourself with the workspace interface.
2. **Switching Configuration**
   * Create 3 VLANs (10, 20, 99).
   * Configure access and trunk ports using 802.1Q tagging.
   * Verify layer-2 isolation between VLANs.
3. **Inter-VLAN Routing**
   * Configure a router-on-a-stick topology on the VyOS router.
   * Set up static routes and a default route toward the OPNsense firewall.
4. **DHCP Implementation**
   * Deploy DHCP server pools for each VLAN subnet.
   * Verify DHCP lease assignments and static reservations.
5. **Firewall & NAT Policy**
   * Configure NAT and create a dedicated DMZ network.
   * Implement firewall policy rules:
     * **Users (VLAN 10):** Permitted to reach DMZ Web Server.
     * **Management (VLAN 99):** Protected from unauthorized inter-VLAN access.
     * **Internet:** Permitted to access DMZ services only.
6. **Service Hardening**
   * Deploy SSH on Linux servers.
   * Configure key-based authentication (`ssh-keygen` / `authorized_keys`) and disable password authentication.
7. **Verification & Testing**
   * Execute cross-platform diagnostic tools: `ping`, `traceroute` / `tracert`, `ipconfig` / `ip a`, `arp`, `nslookup`, and `netstat` / `ss`.
8. **Security Scanning**
   * Perform Nmap scans against DMZ and server infrastructure before and after applying firewall rules.
   * Compare port state results to verify security controls.
9. **Packet Analysis & Wireshark Frame Captures**
   * Capture live traffic on GNS3 links to observe:
     * DHCP DORA process (Discover, Offer, Request, Acknowledge)
     * ARP requests/replies
     * TCP 3-way handshake (`SYN`, `SYN-ACK`, `ACK`)
     * ICMP traffic patterns
     * Encrypted SSH traffic vs. cleartext HTTP traffic
10. **Documentation & Deliverables**
    * Publish network diagrams, IP/VLAN addressing tables, configuration files, proof-of-concept screenshots, and a troubleshooting log ("Problems Hit & Solutions") to GitHub.

---

## 📚 What You'll Learn

* **Architectural Models:** Mapping the OSI 7-Layer and TCP/IP models directly to captured traffic frames.
* **Switching & Routing:** VLAN segmentation, 802.1Q trunking, IP addressing, subnetting, and inter-VLAN routing.
* **Core Network Services:** DHCP server dynamics, ARP table resolution, and DNS lookup behavior.
* **Network Security:** Firewall rule creation, Network Address Translation (NAT), DMZ architecture, and Nmap vulnerability scanning.
* **System Administration:** Windows and Linux command-line tools, SSH key management, and security hardening.
* **Packet Capture & Troubleshooting:** Custom Wireshark display filters, inspecting protocol handshakes, and methodical network troubleshooting.

---

## 🔗 Free Learning Resources

| Resource | Description / Content | URL |
| :--- | :--- | :--- |
| **Jeremy's IT Lab** | Free complete CCNA course covering routing & switching fundamentals. | [YouTube](https://www.youtube me.com) |
| **Professor Messer** | Network+ training series covering OSI, subnets, and protocol ports. | [YouTube](https://www.professormesser.com) |
| **GNS3 Documentation** | Official guides and appliance marketplace downloads. | [gns3.com](https://www.gns3.com) |
| **Appliance Docs** | Official guides for VyOS, OPNsense, and Open vSwitch. | Official Vendor Sites |
| **Nmap Network Scanning** | Free online book by Gordon Lyon (Fyodor). | [nmap.org/book](https://nmap.org/book/) |
| **Wireshark Analysis** | Official Wireshark User Guide & Chris Greer packet analysis tutorials. | [YouTube / Web](https://www.wireshark.org/docs/) |
| **Linux Journey** | Free interactive tutorials covering fundamental Linux navigation & commands. | [linuxjourney.com](https://linuxjourney.com) |
| **Cisco Networking Academy** | Free introductory networking courses ("Networking Basics"). | [netacad.com](https://www.netacad.com) |
| **TryHackMe** | Interactive, browser-based hands-on rooms for Nmap, Wireshark, and networking. | [tryhackme.com](https://tryhackme.com) |
