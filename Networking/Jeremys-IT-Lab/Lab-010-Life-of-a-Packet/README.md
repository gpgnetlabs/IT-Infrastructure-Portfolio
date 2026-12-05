# Lab 010 - Life of a Packet (Day 12)

**Course:** Jeremy's IT Lab - Day 12  
**Software:** Cisco Packet Tracer  
**Topic:** Ethernet frames, ARP, ICMP, and MAC addresses across a routed network

## About this lab

This lab was different from the last few because I wasn't configuring routers or fixing routes. I used Packet Tracer's Simulation Mode to slow down network traffic and follow a packet as it traveled across a network.

I wanted to understand what happens when PC1 sends a ping, especially how ARP finds the next-hop MAC address and why the Ethernet source and destination MAC addresses change when a router forwards a packet.

## My topology

![Full three-router network with two LANs](Screenshots/network-topology.png)

There are three routers between the two LANs: `192.168.1.0/24` on the left and `192.168.3.0/24` on the right. R1–R2 use `192.168.12.0/24`; R2–R3 use `192.168.13.0/24`. Each LAN has three PCs connected to a switch.

For the main test, I observed a ping from **PC1 (`192.168.1.1`)** to **PC4 (`192.168.3.1`)**.

## What I worked on

- Used the CLI to check ARP information on PC1 and R1.
- Used Simulation Mode to watch ARP requests and replies before the ICMP exchange.
- Followed the packet across the switches and routers, looking at each Ethernet segment.
- Worked through the source and destination MAC addresses for a local-LAN destination and a remote-LAN destination.
- Ran pings from PC1 to PC4 and compared the results.

## Following ARP and ICMP

When PC1 needs to send traffic to `192.168.3.1`, it recognizes that the destination is outside its local `192.168.1.0/24` network. It sends the traffic to its default gateway, R1, at `192.168.1.254`.

To build that Ethernet frame, PC1 first needs R1's MAC address. I looked at the ARP table on PC1:

![PC1 ARP table with default gateway mapping](Screenshots/pc1-arp-table.png)

I also checked R1's ARP table to compare the IP-to-MAC mappings on the router:

![R1 ARP table](Screenshots/r1-arp-table.png)

The Simulation Panel made it easier to see the ARP events followed by ICMP events:

![ARP and ICMP entries in Packet Tracer Simulation Mode](Screenshots/simulation-event-list.png)

## What happens to the MAC addresses

The IP destination remains `192.168.3.1` throughout the forwarded echo request, but the Ethernet header is rebuilt at each router hop.

- On the **PC1 → SW1 → R1** part of the journey, PC1 sends the frame using its own MAC as the source and the R1 LAN-interface MAC as the destination. SW1 forwards the frame without replacing those MAC addresses.
- On **R1 → R2**, R1 sends a new Ethernet frame using its outgoing interface MAC as the source and R2's receiving interface MAC as the destination.
- On **R2 → R3**, R2 does the same for the next link.
- On **R3 → SW2 → PC4**, R3 uses its LAN-interface MAC as the source and PC4's MAC as the destination. SW2 forwards that frame toward PC4.

I used the provided exercise prompts and Simulation Mode to work through the MAC addresses on each segment. These screenshots show my observations, not a complete saved table of every packet's decoded Ethernet header.

## Checking the ping results

My first captured ping to `192.168.3.1` had **one reply and three timeouts**:

![First ping with one reply out of four](Screenshots/ping-initial.png)

After the network had exchanged ARP traffic, I repeated the ping and got **four replies with 0% packet loss**:

![Second ping with four replies and zero packet loss](Screenshots/ping-success.png)

This helped me see why the state of ARP caches and the simulation timing can affect the first test. The screenshots don't prove the exact reason for each timeout, but the second test confirms successful connectivity at that point.

## What I noticed

I used to think of a packet as just moving through the network unchanged. Watching Simulation Mode made the difference between Layer 2 and Layer 3 more concrete. The routers make forwarding decisions based on the destination IP address, but the Ethernet frame is recreated for the next link.

It also helped me separate the jobs of switches and routers: a switch forwards an Ethernet frame inside its LAN, while a router forwards the IP packet between networks.

## What I'm taking away

This was a useful observational lab. I'm getting better at following a packet instead of only checking whether a ping works. Understanding the source and destination MAC at each hop should help when I start troubleshooting ARP, switching, and routing problems.

## Lab files

- [Topology screenshot](Screenshots/network-topology.png)
- [PC1 ARP table](Screenshots/pc1-arp-table.png)
- [R1 ARP table](Screenshots/r1-arp-table.png)
- [Simulation event list](Screenshots/simulation-event-list.png)
- [Initial ping](Screenshots/ping-initial.png)
- [Successful ping](Screenshots/ping-success.png)
- [Completed Packet Tracer project](Lab-010.pkt)

## Credit

Based on Jeremy's IT Lab, Day 12 - Life of a Packet. These are my own notes from observing the exercise in Packet Tracer.
