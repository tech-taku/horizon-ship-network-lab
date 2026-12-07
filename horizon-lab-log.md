## Entry 01 — Phase 1: IP Addressing & VLSM Plan
**Date/ Time:** 2026-12-04, 10:20 CAT

**Goal:** Calculate subnet sizes (+25% growth) and allocate non-overlapping VLSM blocks from 10.50.0.0/21.
- **What I Did:**
  - Allocated IPv4 subnets, gateways (.1), and DHCP exclusions (.1–.7)


**Task 1: Growth-rate Calculation (25%)**
**Goal:** Calculate subnet sizes (+25% growth) and allocate non-overlapping VLSM blocks from 10.50.0.0/21.
- **What I Did:**
  - Calculated 25% growth targets for all 9 VLANs.
  - GUEST-WIFI => 400 x 1.25 = 500
  - CREW-WELFARE => 100 X 1.25 = 125
  - VOICE => 96 x 1.25 = 120
  - CCTV => 80 x 1.25 = 100
  - OFFICERS-ADMIN 45 x 1.25 = 57
  - POS-HOTEL => 40 x 1.25 = 50
  - OPS => 24 x 1.25 = 30
  - MGMT => 16 x 1.25 = 20
  - SERVERS => 10 x 1.25 = 13

- **What Broke / Mistakes Caught:** 
  -Calculations were straightforward. All the hosts were given upfront. Two values had to be rounded up Officers (45 × 1.25 = 56.25, so 57) and Servers (10 × 1.25 = 12.5, so 13)
- **Evidence Saved:** 
  `01-planning/ip-plan.md`

**Task 2: Order VLANS**
- **What I Did:**
   - I ordered VLANs from largest host count to smallest.

- **What Broke / Mistakes Caught:**
  - Hosts were predetermined in advance.The process was straightforward.

- **Evidence Saved:**
  `01-planning/ip-plan.md`

**Task 3: Calculate Mask & Prefix then list usable Hosts**
-  **What I Did:**
  -Based calculations on the growth rate hosts. 
  -GUEST-WIFI
    - 2^8 = 256 (a full octet and too low)
    - 2^9 = 256 x 2 = 512 (512 hosts are adequate to support a network with potential 502 hosts)
    - This implies that our network here will have hosts that take addresses from the 3rd octet
    - Prefix is 32 - 9 = 23 which is /23
    - Mask in binary is 11111111.11111111.11111110.00000000
    - Mask is 255.255.(256-(2^1(the lone 0 in the octet))).0 => 255.255.254.0
    - Usable Hosts are 512 - 2(Broadcast and network addresses) = 510

    - SERVERS can be group together to form group 3
    - 2^4 = 16 (Close enough to the two networks. 2^2 is too low and 2^4 is too high)
    - All the network hosts are in the 4th octet
    - Prefix is 32 - 4 = 28 which is /28
    - Mask in binary is 11111111.11111111.11111111.11110000
    - Mask is 255.255.255.240
    - Usable Hosts are 16 - 2 (Broadcast and Network Addresses) = 14

-   **NOTE**
    - The number of hosts we have remaining are not to dissimilar and grouping them can lead to quicker calculations

    **Group 1**
    - CREW-WELFARE, VOICE & CCTV can be grouped together to form group 1
    - 2^7 = 128 (128 hosts are adequate to support network with growth leading to 125, 120 & 100 hosts)
    - All our network hosts here will be in the 4th octet.
    - Prefix is 32 - 7 = 25 which is /25
    - Mask in binary is 11111111.11111111.11111111.10000000
    - Mask is 255.255.255.128
    - Usable Hosts are 128 - 2 (Broadcast and network addresses) = 126

    **Group 2**
    - OFFICERS ADMIN & POS-HOTEL can be grouped together to form group 2
    - 2^6 = 64 (64 hosts are adequate to support networks with potential growth of 57 & 50 hosts)
    - All our network hosts here are in the 4th octet
    - Prefix is 32 - 6 = 26 which is /26
    - Mask in binary is 11111111.11111111.11111111.11000000
    - Mask is 255.255.255.192
    - Usable Hosts are 64 - 2(Broadcast and Network Addresses) = 62

    **Group 3**
    - OPS (Bridge and Engine) & MGMT can also be grouped to form the third group.
    - 2^5 = 32 (32 hosts are adequate to support networks with potential growth of  hosts)
    - All the network hosts here are in the 4th octet
    - Prefix is 32 - 5 = 27 which is /27
    - Mask in binary is 11111111.11111111.11111111.11100000
    - Mask is 255.255.255.224
    - Usable Hosts are 32 - 2(Broadcast and Network Addresses) = 30

-  **What Broke / Mistakes Caught:**
  - A number of mistake were made particulary in the calculation of the mask. There were instances where bit translation into decimal mask felt confusing for a moment but eventually everything checked out after revised workings.
  - Groups were also misaligned with networks such as MGMT being incorrectly grouped having failed to factor in the actual growth size of the network.

**Date/ Time:** 2026-12-05, 08:00 CAT

**Goal:** Determine the Network, Gateway, Dynamic Range and Broadcast addresses



| VLAN | Name           |  HT  |  GR  | Mask          | Pfx  |  UH  |  NA       | Gateway (.1) | DHCP Dynamic Range | Broadcast |
| :--- |     :---       | :--- | :--- | :---          | :--- | :--- | :---      |   :---       |
| 30   | GUEST-WIFI     |400   |500   |255.255.254.0  |/23   |510   |10.50.0.0  |10.50.0.1     ||10.50.1.255|
| 20   | CREW-WELFARE   |100   |125   |255.255.255.128|/25   |126   |10.50.2.0  |10.50.2.1     ||10.50.2.127|
| 70   | VOICE          |96    |120   |255.255.255.128|/25   |126   |10.50.2.128|10.50.2.129   |||
| 60   | CCTV           |80    |100   |255.255.255.128|/25   |126   || |
| 10   | OFFICERS-ADMIN |45    |57    |255.255.255.192|/26   |62    | | |
| 40   | POS-HOTEL      |40    |50    |255.255.255.192|/26   |62    | | |
| 50   | OPS            |24    |30    |255.255.255.224|/27   |30    | | |
| 99   | MGMT           |16    |20    |255.255.255.224|/27   |30    | | |
| 100  | SERVERS        |10    |13    |255.255.255.240|/28   |14    | | |

**KEY:**
  - HT- Hosts Today
  - GR- Growth Rate(25%)
  - Pfx- Prefix
  - UH- Usable Hosts
  - NA- Network Address
