> **Date:** November 15, 2026
> **Course:** NET-330
> **Lab:** IPv6 between 2 Sites — Class Lab
> **File:** NET-330-intro-to_IPv6.pkt

This lab covers building a dual-stack-free, IPv6-only routed network in Packet Tracer linking two college sites, Champlain and Middlebury, through a shared ISP router (VTEL). The goal was dynamic route propagation over RIPng and a successful end-to-end ping between a host at each site, with addressing assigned via SLAAC on the hosts and a mix of manual and autoconfigured addressing on the routers.


## Topology

VTEL-R sits in the middle as the ISP, connecting out to CC-R (Champlain) and MC-R (Middlebury) over a shared hub segment. Each site router then connects down to its own switch and host.

```
                      VTEL-R
                (1800:2200:185::/64)
                   /            \
                Fa0/0          Fa0/0
                 /                \
              CC-R                MC-R
      (2620:E4:C000::/64)   (2001:1890:139D::/64)
             Fa0/1                Fa0/1
               |                    |
        Champlain Switch      Middlebury SW
               |                    |
        Champlain Host        Middlebury Host
```

## Addressing Table

| Device | Interface | Role | IPv6 Address |
|---|---|---|---|
| CC-R | Fa0/1 | Champlain LAN gateway | 2620:E4:C000::1/64 |
| CC-R | Fa0/0 | Link to VTEL-R | autoconfig (SLAAC) |
| MC-R | Fa0/1 | Middlebury LAN gateway | 2001:1890:139D::1/64 |
| MC-R | Fa0/0 | Link to VTEL-R | autoconfig (SLAAC) |
| VTEL-R | Fa0/0 | ISP hub link | 1800:2200:185::/64 eui-64 |
| Champlain Host | FastEthernet0 | Champlain LAN | SLAAC |
| Middlebury Host | FastEthernet0 | Middlebury LAN | SLAAC |

## Configuration Steps

**CC-R:**
```
enable
configure terminal
interface fastEthernet0/1
 ipv6 address 2620:E4:C000::1/64
 no shutdown
 ipv6 rip process1 enable
 exit
ipv6 unicast-routing
interface fastEthernet0/0
 ipv6 address autoconfig
 no shutdown
 ipv6 rip process1 enable
 exit
end
write memory
```
Why I ran this: assigns the Champlain LAN gateway address on Fa0/1, enables IPv6 routing globally, and lets Fa0/0 pick up its ISP-side address automatically once VTEL-R is advertising the shared prefix. RIP is enabled on both interfaces so Champlain's network gets advertised and Middlebury's gets learned.
Result: Fa0/1 came up with 2620:E4:C000::1/64 as a connected network; Fa0/0 autoconfigured onto the 1800:2200:185::/64 segment.

**MC-R:**
```
enable
configure terminal
interface fastEthernet0/1
 ipv6 address 2001:1890:139D::1/64
 no shutdown
 ipv6 rip process1 enable
 exit
ipv6 unicast-routing
interface fastEthernet0/0
 ipv6 address autoconfig
 no shutdown
 ipv6 rip process1 enable
 exit
end
write memory
```
Why I ran this: same pattern as CC-R, mirrored for the Middlebury side.
Result: Fa0/1 came up with 2001:1890:139D::1/64 as a connected network; Fa0/0 autoconfigured onto the ISP segment.

**VTEL-R:**
```
enable
configure terminal
ipv6 unicast-routing
interface fastEthernet0/0
 ipv6 address 1800:2200:185::/64 eui-64
 no shutdown
 ipv6 rip process1 enable
 exit
end
write memory
```
Why I ran this: VTEL-R needed to be addressed and advertising on the shared segment before CC-R and MC-R's `ipv6 address autoconfig` could pick anything up, since SLAAC depends on a Router Advertisement already being sent on that link.
Result: Fa0/0 came up as 1800:2200:185::2d0:ffff:fe07:bd01/64, and began forwarding RIPng updates between Champlain and Middlebury.

**Champlain Host / Middlebury Host (Desktop → IP Configuration):**
Set IPv6 Configuration to **Automatic** on each host's FastEthernet0 interface.

Why I ran this: lets each host pick up its site's prefix and default gateway via SLAAC from its local router, instead of static addressing.
Result: Champlain Host received an address in 2620:E4:C000::/64 with gateway FE80::201:C7FF:FE71:8E02; Middlebury Host received an address in 2001:1890:139D::/64 with gateway FE80::20A:41FF:FED8:7C02.

## Testing and Verification

**CC-R routing table:**
```
CC-R#show ipv6 route
IPv6 Routing Table - 5 entries
R  1800:2200:185::/64 [120/2]
     via FE80::2D0:FFFF:FE07:BD01, FastEthernet0/0
R  2001:1890:139D::/64 [120/2]
     via FE80::20A:41FF:FED8:7C01, FastEthernet0/0
C  2620:E4:C000::/64 [0/0]
     via ::, FastEthernet0/1
L  2620:E4:C000::1/128 [0/0]
     via ::, FastEthernet0/1
L  FF00::/8 [0/0]
     via ::, Null0
```

**MC-R routing table:**
```
MC-R#show ipv6 route
IPv6 Routing Table - 5 entries
R  1800:2200:185::/64 [120/2]
     via FE80::2D0:FFFF:FE07:BD01, FastEthernet0/0
C  2001:1890:139D::/64 [0/0]
     via ::, FastEthernet0/1
L  2001:1890:139D::1/128 [0/0]
     via ::, FastEthernet0/1
R  2620:E4:C000::/64 [120/2]
     via FE80::201:C7FF:FE71:8E01, FastEthernet0/0
L  FF00::/8 [0/0]
     via ::, Null0
```

**VTEL-R routing table:**
```
VTEL-R#show ipv6 route
IPv6 Routing Table - 5 entries
C  1800:2200:185::/64 [0/0]
     via ::, FastEthernet0/0
L  1800:2200:185:0:2D0:FFFF:FE07:BD01/128 [0/0]
     via ::, FastEthernet0/0
R  2001:1890:139D::/64 [120/2]
     via FE80::20A:41FF:FED8:7C01, FastEthernet0/0
R  2620:E4:C000::/64 [120/2]
     via FE80::201:C7FF:FE71:8E01, FastEthernet0/0
L  FF00::/8 [0/0]
     via ::, Null0
```

**Champlain Host → Middlebury Host ping:**
```
C:\>ping 2001:1890:139D::1

Pinging 2001:1890:139D::1 with 32 bytes of data:

Reply from 2001:1890:139D::1: bytes=32 time<1ms TTL=254
Reply from 2001:1890:139D::1: bytes=32 time<1ms TTL=254
Reply from 2001:1890:139D::1: bytes=32 time<1ms TTL=254
Reply from 2001:1890:139D::1: bytes=32 time=5ms TTL=254

Ping statistics for 2001:1890:139D::1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

All three routers show the other two networks via RIP alongside their own connected network, and the cross-site ping succeeded end to end.

## Reflection

- `ipv6 address autoconfig` on a router interface depends entirely on a neighboring router already sending Router Advertisements on that link, so VTEL-R had to be configured and brought up before CC-R and MC-R's ISP-side interfaces could pick up an address.
- RIPng is enabled per interface with `ipv6 rip <name> enable`, not with a single global network statement like IPv4 RIP — every IPv6-enabled interface that should participate needs the command run on it individually.
- `show ipv6 route` only lists a network as connected (`C`) once the interface genuinely has a working global unicast address and is up/up — a router can still be reachable at its link-local address without that network being usable for routing.
- EUI-64 and SLAAC-derived addresses are predictable from the interface's MAC address, which made it possible to confirm which next-hop address belonged to which router when reading the routing tables.
