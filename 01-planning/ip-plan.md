## IP-Plan: Phase 1(IP Addressing)
**Date/ Time:** 2026-12-04, 10:20 CAT
![alt text](host_requirements.png)

**Preliminary VLSM subnetting and DHCP Allocation MAtrix**
**Goal** To fully allocate VLSM subnets and DHCP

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
