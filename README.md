# Project Horizon — Shipboard Network Engineering Lab (Cisco Packet Tracer)

A complete end-to-end network design, security hardening, and operations lab simulating the IT infrastructure of a mid-sized cruise vessel (*MV Horizon*, 2,000 guests / 900 crew).

## Architecture & Key Capabilities
- **Addressing & Planning (`/01-planning`):** Contiguous IPv4 VLSM allocation (`10.50.0.0/21` with +25% growth headroom), point-to-point `/30` edge links, and dual-stack IPv6 (`/48` to `/64`) design.
- **Switching & Redundancy (`/02-configs`, `/03-pkt-files`):** 9 departmental VLANs, 802.1Q trunks with blackhole native VLAN (`999`), LACP EtherChannels, and Rapid PVST+.
- **Layer 3 & Core Services:** Layer 3 SVI inter-VLAN routing, centralized DHCP relay, internal DNS, NTP, Syslog, TFTP configuration backups, and Cisco VoIP (`CME`).
- **Security & Segmentation:** Extended ACLs isolating Guest Wi-Fi, POS, and Bridge/Engine OPS networks; SSH v2 management lockdown; port security; and DHCP snooping.
- **Operations & Troubleshooting (`/05-runbooks`, `/06-troubleshooting`):** Daily health-check runbooks, change requests, asset inventory, and 25 structured fault-isolation tickets.

> **Scope Note:** Built and verified in Cisco Packet Tracer as a simulated home lab environment.
