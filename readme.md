# RIP Routing Protocol Configuration – Palo Alto Firewall & R1 Router

Configuration and verification of the RIP (Routing Information Protocol) dynamic routing protocol between a **Palo Alto VM-Series Firewall** and an **R1 Router**, implemented in a virtual networking lab.

## Overview

This project demonstrates how a Palo Alto Firewall can dynamically learn routes from a neighboring router using RIP, instead of relying on manually configured static routes. R1 advertises the network containing `11.11.11.11`, and the Palo Alto Firewall learns this route through its Virtual Router.

## Domain

Network Security / Routing / Firewall Administration

## Tech Stack / Platform

- **Lab Platform:** EVE-NG / PNETLab
- **Virtualization:** VMware
- **Firewall:** Palo Alto VM-Series (PAN-OS 10.1.0)
- **Router:** Cisco R1 (IOL)
- **Routing Protocol:** RIP
- **Remote Access:** PuTTY / SSH

## Network Architecture

```
                 RIP Advertisement
R1 Router  ───────────────────────────►  Palo Alto Firewall
    │                                          │
    │ Advertises                               │ Learns
    ▼                                          ▼
11.11.11.11                          Route to 11.11.11.11
```

## Key Configuration Details

| Item | Value |
|---|---|
| Palo Alto Virtual Router | `default` |
| RIP Interface | `ethernet1/1` |
| RIP Status | Enabled |
| RIP Peer Count | 1 |
| Required Advertisement | Network containing `11.11.11.11` |
| Palo Alto Management IP | `172.16.16.99` |
| PNETLab Server IP | `192.168.48.128` |
| Gateway | `192.168.48.2` |

## Setup Steps

1. Deploy PNETLab/EVE-NG inside VMware and verify gateway/internet connectivity.
2. Install the Palo Alto VM-Series image (`virtioa.qcow2`) into the QEMU addons directory.
3. Load required Cisco IOL images and configure the license file.
4. Fix image/directory permissions using the PNETLab wrapper script.
5. Build the topology by connecting R1 and Palo Alto.
6. Configure the Palo Alto management interface.
7. Create a Virtual Router on Palo Alto and enable RIP on `ethernet1/1`.
8. Configure RIP on R1 and advertise the network containing `11.11.11.11`.
9. Verify the RIP peer relationship and confirm the route appears in Palo Alto's routing table.
10. Test connectivity to `11.11.11.11`.

## Verification

- RIP peer established (Peer Count: 1)
- Route to the network containing `11.11.11.11` learned dynamically on Palo Alto
- Successful connectivity test to the advertised network

## Troubleshooting Checklist

- Confirm correct Palo Alto CLI mode (operational `>` vs configuration `#`)
- Verify management interface IP, gateway, and access method
- Check RIP is enabled on the correct interface on both devices
- Confirm connectivity between R1 and Palo Alto
- Validate RIP peer and route advertisement chain end-to-end

## Advantages of RIP

- Simple to configure and understand
- Suitable for small networks and lab environments
- Reduces manual static route configuration

## Limitations

- Hop-count based metric with a limited maximum hop count
- Slower convergence compared to OSPF/BGP
- Not suitable for large, complex networks

## Future Scope

- OSPF and BGP configuration
- Route redistribution
- Multiple routers/routing domains
- ECMP and advanced routing policies
- IPv6 / OSPFv3 routing
- High Availability

## Learning Outcomes

- Practical understanding of static vs. dynamic routing
- Hands-on experience with Palo Alto Virtual Routers and RIP configuration
- Experience with EVE-NG/PNETLab virtual lab environments
- Route verification and network troubleshooting skills

## References

- Palo Alto Networks – PAN-OS, Virtual Router, and RIP Documentation
- Cisco Networking Documentation – RIP
- EVE-NG/PNETLab Documentation