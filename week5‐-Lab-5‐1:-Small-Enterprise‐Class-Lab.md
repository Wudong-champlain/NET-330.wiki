> **Lab:** Lab 5-1 Healthcare Enterprise Network Design and Build
> **File:** NET-330-Lab-5-1-Wu.pkt
> **Base Network:** 10.20.0.0/16
> **Border Device:** Hospital-Router (Cisco 3650-24PS Multilayer Switch)
> **Core/Edge Devices:** Cisco 2960-24TT
> **Servers:** DNS-Server, DHCP-Server (Server-PT)

In this lab I designed and built a small enterprise network in Packet Tracer for a community healthcare facility. I planned a VLSM addressing scheme from 10.20.0.0/16 for five subnets, built a single distribution area topology with Border, Core, and Edge tiers, set up inter-VLAN routing on a 3650 multilayer switch, trunked the core and edge switches, and deployed DHCP and DNS servers in the data center. By the end, clients in every VLAN pulled addresses from DHCP, could ping across subnets and wings, and could resolve server names through DNS.

---

##  Overview

The network follows the single distribution area model. The 3650 at the top acts as both the border and the distribution layer (the router for all VLANs). Three 2960 core switches sit under it: North-Core, South-Core, and Data-Center-Core. Edge switches for the North Wing, South Wing, and Counseling Center connect to their core switches, and the PCs connect to the edge switches.

| Tier | Devices |
|---|---|
| Border / Distribution | Hospital-Router (3650-24PS) |
| Core | North-Core, South-Core, Data-Center-Core (2960-24TT), DNS-Server, DHCP-Server |
| Edge | North-Wing-Edge, South-Wing-Edge, Counseling-Edge (2960-24TT) |

---

##  Network Design

### Subnet Table

I sized each subnet to the smallest block that fit the required hosts and allocated from largest to smallest. 300 hosts needs a /23 (510 usable) and 150 hosts needs a /24 (254 usable). The first 10 addresses of each subnet are reserved for the gateway and static devices, so DHCP pools start at .11.

| VLAN ID | Name | Hosts Needed | Network Address | Subnet Mask | Host Range | Broadcast | Default Gateway | DHCP Pool Range |
|---|---|---|---|---|---|---|---|---|
| 10 | Clinic | 300 | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 to 10.20.1.254 | 10.20.1.255 | 10.20.0.1 | 10.20.0.11 to 10.20.1.254 |
| 20 | Visitor | 300 | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 to 10.20.3.254 | 10.20.3.255 | 10.20.2.1 | 10.20.2.11 to 10.20.3.254 |
| 30 | Office | 300 | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 to 10.20.5.254 | 10.20.5.255 | 10.20.4.1 | 10.20.4.11 to 10.20.5.254 |
| 1 | Default (Services) | 150 | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 to 10.20.6.254 | 10.20.6.255 | 10.20.6.1 | 10.20.6.100 to 10.20.6.199 |
| 40 | Counseling | 150 | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 to 10.20.7.254 | 10.20.7.255 | 10.20.7.1 | 10.20.7.11 to 10.20.7.254 |

### Static Addressing

| Device | IP Address | Subnet Mask | Default Gateway | DNS |
|---|---|---|---|---|
| Hospital-Router (VLAN 1 SVI) | 10.20.6.1 | 255.255.255.0 | N/A | N/A |
| DNS-Server | 10.20.6.2 | 255.255.255.0 | 10.20.6.1 | 10.20.6.2 |
| DHCP-Server | 10.20.6.3 | 255.255.255.0 | 10.20.6.1 | 10.20.6.2 |

### Devices

| Tier | Device | Model |
|---|---|---|
| Border | Hospital-Router | 3650-24PS |
| Core | North-Core | 2960-24TT |
| Core | South-Core | 2960-24TT |
| Core | Data-Center-Core | 2960-24TT |
| Core | DNS-Server | Server-PT |
| Core | DHCP-Server | Server-PT |
| Edge | North-Wing-Edge | 2960-24TT |
| Edge | South-Wing-Edge | 2960-24TT |
| Edge | Counseling-Edge | 2960-24TT |

### Cabling Table

| # | From Device | Port | To Device | Port | Cable |
|---|---|---|---|---|---|
| 1 | Hospital-Router | Gi1/0/1 | North-Core | Gi0/1 | Copper Cross-Over |
| 2 | Hospital-Router | Gi1/0/2 | South-Core | Gi0/1 | Copper Cross-Over |
| 3 | Hospital-Router | Gi1/0/3 | Data-Center-Core | Gi0/1 | Copper Cross-Over |
| 4 | North-Core | Gi0/2 | North-Wing-Edge | Gi0/1 | Copper Cross-Over |
| 5 | South-Core | Gi0/2 | South-Wing-Edge | Gi0/1 | Copper Cross-Over |
| 6 | South-Core | Fa0/1 | Counseling-Edge | Gi0/1 | Copper Cross-Over |
| 7 | Data-Center-Core | Fa0/1 | DNS-Server | Fa0 | Copper Straight-Through |
| 8 | Data-Center-Core | Fa0/2 | DHCP-Server | Fa0 | Copper Straight-Through |
| 9 | North-Wing-Edge | Fa0/1, Fa0/7, Fa0/11 | North PCs | Fa0 | Copper Straight-Through |
| 10 | South-Wing-Edge | Fa0/1, Fa0/7, Fa0/11 | South PCs | Fa0 | Copper Straight-Through |
| 11 | Counseling-Edge | Fa0/1 | Counseling-PC | Fa0 | Copper Straight-Through |

### Edge Port Assignments

| Switch | Ports | VLAN |
|---|---|---|
| North-Wing-Edge / South-Wing-Edge | Fa0/1 to Fa0/6 | 10 Clinic |
| North-Wing-Edge / South-Wing-Edge | Fa0/7 to Fa0/10 | 20 Visitor |
| North-Wing-Edge / South-Wing-Edge | Fa0/11 to Fa0/16 | 30 Office |
| North-Wing-Edge / South-Wing-Edge | Gi0/1 | Trunk to core |
| Counseling-Edge | Fa0/1 to Fa0/6 | 40 Counseling |
| Counseling-Edge | Gi0/1 | Trunk to South-Core |

### Client PCs

| PC | Switch | Port | VLAN |
|---|---|---|---|
| North-Clinic-PC | North-Wing-Edge | Fa0/1 | 10 |
| North-Visitor-PC | North-Wing-Edge | Fa0/7 | 20 |
| North-Office-PC | North-Wing-Edge | Fa0/11 | 30 |
| South-Clinic-PC | South-Wing-Edge | Fa0/1 | 10 |
| South-Visitor-PC | South-Wing-Edge | Fa0/7 | 20 |
| South-Office-PC | South-Wing-Edge | Fa0/11 | 30 |
| Counseling-PC | Counseling-Edge | Fa0/1 | 40 |

---

## Pre-Lab

**Packet Tracer: Options > Preferences > Miscellaneous**

| Setting | Value |
|---|---|
| Auto File Backup Interval | 1 minute |
| Saved As | NET-330-Lab-5-1-Wu |

**Why I did this:** Packet Tracer can crash and lose work. Auto backup only starts after the file has been saved once, so I saved it right away.

**Result:** Backups started saving every minute.

---

## Topology Build

### Step 1: Place devices

**Packet Tracer: Network Devices > Switches, End Devices**

I placed the 3650-24PS, six 2960-24TT switches, two Server-PT servers, and seven PCs, then renamed each one under **Config > Global > Settings > Display Name** to match the Devices table.

**Why I did this:** Matching display names to the design makes the topology readable and keeps it consistent with the hostnames set later in the CLI.

**Result:** All devices placed and labeled.

### Step 2: Add power to the 3650

**Hospital-Router: Physical tab**

I dragged the **AC-POWER-SUPPLY** module into the empty power slot on the back of the switch.

**Why I did this:** The 3650 is added to Packet Tracer without a power supply, so none of its ports work until one is installed.

**Result:** The switch booted and its ports became usable.

### Step 3: Cable the network

I cabled every link manually using the Cabling Table above, using cross-over cables between switches and straight-through cables from switches to PCs and servers.

**Why I did this:** Picking the cable and port myself (instead of auto-connect) makes sure each link lands on the port the configuration expects.

**Result:** All links came up green after spanning tree finished converging.

### Step 4: Draw the tier boundaries

**Packet Tracer: Draw Line, Draw Ellipse, Place Note**

I drew dividers between the Border, Core, and Edge rows, labeled each tier with a note, and circled the design as a Single Distribution Area.

**Why I did this:** The boundaries show how the design maps to the hierarchical model.

**Result:** Topology matches the single distribution area example.

><img width="974" height="611" alt="image" src="https://github.com/user-attachments/assets/0447684a-3585-4d38-9842-687d537d0a19" />

---

##  Hospital-Router Configuration

### Step 1: Enter configuration mode and set the hostname

**Hospital-Router CLI**
```
enable
configure terminal
hostname Hospital-Router
```

**Why I ran this:** `enable` moves to privileged EXEC and `configure terminal` moves to global configuration mode, where device settings are changed. The hostname identifies the device in the prompt.

**Result:** Prompt changed to `Hospital-Router(config)#`.

### Step 2: Enable routing

**Hospital-Router CLI**
```
ip routing
```

**Why I ran this:** By default the 3650 only switches. `ip routing` turns on Layer 3 routing so it can route between VLANs.

**Result:** The 3650 can now route traffic between its SVIs.

### Step 3: Create the VLANs

**Hospital-Router CLI**
```
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
```

**Why I ran this:** The router needs each VLAN in its VLAN database before it can carry that VLAN over trunks and bring up the matching SVI.

**Result:** VLANs 10, 20, 30, and 40 created.

### Step 4: Configure the SVIs (default gateways)

**Hospital-Router CLI**
```
interface vlan 1
 ip address 10.20.6.1 255.255.255.0
 no shutdown
exit
interface vlan 10
 ip address 10.20.0.1 255.255.254.0
 no shutdown
exit
interface vlan 20
 ip address 10.20.2.1 255.255.254.0
 no shutdown
exit
interface vlan 30
 ip address 10.20.4.1 255.255.254.0
 no shutdown
exit
interface vlan 40
 ip address 10.20.7.1 255.255.255.0
 no shutdown
exit
```

**Why I ran this:** Each SVI is the default gateway for its subnet. VLAN 1 is shut down by default on the 3650, so `no shutdown` is required to bring it up.

**Result:** All five gateways configured and enabled.

### Step 5: Configure trunks to North-Core and South-Core

**Hospital-Router CLI**
```
interface range gigabitEthernet 1/0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit
```

**Why I ran this:** These links carry multiple VLANs to the core switches. On a multilayer switch the encapsulation has to be set to 802.1Q before the port can be made a trunk.

**Result:** Gi1/0/1 and Gi1/0/2 trunking.

### Step 6: Configure the access port to Data-Center-Core

**Hospital-Router CLI**
```
interface gigabitEthernet 1/0/3
 switchport mode access
 switchport access vlan 1
 no shutdown
exit
```

**Why I ran this:** The data center only uses VLAN 1, so a trunk is not needed on this link.

**Result:** Gi1/0/3 is an access port in VLAN 1.

### Step 7: Save the configuration

**Hospital-Router CLI**
```
end
copy running-config startup-config
```

**Why I ran this:** Saves the running configuration to NVRAM so it survives a reload.

**Result:** `[OK]`

---

##  Core Switch Configuration

### Step 1: North-Core

**North-Core CLI**
```
enable
configure terminal
hostname North-Core
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 no shutdown
exit
end
copy running-config startup-config
```

**Why I ran this:** North-Core passes all VLANs between Hospital-Router (Gi0/1) and North-Wing-Edge (Gi0/2), so both uplinks are trunks. The 2960 only supports 802.1Q, so it does not need the encapsulation command.

**Result:** Gi0/1 and Gi0/2 trunking.

### Step 2: South-Core

**South-Core CLI**
```
enable
configure terminal
hostname South-Core
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 no shutdown
exit
interface fastEthernet 0/1
 switchport mode trunk
 no shutdown
exit
end
copy running-config startup-config
```

**Why I ran this:** Same role as North-Core, with an extra trunk on Fa0/1 for Counseling-Edge. Both Gig ports were already used for the router and South-Wing-Edge.

**Result:** Gi0/1, Gi0/2, and Fa0/1 trunking.

### Step 3: Data-Center-Core

**Data-Center-Core CLI**
```
enable
configure terminal
hostname Data-Center-Core
interface range gigabitEthernet 0/1 , fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 1
exit
end
copy running-config startup-config
```

**Why I ran this:** The data center only uses VLAN 1. The ports are in VLAN 1 by default, but setting them explicitly documents the design.

**Result:** Uplink and both server ports are access ports in VLAN 1.

---

##  Edge Switch Configuration

### Step 1: North-Wing-Edge

**North-Wing-Edge CLI**
```
enable
configure terminal
hostname North-Wing-Edge
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
exit
interface range fastEthernet 0/1 - 6
 switchport mode access
 switchport access vlan 10
exit
interface range fastEthernet 0/7 - 10
 switchport mode access
 switchport access vlan 20
exit
interface range fastEthernet 0/11 - 16
 switchport mode access
 switchport access vlan 30
exit
interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
exit
end
copy running-config startup-config
```

**Why I ran this:** Assigns 6 ports to Clinic, 4 to Visitor, and 6 to Office as the lab requires, and trunks the uplink to North-Core.

**Result:** Access ports assigned and Gi0/1 trunking.

### Step 2: South-Wing-Edge

**South-Wing-Edge CLI**
```
enable
configure terminal
hostname South-Wing-Edge
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
exit
interface range fastEthernet 0/1 - 6
 switchport mode access
 switchport access vlan 10
exit
interface range fastEthernet 0/7 - 10
 switchport mode access
 switchport access vlan 20
exit
interface range fastEthernet 0/11 - 16
 switchport mode access
 switchport access vlan 30
exit
interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
exit
end
copy running-config startup-config
```

**Why I ran this:** Uses the same port layout as the North Wing so both wings behave the same way.

**Result:** Access ports assigned and Gi0/1 trunking to South-Core.

### Step 3: Counseling-Edge

**Counseling-Edge CLI**
```
enable
configure terminal
hostname Counseling-Edge
vlan 40
 name Counseling
exit
interface range fastEthernet 0/1 - 6
 switchport mode access
 switchport access vlan 40
exit
interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
exit
end
copy running-config startup-config
```

**Why I ran this:** The Counseling Center gets its own VLAN to keep mental health traffic separate from the rest of the facility. The uplink trunks to South-Core.

**Result:** Fa0/1 to Fa0/6 in VLAN 40 and Gi0/1 trunking.

---

##  DHCP Server Configuration

### Step 1: Assign the static IP

**DHCP-Server: Desktop > IP Configuration > Static**

| Field | Value |
|---|---|
| IPv4 Address | 10.20.6.3 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.20.6.1 |
| DNS Server | 10.20.6.2 |

**Why I did this:** A DHCP server needs a fixed address so the helper address always points to it. The gateway is needed so offers can get back to clients on other subnets.

**Result:** Server addressed in VLAN 1.

### Step 2: Turn on DHCP and configure the pools

**DHCP-Server: Services > DHCP > On**

I edited `serverPool` and clicked **Save**, then added the client pools with **Add**.

| Pool Name | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|---|
| serverPool | 10.20.6.1 | 10.20.6.2 | 10.20.6.100 | 255.255.255.0 | 100 |
| Clinic | 10.20.0.1 | 10.20.6.2 | 10.20.0.11 | 255.255.254.0 | 500 |
| Visitor | 10.20.2.1 | 10.20.6.2 | 10.20.2.11 | 255.255.254.0 | 500 |
| Office | 10.20.4.1 | 10.20.6.2 | 10.20.4.11 | 255.255.254.0 | 500 |
| Counseling | 10.20.7.1 | 10.20.6.2 | 10.20.7.11 | 255.255.255.0 | 244 |

**Why I did this:** Each VLAN needs its own pool with the right gateway and mask. Max Users is the number of addresses from the start IP to the end of the subnet. The DNS column was set to 0.0.0.0 at first and updated to 10.20.6.2 after DNS was set up.

**Result:** DHCP service on with a pool for every VLAN.

> 
<img width="535" height="538" alt="image" src="https://github.com/user-attachments/assets/ac077bcb-2249-4bf6-a0a6-848cb1f14a41" />
<img width="694" height="273" alt="image" src="https://github.com/user-attachments/assets/9c181062-f120-4e03-aca7-53f87d62228a" />

### Step 3: Configure the DHCP relay

**Hospital-Router CLI**
```
enable
configure terminal
interface vlan 10
 ip helper-address 10.20.6.3
exit
interface vlan 20
 ip helper-address 10.20.6.3
exit
interface vlan 30
 ip helper-address 10.20.6.3
exit
interface vlan 40
 ip helper-address 10.20.6.3
exit
end
copy running-config startup-config
```

**Why I ran this:** DHCP Discover messages are broadcasts, and routers do not forward broadcasts to other subnets. The helper address makes the router relay them to the DHCP server as unicast. VLAN 1 does not need one because the server is on that subnet.

**Result:** Client VLANs relay DHCP requests to 10.20.6.3.

---

##  Client Configuration and Testing

### Step 1: Set the PCs to DHCP

**Each PC: Desktop > IP Configuration > DHCP**

| PC | Expected Range | Gateway |
|---|---|---|
| North-Clinic-PC / South-Clinic-PC | 10.20.0.11 and up | 10.20.0.1 |
| North-Visitor-PC / South-Visitor-PC | 10.20.2.11 and up | 10.20.2.1 |
| North-Office-PC / South-Office-PC | 10.20.4.11 and up | 10.20.4.1 |
| Counseling-PC | 10.20.7.11 and up | 10.20.7.1 |

**Why I did this:** Confirms VLAN assignment, trunking, relay, and DHCP pools all work end to end.

**Result:** Each PC received an address from its VLAN's pool.

> <img width="620" height="792" alt="image" src="https://github.com/user-attachments/assets/97cd0da7-087d-4ca4-b3db-77b89d70cd82" />

### Step 2: Ping between subnets

**North-Clinic-PC: Desktop > Command Prompt**
```
ping 10.20.2.11
ping 10.20.4.11
```

**Why I ran this:** Tests inter-VLAN routing on Hospital-Router between Clinic, Visitor, and Office.

**Result:** Replies received. The first ping can time out while ARP resolves.

> <img width="468" height="521" alt="image" src="https://github.com/user-attachments/assets/d082292f-5cb3-4966-93cd-f26993dfa919" />

### Step 3: Ping North Wing to South Wing

**North-Clinic-PC: Desktop > Command Prompt**
```
ping <South-Clinic-PC IP>
```

**Why I ran this:** Tests the full path from North-Wing-Edge through North-Core, Hospital-Router, South-Core, and South-Wing-Edge.

**Result:** Replies received.

> <img width="623" height="885" alt="image" src="https://github.com/user-attachments/assets/99bb4b8a-669c-4fab-8012-4f78308df9fb" />

### Step 4: Ping from the Counseling Center

**Counseling-PC: Desktop > Command Prompt**
```
ping <North-Clinic-PC IP>
```

**Why I ran this:** Confirms the Counseling VLAN routes to the rest of the network through the Fa0/1 trunk on South-Core.

**Result:** Replies received.

> <img width="706" height="620" alt="image" src="https://github.com/user-attachments/assets/fe3ac041-4184-4e01-867d-379226fca3e5" />

---

##  DNS Server Configuration

### Step 1: Assign the static IP

**DNS-Server: Desktop > IP Configuration > Static**

| Field | Value |
|---|---|
| IPv4 Address | 10.20.6.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.20.6.1 |
| DNS Server | 10.20.6.2 |

**Why I did this:** Clients need a fixed address for the DNS server so DHCP can hand it out.

**Result:** Server addressed in VLAN 1.

### Step 2: Enable DNS and create A records

**DNS-Server: Services > DNS > On**

| Name | Type | Address |
|---|---|---|
| ns.twenty.com | A Record | 10.20.6.2 |
| dhcp.twenty.com | A Record | 10.20.6.3 |

**Why I did this:** A records map each server's hostname to its IP so clients can reach servers by name.

**Result:** Both records added.

> <img width="691" height="346" alt="image" src="https://github.com/user-attachments/assets/2d52a2e6-eb79-4282-896f-7da5ded679f3" />

### Step 3: Update the DHCP pools with the DNS server

**DHCP-Server: Services > DHCP**

For each pool I selected the row, changed **DNS Server** to `10.20.6.2`, and clicked **Save**.

**Why I did this:** Clients learn their DNS server from DHCP, so every pool needs it. Save updates the selected pool, while Add would create a duplicate.

**Result:** Every pool shows 10.20.6.2 as the DNS server.

### Step 4: Renew client leases

**Each PC: Desktop > Command Prompt**
```
ipconfig /release
ipconfig /renew
ipconfig /all
```

**Why I ran this:** PCs keep their old lease until it renews, so they would not pick up the new DNS setting on their own.

**Result:** `ipconfig /all` shows DNS Server 10.20.6.2.

### Step 5: Verify name resolution

**North-Clinic-PC: Desktop > Command Prompt**
```
nslookup ns.twenty.com
nslookup dhcp.twenty.com
ping dhcp.twenty.com
```

**Why I ran this:** Confirms the client can query the DNS server and reach a server by name.

**Result:** ns.twenty.com resolved to 10.20.6.2 and dhcp.twenty.com resolved to 10.20.6.3. The ping by name got replies.

> <img width="413" height="436" alt="image" src="https://github.com/user-attachments/assets/2a80fa38-ada3-4786-8da4-c7286a28eead" />

---
##  Bonus Activities

### Bonus 1: Finish the South Wing

**South-Core, South-Wing-Edge, South PCs**

I configured South-Core with the same VLANs and trunks as North-Core, and South-Wing-Edge with the same port layout as North-Wing-Edge (see [Core Switch Configuration](#-core-switch-configuration) and [Edge Switch Configuration](#-edge-switch-configuration)). Then I set South-Clinic-PC, South-Visitor-PC, and South-Office-PC to DHCP.

**Why I did this:** Building out the second wing shows the design scales without any changes on Hospital-Router, since the VLANs and gateways already existed.

**Result:** All three South PCs received addresses from their VLAN pools and could ping the North Wing PCs.

> <img width="365" height="889" alt="image" src="https://github.com/user-attachments/assets/3668633e-c549-4006-9187-77d8a27c2fbe" />

> <img width="532" height="667" alt="image" src="https://github.com/user-attachments/assets/b5f96777-b60b-4cdd-8976-674bfc2b02c0" />

### Bonus 2: Counseling Center Edge Switch and Client

**South-Core, Counseling-Edge, Counseling-PC**

I added a trunk on South-Core Fa0/1 to Counseling-Edge, assigned Fa0/1 to Fa0/6 on Counseling-Edge to VLAN 40, and set Counseling-PC to DHCP.

**Why I did this:** The Counseling Center gets its own VLAN and switch to keep mental health practice traffic separate from the rest of the facility.

**Result:** Counseling-PC received an address in 10.20.7.0/24 with gateway 10.20.7.1 and could ping PCs in the North and South Wings.

> <img width="689" height="290" alt="image" src="https://github.com/user-attachments/assets/c1f7b872-13b7-4a7b-ab30-efc83f95db48" />

### Bonus 3: Web Server in the Data Center

**Web-Server: Desktop > IP Configuration > Static**

I added a Server-PT named Web-Server and connected it to Data-Center-Core Fa0/3 with a copper straight-through cable.

| Field | Value |
|---|---|
| IPv4 Address | 10.20.6.4 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.20.6.1 |
| DNS Server | 10.20.6.2 |

**Why I did this:** A web server is a typical data center service. It sits in VLAN 1 with the other servers, so it needs a static address in 10.20.6.0/24.

**Result:** Web-Server addressed in VLAN 1.

**Web-Server: Services > HTTP > On**

**Why I did this:** The HTTP service has to be running for clients to load the web page.

**Result:** HTTP service on.

**DNS-Server: Services > DNS**

| Name | Type | Address |
|---|---|---|
| www.twenty.com | A Record | 10.20.6.4 |

**Why I did this:** The A record lets clients reach the web server by name instead of by IP.

**Result:** Record added.

**North-Clinic-PC: Desktop > Command Prompt**
```
nslookup www.twenty.com
```

**Why I ran this:** Confirms the new record resolves before testing the page.

**Result:** www.twenty.com resolved to 10.20.6.4.

**North-Clinic-PC: Desktop > Web Browser**

I browsed to `www.twenty.com`.

**Why I did this:** Confirms the full path works: DNS resolution, routing to VLAN 1, and the HTTP service on the server.

**Result:** The default Packet Tracer web page loaded.

> <img width="927" height="684" alt="image" src="https://github.com/user-attachments/assets/cf9157d7-fbc5-4706-8dcf-055a90927b36" />
<img width="694" height="281" alt="image" src="https://github.com/user-attachments/assets/cbd7de1b-d003-4ff5-b2da-628ccb8e5abf" />
<img width="695" height="385" alt="image" src="https://github.com/user-attachments/assets/100d3844-7c8d-400e-a019-3b02be548731" />
<img width="694" height="397" alt="image" src="https://github.com/user-attachments/assets/e12a54eb-31c2-41d3-9829-686a52565721" />
---

## 💭 Reflection

- Doing VLSM largest first kept the /23 subnets on clean boundaries and left the /24s packed right after them with no gaps.
- The 3650 needs a power supply added in the Physical tab before any port works, which is easy to miss since the other switches power on by themselves.
- On the multilayer switch, `switchport trunk encapsulation dot1q` has to come before `switchport mode trunk`. The 2960s do not need it because they only support 802.1Q.
- VLAN 1 on the router is shut down by default, so `no shutdown` on the SVI matters.
- DHCP across subnets depends on two things: the helper address on each client SVI, and a default gateway on the DHCP server so offers can get back.
- When editing a DHCP pool in Packet Tracer, Save updates the selected pool and Add makes a new one. Clients also need a renew to pick up changes.
- Laying out the topology by tier (Border, Core, Edge) made it much easier to read, and putting the data center in the Core row matches how the hierarchical model is drawn.

---