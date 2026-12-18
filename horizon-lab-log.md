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

    **Group 1 (/25)**
    - CREW-WELFARE, VOICE, CCTV & SPA can be grouped together to form group 1
    - 2^7 = 128 (128 hosts are adequate to support network with growth leading to 125, 120 & 100 hosts)
    - All our network hosts here will be in the 4th octet.
    - Prefix is 32 - 7 = 25 which is /25
    - Mask in binary is 11111111.11111111.11111111.10000000
    - Mask is 255.255.255.128
    - Usable Hosts are 128 - 2 (Broadcast and network addresses) = 126
      *Note*
        - The allocation of SPA addresses is a bit tricky.
        - Requirement is 60 addresses, but that is before factoring in the +25% growth rate.
        - After growth rate, that number rises to 75, and a /25 (126 usable hosts) is the smallest subnet that can cater for it.
        - Therefore, we group SPA in Group 1 (/25). However, something trickier happens when allocating SPA after SERVERS (which ends at 10.50.4.79):
        - Because a /25 mask (255.255.255.128) has a block size of 128, its network address MUST start on a multiple of 128 (.0 or .128). We cannot start SPA at 10.50.4.80 because .80 falls inside the 10.50.4.0/25 boundary and would overlap with OPS, MGMT, and SERVERS.
        - Fix: We skip the 48-address gap (10.50.4.80–10.50.4.127, keeping it reserved for future small /27 or /28 subnets) and start SPA cleanly on the next valid /25 boundary at **10.50.4.128/25** (10.50.4.128 – 10.50.4.255), right before the reserved 10.50.5.0/24 router block.


    **Group 2**
    - OFFICERS ADMIN, POS-HOTEL can be grouped together to form group 2
    - 2^6 = 64 (64 hosts are adequate to support networks with potential growth of 57 & 50 hosts)
    - All our network hosts here are in the 4th octet
    - Prefix is 32 - 6 = 26 which is /26
    - Mask in binary is 11111111.11111111.11111111.11000000
    - Mask is 255.255.255.192
    - Usable Hosts are 64 - 2(Broadcast and Network Addresses) = 62
    - 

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
**Rules:**
  - Allocate the largest first- (Guest Wifi)
  - All nine subnets feed from 10.50.0.0/21 and 10.50.5.0/24 is reserved for router links
  - DHCP addressing pool should exclude the first 7 addresses for infrastructure and this includes the gateway.
  **What I did**
    *Allocating Addresses*
    - GUEST-WIFI has 500 addresses
      - Starting point is 10.50.0.0 i.e Network Address
      - 10.50.0.0 + 512 gives us addresses from 10.50.0.0 to 10.50.1.255 (Total allocated addresses for GUEST-WIFI is 512 with 510 usable)
      - Network Address is 10.50.0.0  and Gateway (.1) is Network address + 1 which gets us to 10.50.0.1
      - DHCP Excluded Range is Gateway (.1) + 6 giving us 10.50.0.1- 10.50.0.7. Dynamic Range therefore is 10.50.0.8 - 10.50.1.254
      - Broadcast is the last address which is 10.50.1.255
    
    - CREW-WELFARE
      - Starting point is 10.50.2.0 i.e Network Address
      - 10.50.2.0 + 128 gives us addresses from 10.50.2.0 to 10.50.2.127 (Total allocated addresses for CREW-WELFARE is 128 with 126 usable)
      - Gateway (.1) is Network Address + 1 which gets us to 10.50.2.1
      - DHCP Excluded Range is Gateway (.1) + 6 giving us 10.50.2.1- 10.50.2.7. Dynamic Range therefore is 10.50.2.8 - 10.50.2.126
      - Broadcast is the last address which is 10.50.2.127

    -VOICE
      - Stating point is 10.50.2.128 i.e Network Address
      - 10.50.2.128 + 128 gives us addresses from 10.50.2.128 to 10.50.2.255 (Total allocated addresses for VOICE is 128)
      - Gateway (.1) is Network Address + 1 which gets us 10.50.2.129
      - DHCP Excluded Range is Gateway (.1) + 6 giving us 10.50.2.129- 10.50.2.135. Dynamic Range therefore is 10.50.2.136 - 10.50.2.254
      - Broadcast is the last address which is 10.50.2.255

    - CCTV
      -Starting point is 10.50.3.0 i.e Network Address
      - 10.50.3.0 + 128 gives us addresses from 10.50.3.0 to 10.50.3.127 (Total allocated addresses for CCTV is 128)
      - Gateway (.1) is Network Address + 1 which gets us 10.50.3.1
      - DCHP Excluded Range is Gateway(.1) + 6 giving us 10.50.3.1- 10.50.3.7. Dynamic Range therefore is 10.50.3.8- 10.126
      - Broadcast is the last address which is 10.50.3.127

    - OFFICERS-ADMIN
      - Starting point is 10.50.3.128 i.e Network Address
      - 10.50.3.128 + 64 gives us addresses from 10.50.3.128 to 10.50.3.192 (Total allocated addresses for OFFICERS-ADMIN is 64 with 62 usable)
      - Gateway(.1) is Network Address + 1 which gives us 10.50.3.129
      - DHCP Excluded Range is Gateway(.1) + 6 giving us 10.50.3.129- 10.50.3.135. Dynamic Range therefore is 10.50.3.136- 10.50.3.190
      -Broadcast is the last address which is 10.50.3.191

    - POS-HOTEL
      - Starting point is 10.50.3.192 i.e Network Address
      - 10.50.3.192 + 64 gives us addresses from 10.50.3.192 to 10.50.3.255 (Total allocated addresses for POS-HOTEL is 64 with 62 usable)
      - Gateway(.1) is Network Address + 1 which gives us 10.50.3.194
      - DHCP Excluded Range is Gateway(.1) + 6 giving us 10.50.3.193- 10.50.3.199. Dynamic Range therefore is 10.50.3.201- 10.50.3.254
      -Broadcast is the last address which is 10.50.3.255

    - OPS
      - Starting point is 10.50.4.0 i.e Network Address
      - 10.50.4.0 + 32 gives us addresses from 10.50.4.0 to 10.50.4.31 (Total allocated addresses for POS is 32 with 30 usable)
      - Gateway(.1) is Network Address + 1 which gives us 10.50.4.1
      - DHCP Excluded Range is Gateway(.1) + 6 giving us 10.50.4.1- 10.50.4.7. Dynamic Range therefore is 10.50.4.8- 10.50.4.30
      -Broadcast is the last address which is 10.50.4.31

    - MGMT
      - Starting point is 10.50.4.32 i.e Network Address
      - 10.50.4.0 + 32 gives us addresses from 10.50.4.32 to 10.50.4.63 (Total allocated addresses for MGMT is 32 with 30 usable)
      - Gateway(.1) is Network Address + 1 which gives us 10.50.4.33
      - MGMT is not going to have reserved addresses so the DHCP pool will take from 10.50.4.33- 10.50.4.62
      -Broadcast is the last address which is 10.50.4.63

    - SERVERS
      - Starting point is 10.50.4.64 i.e Network Address
      - 10.50.4.64 + 16 gives us addresses from 10.50.4.64 to 10.50.4.79 (Total allocated addresses for SERVERS is 16 with 14 usable)
      - Gateway(.1) is Network Address + 1 which gives us 10.50.4.65
      - SERVERS is not going to have reserved addresses so the DHCP pool will take from 10.50.4.65- 10.50.4.78
      -Broadcast is the last address which is 10.50.4.79

|VLAN  |Name            |HT    |GR    |Mask            |Pfx   |UH    |NA          |Gateway (.1)  |DHCP Excluded Range      | Broadcast  |
| :--- |     :---       | :--- | :--- | :---           | :--- | :--- | :---       |   :---       | :---                    |:---        |
| 30   | GUEST-WIFI     |400   |500   |255.255.254.0   |/23   |510   |10.50.0.0   |10.50.0.1     |10.50.0.1- 10.50.0.7     |10.50.1.255 |
| 20   | CREW-WELFARE   |100   |125   |255.255.255.128 |/25   |126   |10.50.2.0   |10.50.2.1     |10.50.2.1- 10.50.2.7     |10.50.2.127 |
| 70   | VOICE          |96    |120   |255.255.255.128 |/25   |126   |10.50.2.128 |10.50.2.129   |10.50.2.129- 10.50.2.135 |10.50.2.255 |
| 60   | CCTV           |80    |100   |255.255.255.128 |/25   |126   |10.50.3.0   |10.50.3.1     |10.50.3.1- 10.50.3.7     |10.50.3.127 |
| 10   | OFFICERS-ADMIN |45    |57    |255.255.255.192 |/26   |62    |10.50.3.128 |10.50.3.129   |10.50.3.129- 10.50.3.135 |10.50.3.191 |
| 40   | POS-HOTEL      |40    |50    |255.255.255.192 |/26   |62    |10.50.3.192 |10.50.3.193   |10.50.3.193- 10.50.3.199 |10.50.3.255 |
| 50   | OPS            |24    |30    |255.255.255.224 |/27   |30    |10.50.4.0   |10.50.4.1     |10.50.4.1- 10.50.4.7     |10.50.4.31  |
| 99   | MGMT           |16    |20    |255.255.255.224 |/27   |30    |10.50.4.32  |10.50.4.33    |N/A                      |10.50.4.63  |
| 100  | SERVERS        |10    |13    |255.255.255.240 |/28   |14    |10.50.4.64  |10.50.4.65    |N/A                      |10.50.4.79  |
| 110  |SPA             |60    |75    |255.255.255.128 |/25   |126   |10.50.4.128  |10.50.4.129  |10.50.4.129- 10.50.4.135 |10.50.4.255 |

**KEY:**
  - HT- Hosts Today
  - GR- Growth Rate(25%)
  - Pfx- Prefix
  - UH- Usable Hosts
  - NA- Network Address

**GOAL:** Carve out /30s for the four point to point links from 10.50.5.0/24
**NOTE**
  - Do not forget to explain why a /30 would work for a 2 device link. Explain as well why a /31 would also work on modern gear?

  *What I did*
    - Calculations for this are quite easy since we are makig use of the /30 is gives us a block size of 4 and the Streating point is 10.50.5.0
    - We therefore have the following 4 addresses:
      - 1. Core-to-Edge will have 10.50.5.0/30
      - 2. Edge-to-Satellite will have 10.50.5.4/30
      - 3. Edge-to-Backup will have 10.50.5.8/30
      - 4. Spare Link will have 10.50.5.12/30
    - The resulting table is displayed in ip-plan.md
  
|Point-to-Point Link  |Network Address(/30) |Usable IP 1 |Usable IP 2 |Broadcast Address |
| :---                |  :---               |  :---      |  :---      |  :---            |
|1. Core-to-Edge      |10.50.5.0/30         |10.50.5.1   |10.50.5.2   |10.50.5.3         |
|2. Edge-to-Satellite |10.50.5.4/30         |10.50.5.5   |10.50.5.6   |10.50.5.7         |
|3. Edge-to-Backup    |10.50.5.8/30         |10.50.5.9   |10.50.5.10  |10.50.5.11        |
|4. Spare Link        |10.50.5.12/30        |10.50.5.13  |10.50.5.14  |10.50.5.14        |


  - A /30 works for a 2 device link because at most the usable hosts or addresses are 2 which are able to cater for the 2 devices.
  - A /31 will also work for modern gear because RFC 3021 allows for the usage of the 2 addresses that come out of the subnet mask as host address. Since the communications are point to point involving 2 devices, there is no point for the broadcast address and network so they are dropped.
  
  **What Broke / Mistakes Caught:**
    - The calculations for this were fairly easy and I actually got the chance to learn about the RFC 3021.

**GOAL:** From the Parent block of 10.50.0.0/21 check to see if its possible to add Spa VLAN with 60 hosts
  *What I did*
  - Calculate total available addresses from parent block
    - 32- 21 = 11 and 2^11 = 2048 Available addresse
  - Addresses that have been distributed across VLANS and Point-to-Point Links
    - 512 + 128 + 128 + 128 + 64 + 64 + 32 + 32 + 16 + 16 = 1120 distributed
  - This leaves space for 928 addresses and a Spa Vlan with 60 hosts is possible.
  - The new Spa VLAN can be grouped together with CREW-WELFARE, VOICE & CCTV and will be fit just after the SERVERS.
  **What Broke / Mistakes Caught:**
    - Allocating Spa after the smallest networks introduced an overlapping risk and challenge. The Servers took addresses up to 10.50.4.79.
    - Initially I made the mistake of allocating the 128 from 10.50.4.80 but a /25 can only start from a multiple of .128 which is either .0 or .128
    - This is an expansion problem that requires carefull consideration otherwise the design of the network will become a big challenge

**GOAL:** Summarise the route and explain why it matters 
  - Network sumaarisation is the practise of combining all of the ship's smaller VLAN and point to point subnets under one single umbrella network and mask.
  - In this case our summary network address is 10.50.0.0 and the summary subnet mask is 255.255.248.0 (/21)
  - This will allow our network to advertise itself to shore and or satellite as a single route upstream and without summarisation, the network may end advertising 10+ separate line which is an expensive and may not be viable for a bandwidht constrained satellite WAN link.
  
|Summary Network Address| Summary Subnet Mask|
|:----                  |:----               |
|10.50.0.0              |255.255.248.0 (/21) |

**GOAL:** Design A IPV6 Plan with /64 per VLAN using the VLAN number as the subnet ID written in digits
  *What I did*
   - Made use of the VLAN numbers as subnet IDs
  
**IPV6 Plan table**

|VLAN |Name           |IPV6                 |Gateway       |
|:----|:----          |:----                |:----         |
|30   |GUEST-WIFI     |2001:db8:50:30::/64  |2001:db8:50:1 |
|20   |CREW-WELFARE   |2001:db8:50:20::/64  |2001:db8:50:1 |
|70   |VOICE          |2001:db8:50:70::/64  |2001:db8:50:1 |
|60   |CCTV           |2001:db8:50:60::/64  |2001:db8:50:1 |
|10   |OFFICERS-ADMIN |2001:db8:50:10::/64  |2001:db8:50:1 | 
|40   |POS-HOTEL      |2001:db8:50:40::/64  |2001:db8:50:1 |
|50   |OPS            |2001:db8:50:50::/64  |2001:db8:50:1 |
|99   |MGMT           |2001:db8:50:99::/64  |2001:db8:50:1 |
|100  |SERVERS        |2001:db8:50:100::/64 |2001:db8:50:1 |
|110  |SPA            |2001:db8:50:110::/64 |2001:db8:50:1 |

## Entry 02 — Phase 2: Topology & Baselining Every Device
**Date/ Time:** 2026-12-18, 14:40 CAT