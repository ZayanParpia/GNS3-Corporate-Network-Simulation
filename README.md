# Phase 1: Segmented Corporate Network with a Firewall-Enforced Three-Tier Architecture

**Core Objective:** Practice Windows and Linux VM management, essential networking commands, firewall policy design, tcpdump, and custom test scripting on a simulated GNS3 network where all inter-VLAN traffic is inspected by a firewall.

## 🎯 Project Goal
Build a mini-corporate network in GNS3 with a three-tier flow: **Users (VLAN 10) → Web Tier (VLAN 99) → Backend Servers (VLAN 20)**. Every inter-VLAN path passes through OPNsense, so each hop is controlled by explicit rules. The network is **outbound-only**: nothing on the Internet can initiate a connection inward. Then test connectivity, run Nmap scans, and analyze captures in Wireshark.

## 🛠️ Free Tooling
- **Firewall / Inter-VLAN Gateway:** OPNsense (routed mode, no NAT)
- **Edge Router (single outbound NAT point):** VyOS
- **VLAN Switch:** Open vSwitch
- **Servers & Clients:** Ubuntu / Alpine containers or VMs
- **Security & Analysis:** Kali Linux (Nmap, Wireshark, tcpdump)
- **Windows Workstations:** Local Windows host or free Windows Evaluation VM

## 📐 Network Topology
```
            Internet (GNS3 Cloud/NAT)
                       ^  (outbound only)
              [ VyOS Edge Router ]  <- only NAT point
                       |
              [ OPNsense Firewall ] ---- DMZ (10.0.30.0/24, internal-only)
                       |  (802.1Q trunk, VLAN interfaces = gateways)
              [ Open vSwitch ]
          /            |             \
     VLAN 10        VLAN 99        VLAN 20
     (Users)     (Web Tier)     (Backend Servers)
```
OPNsense hosts the gateway for each VLAN, so inter-VLAN traffic cannot bypass it. NAT happens only once, on VyOS, which avoids double-NAT problems.

## 🔐 Traffic Policy Matrix
| Source → Destination | Policy |
|---|---|
| VLAN 10 → VLAN 99 | **Allow** web only (TCP 80/443) |
| VLAN 99 → VLAN 20 | **Allow** backend ports only (e.g., TCP 3306 DB, 8080 API) |
| VLAN 10 → VLAN 20 | **Deny** |
| VLAN 10 → DMZ | **Allow** web only (TCP 80/443) |
| DMZ → any internal VLAN | **Deny** |
| VLAN 20 / VLAN 99 → VLAN 10 | **Deny** new connections (return traffic allowed by stateful rules) |
| VLAN 20 → VLAN 99 | **Deny** new connections |
| VLAN 10 / VLAN 99 / DMZ → Internet | **Allow** outbound only (updates, DNS) |
| VLAN 20 → Internet | **Deny** |
| **Internet → anything** | **Deny** (no port forwards, no inbound rules) |

Default rule on every interface is **deny all**, with explicit allows above it and logging on denies.

## 🚀 Build Stages
1. **Setup & Infrastructure:** Install GNS3 and the GNS3 VM, import appliances, and learn the workspace.
2. **Switching Configuration:** Create VLANs 10, 20, 99. Configure access and trunk ports (802.1Q) and verify layer-2 isolation.
3. **Firewall-Based Inter-VLAN Routing:** Create VLAN sub-interfaces on OPNsense (router-on-a-stick) as each VLAN's gateway. Point OPNsense's default route to VyOS.
4. **Edge Routing & NAT:** Configure VyOS for outbound NAT only, with static routes back to the internal networks. Keep NAT disabled on OPNsense.
5. **DHCP Implementation:** Deploy DHCP pools per VLAN on OPNsense. Verify leases and static reservations for the web, backend and DMZ servers.
6. **Firewall Policy:**
   - Build the policy matrix above using aliases for hosts and ports.
   - Place the web server in VLAN 99, the backend (DB/API) in VLAN 20, and a test web server in the DMZ.
   - Verify the web server can reach the backend while Users cannot.
   - Confirm no inbound Internet traffic is accepted anywhere.
7. **Service Hardening:** Deploy SSH on Linux servers, use key-based auth (`ssh-keygen` / `authorized_keys`), and disable password authentication. Restrict SSH access to VLAN 99 only.
8. **Verification & Testing:** Run `ping`, `traceroute`/`tracert`, `ip a`/`ipconfig`, `arp`, `nslookup`, `ss`/`netstat` from each segment. Confirm expected successes and expected failures, including outbound-only Internet access.
9. **Security Scanning:** Run Nmap from VLAN 10 against VLAN 99, VLAN 20 and the DMZ, and from VLAN 99 against VLAN 20, before and after the firewall rules. Compare open/filtered port states.
10. **Packet Analysis:** Capture on GNS3 links to observe the DHCP DORA exchange, ARP, the TCP 3-way handshake, ICMP, SSH vs. cleartext HTTP, and **firewall-blocked traffic (SYN with no reply or RST)** for VLAN 10 → 20 and DMZ → internal attempts.
11. **Documentation & Deliverables:** Publish diagrams, IP/VLAN tables, the policy matrix, configs, screenshots, firewall logs showing allowed and blocked flows, and a "Problems Hit & Solutions" log to GitHub.

## 📚 What I Learned
- **Architecture:** Mapping OSI and TCP/IP layers to captured frames.
- **Switching & Routing:** VLAN segmentation, 802.1Q trunking, subnetting, and firewall-as-gateway routing.
- **Core Services:** DHCP, ARP, and DNS behavior.
- **Network Security:** Least-privilege tiered segmentation, stateful rules, single-point outbound NAT, an isolated DMZ, and Nmap validation of controls.
- **System Administration:** Windows and Linux CLI tools, SSH key management, and hardening.
- **Troubleshooting:** Wireshark display filters, handshake inspection, and using firewall logs to diagnose blocked flows.

---

**Rating: 8/10**, since the design stays strong and far easier to build, but it no longer demonstrates exposing a service to the Internet.
