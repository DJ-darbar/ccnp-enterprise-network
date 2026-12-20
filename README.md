# CCNP Enterprise Multi-Site Campus & WAN Architecture

![Cisco Packet Tracer](https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-CCNP%20Enterprise-0D47A1?style=flat-square)
![Protocols](https://img.shields.io/badge/Routing-OSPF%20%7C%20EIGRP%20%7C%20eBGP-2E7D32?style=flat-square)
![Redundancy](https://img.shields.io/badge/High%20Availability-HSRP%20%7C%20LACP%20%7C%20Dual--WAN-EF6C00?style=flat-square)

An enterprise-grade, multi-site network infrastructure designed, implemented, and verified in **Cisco Packet Tracer**. The architecture demonstrates redundant campus switching, first-hop gateway load balancing, multi-area OSPF, dual-homed eBGP internet connectivity with PAT/NAT overload, and site-to-site branch connectivity over a GRE tunnel running EIGRP with one-way route redistribution (`EIGRP → OSPF`).

![Network Topology](topology/topology_diagram.png)
## Architecture Overview

The infrastructure is divided into three operational zones:

1. **Headquarters (HQ):** Collapsed Core/Distribution design built on dual Cisco 3560 Layer 3 switches (`HQ-Core-1`, `HQ-Core-2`) and dual Cisco 2960 Access switches (`HQ-Acc-1`, `HQ-Acc-2`), segmented into User, IT/Voice, DMZ, and Management VLANs.
2. **WAN / Internet:** Dual-homed external edge (`HQ-Edge-1`, `HQ-Edge-2` in AS `65001`) peering via eBGP with two independent service providers (`ISP-1` in AS `65100` and `ISP-2` in AS `65200`) for automatic WAN failover.
3. **Branch Office:** Remote site (`Branch-R1`, `Branch-SW1`) connected to HQ across the WAN via a point-to-point GRE tunnel (`Tunnel0`), exchanging internal prefixes dynamically via EIGRP redistributed into HQ's OSPF domain.
## Core Technologies & Features

### Layer 2 Switching & Security

- **EtherChannel (LACP):** Bundled redundant trunk (`Po1`) across `Fa0/23` and `Fa0/24` between `HQ-Core-1` and `HQ-Core-2`.
- **Spanning Tree (Rapid-PVST+):** Loop-free cross-connected links between Access and Core layers with fast convergence.
- **Port Security:** Sticky MAC address learning on user-facing access ports (`HQ-Acc-1`, `HQ-Acc-2`) to restrict unauthorized endpoints.

### High Availability & Gateway Redundancy

- **HSRP Load Balancing:** Active/Standby gateway distribution with preemption enabled:
  - `HQ-Core-1` — **Active** (Priority `110`) for VLANs `10` & `20`; **Standby** for VLANs `30` & `99`.
  - `HQ-Core-2` — **Active** (Priority `110`) for VLANs `30` & `99`; **Standby** for VLANs `10` & `20`.

### Dynamic Routing, WAN & Tunneling

- **Multi-Area OSPF (Process `1`):** Core-to-Edge routing with dynamic default route propagation (`default-information originate`) and external EIGRP route injection.
- **Dual-Homed eBGP & PAT (NAT Overload):** Edge routers peer with `ISP-1` and `ISP-2` while translating RFC 1918 internal subnets (`10.0.0.0/8`) to edge WAN interfaces.
- **GRE Tunnel & EIGRP (AS `100`):** Point-to-point overlay (`172.16.0.0/30`) between `HQ-Edge-1` and `Branch-R1` with one-way `EIGRP → OSPF` redistribution. _(Implemented with standard GRE due to Cisco Packet Tracer `securityk9` license limitations for IPsec)._
  - **GRE Recursion Prevention:** To prevent `%TUN-5-RECURDOWN` in Packet Tracer, `/32` underlay static host routes (`203.0.113.5/32` on `HQ-Edge-1` and `203.0.113.1/32` on `Branch-R1`) pin the tunnel endpoints to the ISP underlay alongside one-way redistribution (`EIGRP → OSPF`) and a branch static summary route (`10.10.0.0/16` via `172.16.0.1`).
## IP Addressing & VLAN Plan

| Zone / Link               | VLAN | Subnet                       | VIP / Gateway | Device Interface Assignments                                       |
| :------------------------ | :--: | :--------------------------- | :------------ | :----------------------------------------------------------------- |
| **HQ Users**              | `10` | `10.10.10.0/24`              | `10.10.10.1`  | `HQ-Core-1`: `.2` \| `HQ-Core-2`: `.3` \| `PC-HQ-1`: `.10`         |
| **HQ IT / Voice**         | `20` | `10.10.20.0/24`              | `10.10.20.1`  | `HQ-Core-1`: `.2` \| `HQ-Core-2`: `.3` \| `PC-HQ-2`: `.10`         |
| **HQ DMZ**                | `30` | `10.10.30.0/24`              | `10.10.30.1`  | `HQ-Core-1`: `.2` \| `HQ-Core-2`: `.3` \| `DMZ-Web-DNS`: `.10`     |
| **HQ Management**         | `99` | `10.10.99.0/24`              | `10.10.99.1`  | `HQ-Core-1`: `.2` \| `HQ-Core-2`: `.3` \| `Mgmt-Syslog-AAA`: `.10` |
| **HQ-Edge-1 ↔ HQ-Core-1** |  —   | `10.10.255.0/30`             | —             | `HQ-Edge-1 (Gig0/0)`: `.1` \| `HQ-Core-1 (Gig0/1)`: `.2`           |
| **HQ-Edge-2 ↔ HQ-Core-2** |  —   | `10.10.255.4/30`             | —             | `HQ-Edge-2 (Gig0/0)`: `.5` \| `HQ-Core-2 (Gig0/1)`: `.6`           |
| **HQ-Edge-1 ↔ ISP-1**     |  —   | `203.0.113.0/30`             | —             | `HQ-Edge-1 (Gig0/1)`: `.1` \| `ISP-1 (Gig0/0)`: `.2`               |
| **HQ-Edge-2 ↔ ISP-2**     |  —   | `198.51.100.0/30`            | —             | `HQ-Edge-2 (Gig0/1)`: `.1` \| `ISP-2 (Gig0/0)`: `.2`               |
| **ISP-1 ↔ ISP-2**         |  —   | `192.0.2.0/30`               | —             | `ISP-1 (Gig0/2)`: `.1` \| `ISP-2 (Gig0/2)`: `.2`                   |
| **ISP-1 ↔ Branch-R1**     |  —   | `203.0.113.4/30`             | —             | `ISP-1 (Gig0/1)`: `.6` \| `Branch-R1 (Gig0/1)`: `.5`               |
| **GRE Tunnel (`Tun0`)**   |  —   | `172.16.0.0/30`              | —             | `HQ-Edge-1`: `.1` \| `Branch-R1`: `.2`                             |
| **Branch LAN**            |  —   | `10.20.10.0/24`              | `10.20.10.1`  | `Branch-R1 (Gig0/0)`: `.1` \| `PC-Branch-1`: `.10`                 |
| **Simulated Internet**    |  —   | `8.8.8.8/32` \| `1.1.1.1/32` | —             | `ISP-1 (Lo0)`: `8.8.8.8` \| `ISP-2 (Lo0)`: `1.1.1.1`               |
## Verification & Failover Scenarios

### 1. End-to-End Connectivity

Verified full ICMP reachability from `PC-HQ-1` (`10.10.10.10`) to:

- Inter-VLAN & Server segments (`10.10.20.10`, `10.10.30.10`, `10.10.99.10`)
- Remote Branch workstation (`10.20.10.10`) over GRE/EIGRP
- Simulated public DNS targets on both ISPs (`8.8.8.8` and `1.1.1.1`) via eBGP & PAT

### 2. Gateway Failover (HSRP)

- Shutting down `Vlan10` on `HQ-Core-1` triggers immediate failover to `HQ-Core-2` (`Standby` → `Active`) with uninterrupted external reachability.

### 3. Dual-Homed ISP Failover (OSPF + eBGP)

- Shutting down `Gig0/1` on `HQ-Edge-1` withdraws the primary default route and automatically reroutes HQ internet traffic via `HQ-Core-2` → `HQ-Edge-2` → `ISP-2`.

### 4. Key Verification Commands

```ios
! Layer 2, HSRP & OSPF on HQ-Core-1 / HQ-Core-2
show etherchannel summary
show standby brief
show ip ospf neighbor
show ip route

! EIGRP Tunnel, eBGP & NAT on HQ-Edge-1 / HQ-Edge-2
show ip eigrp neighbors
show ip bgp summary
show ip nat translations

! Access Port Security on HQ-Acc-1 / HQ-Acc-2
show port-security interface fa0/1
```

## Repository Structure

```text
ccnp-enterprise-network/
├── README.md
├── LICENSE
├── .gitignore
├── topology/
│   ├── enterprise_net.pkt
│   └── topology_diagram.png
└── configs/
    ├── HQ-Core-1.txt
    ├── HQ-Core-2.txt
    ├── HQ-Edge-1.txt
    ├── HQ-Edge-2.txt
    ├── Branch-R1.txt
    ├── ISP-1.txt
    └── ISP-2.txt
```
