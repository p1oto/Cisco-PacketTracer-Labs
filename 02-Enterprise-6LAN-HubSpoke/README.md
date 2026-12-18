# Lab 02: Enterprise 6-LAN Hub-and-Spoke Topology

A Cisco Packet Tracer lab simulating a 6-branch enterprise network interconnected via a central hub router using **Multi-Area OSPFv2** and **DHCP**, with an external server staged for future internet-access routing.

## Network Topology

<p align="center">
  <img src="./topology.png" alt="Enterprise 6-LAN Hub-and-Spoke Topology" width="85%">
</p>

## Architecture Breakdown

- **Branch LANs (6 Zones):** 6 color-coded networks, each assigned to its own OSPF area (`Area 1`–`Area 6`) with 6 PCs, a Cisco 2960-24TT switch, and a Cisco 2911 router (`Router1`–`Router6`).
- **Core / Hub (Backbone):** `central router` operates as an internal backbone router inside **Area 0**, linking all 6 branch routers in a Hub-and-Spoke layout.
- **Area Border Routers (ABRs):** `Router1`–`Router6` act as ABRs, connecting their respective LAN areas to **Area 0** on the interface facing `central router`.
- **Dynamic Routing:** Multi-Area OSPFv2 providing full inter-area (`O IA`) reachability across all 6 LANs.
- **IP Assignment:** DHCP pools configured to dynamically hand out IPs, subnet masks, and default gateways.
- **External Staging:** `Router0` connected to a pre-configured `Server0` (simulated web service).

## Lab Status

- ✅ Build and cable the 6-LAN Hub-and-Spoke topology
- ✅ Configure router interfaces and IP addressing
- ✅ Enable **Multi-Area OSPF** (`Area 0` + 6 LAN areas with `Router1`–`Router6` as ABRs)
- ✅ Configure **DHCP** for automatic host addressing
- ✅ Set up `Server0` and connect it to `Router0`
- ⏳ Configure routing from `central router` to `Router0` for simulated Google/internet access *(Phase 2)*

---

<p align="center">
  <a href="https://raw.githubusercontent.com/p1oto/Cisco-PacketTracer-Labs/main/02-Enterprise-6LAN-HubSpoke/Enterprise-6LAN-HubSpoke.pkt">
    <img src="https://img.shields.io/badge/📥_Download_Packet_Tracer_Lab_File-(.pkt)-blue?style=for-the-badge" alt="Download Lab">
  </a>
</p>