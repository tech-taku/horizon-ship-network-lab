## Entry 01 — Phase 1: IP Addressing & VLSM Plan
**Date/ Time:** 2026-12-04, 10:20 CAT
**Goal:** Calculate subnet sizes (+25% growth) and allocate non-overlapping VLSM blocks from 10.50.0.0/21.
- **What I Did:**
  - Calculated 25% growth targets for all 9 VLANs.
  - Ordered VLANs from largest host count to smallest.
  - Allocated IPv4 subnets, gateways (.1), and DHCP exclusions (.1–.7).
- **What Broke / Mistakes Caught:** (e.g., "Initially placed a /26 on a .32 boundary, caught it before moving on")
- **Evidence Saved:** `01-planning/ip-plan.md`
- **Questions / Still Unclear:**

| VLAN | Name           | Hosts Today | +25% (Rounded Up) | Prefix & Mask | Network Address | Gateway (.1) | DHCP Dynamic Range | Broadcast |
| :--- |     :---       |    :---:    |        :---:      |      :---     |        :---     |     :---     |        :---        |    :---   |
| 30   | GUEST-WIFI     |          | | | | | | |
| 20   | CREW-WELFARE   |          | | | | | | |
| 70   | VOICE          |           | | | | | | |
| 60   | CCTV           |           | | | | | | |
| 10   | OFFICERS-ADMIN |           | | | | | | |
| 40   | POS-HOTEL      |           | | | | | | |
| 50   | OPS            |           | | | | | | |
| 99   | MGMT           |           | | | | | | |
| 100  | SERVERS        |           | | | | | | |
