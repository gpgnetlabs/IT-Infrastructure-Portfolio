# Lab 1.0.5 - Logical and Physical Mode Exploration

**Course:** Cisco Networking Academy - CCNA: Introduction to Networks  
**Tools:** Cisco Packet Tracer  
**Date:** December 2, 2026

## Overview

In this lab, I explored an existing branch office network in both Logical and Physical modes. I identified networking equipment, connected devices using Ethernet and management cables, installed a backup router, and configured its hostname through the Cisco IOS CLI.

## Lab tasks

- Explored the network device categories in Packet Tracer.
- Investigated the Seward Branch Office wiring closet and its rack-mounted equipment.
- Identified the wired connections to ALS2: ALS1, Access_Point, and WebServer.
- Identified Laptop_1 as the wireless client connected to Access_Point, physically located on a table in the wiring closet.
- Worked through Ethernet and console cabling for PC_1, backup router installation, and USB console access.
- Configured the backup router hostname and reviewed the difference between its display name and IOS hostname.
- Explored the network in both workspace modes.

## Connections

| Source | Destination | Cable | Purpose |
| --- | --- | --- | --- |
| PC_1 FastEthernet0 | ALS2 available Fast Ethernet port | Copper straight-through | Network connectivity |
| PC_1 RS232 | Edge_Router Console | Console | Local management |
| Laptop_1 USB | Backup_Router USB Console | USB | Local management |

## IOS configuration

```text
Router> enable
Router# configure terminal
Router(config)# hostname Edge_Router_Backup
Edge_Router_Backup(config)# end
Edge_Router_Backup#
```

The IOS hostname is `Edge_Router_Backup`, while the Packet Tracer display name remains `Backup_Router`.

## What I learned

This activity helped me connect logical network topology to the physical layout of networking equipment. It also reinforced the difference between Ethernet connections used for network traffic and console connections used for local device management.

## Verification

**Packet Tracer assessment score: 100%.**

Status: Completed.

## Screenshots

### Logical Network Topology

![Logical Network Topology](Screenshots/01-Logical-Topology.webp)

*Logical view of the branch office, data center and telecommuter home.*

### Physical Wiring Closet

![Physical Wiring Closet](Screenshots/02-Physical-Wiring-Closet.webp)

*Physical view of the equipment rack, cable pegboard, worktable and storage shelf.*

### PC Ethernet and Console Connections

![PC Ethernet and Console Connections](Screenshots/03-PC-Ethernet-and-Console.webp)

*PC_1 connected through Ethernet and RS232 for network access and local management.*

### Backup Router USB Console

![Backup Router USB Console](Screenshots/04-Backup-Router-USB-Console.webp)

*Rear view of the backup router showing its USB console connection.*

### Router and Switch Connections

![Router and Switch Connections](Screenshots/05-Router-and-Switch-Connections.webp)

*Close-up of the Edge_Router, ALS1 and ALS2 connections.*

## Reference

Cisco Networking Academy, CCNA: Introduction to Networks, activity 1.0.5. This README is a personal lab summary, not a reproduction of the course worksheet.
