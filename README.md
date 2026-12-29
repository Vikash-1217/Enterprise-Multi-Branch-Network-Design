Enterprise Multi-Branch Network Design

Project Overview

This project demonstrates an enterprise network connecting three different branches using Cisco Packet Tracer.

The network is designed with VLAN segmentation, inter-VLAN routing, dynamic routing, DHCP and access control security.

Network Topology

- 3 Routers – Headquarters, Branch 1 and Branch 2
- 3 Switches
- 18 PCs
- Triangle WAN topology

VLAN and IP Addressing

Branch| VLAN| Department| Network

HQ| 10| Admin| 192.168.10.0/24

HQ| 20| IT| 192.168.20.0/24

HQ| 30| HR| 192.168.30.0/24

Branch 1| 40| HR| 192.168.40.0/24

Branch 1| 50| Sales| 192.168.50.0/24

Branch 1| 60| Finance| 192.168.60.0/24

Branch 2| 70| Reception| 192.168.70.0/24

Branch 2| 80| Store| 192.168.80.0/24

Branch 2| 90| Logistics| 192.168.90.0/24

Technologies Used

- Cisco Packet Tracer
- VLAN Configuration
- Router-on-a-Stick
- Inter-VLAN Routing
- OSPF Dynamic Routing
- DHCP
- Extended Access Control Lists (ACL)

Security Implementation

An extended ACL was configured to block traffic from VLAN 10 (Admin) to VLAN 60 (Finance), while allowing other IP traffic.

Testing and Verification

- Verified VLAN configurations.
- Verified OSPF neighbor relationships.
- Verified routing tables.
- Tested DHCP address allocation.
- Tested inter-VLAN communication.
- Verified ACL deny and permit behavior.

Project Outcome

Successfully designed and tested a multi-branch enterprise network with departmental segmentation, dynamic routing, automatic IP allocation and traffic security.

Project Files

- Cisco Packet Tracer topology (.pkt)
- Project documentation (PDF)

Author

CCNA / Network Engineering Learner

Tools

Cisco Packet Tracer
