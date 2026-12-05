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

## Checking the device addresses

I also opened `ipconfig /all` on PC1 to compare its network settings with the packet captures. PC1 showed:

- IPv4 address: `192.168.1.1`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.1.254`
- Physical (MAC) address: `00D0.BA11.1111`

![PC1 ipconfig all output](Screenshots/pc1-ipconfig-details.png)

On R1 I used `show interface g0/0` to check the LAN-facing interface. It showed the IP address `192.168.1.254/24`, the interface as up/up, and the configured Ethernet MAC address `0000.01AA.AAAA`. I also checked the running configuration to see where that MAC was set.

![R1 GigabitEthernet0/0 IP and MAC address](Screenshots/r1-interface-mac.png)

These checks helped me match the addresses in the CLI to the Ethernet headers shown in the PDU windows.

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

### Checking the PDU details at every hop

I opened the PDU Information window at SW1, R1, R2, R3, and PC4 to check the Layer 2 fields directly. The following addresses were visible in my screenshots for the **ICMP echo request from PC1 to PC4**:

| Point in the path | Source MAC | Destination MAC |
| --- | --- | --- |
| PC1 → SW1 → R1 | `00D0.BA11.1111` | `0000.01AA.AAAA` |
| R1 → R2 | `0000.01BB.BBBB` | `0000.01CC.CCCC` |
| R2 → R3 | `0000.01DD.DDDD` | `0000.01EE.EEEE` |
| R3 → SW2 → PC4 | `0000.01FF.FFFF` | `000C.8544.4444` |

At SW1, I could see that the source and destination MAC addresses stayed the same between the inbound and outbound Layer 2 views. That makes sense because SW1 was forwarding the Ethernet frame rather than routing the IP packet.

![SW1 PDU showing unchanged Ethernet source and destination](Screenshots/pdu-sw1.png)

The PDU at R1 made the change easier to understand. The inbound frame was addressed to R1's LAN interface, but the outbound frame used the MAC addresses for the R1–R2 link. The IP header still showed source `192.168.1.1` and destination `192.168.3.1`.

![R1 PDU inbound and outbound Ethernet headers](Screenshots/pdu-r1.png)

I repeated the comparison on R2 and R3. At each router, the IP source and destination stayed the same for the forwarded echo request, while the Ethernet source and destination changed to the addresses used on the next link.

![R2 PDU showing the next Ethernet header](Screenshots/pdu-r2.png)

![R3 PDU showing the Ethernet header toward PC4](Screenshots/pdu-r3.png)

Finally, PC4 received the echo request and prepared an **ICMP echo reply (Type 0)**. Its outbound frame reversed the direction: PC4's MAC became the source and R3's LAN-facing MAC became the destination. The outgoing IP addresses also reversed for the reply.

![PC4 PDU showing the received echo request and outgoing echo reply](Screenshots/pdu-pc4.png)

This gave me a much clearer way to connect the MAC addresses to the physical interfaces rather than just memorizing which addresses belonged to which devices.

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
- [Additional PC1 interface details](Screenshots/pc1-ipconfig-details.png)
- [R1 interface MAC address](Screenshots/r1-interface-mac.png)
- PDU detail screenshots for [SW1](Screenshots/pdu-sw1.png), [R1](Screenshots/pdu-r1.png), [R2](Screenshots/pdu-r2.png), [R3](Screenshots/pdu-r3.png), and [PC4](Screenshots/pdu-pc4.png) (additional screenshot uploads pending)
- [Completed Packet Tracer project](Lab-010.pkt)

## Credit

Based on Jeremy's IT Lab, Day 12 - Life of a Packet. These are my own notes from observing the exercise in Packet Tracer.
