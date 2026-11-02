> **Date:** November 2, 2026
> **Course:** NET-330
> **Lab:** Build a Network Challenge 2: BGP
> **File:** Build-a-Net-with-BGP-Starter-F17-Update.pkt

##  Topology

Vermont-ISP sits between the open internet and Foster 202 Co., peering with Pacific-ISP on one side and BTV-Router on the other. Pacific-ISP is the hub for the two external companies, peering with Partner Co over Fast Ethernet and with Customer Co over a serial link. Foster 202's internal OSPF domain from Challenge 1 (BTV-Router, BTV-Dist-MultiLayerSwitch, MTL-Router) is unchanged; BGP only touches BTV-Router.

```
Partner Co ---- Pacific-ISP ---- Vermont-ISP ---- BTV-Router ---- (Foster 202 OSPF domain)
(AS 34908)   /  (AS 2054)        (AS 1010)        (AS 3033)
            Customer Co
            (AS 5132)
```

##  Addressing Table

| Device | Interface | IP Address | Subnet Mask | Connects To |
|---|---|---|---|---|
| Vermont-ISP | FastEthernet0/0 | 192.168.1.1 | 255.255.255.252 | Pacific-ISP |
| Vermont-ISP | FastEthernet0/1 | 192.168.2.1 | 255.255.255.252 | BTV-Router |
| BTV-Router | FastEthernet0/1 | 192.168.2.2 | 255.255.255.252 | Vermont-ISP |
| Pacific-ISP | FastEthernet0/0 | 192.168.1.2 | 255.255.255.252 | Vermont-ISP |
| Pacific-ISP | FastEthernet0/1 | 192.168.3.1 | 255.255.255.252 | Partner Co |
| Pacific-ISP | Serial0/1/0 | 192.168.4.1 | 255.255.255.252 | Customer Co |
| Partner Co | FastEthernet0/0 | 192.168.3.2 | 255.255.255.252 | Pacific-ISP |
| Partner Co | FastEthernet0/1 | 10.15.6.1 | 255.255.255.0 | Partner Switch (gateway) |
| Partner PC | NIC | 10.15.6.2 | 255.255.255.0 | Partner Switch |
| Customer Co | Serial0/1/0 | 192.168.4.2 | 255.255.255.252 | Pacific-ISP |
| Customer Co | FastEthernet0/0 | 10.200.24.1 | 255.255.255.0 | Customer Switch (gateway) |
| Customer PC | NIC | 10.200.24.2 | 255.255.255.0 | Customer Switch |

##  AS and Peering Table

| AS Number | Owner | Networks Advertised into BGP |
|---|---|---|
| 1010 | Vermont-ISP | 192.168.1.0/30, 192.168.2.0/30 |
| 2054 | Pacific-ISP | 192.168.3.0/30, 192.168.4.0/30 |
| 3033 | Foster 202 Co. (BTV-Router) | All Foster 202 OSPF routes, via redistribution |
| 34908 | Partner Co | 10.15.6.0/24 |
| 5132 | Customer Co | 10.200.24.0/24 |

| eBGP Peering | Neighbor IP A | Neighbor IP B |
|---|---|---|
| BTV-Router (AS 3033) to Vermont-ISP (AS 1010) | 192.168.2.2 | 192.168.2.1 |
| Vermont-ISP (AS 1010) to Pacific-ISP (AS 2054) | 192.168.1.1 | 192.168.1.2 |
| Pacific-ISP (AS 2054) to Partner Co (AS 34908) | 192.168.3.1 | 192.168.3.2 |
| Pacific-ISP (AS 2054) to Customer Co (AS 5132) | 192.168.4.1 | 192.168.4.2 |

##  Troubleshooting

**Problem:** The starter file didn't label which physical interface on Vermont-ISP, Pacific-ISP, Partner Co, or Customer Co connected to which neighbor.

**Fix:** Ran `show cdp neighbors detail` on each new router. Every neighbor's IP address showed up directly in the CDP output, which confirmed the full interface map against the diagram before any addressing commands were run.

**Problem:** Needed to know whether the new Pacific-ISP to Customer Co serial link required a manually set clock rate.

**Fix:** Ran `show controllers serial0/1/0` on both ends. One side reported `DCE V.35, clock rate 2000000` (already preconfigured in the starter file) and the other reported `DTE V.35 TX and RX clocks detected`. Since the DCE side already had a working clock rate, no `clock rate` command was needed on either router.

##  Configuration Steps

### BTV-Router: New Interface, Default Route, BGP

```text
enable
configure terminal
interface FastEthernet0/1
ip address 192.168.2.2 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
default-information originate
exit
router bgp 3033
neighbor 192.168.2.1 remote-as 1010
redistribute ospf 1
exit
exit
write memory
```

**Why I ran this:** This builds on the Challenge 1 config without changing it. The static default route sends anything BTV-Router doesn't have a specific route for out to Vermont-ISP. `default-information originate` pushes that default route into OSPF so MTL-Router and the BTV switch also learn to send unknown traffic this way. `redistribute ospf 1` takes BTV-Router's OSPF-learned routes and injects them into BGP so the external network can reach them.

**Result:** BGP neighbor relationship with Vermont-ISP came up once Vermont-ISP's side was configured.

### Vermont-ISP

```text
enable
configure terminal
hostname Vermont-ISP
interface FastEthernet0/0
ip address 192.168.1.1 255.255.255.252
no shutdown
exit
interface FastEthernet0/1
ip address 192.168.2.1 255.255.255.252
no shutdown
exit
router bgp 1010
neighbor 192.168.1.2 remote-as 2054
neighbor 192.168.2.2 remote-as 3033
network 192.168.1.0 mask 255.255.255.252
network 192.168.2.0 mask 255.255.255.252
exit
exit
write memory
```

**Why I ran this:** Addresses both of Vermont-ISP's links and starts BGP with peers toward both Pacific-ISP and BTV-Router. The two `network` statements advertise Vermont-ISP's own directly connected subnets into BGP.

**Result:** `ping 192.168.2.1` from BTV-Router succeeded, confirming the link to Vermont-ISP.

### Pacific-ISP

```text
enable
configure terminal
hostname Pacific-ISP
interface FastEthernet0/0
ip address 192.168.1.2 255.255.255.252
no shutdown
exit
interface FastEthernet0/1
ip address 192.168.3.1 255.255.255.252
no shutdown
exit
interface Serial0/1/0
ip address 192.168.4.1 255.255.255.252
no shutdown
exit
router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132
network 192.168.3.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
exit
exit
write memory
```

**Why I ran this:** Pacific-ISP sits in the middle of the topology with three neighbors, so it needed all three interfaces addressed and three BGP neighbor statements. No `clock rate` command was needed since the serial interface's DCE clocking was already preconfigured in the starter file.

**Result:** `ping 192.168.1.2` from Vermont-ISP succeeded.

### Partner Co

```text
enable
configure terminal
hostname Partner-Co
interface FastEthernet0/0
ip address 192.168.3.2 255.255.255.252
no shutdown
exit
interface FastEthernet0/1
ip address 10.15.6.1 255.255.255.0
no shutdown
exit
router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 10.15.6.0 mask 255.255.255.0
exit
exit
write memory
```

**Why I ran this:** Addresses Partner Co's link to Pacific-ISP and its own LAN, then peers with Pacific-ISP over BGP and advertises its LAN network so the rest of the network can route back to Partner PC.

**Result:** `ping 192.168.3.1` from Partner Co succeeded.

### Partner Switch and Partner PC

No CLI configuration on Partner Switch; it's Layer 2 only, same as the MTL switch. On Partner PC, **Desktop tab > IP Configuration > Static**:

| Field | Value |
|---|---|
| IP Address | 10.15.6.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.15.6.1 |

**Why I did this:** Gives Partner PC an address inside its own LAN with a gateway pointing at Partner Co's router.

**Result:** Partner PC successfully pinged its gateway, 10.15.6.1.

### Customer Co

```text
enable
configure terminal
hostname Customer-Co
interface Serial0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown
exit
interface FastEthernet0/0
ip address 10.200.24.1 255.255.255.0
no shutdown
exit
router bgp 5132
neighbor 192.168.4.1 remote-as 2054
network 10.200.24.0 mask 255.255.255.0
exit
exit
write memory
```

**Why I ran this:** Same pattern as Partner Co: address both interfaces, peer with Pacific-ISP, advertise the LAN network.

**Result:** `ping 192.168.4.1` from Customer Co succeeded.

### Customer Switch and Customer PC

No CLI configuration on Customer Switch. On Customer PC, **Desktop tab > IP Configuration > Static**:

| Field | Value |
|---|---|
| IP Address | 10.200.24.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.200.24.1 |

**Why I did this:** Gives Customer PC an address inside its own LAN with a gateway pointing at Customer Co's router.

**Result:** Customer PC successfully pinged its gateway, 10.200.24.1.

## Verification

- `show ip bgp summary` on BTV-Router, Vermont-ISP, Pacific-ISP, Partner Co, and Customer Co showed every neighbor in `Established` state.
- `show ip route` on Pacific-ISP and Vermont-ISP showed BGP-learned (`B`) routes to the Foster 202 networks (172.16.5.0/24, 172.16.6.0/24, 172.16.20.0/24), learned through BTV-Router's redistributed OSPF routes.
- `show ip route` on BTV-Router showed a BGP-learned default route and specific routes to the Partner and Customer LAN networks.
- `ping 172.16.6.2` from Customer PC succeeded, confirming the full path: Customer PC through Customer Co, Pacific-ISP, Vermont-ISP, BTV-Router, and into the Foster 202 OSPF domain to Data-Center Station.

## Reflection

- `redistribute ospf 1` only pulls in routes that show as OSPF-learned in the local routing table, not routes that are directly connected on that same router. On BTV-Router this meant the Users, Data Center, and MTL networks got redistributed, since those are learned from the switch and MTL-Router, while BTV-Router's own directly connected links stayed out of BGP, which matched what the lab actually needed.
- `default-information originate` was the piece that let the rest of Foster 202's OSPF domain (not just BTV-Router) know how to reach the internet, without adding static routes anywhere except the one on BTV-Router.
- Checking `show controllers` before assuming a clock rate was needed saved a step. The starter file already had it preconfigured, so adding one manually would have been unnecessary.
- Confirming every new router's interfaces with CDP before addressing anything avoided misconfiguring a port that was actually facing a different neighbor than expected.
