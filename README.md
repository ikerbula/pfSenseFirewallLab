# 🔥 pfSense Firewall Lab — Network Segmentation with VLANs

A home lab project focused on deploying and configuring pfSense CE (Community Edition) as a dedicated firewall and router in a virtualized environment. This lab covers full pfSense installation, VLAN-based network segmentation, DHCP per segment, and firewall rule configuration — all managed through the pfSense web GUI accessed from Linux Mint.

---

## 📋 Overview

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Firewall/Router | pfSense CE 2.8.1-RELEASE (amd64) |
| Installer | Netgate Installer v1.2-RELEASE |
| Client OS | Linux Mint 22.3 Cinnamon (64-bit) |
| WAN Interface | em1 — NAT (DHCP from VirtualBox) |
| LAN Interface | em0 — Internal Network (intnet) |
| LAN IP | 192.168.1.1 |
| Web GUI Access | http://192.168.1.1 (from Linux Mint via Firefox) |

---

## 🌐 VLAN Configuration

Three VLANs were created on the LAN (em0) interface to segment network traffic:

| VLAN Tag | Name | Interface | Subnet | DHCP Pool |
|---|---|---|---|---|
| 10 | CORP | OPT1 (em0.10) | 192.168.10.0/24 | 192.168.10.100 – 192.168.10.200 |
| 20 | Guest | OPT2 (em0.20) | 192.168.20.0/24 | 192.168.20.100 – 192.168.20.200 |
| 30 | SERVERS | OPT3 (em0.30) | 192.168.30.0/24 | 192.168.30.100 – 192.168.30.200 |

---

## 🛠️ What Was Built

**1. pfSense Installation**
- Created pfSense VM in VirtualBox: FreeBSD 64-bit, 4GB RAM, 22GB disk
- Configured two network adapters: Internal Network (em0/LAN) + NAT (em1/WAN)
- Booted from Netgate Installer ISO and installed pfSense CE
- Assigned WAN to em1 (DHCP client) and LAN to em0 (static)
- Verified connectivity by pinging yahoo.com from the pfSense console

**2. Web GUI Access from Linux Mint**
- Deployed Linux Mint 22.3 Cinnamon VM on Internal Network
- Accessed pfSense web GUI at `192.168.1.1` via Firefox on Linux Mint

**3. VLAN Creation**
- Created 3 VLANs under Interfaces → VLANs on the LAN (em0) parent interface:
  - VLAN 10 — CORP
  - VLAN 20 — Guest  
  - VLAN 30 — SERVERS

**4. Interface Assignments**
- Assigned VLANs as additional interfaces:
  - OPT1 → VLAN 10 on em0 (CORP) — Static IP: 192.168.10.1/24
  - OPT2 → VLAN 20 on em0 (Guest) — Static IP: 192.168.20.1/24
  - OPT3 → VLAN 30 on em0 (SERVERS) — Static IP: 192.168.30.1/24

**5. DHCP Server per VLAN**
- Enabled DHCP server on each OPT interface
- Each VLAN gets its own address pool (192.168.x.100 – 192.168.x.200)
- DNS server set to each interface's gateway IP

**6. Firewall Rules**
- Created pass rules on each OPT interface allowing traffic from VLAN subnets
- Rule structure: Source = OPT subnet, Destination = Any, Protocol = IPv4 Any
- Verified firewall rules applied successfully (rules reloaded in background)

**7. Connectivity Testing**
- Linux Mint successfully pinged across VLAN segments (192.168.1.10 — 17 packets, 0% loss)
- Verified inter-VLAN routing and firewall rule enforcement

---

## 🖥️ Network Diagram

```
[ Internet / WAN ]
        |
   [ pfSense CE 2.8.1 ]
   WAN: em1 (NAT/DHCP)
   LAN: em0 (192.168.1.1)
        |
   _____|_______________________
   |           |               |
[OPT1]      [OPT2]          [OPT3]
VLAN 10     VLAN 20         VLAN 30
CORP        Guest           SERVERS
192.168.10  192.168.20      192.168.30
```

---

## 📺 Demo

🎥 *Video walkthrough coming soon*

---

## 📚 Skills Demonstrated

- pfSense CE installation and configuration
- VLAN creation and 802.1Q tagging
- Interface assignment and static IP configuration
- DHCP server configuration per network segment
- Firewall rule creation and enforcement
- Network segmentation and inter-VLAN routing
- Linux Mint endpoint configuration
- Oracle VirtualBox networking

---

## 🔗 Related Projects

- [Active Directory Home Lab](https://github.com/ikerbula/active-directory-lab)
- [Full Home Lab Integration](https://github.com/ikerbula/home-lab-integration)
