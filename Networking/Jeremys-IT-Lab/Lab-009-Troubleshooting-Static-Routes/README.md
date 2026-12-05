# Lab 009 - Troubleshooting Static Routes (Day 11, Part 2)

**Course:** Jeremy's IT Lab - Day 11, Part 2  
**Software:** Cisco Packet Tracer  
**Topic:** Finding and correcting routing and interface configuration errors

## About this lab

For the second Day 11 exercise, I was given a network that couldn't communicate from PC1 to PC2. The instructions said there was one misconfiguration on each router, so this time I had to figure out what was wrong rather than build the routing from scratch.

I started at PC1, worked my way through the routers, checked the running configuration and routing tables, and made changes as I found the problems.

## My topology

![Static routing troubleshooting topology](Screenshots/network-topology.png)

The network connects PC1 (`192.168.1.1/24`) to PC2 (`192.168.3.1/24`) through R1, R2, and R3. The router-to-router networks are `192.168.12.0/24` and `192.168.13.0/24`.

## Starting with the problem

My first ping from PC1 to `192.168.3.1` failed: four requests timed out, with 100% packet loss.

![Initial failed ping](Screenshots/ping-before.png)

Before changing anything, I checked PC1's IPv4 configuration and then pinged its default gateway (`192.168.1.254`). That ping succeeded, with four replies. It helped narrow the problem down: PC1 could reach R1 locally, so I needed to look further along the route.

![Successful ping to PC1's default gateway](Screenshots/gateway-ping.png)

## What I checked and fixed

### R1 - Incorrect next hop

R1's routing table showed a static route to the `192.168.3.0/24` LAN through `192.168.12.3`. But the router neighboring R1 on that link is R2, at `192.168.12.2`.

![R1 routing table with incorrect next hop](Screenshots/r1-before.png)

I removed the old route and added one pointing to R2:

```text
no ip route 192.168.3.0 255.255.255.0 192.168.12.3
ip route 192.168.3.0 255.255.255.0 192.168.12.2
```

Then I checked `show ip route` and saw the updated next hop.

![R1 route correction and verification](Screenshots/r1-correction.png)

### R2 - Wrong exit interface

R2 had a route toward the PC2 LAN showing `192.168.3.0/24` as directly connected through GigabitEthernet0/0. The topology shows that G0/0 faces R1, while G0/1 faces R3.

![R2 routing table before correction](Screenshots/r2-before.png)

I changed the interface-only static route so it used G0/1 instead of G0/0. The screenshot shows the old route being removed and the routing table afterward.

![R2 routing changes](Screenshots/r2-correction.png)

This is one thing I want to remember for future labs: an interface-only static route is possible, but on Ethernet it is usually better to specify the neighboring router's IP address. In this case, the next-hop address toward R3 would be `192.168.13.3`.

### R3 - Router-to-router address mismatch

When I checked R3, its G0/0 interface was shown with `192.168.23.3/24`. That didn't match the `192.168.13.0/24` link in the topology or R2's address on that connection.

![R3 interface addressing before correction](Screenshots/r3-before.png)

In the later configuration output, R3's G0/0 used `192.168.13.3/24`, and its static route toward the PC1 LAN pointed to R2 at `192.168.13.2`.

![R3 corrected routing table](Screenshots/r3-final.png)

## Final connectivity test

After fixing the issues, I went back to PC1 and ran the same ping:

```text
C:\>ping 192.168.3.1

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

![Successful final ping from PC1 to PC2](Screenshots/ping-after.png)

This time all four replies came back. That confirmed that traffic could travel to the other LAN and receive a response.

## What I noticed

I liked that this lab forced me to work from the symptoms instead of immediately typing configuration commands. Being able to ping the local gateway didn't mean the entire network was working; it only confirmed the first part of the path.

The routing tables were really helpful, especially when comparing the next-hop address or exit interface against the topology. A route can appear in the table and still send traffic the wrong way.

I also saw how important it is to check an interface's IP address. Even if the link is physically up, the address has to match the intended network for the routing design.

## What I'm taking away

I'm getting more comfortable with a troubleshooting process: test the connection, check addressing and interface status, look at the routing table, compare it with the topology, change one issue, and verify again.

The biggest takeaway is that **forward and return paths both matter**. A successful end-to-end ping is stronger evidence than simply seeing a route in a router's table.

## Lab files

- [Completed Packet Tracer project](Lab-009.pkt)
- Ten screenshots embedded above, documenting the initial errors, corrections, and successful connectivity test

## Credit

Based on Jeremy's IT Lab, Day 11 Part 2 - Troubleshooting Static Routes. These are my personal notes and screenshots from working through the exercise.
