> **Course:** NET-330
> **Lab:** Lab 4-1, Small Enterprise Class Lab
> **Topics:** VLAN trunking, 802.1Q encapsulation, inter-VLAN routing, static routing between multilayer switches

This lab builds a small three-site enterprise network in Packet Tracer. Each site (West, Center, East) has a 3560-24PS multilayer switch acting as the distribution/routing layer, two 2960-24TT edge switches, and two PCs (a Clinic PC and an Admin PC). The three MLS switches are linked together over a backbone VLAN so that a PC on one site can reach a PC on another site across the whole network.

---

##  Topology, Addressing, and Cabling Plan

**Cabling plan:**

| Switch | Port | Connects to | Cable Type |
|---|---|---|---|
| West | GigabitEthernet0/2 | NWW GigabitEthernet0/1 (trunk) | Crossover |
| West | FastEthernet0/1 | SWW FastEthernet0/1 (trunk) | Crossover |
| West | GigabitEthernet0/1 | Center GigabitEthernet0/1 (backbone trunk) | Crossover |
| Center | FastEthernet0/1 | NCW FastEthernet0/1 (trunk) | Crossover |
| Center | FastEthernet0/2 | SCW FastEthernet0/1 (trunk) | Crossover |
| Center | GigabitEthernet0/2 | East GigabitEthernet0/1 (backbone trunk) | Crossover |
| East | GigabitEthernet0/2 | NEW GigabitEthernet0/1 (trunk) | Crossover |
| East | FastEthernet0/1 | SEW FastEthernet0/1 (trunk) | Crossover |
| NWW | FastEthernet0/1 | WC pc (access, VLAN 100) | Straight-through |
| SWW | FastEthernet0/2 | WA pc (access, VLAN 110) | Straight-through |
| NCW | FastEthernet0/2 | CC pc (access, VLAN 200) | Straight-through |
| SCW | FastEthernet0/2 | CA pc (access, VLAN 210) | Straight-through |
| NEW | FastEthernet0/1 | EC pc (access, VLAN 300) | Straight-through |
| SEW | FastEthernet0/2 | EA pc (access, VLAN 310) | Straight-through |

**Backbone addressing (VLAN 50, 192.168.50.0/24):**

| MLS | SVI Address |
|---|---|
| West | 192.168.50.1 |
| Center | 192.168.50.2 |
| East | 192.168.50.3 |

**PC addressing:**

| PC | IP | Mask | Gateway |
|---|---|---|---|
| WC pc | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| WA pc | 192.168.11.10 | 255.255.255.0 | 192.168.11.1 |
| CC pc | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| CA pc | 192.168.21.10 | 255.255.255.0 | 192.168.21.1 |
| EC pc | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| EA pc | 192.168.31.10 | 255.255.255.0 | 192.168.31.1 |

<img width="750" height="381" alt="image" src="https://github.com/user-attachments/assets/0c501cb5-dae4-4ede-b5e9-65e4f2815660" />
<img width="2112" height="609" alt="image" src="https://github.com/user-attachments/assets/ca2ee469-ac32-413d-9ac3-a7ebb7453b3e" />


---

##  Configuring West

**West, hostname and routing:**
```
enable
configure terminal
hostname West
ip routing
```
**Why I ran this:** Sets the switch's name so it is identifiable in the topology and turns on Layer 3 routing, which the 3560 needs before it can route between VLANs or use static routes.

**Result:** Prompt changes to `West(config)#`, confirming the hostname took effect.

**West, create VLANs:**
```
vlan 100
 name West-Clinic
 exit
vlan 110
 name West-Admin
 exit
vlan 50
 name Backbone
 exit
```
**Why I ran this:** Defines the local VLANs West needs, its own Clinic and Admin VLANs plus the shared Backbone VLAN used to reach Center and East.

**Result:** `show vlan brief` lists VLANs 50, 100, and 110 with their names.

**West, configure SVIs (VLAN interfaces):**
```
interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
 exit

interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
 exit
```
**Why I ran this:** Each VLAN needs a virtual interface (SVI) with an IP address to act as the default gateway for that VLAN, and the Backbone SVI is what lets West route traffic to the other two sites.

**Result:** `show ip interface brief` shows Vlan100, Vlan110, and Vlan50 as up/up with the correct addresses.

**West, configure trunk ports:**
```
interface gigabitEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit

interface gigabitEthernet 0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit

interface fastEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit
```
**Why I ran this:** These three ports carry traffic to Center (backbone), NWW, and SWW. On the 3560, the encapsulation has to be set explicitly to dot1q before the port will actually go into trunk mode.

**Result:** `show interfaces trunk` lists Gi0/1, Gi0/2, and Fa0/1 as trunking, encapsulation 802.1q.

**West, static routes:**
```
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
ip route 192.168.30.0 255.255.255.0 192.168.50.2
ip route 192.168.31.0 255.255.255.0 192.168.50.2
```
**Why I ran this:** West has no direct link to East, so all traffic to Center's and East's subnets has to be routed through Center first.

**Result:** `show ip route` lists all four networks as static (S) routes via 192.168.50.2.

**West, save configuration:**
```
end
copy running-config startup-config
```
**Why I ran this:** Configuration changes are only in running memory until saved. Saving makes sure the config survives a reboot.

**Result:** `[OK]` message confirms the save.

<img width="626" height="502" alt="image" src="https://github.com/user-attachments/assets/0c1280ac-d355-4de2-a897-f9f1714bdf57" />

---

##  Configuring Center

**Center, hostname and routing:**
```
enable
configure terminal
hostname Center
ip routing
```
**Why I ran this:** Same reasoning as West, name the switch and enable Layer 3 routing.

**Result:** Prompt changes to `Center(config)#`.

**Center, create VLANs:**
```
vlan 200
 name Center-Clinic
 exit
vlan 210
 name Center-Admin
 exit
vlan 50
 name Backbone
 exit
```
**Why I ran this:** Center needs its own local VLANs plus the shared Backbone VLAN, since Center sits in the middle of the West-East link and has to pass Backbone traffic through.

**Result:** `show vlan brief` lists VLANs 50, 200, and 210.

**Center, configure SVIs:**
```
interface vlan 200
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit

interface vlan 210
 ip address 192.168.21.1 255.255.255.0
 no shutdown
 exit

interface vlan 50
 ip address 192.168.50.2 255.255.255.0
 no shutdown
 exit
```
**Why I ran this:** Gives Center's own VLANs a gateway, and gives Center a Backbone address so West and East have something to route through.

**Result:** `show ip interface brief` shows Vlan200, Vlan210, and Vlan50 up/up.

**Center, configure trunk ports:**
```
interface gigabitEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit

interface gigabitEthernet 0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit

interface fastEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit

interface fastEthernet 0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit
```
**Why I ran this:** Center has four trunk links total, one to West, one to East, and one each to NCW and SCW. All four need the encapsulation set before trunk mode works.

**Result:** `show interfaces trunk` lists all four ports as trunking.

**Center, static routes:**
```
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
```
**Why I ran this:** Center can reach West directly and East directly, so it just needs one route per remote network pointing at whichever backbone IP is on that side.

**Result:** `show ip route` lists West's networks via 192.168.50.1 and East's networks via 192.168.50.3.

**Center, save configuration:**
```
end
copy running-config startup-config
```
**Why I ran this:** Save the running config so it survives a reboot.

**Result:** `[OK]` message confirms the save.

<img width="630" height="509" alt="image" src="https://github.com/user-attachments/assets/5c2312db-f02c-4b50-ac98-56888248ccce" />

---

##  Configuring East

**East, hostname and routing:**
```
enable
configure terminal
hostname East
ip routing
```
**Why I ran this:** Same as the other two, name the switch and enable routing.

**Result:** Prompt changes to `East(config)#`.

**East, create VLANs:**
```
vlan 300
 name East-Clinic
 exit
vlan 310
 name East-Admin
 exit
vlan 50
 name Backbone
 exit
```
**Why I ran this:** East needs its own local VLANs plus the Backbone VLAN to link back to Center.

**Result:** `show vlan brief` lists VLANs 50, 300, and 310.

**East, configure SVIs:**
```
interface vlan 300
 ip address 192.168.30.1 255.255.255.0
 no shutdown
 exit

interface vlan 310
 ip address 192.168.31.1 255.255.255.0
 no shutdown
 exit

interface vlan 50
 ip address 192.168.50.3 255.255.255.0
 no shutdown
 exit
```
**Why I ran this:** Gateways for East's own VLANs, plus the Backbone address so the other two sites can route to East.

**Result:** `show ip interface brief` shows Vlan300, Vlan310, and Vlan50 up/up.

**East, configure trunk ports:**
```
interface gigabitEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit

interface gigabitEthernet 0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit

interface fastEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit
```
**Why I ran this:** These three ports carry traffic to Center (backbone), NEW, and SEW.

**Result:** `show interfaces trunk` lists Gi0/1, Gi0/2, and Fa0/1 as trunking.

**East, static routes:**
```
ip route 192.168.10.0 255.255.255.0 192.168.50.2
ip route 192.168.11.0 255.255.255.0 192.168.50.2
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
```
**Why I ran this:** East has no direct link to West, so like West did in reverse, everything not local gets routed through Center.

**Result:** `show ip route` lists all four networks as static routes via 192.168.50.2.

**East, save configuration:**
```
end
copy running-config startup-config
```
**Why I ran this:** Save the running config so it survives a reboot.

**Result:** `[OK]` message confirms the save.

<img width="607" height="264" alt="image" src="https://github.com/user-attachments/assets/bdc4ab56-fe11-43cb-8191-4d9b7864990e" />

---

##  Configuring the Edge Switches

The edge switches are 2960-24TT models, which only support 802.1Q, so the `switchport trunk encapsulation dot1q` line is not needed on these (and errors out if you try it).

**NWW:**
```
enable
configure terminal
hostname NWW

vlan 100
 name West-Clinic
 exit

interface gigabitEthernet 0/1
 switchport mode trunk
 exit

interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 100
 exit

end
copy running-config startup-config
```
**Why I ran this:** NWW needs the West-Clinic VLAN locally, a trunk uplink to West, and an access port in VLAN 100 for WC pc.

**Result:** `show vlan brief` shows Fa0/1 assigned to VLAN 100.
<img width="572" height="211" alt="image" src="https://github.com/user-attachments/assets/b8131e92-6f6f-4d0e-bab6-9298b7158b3f" />

**SWW:**
```
enable
configure terminal
hostname SWW

vlan 110
 name West-Admin
 exit

interface fastEthernet 0/1
 switchport mode trunk
 exit

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 110
 exit

end
copy running-config startup-config
```
**Why I ran this:** SWW carries the West-Admin VLAN, trunks to West, and gives WA pc an access port.

**Result:** `show vlan brief` shows Fa0/2 assigned to VLAN 110.
<img width="588" height="219" alt="image" src="https://github.com/user-attachments/assets/4575180a-f895-4b39-90e5-5b3c9df03ec8" />

**NCW:**
```
enable
configure terminal
hostname NCW

vlan 200
 name Center-Clinic
 exit

interface fastEthernet 0/1
 switchport mode trunk
 exit

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 200
 exit

end
copy running-config startup-config
```
**Why I ran this:** Same pattern for Center's Clinic side.

**Result:** `show vlan brief` shows Fa0/2 assigned to VLAN 200.
<img width="558" height="189" alt="image" src="https://github.com/user-attachments/assets/4e51bf20-e43a-4f12-84e4-077aa822127a" />

**SCW:**
```
enable
configure terminal
hostname SCW

vlan 210
 name Center-Admin
 exit

interface fastEthernet 0/1
 switchport mode trunk
 exit

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 210
 exit

end
copy running-config startup-config
```
**Why I ran this:** Same pattern for Center's Admin side.

**Result:** `show vlan brief` shows Fa0/2 assigned to VLAN 210.
<img width="565" height="214" alt="image" src="https://github.com/user-attachments/assets/12b96f09-8c87-45a4-97a7-1d182ab5c2fb" />

**NEW:**
```
enable
configure terminal
hostname NEW

vlan 300
 name East-Clinic
 exit

interface gigabitEthernet 0/1
 switchport mode trunk
 exit

interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 300
 exit

end
copy running-config startup-config
```
**Why I ran this:** Same pattern for East's Clinic side.

**Result:** `show vlan brief` shows Fa0/1 assigned to VLAN 300.
<img width="569" height="213" alt="image" src="https://github.com/user-attachments/assets/e2077b41-1dea-4399-9971-2d1776372e9f" />

**SEW:**
```
enable
configure terminal
hostname SEW

vlan 310
 name East-Admin
 exit

interface fastEthernet 0/1
 switchport mode trunk
 exit

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 310
 exit

end
copy running-config startup-config
```
**Why I ran this:** Same pattern for East's Admin side, this is EA pc's switch, the one used in the final deliverable ping.

**Result:** `show vlan brief` shows Fa0/2 assigned to VLAN 310.
<img width="582" height="218" alt="image" src="https://github.com/user-attachments/assets/6c9bb9cb-d082-4b15-a21c-79eddcc80881" />

---

##  Verification and Deliverable

From WC pc's Command Prompt:
```
ping 192.168.10.1
ping 192.168.50.1
ping 192.168.31.10
```
**Why I ran this:** First ping confirms WC pc can reach its own gateway. Second confirms West's own Backbone SVI is reachable. Third is the actual deliverable, WC pc pinging EA pc all the way across West, Center, and East.

**Result:** First two pings succeeded immediately. The third timed out on the very first attempt, then succeeded once retried (see Troubleshooting below), with a reply showing `TTL=125`, confirming the packet crossed 3 routed hops (West to Center to East), the expected path.

<img width="524" height="676" alt="image" src="https://github.com/user-attachments/assets/3bf6fca5-5021-45a6-8e88-7032f5ba35a0" />

---

## Troubleshooting

The final deliverable ping (WC pc to EA pc, 192.168.31.10) failed on the very first attempt with "Request timed out," even though every route, VLAN, and IP address was already configured correctly. Checked the following to rule things out:

- Ran pings directly from West to Center's and East's Backbone SVIs, both succeeded.
- Ran a ping from Center to East's VLAN 310 SVI directly, succeeded.
- Ran a ping from East to EA pc directly, succeeded.
- Double checked EA pc's IP configuration, it was correct.
- Checked `show ip route` on West and Center, both had the correct static routes in place.

After running through those checks, the original ping from WC pc to EA pc was retried and succeeded with no configuration changes made. This points to Spanning Tree Protocol (STP) convergence delay, when a trunk port first comes up, STP holds it in a listening/learning state for roughly 30 to 50 seconds before it moves to forwarding, even though the link light is already green and the interface already shows up/up. The first ping likely hit a port that had not finished that transition yet.

 <img width="521" height="547" alt="image" src="https://github.com/user-attachments/assets/6ce75246-e116-4f46-b87b-36ad8134d3c0" />
---

## Reflection

- Learned that a 3560 needs the trunk encapsulation set explicitly before it will go into trunk mode, but 2960 edge switches skip that step since they only speak 802.1Q anyway.
- Static routing between the three MLS switches made sense once I saw it as "whatever isn't local, send toward the Backbone address of whichever site is next in line."
- Center acting as the middle relay meant its route table only ever needed to reference the switch on each side, not the far site directly.
- The TTL value on a successful ping turned out to be a useful way to confirm a packet actually took the expected multi-hop path instead of some shorter one.
- The STP convergence delay was the most useful thing I ran into. A failed ping right after bringing up new trunks does not always mean something is misconfigured, sometimes it just means the network hasn't finished converging yet.

---