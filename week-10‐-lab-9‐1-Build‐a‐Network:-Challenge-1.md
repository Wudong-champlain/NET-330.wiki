> **Date:** November 2, 2026
> **Course:** NET-330
> **Lab:** Build a Network Challenge 1: Foster 202 Co.

## Topology

BTV-Router and MTL-Router connect to each other over a point-to-point serial link. On the BTV side, BTV-Router connects down to a 3550 multilayer switch, which routes between two VLANs: Users and Data Center. On the MTL side, MTL-Router connects to a plain Layer 2 switch with one laptop attached. BTV-Router also has a separate link to Vermont-ISP, which is part of a later lab and was left unconfigured here.

```
      BTV-Router ======= Serial0/1/0 ======= MTL-Router
          |            172.16.0.0/30               |
   FastEthernet0/0                          FastEthernet0/0
   172.16.10.1 (VLAN 10)                    172.16.20.1
          |                                          |
BTV-Dist-MultiLayerSwitch                    MTL-2950-Switch
  (routes VLAN 5 / VLAN 6)                  (Layer 2 only)
      /            \                                 |
 Fa0/2: VLAN 5   Fa0/3: VLAN 6                 Montreal Laptop
172.16.5.0/24   172.16.6.0/24                   172.16.20.2
     |                |
User-Laptop    DataCenter-Station
172.16.5.2        172.16.6.2
```

##  Addressing Table

| Network | Address | Mask | Gateway Device | Gateway IP |
|---|---|---|---|---|
| BTV-MTL Link | 172.16.0.0/30 | 255.255.255.252 | BTV-Router / MTL-Router | 172.16.0.1 / 172.16.0.2 |
| BTV Core (VLAN 10) | 172.16.10.0/24 | 255.255.255.0 | BTV-Router | 172.16.10.1 |
| BTV Users (VLAN 5) | 172.16.5.0/24 | 255.255.255.0 | BTV-Dist-MultiLayerSwitch | 172.16.5.1 |
| BTV Data Center (VLAN 6) | 172.16.6.0/24 | 255.255.255.0 | BTV-Dist-MultiLayerSwitch | 172.16.6.1 |
| MTL Net | 172.16.20.0/24 | 255.255.255.0 | MTL-Router | 172.16.20.1 |

| Device | Interface | IP Address | Mask |
|---|---|---|---|
| BTV-Router | Serial0/1/0 | 172.16.0.1 | 255.255.255.252 |
| BTV-Router | FastEthernet0/0 | 172.16.10.1 | 255.255.255.0 |
| MTL-Router | Serial0/1/0 | 172.16.0.2 | 255.255.255.252 |
| MTL-Router | FastEthernet0/0 | 172.16.20.1 | 255.255.255.0 |
| BTV-Dist-MultiLayerSwitch | VLAN 10 (SVI) | 172.16.10.2 | 255.255.255.0 |
| BTV-Dist-MultiLayerSwitch | VLAN 5 (SVI) | 172.16.5.1 | 255.255.255.0 |
| BTV-Dist-MultiLayerSwitch | VLAN 6 (SVI) | 172.16.6.1 | 255.255.255.0 |
| User-Laptop | NIC | 172.16.5.2 | 255.255.255.0 |
| DataCenter-Station | NIC | 172.16.6.2 | 255.255.255.0 |
| Montreal Laptop | NIC | 172.16.20.2 | 255.255.255.0 |

## Port Mapping

The starter file didn't label which physical port connects to what, so every link here was confirmed with `show cdp neighbors detail` (for router/switch links) or by clicking the cable directly in the Packet Tracer topology view (for the laptop links, since PCs don't run CDP).

| Link | Device A / Port | Device B / Port | Confirmed via |
|---|---|---|---|
| BTV-Router to MTL-Router | BTV-Router Serial0/1/0 | MTL-Router Serial0/1/0 | `show ip interface brief` |
| BTV-Router to BTV-Dist-MultiLayerSwitch | BTV-Router FastEthernet0/0 | Switch FastEthernet0/1 | `show cdp neighbors detail` |
| BTV-Router to Vermont-ISP | BTV-Router FastEthernet0/1 | Vermont-ISP (out of scope, not configured) | `show cdp neighbors detail` |
| MTL-Router to MTL-2950-Switch | MTL-Router FastEthernet0/0 | Switch FastEthernet0/1 | `show cdp neighbors detail` |
| Switch to User-Laptop | FastEthernet0/2 | User-Laptop NIC | Clicked the cable in topology view |
| Switch to DataCenter-Station | FastEthernet0/3 | DataCenter-Station NIC | Clicked the cable in topology view (first assumed Fa0/4, corrected after checking) |
| MTL-2950-Switch to Montreal Laptop | FastEthernet0/1 | Montreal Laptop NIC | Layer 2 pass-through, no config needed |

## Troubleshooting

**Problem:** Typed placeholder interface names like `interface [Serial-to-MTL]` straight from planning notes, including the brackets.

**Fix:** The brackets were meant to be replaced with the real interface name, not typed literally. Once the real names (`Serial0/1/0`, `FastEthernet0/0`) were confirmed with `show ip interface brief` and `show cdp neighbors detail`, the same commands worked.

**Problem:** `ping` command rejected with `Invalid input detected`.

**Fix:** The prompt was still `BTV-Router(config-if)#`, meaning the session was inside interface configuration mode. `ping` only works from privileged EXEC (`Router#`). Ran `exit` twice to back out of interface config and global config before pinging.

**Problem:** Every OSPF command on the switch rejected with `Invalid input detected`, including `configure terminal` itself.

**Fix:** The prompt was `BTV-Dist-MultiLayerSwitch>` with a `>`, meaning the session was still in user EXEC mode and had never run `enable`. Running `enable` first dropped into privileged EXEC (`#`), and `configure terminal` worked from there.

**Problem:** DataCenter-Station was assumed to be on FastEthernet0/4 based on earlier switch config history, but `switchport access vlan 6` on that port didn't match the actual cable.

**Fix:** Clicked the DataCenter-Station cable directly in the topology view and found it actually lands on FastEthernet0/3. Reconfigured Fa0/3 with the VLAN 6 access settings instead. Fa0/4 was left with a harmless, unused VLAN 6 assignment since nothing is plugged into it.

**Problem:** Typed the lab sheet's submission checklist text ("Screenshot of 'sh ip route' on BTV-Router") directly into the CLI, which was rejected as `Invalid input`.

**Fix:** That text was describing what screenshot to take for the assignment, not a command. The actual commands are just `show ip route` and `ping <ip>`.

## Configuration Steps

### BTV-Router: Interface Addressing

```text
enable
configure terminal
hostname BTV-Router
interface Serial0/1/0
ip address 172.16.0.1 255.255.255.252
clock rate 64000
no shutdown
exit
interface FastEthernet0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
exit
exit
write memory
```

**Why I ran this:** Addresses the two interfaces BTV-Router actually needs for this lab: the serial link to MTL-Router and the Fast Ethernet link down to the 3550 switch. `clock rate 64000` is only needed because BTV-Router's end of the serial cable is the DCE side; the DTE side (MTL-Router) doesn't set a clock rate.

**Result:** Both interfaces came up (`up/up`). Confirmed with `show ip interface brief`.

### MTL-Router: Interface Addressing

```text
enable
configure terminal
hostname MTL-Router
interface Serial0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown
exit
interface FastEthernet0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
exit
exit
write memory
```

**Why I ran this:** Addresses MTL-Router's two interfaces: the serial link back to BTV-Router (DTE side, no clock rate needed) and the Fast Ethernet link to the MTL switch.

**Result:** `ping 172.16.0.1` from MTL-Router succeeded, confirming the WAN link was up before moving on.

### BTV-Dist-MultiLayerSwitch: VLANs and SVIs

```text
enable
configure terminal
hostname BTV-Dist-MultiLayerSwitch
ip routing
vlan 5
name Users
exit
vlan 6
name DataCenter
exit
vlan 10
name Core
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
no shutdown
exit
interface Vlan10
ip address 172.16.10.2 255.255.255.0
no shutdown
exit
interface Vlan5
ip address 172.16.5.1 255.255.255.0
no shutdown
exit
interface Vlan6
ip address 172.16.6.1 255.255.255.0
no shutdown
exit
write memory
```

**Why I ran this:** `ip routing` turns the 3550 into a Layer 3 device so the VLAN interfaces (SVIs) can route between VLANs. On a multilayer switch the IP address goes on the VLAN interface, not the physical port. Fa0/1 is the access port facing BTV-Router, so it goes into VLAN 10 to match that link.

**Result:** `ping 172.16.10.1` from the switch succeeded, confirming the router-to-switch link was up.

### BTV-Dist-MultiLayerSwitch: Laptop-Facing Ports

```text
enable
configure terminal
interface FastEthernet0/2
switchport mode access
switchport access vlan 5
no shutdown
exit
interface FastEthernet0/3
switchport mode access
switchport access vlan 6
no shutdown
exit
exit
write memory
```

**Why I ran this:** Fa0/2 goes to User-Laptop, so it's assigned to VLAN 5. Fa0/3 goes to DataCenter-Station, so it's assigned to VLAN 6. These ports were confirmed by clicking each cable in the topology view rather than assumed from the diagram.

**Result:** Both ports came up and matched their laptop's intended VLAN.

### User-Laptop, DataCenter-Station, Montreal Laptop: IP Configuration

No CLI involved. On each laptop: **Desktop tab > IP Configuration > Static**, then entered:

| Laptop | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| User-Laptop | 172.16.5.2 | 255.255.255.0 | 172.16.5.1 |
| DataCenter-Station | 172.16.6.2 | 255.255.255.0 | 172.16.6.1 |
| Montreal Laptop | 172.16.20.2 | 255.255.255.0 | 172.16.20.1 |

**Why I did this:** Each laptop needs an address inside its VLAN's subnet and a gateway pointing at the matching SVI (or MTL-Router, for Montreal Laptop).

**Result:** Each laptop successfully pinged its own gateway before any routing was configured.

### MTL-2950-Switch

No configuration needed. It's a Layer 2 switch passing traffic between MTL-Router and Montreal Laptop in the default VLAN.

### BTV-Router: OSPF

```text
enable
configure terminal
router ospf 1
network 172.16.0.0 0.0.0.3 area 0
network 172.16.10.0 0.0.0.255 area 0
exit
exit
write memory
```

**Why I ran this:** Advertises BTV-Router's two directly connected networks into OSPF area 0 so MTL-Router learns the BTV Core/Users/DataCenter networks dynamically, and BTV learns MTL's.

**Result:** OSPF neighbor formed with MTL-Router.

### BTV-Dist-MultiLayerSwitch: OSPF

```text
enable
configure terminal
router ospf 1
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
exit
exit
write memory
```

**Why I ran this:** Advertises the Users, Data Center, and Core networks so BTV-Router (and from there, MTL-Router) learns routes to both laptop subnets.

**Result:** OSPF neighbor formed with BTV-Router.

### MTL-Router: OSPF

```text
enable
configure terminal
router ospf 1
network 172.16.0.0 0.0.0.3 area 0
network 172.16.20.0 0.0.0.255 area 0
exit
exit
write memory
```

**Why I ran this:** Advertises the WAN link and the MTL network so BTV-side devices learn a route to Montreal Laptop's subnet.

**Result:** OSPF neighbor formed with BTV-Router.

## Verification

- `show ip ospf neighbor` on all three OSPF-speaking devices (BTV-Router, BTV-Dist-MultiLayerSwitch, MTL-Router) showed the expected neighbor(s) in `FULL` state.
- `show ip route` on BTV-Router listed the MTL network (172.16.20.0/24) as an OSPF-learned (`O`) route.
- `show ip route` on MTL-Router listed the BTV Core, Users, and Data Center networks (172.16.10.0/24, 172.16.5.0/24, 172.16.6.0/24) as OSPF-learned (`O`) routes.
- Ping succeeded between User-Laptop, DataCenter-Station, and Montreal Laptop in every direction, with no static routes configured anywhere.

## Reflection

- Most of the errors in this lab traced back to not checking the router prompt before running a command. `>` means user EXEC, `#` means privileged EXEC, and anything in parentheses means still inside some config mode. Getting in the habit of reading the prompt first would have avoided several rounds of `Invalid input detected`.
- Placeholder text in planning notes (like a bracketed interface name) needs to be swapped out for the real value, never typed as-is.
- Confirming physical ports with `show cdp neighbors detail` or by clicking the cable in the topology view is more reliable than assuming from a diagram or from earlier config history.
- Assignment instructions describing what to screenshot are not the same as commands to run. Worth reading a line twice before pasting it into a CLI.