# Comprehensive Campus Enterprise Network Infrastructure 

A realistic, production-grade network infrastructure project simulated in Cisco Packet Tracer. This project models a secure, scalable multi-building academic campus utilizing dynamic routing protocol redistribution, enterprise-level NAT and switch security implementations, site-to-site VPN architecture, and a standard home-office remote network.

## 📍 Topology Overview
Below is the complete architectural design of the network layout:
![Network Topology](topology.png)

## 🛠️ Detailed Technical Architecture

### 1. Advanced Core Routing & Redistribution
* **Heterogeneous Dynamic Routing:** Deployed **OSPFv2** for link-state routing inside the core campus backbone and **EIGRP** as the advanced distance-vector routing protocol within specialized departmental segments.
* **Mutual Bi-directional Redistribution:** Configured an Autonomous System Boundary Router (ASBR) to enable full data exchange between OSPF and EIGRP. Adjusted Administrative Distances (AD) and defined explicit seed metrics (`metric` values for EIGRP; `subnets` parameter for OSPF) to guarantee loop-free optimal path selection.
* **Passive Interfaces:** Fine-tuned routing updates by enabling passive interfaces on all user-facing LAN subnets, protecting hosts from broadcast overhead and securing the network from unauthorized routing advertisements.

### 2. Enterprise Network Address Translation (NAT)
* **Dynamic NAT with PAT (Overload):** Configured a Dynamic Network Address Translation pool using Port Access Translation (PAT) on the primary ISP-facing gateway. This allows internal campus hosts (students/staff) to share a limited pool of public IP addresses safely.
* **Static NAT Mapping:** Established explicit one-to-one Static NAT translations for internal critical infrastructure (such as local web and FTP servers), rendering them accessible from the external internet via dedicated public IP addresses.

### 3. Site-to-Site VPN Tunneling
* **Secure Remote Connectivity:** Implemented a secure site-to-site **IPsec VPN Tunnel** utilizing GRE encapsulation over IPsec across the public ISP cloud.
* **Data Privacy:** Configured ISAKMP policies, pre-shared keys, Transform Sets (using AES encryption and SHA authentication), and crypto maps to secure confidential data traveling between the main campus core and remote research structures.

### 4. Basic Switch Configuration & Layer 2 Security
* **Infrastructure Hardening:** Performed fundamental Cisco IOS switch security baseline tasks across all distribution and access layer switches.
* **Secure Management:** Enabled encrypted secret passwords, restricted virtual terminal lines (`line vty`), customized warning Banners (MOTD), and implemented port security rules to limit MAC addresses per port and mitigate rogue switch attachments.
* **VLAN Trunking & Inter-VLAN Routing:** Established IEEE 802.1Q trunk links alongside sub-interface routing (Router-on-a-Stick) to properly segment academic departments, guests, and administration traffic into distinct broadcast domains.

### 5. SOHO Home Network Integration
* **Wireless LAN Deployment:** Configured a standard Small Office/Home Office (SOHO) home router to simulate a remote workspace environment.
* **WLAN Configuration:** Setup a standard 2.4GHz wireless network profile utilizing secure WPA2-Personal authentication. 
* **End-Device Connectivity:** Configured and connected consumer end-devices (smartphones, tablets, and laptops) to the local WLAN, verifying automatic DHCP IP address allocation and ensuring full, end-to-end routing to the public internet.

---

## 📊 Verification & Validation Proofs
To demonstrate complete infrastructure stability, multiple cross-domain validation scenarios were verified:
* **End-to-End ICMP Tests:** Successful cross-protocol pings between OSPF subnets and EIGRP subnets.
* **NAT Translations:** Executed `show ip nat translations` to confirm active dynamic PAT allocations and static mappings during external traffic spikes.
* **VPN Validation:** Checked tunnel status using `show crypto isakmp sa` and `show crypto ipsec sa` to ensure packets are being actively encrypted and decrypted across the ISP boundary.

![Network Verification](verification.png)

---

## 📁 Repository Structure
```text
├── network-design.pkt       # Master Cisco Packet Tracer Simulation File
├── topology.png             # Visual Network Topology Diagram
├── verification.png         # Command verification screenshots
└── documentation/
    └── project-report.pdf   # Complete Engineering & Configuration Documentation