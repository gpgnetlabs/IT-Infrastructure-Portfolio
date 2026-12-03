# Lab 1.5.5 - Network Representation

**Course:** Cisco Networking Academy - CCNA: Introduction to Networks  
**Tools:** Cisco Packet Tracer  
**Date:** December 2, 2026

## Overview

This activity explores a simulated small-to-medium-sized business network to identify network components, understand their purposes, and distinguish LANs from WANs.

## Lab tasks

- [x] Identify network components and media in Packet Tracer.
- [x] Explain the purpose of end devices and intermediary devices.
- [x] Compare LANs and WANs and identify internet connectivity methods.

## Observations

### Network components

| Location | Endpoints (single connection) | Intermediary devices (multiple connections) | Non-desktop endpoints |
| --- | ---: | ---: | ---: |
| Home Office | 4 | 2 | 3 |
| Central | 5 | 6 | 1 |
| Branch | 6 | 5 | 4 |
| Total | 15 | 13 | 8 |

The two branch IP phones are counted as intermediary devices under the activity's connection-count definition. Internet and intranet clouds are excluded.

Device categories: routers, switches, hubs, wireless devices, security and WAN emulation.

Visible media families: copper Ethernet, serial, coaxial and wireless. Straight-through versus crossover Ethernet cable types have not yet been independently confirmed.

### Device functions and media selection

- **Client-server model:** Clients request services from servers, which provide services to clients. Server-PT represents a server in Packet Tracer.
- **Intermediary devices:** Connect end devices to networks and forward data within or between networks.
- **Media selection:** Transmission speed and maximum transmission distance are two important criteria.

### LANs, WANs and internet connectivity

- **LAN:** A network covering a limited geographic area, such as a home, office, department or building floor.
- **WAN:** Connects geographically separated networks, such as company branches in different cities.
- **Topology:** Three LANs (Home Office, Central and Branch) and two represented WANs (Internet and Intranet).
- **Internet:** A global network of interconnected networks communicating through standardized protocols.
- **Residential internet access:** Cable broadband, fiber, DSL, cellular and satellite.
- **Business internet access:** Business fiber, cable broadband, dedicated leased lines and fixed wireless.
- Ethernet and Wi-Fi typically provide local connectivity, while an ISP provides external internet access.

## Optional challenge 1 - Add an end device

I added PC0 to the Home Office LAN and connected its FastEthernet0 interface to the WRT300N router using a copper straight-through cable. I enabled DHCP and confirmed that the request succeeded.

| Parameter | Value |
| --- | --- |
| IPv4 address | 192.168.0.103 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.0.1 |
| DNS server | 8.8.8.8 |
| Subnet | 192.168.0.0/24 |

### Connectivity tests

| Destination | Sent | Received | Packet loss | Result |
| --- | ---: | ---: | ---: | --- |
| 192.168.0.101 (HomeDesktop) | 4 | 4 | 0% | Successful |
| 8.8.8.8 (external address) | 4 | 0 | 100% | Timed out |
| 10.10.10.2 (CentralServer) | 4 | 3 | 25% | Reachable |

The successful local ping confirms LAN connectivity. The external ping failed; the exact cause was not established. Packet Tracer uses a simulated internet, so a real public IP is not necessarily reachable. A subsequent ping to CentralServer (10.10.10.2), on the remote 10.10.10.0/24 subnet, returned three replies after an initial timeout, confirming inter-network reachability. Reply TTL was 125; round-trip times were 2–53 ms (34 ms average). Initial ARP resolution is a possible explanation for the first timeout, but the cause was not verified. Reachability to 8.8.8.8 remains unverified.

CentralServer uses static IPv4 address 10.10.10.2, mask 255.255.255.0, gateway 10.10.10.1 and DNS 64.100.8.8.

## What I learned

I reinforced my understanding of endpoint and intermediary devices, the client-server model, network media selection, and the differences between LANs and WANs. I also clarified the distinction between local network connectivity and internet access technologies.

## Verification

Status: Required questions reviewed; final activity completion pending. Optional challenge 1 completed; challenges 2 and 3 not yet attempted.

Assessment score: Not yet reported.

## Reference

Cisco Networking Academy, CCNA: Introduction to Networks, activity 1.5.5. Personal lab documentation.
