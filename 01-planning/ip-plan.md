## IP-Plan: Phase 1(IP Addressing)
**Date/ Time:** 2026-12-04, 10:20 CAT
![alt text](host_requirements.png)

**VLSM subnetting and DHCP Allocation Matrix Table**
**Goal** To fully allocate VLSM subnets and DHCP and display in a table

| VLAN | Name           |  HT  |  GR  | Mask           | Pfx  |  UH  |  NA        | Gateway (.1) | DHCP Excluded Range     | Broadcast  |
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

**KEY:**
  - HT- Hosts Today
  - GR- Growth Rate(25%)
  - Pfx- Prefix
  - UH- Usable Hosts
  - NA- Network Address
  
**Point-to-Point Links Table**
**Goal:** Carve out /30s for the four point to point links from 10.50.5.0/24

|Point-to-Point Link  |Network Address(/30) |Usable IP 1 |Usable IP 2 |Broadcast Address |
| :---                |  :---               |  :---      |  :---      |  :---            |
|1. Core-to-Edge      |10.50.5.0/30         |10.50.5.1   |10.50.5.2   |10.50.5.3         |
|2. Edge-to-Satellite |10.50.5.4/30         |10.50.5.5   |10.50.5.6   |10.50.5.7         |
|3. Edge-to-Backup    |10.50.5.8/30         |10.50.5.9   |10.50.5.10  |10.50.5.11        |
|4. Spare Link        |10.50.5.12/30        |10.50.5.13  |10.50.5.14  |10.50.5.14        |

**Network Summarisation Table**
**Goal:** Summarise the route and explain why it matters
  
|Summary Network Address| Summary Subnet Mask|
|:----                  |:----               |
|10.50.0.0              |255.255.248.0 (/21) |

*Why it matters*
   - Network sumaarisation is the practise of combining all of the ship's smaller VLAN and point to point subnets under one single umbrella network and mask.
   - In this case our summary network address is 10.50.0.0 and the summary subnet mask is 255.255.248.0 (/21)
   - This will allow our network to advertise itself to shore and or satellite as a single route upstream and without summarisation, the network may end advertising 10+ separate line which is an expensive and may not be viable for a bandwidht constrained satellite WAN link.
