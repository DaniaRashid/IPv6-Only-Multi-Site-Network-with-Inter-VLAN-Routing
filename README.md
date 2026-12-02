==============================================================
 COMPUTER NETWORKS PROJECT - README
 IPv6-Only Multi-Site Network with Inter-VLAN Routing
 Tool: Cisco Packet Tracer
==============================================================

FILES
-----
CN_final_project_.pkt        Packet Tracer project file (open this to run the network)
CN_Project_IPv6_Report.docx  Project report with configuration and test screenshots
README.txt                   This file

HOW TO OPEN
-----------
1. Install Cisco Packet Tracer (version 8.x recommended).
2. Open CN_final_project_.pkt (File > Open).
3. Wait until all link lights turn green (about 30 seconds).
4. Click a device and use the CLI or Desktop > Command Prompt tab to run tests.

PROJECT SUMMARY
---------------
A two-site network. The Lahore (LHR) and Karachi (KHI) LANs are divided into
VLANs and connected through a central ISP router. The whole project uses IPv6
only. No IPv4 address, route or ping is used. The IPv4 fields on the PCs and
the server are left blank.

DEVICES
-------
Switches (2960)    : S-LHR, S-KHI        (Layer 2 only, no IP address)
Routers (ISR4331)  : R-LHR, R-ISP, R-KHI
Lahore hosts       : PC-L1, PC-L2, PC-L3, WEB-L (web server)
Karachi hosts      : PC-K1, PC-K2, PC-K3

TOPOLOGY
--------
  PC-L1 \                                         / PC-K1
  PC-L2 --- S-LHR --- R-LHR --- R-ISP --- R-KHI --- S-KHI --- PC-K2
  PC-L3 /      |                                         \ PC-K3
  WEB-L -------+

VLANS
-----
VLAN   Lahore (S-LHR)   Karachi (S-KHI)
10     SALES            SALES
20     IT               SUPPORT
30     SERVERS          (not used)

Switch ports: Fa0/1-2 = VLAN 10, Fa0/3 = VLAN 20, Fa0/4 = VLAN 30 (Lahore only),
Fa0/24 = 802.1Q trunk to the router.

IPv6 ADDRESSING
---------------
Routers
  R-LHR  Gi0/0/0.10   2001:DB8:1:10::1/64    (gateway VLAN 10)
  R-LHR  Gi0/0/0.20   2001:DB8:1:20::1/64    (gateway VLAN 20)
  R-LHR  Gi0/0/0.30   2001:DB8:1:30::1/64    (gateway VLAN 30)
  R-LHR  Gi0/0/1      2001:DB8:FF:1::1/64    (link to R-ISP)
  R-ISP  Gi0/0/0      2001:DB8:FF:1::2/64    (link to R-LHR)
  R-ISP  Gi0/0/1      2001:DB8:FF:2::1/64    (link to R-KHI)
  R-KHI  Gi0/0/0.10   2001:DB8:2:10::1/64    (gateway VLAN 10)
  R-KHI  Gi0/0/0.20   2001:DB8:2:20::1/64    (gateway VLAN 20)
  R-KHI  Gi0/0/1      2001:DB8:FF:2::2/64    (link to R-ISP)

Hosts (all /64)
  Device   IPv6 Address          Default Gateway
  PC-L1    2001:DB8:1:10::10     2001:DB8:1:10::1
  PC-L2    2001:DB8:1:10::11     2001:DB8:1:10::1
  PC-L3    2001:DB8:1:20::10     2001:DB8:1:20::1
  WEB-L    2001:DB8:1:30::10     2001:DB8:1:30::1
  PC-K1    2001:DB8:2:10::10     2001:DB8:2:10::1
  PC-K2    2001:DB8:2:10::11     2001:DB8:2:10::1
  PC-K3    2001:DB8:2:20::10     2001:DB8:2:20::1

ROUTING (IPv6 STATIC)
---------------------
R-LHR  ipv6 route ::/0 2001:DB8:FF:1::2
R-KHI  ipv6 route ::/0 2001:DB8:FF:2::1
R-ISP  ipv6 route 2001:DB8:1::/48 2001:DB8:FF:1::1
R-ISP  ipv6 route 2001:DB8:2::/48 2001:DB8:FF:2::2
All routers also run: ipv6 unicast-routing

KEY CONFIGURATION IDEAS
-----------------------
Switches : vlan <id> / name <name>; access ports with
           "switchport mode access" + "switchport access vlan <id>";
           Fa0/24 with "switchport mode trunk".
Routers  : router-on-a-stick. Each VLAN has a sub-interface on Gi0/0/0 with
           "encapsulation dot1q <vlan>" and an "ipv6 address" on it.
           Gi0/0/1 is the point-to-point link towards the ISP.

HOW TO TEST
-----------
All tests use IPv6 addresses.
  On a PC/server : Desktop > Command Prompt
      ping 2001:DB8:1:10::1        (own gateway)
      ping 2001:DB8:1:20::10       (other VLAN, same site)
      ping 2001:DB8:2:10::10       (other site)
  On a router    : CLI
      ping 2001:DB8:FF:2::2
      show ipv6 route
      show ipv6 interface brief
  On a switch    : CLI
      show interfaces trunk        (Fa0/24 should be trunking, 802.1q)
      show vlan brief

EXPECTED RESULT
---------------
Every host can ping its gateway, every other host in its own site and every
host at the other site (5/5 or 4/4 replies, 0% loss).
Switches cannot be pinged because they are Layer 2 devices with no IPv6
address. Their status is verified with "show interfaces trunk".

NOTES
-----
- Link-local addresses (FE80::) are generated automatically by Packet Tracer.
- Use only IPv6 commands (ipv6 address, ipv6 route, ping <IPv6 address>).
  Do not add any IPv4 configuration.
- This README was written from the project screenshots and configuration
  output. The .pkt file itself is encrypted and could not be opened outside
  Packet Tracer, so check the details above against your own file once.
