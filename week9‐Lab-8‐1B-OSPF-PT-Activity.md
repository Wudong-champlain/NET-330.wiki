> **Date:** October 27, 2026
> **Course:** NET-330
> **Lab:** 8-1 — Single-Area OSPF Configuration + Authentication
> **File:** NET-330-Lab-OSPF-Starter-1.pkt

This lab covers configuring single-area OSPF (area 0) across four routers in Packet Tracer so that two separate LANs, East and West, can reach each other through a central data center router. Part 2 adds MD5 authentication to the OSPF interfaces so routers only form adjacencies with neighbors that know the shared key.

## Topology

Border-Router1 sits at the top of the network and connects down to DataCenter-Router3. DataCenter-Router3 is the hub, branching out to East-Router2 on one side and West-Router4 on the other. Each of those two routers connects to its own switch, which connects to its own PC.

```
                Border-Router1
                      |
               DataCenter-Router3
                /              \
        West-Router4         East-Router2
             |                     |
        West-Switch            East-Switch
             |                     |
          West-PC                East-PC
```
<img width="662" height="558" alt="image" src="https://github.com/user-attachments/assets/f23ea7e2-2a02-4901-ade9-091cda623eed" />

##  Addressing Table

Birthday digit used for this lab: X = 20

| Network | Address | Mask | Gateway Device | Gateway IP |
|---|---|---|---|---|
| Border ↔ DataCenter | 10.20.1.0/29 | 255.255.255.248 | Border-Router1 | 10.20.1.1 |
| East-Router2 ↔ DataCenter | 10.20.1.20/30 | 255.255.255.252 | East-Router2 | 10.20.1.21 |
| DataCenter ↔ West-Router4 | 10.20.1.32/30 | 255.255.255.252 | DataCenter-Router3 | 10.20.1.33 |
| East | 10.20.20.0/24 | 255.255.255.0 | East-Router2 | 10.20.20.1 |
| West | 10.20.40.0/24 | 255.255.255.0 | West-Router4 | 10.20.40.1 |

##  Port Mapping

The 2911 routers don't label which onboard Gigabit port connects where, so this had to be confirmed with `show cdp neighbors` on each router before any IPs went in.

| Link | Device A / Port | Device B / Port |
|---|---|---|
| Border ↔ DataCenter | Border-Router1 Gi0/0 | DataCenter-Router3 Gi0/2 |
| East ↔ DataCenter | East-Router2 Gi0/0 | DataCenter-Router3 Gi0/0 |
| West ↔ DataCenter | West-Router4 Gi0/0 | DataCenter-Router3 Gi0/1 |
| East ↔ East-Switch | East-Router2 Gi0/1 | East-Switch Fa0/1 |
| West ↔ West-Switch | West-Router4 Gi0/1 | West-Switch Fa0/1 |

##  Troubleshooting

**Problem:** All interfaces came up administratively down, and the starter file gave no indication of which physical port connected to which neighbor.

**Fix:** In all the router turn all the interface "on" and follow the part map above.

##  Configuration Steps

**Border-Router1:**
```
enable
configure terminal
hostname Wu-BorderRouter1
interface GigabitEthernet0/0
 ip address 10.20.1.1 255.255.255.248
exit
router ospf 1
 network 10.20.1.0 0.0.0.7 area 0
exit
end
write memory
```
Why I ran this: assigns the Border-to-DataCenter link address and advertises that one directly connected network into OSPF area 0.
Result: interface came up and formed an OSPF adjacency with Wu-DataCenterRouter3 over the 10.20.1.0/29 link.

**DataCenter-Router3:**
```
enable
configure terminal
hostname Wu-DataCenterRouter3
interface GigabitEthernet0/2
 ip address 10.20.1.2 255.255.255.248
exit
interface GigabitEthernet0/0
 ip address 10.20.1.22 255.255.255.252
exit
interface GigabitEthernet0/1
 ip address 10.20.1.33 255.255.255.252
exit
router ospf 1
 network 10.20.1.0 0.0.0.7 area 0
 network 10.20.1.20 0.0.0.3 area 0
 network 10.20.1.32 0.0.0.3 area 0
exit
end
write memory
```
Why I ran this: this router touches all three transit networks, so it needed three separate IP assignments and three OSPF network statements, one per link.
Result: all three interfaces showed `changed state to up`, and OSPF adjacencies formed with Border-Router1, East-Router2, and West-Router4.

**East-Router2:**
```
enable
configure terminal
hostname Wu-EastRouter2
interface GigabitEthernet0/0
 ip address 10.20.1.21 255.255.255.252
exit
interface GigabitEthernet0/1
 ip address 10.20.20.1 255.255.255.0
exit
router ospf 1
 network 10.20.1.20 0.0.0.3 area 0
 network 10.20.20.0 0.0.0.255 area 0
exit
end
write memory
```
Why I ran this: assigns the link to DataCenter plus the East LAN gateway address, and advertises both into OSPF so the East network gets propagated to the rest of the topology.
Result: adjacency formed with DataCenter-Router3, and the East LAN began showing up in the other routers' tables.

**West-Router4:**
```
enable
configure terminal
hostname Wu-WestRouter4
interface GigabitEthernet0/0
 ip address 10.20.1.34 255.255.255.252
exit
interface GigabitEthernet0/1
 ip address 10.20.40.1 255.255.255.0
exit
router ospf 1
 network 10.20.1.32 0.0.0.3 area 0
 network 10.20.40.0 0.0.0.255 area 0
exit
end
write memory
```
Why I ran this: same pattern as East-Router2, assigns the DataCenter link and the West LAN gateway and advertises both.
Result: adjacency formed with DataCenter-Router3, and the West LAN began showing up in the other routers' tables.

**East-PC and West-PC:**
Set static IPv4 addressing under Desktop → IP Configuration on each PC.

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| East-PC | 10.20.20.10 | 255.255.255.0 | 10.20.20.1 |
| West-PC | 10.20.40.10 | 255.255.255.0 | 10.20.40.1 |

Why I ran this: without a gateway address, neither PC would know how to send traffic off its local subnet.
Result: both PCs could reach their local router interface, which set up the end-to-end ping test.

##  Verification

**East-PC → West-PC ping:**
```
C:\>ping 10.20.40.10

Pinging 10.20.40.10 with 32 bytes of data:

Request timed out.
Reply from 10.20.40.10: bytes=32 time<1ms TTL=125
Reply from 10.20.40.10: bytes=32 time<1ms TTL=125
Reply from 10.20.40.10: bytes=32 time<1ms TTL=125

Ping statistics for 10.20.40.10:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```
The single timeout was the ARP request resolving the gateway's MAC address before the first ICMP packet could go out. All three replies after that succeeded, and TTL=125 confirms the packet passed through all three router hops.

**DataCenter-Router3 routing table:**
```
     10.0.0.0/8 is variably subnetted, 8 subnets, 4 masks
C    10.20.1.0/29 is directly connected, GigabitEthernet0/2
L    10.20.1.2/32 is directly connected, GigabitEthernet0/2
C    10.20.1.20/30 is directly connected, GigabitEthernet0/0
L    10.20.1.22/32 is directly connected, GigabitEthernet0/0
C    10.20.1.32/30 is directly connected, GigabitEthernet0/1
L    10.20.1.33/32 is directly connected, GigabitEthernet0/1
O    10.20.20.0/24 [110/2] via 10.20.1.21, 00:02:48, GigabitEthernet0/0
O    10.20.40.0/24 [110/2] via 10.20.1.34, 00:02:37, GigabitEthernet0/1
```
All five networks are present, with East and West learned dynamically via OSPF as required.

**East-Router2 routing table:**
```
O    10.20.1.0/29 [110/2] via 10.20.1.22, 00:03:06, GigabitEthernet0/0
C    10.20.1.20/30 is directly connected, GigabitEthernet0/0
L    10.20.1.21/32 is directly connected, GigabitEthernet0/0
O    10.20.1.32/30 [110/2] via 10.20.1.22, 00:02:50, GigabitEthernet0/0
C    10.20.20.0/24 is directly connected, GigabitEthernet0/1
L    10.20.1.32/32 is directly connected, GigabitEthernet0/1
O    10.20.40.0/24 [110/3] via 10.20.1.22, 00:02:50, GigabitEthernet0/0
```

**West-Router4 routing table:**
```
O    10.20.1.0/29 [110/2] via 10.20.1.33, 00:03:10, GigabitEthernet0/0
O    10.20.1.20/30 [110/2] via 10.20.1.33, 00:03:10, GigabitEthernet0/0
C    10.20.1.32/30 is directly connected, GigabitEthernet0/0
L    10.20.1.34/32 is directly connected, GigabitEthernet0/0
O    10.20.20.0/24 [110/3] via 10.20.1.33, 00:03:10, GigabitEthernet0/0
C    10.20.40.0/24 is directly connected, GigabitEthernet0/1
L    10.20.40.1/32 is directly connected, GigabitEthernet0/1
```

##  Part 2: OSPF Authentication

Added MD5 authentication to every OSPF-enabled interface on all four routers, using the same key ID and key string throughout so adjacencies stay up.

**Border-Router1:**
```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Net330OSPF26
exit
end
write memory
```
Why I ran this: this is Border's only OSPF-facing interface, so it only needs the key applied once.
Result: adjacency with DataCenter-Router3 stayed up since both sides now share the same key.

**DataCenter-Router3:**
```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Net330OSPF26
exit
interface GigabitEthernet0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Net330OSPF26
exit
interface GigabitEthernet0/2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Net330OSPF26
exit
end
write memory
```
Why I ran this: DataCenter touches all three router links, so each of its three interfaces needed the same key applied.
Result: all three adjacencies (Border, East, West) remained up after authentication was enabled on both ends of each link.

**East-Router2:**
```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Net330OSPF26
exit
interface GigabitEthernet0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Net330OSPF26
exit
end
write memory
```
Why I ran this: Gi0/0 is the OSPF link to DataCenter, and Gi0/1 is also OSPF-enabled since it's part of the advertised East LAN, so both got the key for consistency.
Result: adjacency to DataCenter-Router3 stayed up with no renegotiation issues.

**West-Router4:**
```
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Net330OSPF26
exit
interface GigabitEthernet0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Net330OSPF26
exit
end
write memory
```
Why I ran this: same reasoning as East-Router2, both OSPF-enabled interfaces got the key.
Result: adjacency to DataCenter-Router3 stayed up with no renegotiation issues.

##  Reflection

- Learned that onboard router ports aren't labeled by neighbor in Packet Tracer, so `show cdp neighbors` is the fastest way to confirm cabling before assigning any addresses.
- Realized a router touching multiple subnets (DataCenter-Router3) needs one `network` statement per OSPF-enabled interface, not just one for the whole router.
- The single dropped ping before three successful replies was a good reminder that ARP resolution happens before the first ICMP packet, not a sign anything was actually broken.
- OSPF route costs increase by hop count going outward from DataCenter-Router3 ([110/2] on directly adjacent routers, [110/3] for networks two hops away), which lines up with how OSPF cost accumulates across links.
- For MD5 authentication, the key ID and key string have to match exactly on both ends of a link or the adjacency drops, so keeping one consistent key across all four routers avoided any mismatches.
