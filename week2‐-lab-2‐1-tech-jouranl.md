> **Lab:** Module 2 - VLSM Subnetting and VLAN/Trunking Design
> **Course:** NET-330
> **Network Assigned:** 10.20.0.0/16 (birth day = 20)
> **Topology:** 2 core switches (3560-24PS), 4 edge switches (2960-24TT), 14 end devices

This journal documents the full process of designing a VLSM subnet scheme for a school network and building it out in Cisco Packet Tracer, from initial addressing through VLANs, trunking, inter-VLAN routing, and full end-to-end verification.

---

## Part 1: Subnet Design

The assigned network was 10.20.0.0/16. Using VLSM, each VLAN was sized to the smallest block that could hold its required hosts, then allocated largest to smallest so blocks lined up with no gaps or overlaps.

| VLAN | VLAN Name | Hosts Needed | Network | Netmask (CIDR) | Broadcast | Usable Range | Router Address |
|---|---|---|---|---|---|---|---|
| 200 | StuWireless | 1024 | 10.20.0.0 | 255.255.248.0 (/21) | 10.20.7.255 | 10.20.0.1 - 10.20.7.254 | 10.20.0.1 |
| 210 | FSWireless | 650 | 10.20.8.0 | 255.255.252.0 (/22) | 10.20.11.255 | 10.20.8.1 - 10.20.11.254 | 10.20.8.1 |
| 110 | Student | 450 | 10.20.12.0 | 255.255.254.0 (/23) | 10.20.13.255 | 10.20.12.1 - 10.20.13.254 | 10.20.12.1 |
| 1 | Management | 250 | 10.20.14.0 | 255.255.255.0 (/24) | 10.20.14.255 | 10.20.14.1 - 10.20.14.254 | 10.20.14.1 |
| 100 | FacStaff | 200 | 10.20.15.0 | 255.255.255.0 (/24) | 10.20.15.255 | 10.20.15.1 - 10.20.15.254 | 10.20.15.1 |
| 140 | StuLab2 | 65 | 10.20.16.0 | 255.255.255.128 (/25) | 10.20.16.127 | 10.20.16.1 - 10.20.16.126 | 10.20.16.1 |
| 130 | StuLab1 | 35 | 10.20.16.128 | 255.255.255.192 (/26) | 10.20.16.191 | 10.20.16.129 - 10.20.16.190 | 10.20.16.129 |

**Why I ran this:** Before touching a single switch, the subnet math has to be worked out on paper first. VLSM lets each VLAN get a block sized to what it actually needs instead of wasting addresses on a flat subnet scheme.

**Result:** Every subnet fits its host requirement, and each block starts exactly where the previous one's broadcast ends, confirming no addressing gaps or overlaps.

<img width="674" height="298" alt="image" src="https://github.com/user-attachments/assets/c542564d-5689-477c-84d5-80a2c180b46d" />

---

## Part 2: VLAN and Access Port Configuration

### Mode Navigation Reference

| Mode | Prompt Looks Like | How You Get There | How You Leave |
|---|---|---|---|
| User EXEC | `Switch>` | Default on login | N/A |
| Privileged EXEC | `Switch#` | Type `enable` | Type `disable` |
| Global Config | `Switch(config)#` | Type `configure terminal` from Privileged EXEC | Type `exit` or `end` |
| Interface Config | `Switch(config-if)#` | Type `interface <name>` from Global Config | Type `exit` |
| Interface Range Config | `Switch(config-if-range)#` | Type `interface range <name>` from Global Config | Type `exit` |
| VLAN Config | `Switch(config-vlan)#` | Type `vlan <number>` from Global Config | Type `exit` |

**Why this matters:** The prompt itself tells you what mode you're in at any point. If a command gets rejected, the first thing to check is whether you're actually in the right mode for it.

### VLANs and ports assigned per switch

VLANs 100 (FacStaff) and 110 (Student) were added to every edge switch. VLAN 130 (StuLab1) was added only to East-Edge-02, and VLAN 140 (StuLab2) only to West-Edge-02, per the lab requirements.

| Switch | VLAN 100/110 + Ports 4-20 | VLAN 130 + Ports 21-24 | VLAN 140 + Ports 21-24 |
|---|---|---|---|
| East-Edge-01 | Yes | No | No |
| East-Edge-02 | Yes | Yes | No |
| West-Edge-01 | Yes | No | No |
| West-Edge-02 | Yes | No | Yes |

**Terminal: East-Edge-01, East-Edge-02, West-Edge-01, West-Edge-02 (all four)**

enable
configure terminal
vlan 100
name FacStaff
exit
vlan 110
name Student
exit
interface range FastEthernet 0/4-12
switchport mode access
switchport access vlan 100
exit
interface range FastEthernet 0/13-20
switchport mode access
switchport access vlan 110
exit
end
copy running-config startup-config


**Why I ran this:** This creates the VLANs in each switch's local VLAN database and locks a specific range of ports to each one. Ports 4-12 carry FacStaff traffic, ports 13-20 carry Student traffic, on every edge switch identically.

**Result:** Ran `show vlan brief` on each switch to confirm VLANs 100 and 110 existed and the correct ports appeared under each.

**Terminal: East-Edge-02 only**

configure terminal
vlan 130
name StuLab1
exit
interface range FastEthernet 0/21-24
switchport mode access
switchport access vlan 130
exit
end
copy running-config startup-config


**Terminal: West-Edge-02 only**

configure terminal
vlan 140
name StuLab2
exit
interface range FastEthernet 0/21-24
switchport mode access
switchport access vlan 140
exit
end
copy running-config startup-config


**Why I ran this:** The lab spec calls for Lab1 to exist only on East-Edge-02 and Lab2 only on West-Edge-02, so these VLANs were kept off the other two edge switches entirely.

**Result:** `show vlan brief` on East-Edge-02 shows VLAN 130 with ports 21-24. Same check on West-Edge-02 shows VLAN 140 with ports 21-24. East-Edge-01 and West-Edge-01 show no VLAN 130 or 140 at all.

<img width="1400" height="707" alt="image" src="https://github.com/user-attachments/assets/d2c80ed7-09dc-43f8-9b67-2a5fde60bc0a" />

---

## Part 3: End Device IP Addressing

Every FacStaff device across all four switches shares one VLAN 100 subnet, every Student device shares one VLAN 110 subnet, and each Lab device uses its switch's own local subnet. Host addresses were assigned sequentially so nothing overlaps.

| Device | Switch | Port | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|---|
| FacStaff-01 | East-Edge-01 | Fa0/4 | 10.20.15.2 | 255.255.255.0 | 10.20.15.1 |
| FacStaff-02 | East-Edge-01 | Fa0/5 | 10.20.15.3 | 255.255.255.0 | 10.20.15.1 |
| Student-01 | East-Edge-01 | Fa0/13 | 10.20.12.2 | 255.255.254.0 | 10.20.12.1 |
| Student-02 | East-Edge-01 | Fa0/14 | 10.20.12.3 | 255.255.254.0 | 10.20.12.1 |
| FacStaff-03 | East-Edge-02 | Fa0/4 | 10.20.15.4 | 255.255.255.0 | 10.20.15.1 |
| FacStaff-04 | East-Edge-02 | Fa0/5 | 10.20.15.5 | 255.255.255.0 | 10.20.15.1 |
| Student-03 | East-Edge-02 | Fa0/13 | 10.20.12.4 | 255.255.254.0 | 10.20.12.1 |
| Student-04 | East-Edge-02 | Fa0/14 | 10.20.12.5 | 255.255.254.0 | 10.20.12.1 |
| Lab1-01 | East-Edge-02 | Fa0/21 | 10.20.16.130 | 255.255.255.192 | 10.20.16.129 |
| Lab1-02 | East-Edge-02 | Fa0/22 | 10.20.16.131 | 255.255.255.192 | 10.20.16.129 |
| FacStaff-05 | West-Edge-01 | Fa0/4 | 10.20.15.6 | 255.255.255.0 | 10.20.15.1 |
| Student-05 | West-Edge-01 | Fa0/13 | 10.20.12.6 | 255.255.254.0 | 10.20.12.1 |
| FacStaff-06 | West-Edge-02 | Fa0/4 | 10.20.15.7 | 255.255.255.0 | 10.20.15.1 |
| Student-06 | West-Edge-02 | Fa0/13 | 10.20.12.7 | 255.255.254.0 | 10.20.12.1 |
| Lab2-01 | West-Edge-02 | Fa0/21 | 10.20.16.2 | 255.255.255.128 | 10.20.16.1 |

All connections from PC/laptop to switch used copper straight-through cables.

**Why I ran this:** Each device needs a static IP inside its VLAN's subnet, the matching mask for that subnet, and the router address for that VLAN as its gateway, so traffic knows where to go once it needs to leave the local VLAN.

**Result:** Devices on the same VLAN and same switch could ping each other successfully. Devices on different VLANs or switches could not yet ping each other, which was expected since no trunking or routing had been configured at this point.

<img width="700" height="584" alt="image" src="https://github.com/user-attachments/assets/0a2d00ab-60cc-4af9-833a-6739a0be12b6" />
<img width="708" height="620" alt="image" src="https://github.com/user-attachments/assets/fecaeaed-b7ff-4d5e-82e5-9b3a81ace4ff" />
<img width="702" height="963" alt="image" src="https://github.com/user-attachments/assets/1731b7d5-0307-40c7-8f95-da38c8205302" />


---

## Part 4: Trunk Configuration (Edge to Core)

**Terminal: East-Edge-01, East-Edge-02, West-Edge-01, West-Edge-02 (all four edge switches)**

configure terminal
interface FastEthernet 0/1
switchport mode trunk
exit


**Why I ran this:** Port 0/1 on each edge switch connects up to the core, and it needs to carry every VLAN's traffic at once instead of being locked to a single VLAN like the access ports were.

**Terminal: East-Core-Switch-01 and West-Core-Swith-01 (both core switches)**

enable
configure terminal
vlan 100
name FacStaff
exit
vlan 110
name Student
exit
vlan 130
name StuLab1
exit
vlan 140
name StuLab2
exit
interface FastEthernet 0/1
switchport mode trunk
exit
interface FastEthernet 0/2
switchport mode trunk
exit


**Why I ran this:** The VLANs need to exist in the core switch's database too, or the trunk will refuse to pass traffic for VLANs it doesn't recognize. Fa0/1 and Fa0/2 on each core switch face the two edge switches on that side.

**Cabling:**

| From | Port | To | Port | Cable Type |
|---|---|---|---|---|
| East-Edge-01 | Fa0/1 | East-Core-Switch-01 | Fa0/1 | Copper cross-over |
| East-Edge-02 | Fa0/1 | East-Core-Switch-01 | Fa0/2 | Copper cross-over |
| West-Edge-01 | Fa0/1 | West-Core-Swith-01 | Fa0/1 | Copper cross-over |
| West-Edge-02 | Fa0/1 | West-Core-Swith-01 | Fa0/2 | Copper cross-over |

**Result:** Pinged FacStaff-01 (East-Edge-01, 10.20.15.2) to FacStaff-03 (East-Edge-02, 10.20.15.4). Got 0% packet loss, confirming the trunk correctly passed VLAN 100 traffic between two edge switches through the core.

<img width="1199" height="627" alt="image" src="https://github.com/user-attachments/assets/4ab4cd93-5880-4396-b35a-fafe7a1eb0b2" />
<img width="1315" height="961" alt="image" src="https://github.com/user-attachments/assets/9ce0ff72-e05f-4cb3-a47f-433366ed38e5" />

---

## Part 5: Inter-VLAN Routing

**Terminal: East-Core-Switch-01 only**

enable
configure terminal
ip routing
interface vlan 100
ip address 10.20.15.1 255.255.255.0
no shutdown
exit
interface vlan 110
ip address 10.20.12.1 255.255.254.0
no shutdown
exit
interface vlan 130
ip address 10.20.16.129 255.255.255.192
no shutdown
exit
interface vlan 140
ip address 10.20.16.1 255.255.255.128
no shutdown
exit


**Why I ran this:** `ip routing` turns on Layer 3 routing on the multilayer switch. Each `interface vlan X` gives that VLAN a virtual gateway address on East-Core, which is what lets traffic move between VLANs instead of staying trapped inside one. Only East-Core got this configuration, since the design uses it as the single router for the whole network.

**Result:** Pinged FacStaff-01 (10.20.15.2) to Student-01 (10.20.12.2), both on the East side. Got a successful reply after the first packet (some initial ARP delay is normal), confirming East-Core was routing correctly between VLAN 100 and VLAN 110.

<img width="1401" height="1001" alt="image" src="https://github.com/user-attachments/assets/b8d3e3a5-175c-45a6-8bd4-d69e455e88cc" />

---

## Part 6: East-West Core Trunk

**Cabling:** Copper cross-over cable between East-Core-Switch-01 GigabitEthernet 0/1 and West-Core-Swith-01 GigabitEthernet 0/1.

**Terminal: East-Core-Switch-01 and West-Core-Swith-01 (both)**

configure terminal
interface GigabitEthernet 0/1
switchport trunk encapsulation dot1q
switchport mode trunk
exit
end
copy running-config startup-config


**Why I ran this:** The 3560 switches support two trunk encapsulation types (ISL and 802.1Q), unlike the 2960 edge switches which only support one. Because of that, `switchport mode trunk` alone gets rejected on a 3560 until the encapsulation type is set explicitly first with `switchport trunk encapsulation dot1q`.

**Result:** Before this fix, `show interfaces trunk` showed the Gi0/1 link as physically up but not actually trunking, and cross-side pings (East to West) failed at 100% loss. After adding the encapsulation command, the same command showed Gi0/1 trunking correctly on both core switches, and a ping from FacStaff-01 (East, 10.20.15.2) to FacStaff-05 (West, 10.20.15.6) succeeded at 0% loss.

<img width="1391" height="719" alt="image" src="https://github.com/user-attachments/assets/b6d78b44-a615-401f-89e9-18df9d40dd58" />
<img width="560" height="287" alt="image" src="https://github.com/user-attachments/assets/cfea3d76-6b9d-4f44-89c2-c3d3b372793c" />


---

## Troubleshooting Log

**Issue:** East-West ping between FacStaff-01 and FacStaff-05 failed with 100% loss even though the physical link between the two core switches showed as up.

**Cause:** The 3560 core switches require the trunk encapsulation type to be set manually with `switchport trunk encapsulation dot1q` before `switchport mode trunk` will be accepted. Running `switchport mode trunk` alone on a 3560 returns:

Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.


**Fix:** Ran `switchport trunk encapsulation dot1q` on GigabitEthernet 0/1 on both core switches before setting trunk mode. Confirmed with `show interfaces trunk` that the link came up trunking, then re-ran the ping test and got a clean 0% loss result.

**Lesson:** 2960 switches only run 802.1Q, so they never need this step, which is why it was easy to miss when the same command worked fine on all four edge switches but got rejected on both core switches.

---