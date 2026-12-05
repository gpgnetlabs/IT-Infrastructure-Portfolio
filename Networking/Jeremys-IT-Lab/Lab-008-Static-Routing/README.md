# Lab 008 - Static Routing (Day 11)

**Course:** Jeremy's IT Lab - Day 11  
**Software:** Cisco Packet Tracer  
**Topic:** Static routes and communication between different networks

## About this lab

For Day 11, I worked on getting two PCs on separate networks to communicate through three routers. This felt like a step up from assigning IP addresses because now I had to think about where each router should send traffic, including the return traffic.

I started with the devices unconfigured and worked through the router interfaces, PC addresses and gateways, and static routes. I also made a couple of mistakes with the commands, so I spent some time checking the routing tables instead of assuming everything was correct.

## My topology

![Three-router static routing lab topology](Screenshots/network-topology.png)

The path between the PCs goes through R1, R2, and R3.

| Network | Purpose |
| --- | --- |
| `192.168.1.0/24` | PC1's LAN, connected to R1 |
| `192.168.12.0/24` | Link between R1 and R2 |
| `192.168.13.0/24` | Link between R2 and R3 |
| `192.168.3.0/24` | PC2's LAN, connected to R3 |

PC1 uses `192.168.1.1/24` with default gateway `192.168.1.254`. PC2 uses `192.168.3.1/24` with default gateway `192.168.3.254`.

### PC addressing

![PC1 static IPv4 address](Screenshots/pc1-ip-configuration.png)

![PC2 static IPv4 address](Screenshots/pc2-ip-configuration.png)

## What I worked on

I configured the router interfaces with IP addresses and brought them up with `no shutdown`. On R3, I verified that its links to R2 and the local LAN showed **up/up**.

![R3 interface status](Screenshots/r3-interface-verification.png)

Then I added static routes to reach networks the routers weren't directly connected to. The key thing I had to remember was that a route needs to point toward the next router along the path.

### R1's route toward PC2

R1 needs to reach the `192.168.3.0/24` LAN through R2:

```text
ip route 192.168.3.0 255.255.255.0 192.168.12.2
```

The routing table showed that static route alongside R1's directly connected networks.

![R1 routing table](Screenshots/r1-routing-table.png)

### R2's routes toward each LAN

R2 sits between the other two routers, so it needs a route toward both PC networks. My routing table showed a route to `192.168.3.0/24` through `192.168.13.3`. It also showed an interface-only static route toward `192.168.1.0/24` through GigabitEthernet0/0.

![R2 routing table](Screenshots/r2-routing-table.png)

One detail I learned here is that a static route can specify either an exit interface or a next-hop address. For a route over Ethernet, using the next-hop router address is generally clearer. In this topology, the next hop toward PC1 is `192.168.12.1`. The screenshot records the interface-only route I had configured during this attempt.

### R3's return route

R3 needs to know how to get traffic back to PC1's network:

```text
ip route 192.168.1.0 255.255.255.0 192.168.13.2
```

I checked `show ip route` and confirmed that R3 installed the static route through R2.

![R3 routing table](Screenshots/r3-routing-table.png)

## What I noticed

I accidentally started configuring static routes on R1 when I meant to be working on R2. That made me pay more attention to the router prompt before entering commands.

I also tried to use R2's own interface address as a next hop and IOS rejected it. That was a useful reminder that the next hop must be the **neighboring router's address**, not the address of the router I'm currently configuring.

The routing tables were probably the most useful part of the exercise for me. They helped me see the difference between routes the router learns automatically from its connected interfaces and the static routes I added manually.

## Testing connectivity

After working through the routes, I tested communication from PC1 to PC2:

```text
C:\>ping 192.168.3.1

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

![Successful ping from PC1 to PC2](Screenshots/pc1-to-pc2-ping.png)

All four replies came back. That confirmed that PC1 could reach the remote LAN and receive replies through the routed path. I didn't capture a traceroute, so I'm not including one as evidence.

## What I'm taking away

This lab helped me understand that configuring IP addresses on router interfaces isn't enough to reach a remote network. Every router along the path needs to know where to forward the packet, and the destination side needs a way to send the reply back.

I'm getting more comfortable using `show ip route` to check what a router actually knows rather than just looking at the commands I typed. Seeing a successful ping at the end helped connect the routing tables to real communication between the PCs.

## Lab files

- [Completed Packet Tracer project](Lab-008.pkt)
- [Network topology](Screenshots/network-topology.png)
- [PC1 IP configuration](Screenshots/pc1-ip-configuration.png)
- [PC2 IP configuration](Screenshots/pc2-ip-configuration.png)
- [R3 interface verification](Screenshots/r3-interface-verification.png)
- [R1 routing table](Screenshots/r1-routing-table.png)
- [R2 routing table](Screenshots/r2-routing-table.png)
- [R3 routing table](Screenshots/r3-routing-table.png)
- [Successful ping](Screenshots/pc1-to-pc2-ping.png)

## Credit

Based on Jeremy's IT Lab, Day 11: Static Routing. These are my own study notes and screenshots from completing the exercise.
