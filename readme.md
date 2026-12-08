# PROJECT-9: Configure RIP Protocol on Palo Alto and R1

## Project Title

**Configuration of RIPv2 on Palo Alto Firewall and Cisco R1 to Advertise the 11.11.11.0/24 Network**

---

## Project Overview

This project demonstrates the configuration and verification of the Routing Information Protocol version 2 (RIPv2) between a Palo Alto Firewall and a Cisco R1 router in a virtual networking laboratory.

The main objective is to configure RIP on both devices and ensure that Cisco R1 advertises its Loopback network, `11.11.11.0/24`, to the Palo Alto Firewall.

The Palo Alto Firewall learns the route dynamically through RIP using Cisco R1 as the next-hop router.

The complete project is implemented using:

- VMware Workstation
- PNETLab
- Palo Alto VM-Series Firewall
- Cisco R1 Router
- PAN-OS CLI
- Cisco IOS CLI

---

## Project Objective

The main objective of this project is:

> To configure RIPv2 on Palo Alto Firewall and Cisco R1 and verify that Cisco R1 advertises the `11.11.11.0/24` network to Palo Alto Firewall through the `192.168.10.0/24` network.

The project also aims to:

1. Understand the concept of dynamic routing.
2. Understand the working of RIPv2.
3. Configure IP addresses on Palo Alto and Cisco R1.
4. Configure a Loopback interface on Cisco R1.
5. Enable RIP on Cisco R1.
6. Enable RIP on Palo Alto Firewall.
7. Advertise the Loopback network from Cisco R1.
8. Verify the RIP route on Palo Alto.
9. Test connectivity between Palo Alto and Cisco R1.
10. Verify end-to-end connectivity to `11.11.11.11`.

----

## Network Topology

```text
                         LAN ZONE
       192.168.10.0/24 Transit Network

+------------------+                         +-----------------------+
|                  |                         |                       |
|  Palo Alto       |                         |       Cisco R1        |
|  Firewall        |                         |                       |
|                  |                         |                       |
| Ethernet1/1      |-------------------------| Ethernet0/0           |
| 192.168.10.1/24  |                         | 192.168.10.2/24       |
|                  |                         |                       |
+------------------+                         | Loopback1             |
                                             | 11.11.11.11           |
                                             | 11.11.11.0/24         |
                                             +-----------------------+
