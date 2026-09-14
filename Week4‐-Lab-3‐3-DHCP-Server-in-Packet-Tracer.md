> **Course:** NET-330
> **Lab:** DHCP in Packet Tracer
> **Topology:** East-Core-Switch-01 / West-Core-Switch-01 (3560-24PS), East/West Edge switches (2960-24TT)
> **Network:** 10.20.0.0/16

This entry covers setting up a DHCP server in Packet Tracer to replace static IP addressing across all client VLANs, configuring DHCP relay so requests can cross the router, and fixing some leftover addressing from the starter file along the way.

## Setting Up the DHCP Server

**Machine:** DHCP-01 (Server-PT)

Renamed the generic server from the lab prep to `DHCP-01` under Config → Global Settings, then gave it a static IP inside the management subnet so it would be reachable for relay later.

**Config tab → FastEthernet0:**
- IP Address: `10.20.14.2`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `10.20.14.1`

**Why I did this:** DHCP-01 needed a fixed address that both the local VLAN 1 clients and the `ip helper-address` commands on East-Core-Switch-01 could reliably point to.

**Result:** Server renamed and addressed correctly on the management subnet.

<img width="693" height="263" alt="image" src="https://github.com/user-attachments/assets/2783f515-e147-4e34-91b3-7abfd862ffcb" />

## Creating the DHCP Pools

**Machine:** DHCP-01 → Services tab → DHCP

Turned the DHCP service on, then edited the default `serverPool` and added a pool for each VLAN.

| Pool | Gateway | Mask | Start IP |
|---|---|---|---|
| serverPool | 10.20.14.1 | 255.255.255.0 | 10.20.14.100 |
| FacStaff | 10.20.15.1 | 255.255.255.0 | 10.20.15.20 |
| Student | 10.20.12.1 | 255.255.254.0 | 10.20.12.20 |
| Lab1 | 10.20.16.129 | 255.255.255.192 | 10.20.16.150 |
| Lab2 | 10.20.16.1 | 255.255.255.128 | 10.20.16.20 |

**Why I did this:** `serverPool` is the default pool and can't be removed, so instead of deleting it I repointed it to cover VLAN 1 Management. Each additional VLAN needed its own pool with a gateway matching that VLAN's router address, and a subnet mask matching its actual size from the VLSM table.

**Result:** All five pools showing correctly in the pool list with the right gateway, mask, and max users for each VLAN.

<img width="511" height="481" alt="image" src="https://github.com/user-attachments/assets/0edd9278-b21c-4291-a7d2-4b75cd478afb" />

## Testing the DHCP Server

**Machine:** test workstation on East-Core-Switch-01, FastEthernet0/4 (VLAN 1)

Added a PC directly to East-Core-Switch-01 and set it to pull an address from DHCP.

**Terminal: test PC, Command Prompt**

ipconfig /release
ipconfig /renew
ipconfig /all


**Why I ran this:** Wanted to confirm the server was actually leasing addresses before relying on it for every other VLAN.

**Result:** PC leased an address starting at `10.20.14.100` with mask `255.255.255.0` and gateway `10.20.14.1`, confirming `serverPool` worked.

<img width="698" height="292" alt="image" src="https://github.com/user-attachments/assets/189d72a2-38e5-46f0-97da-b58918b1c9c1" />
<img width="567" height="499" alt="image" src="https://github.com/user-attachments/assets/c0cd7837-9dd2-4bba-878b-89f03d14fe32" />

## Fixing VLAN Interface Addressing

**Machine:** East-Core-Switch-01, CLI

Before setting up relay, checked the VLAN interfaces and found that VLAN100, VLAN110, VLAN130, and VLAN140 still had leftover `10.34.x.x` addresses from the starter file. Only VLAN1 had the correct `10.20.x.x` address.

**Terminal: east-csw-01**

show ip interface brief


**Why I ran this:** Needed to see the current state of every VLAN interface before configuring relay, since `ip helper-address` is useless if the interface it's on has the wrong subnet.

**Result:** Confirmed VLAN100, 110, 130, and 140 were still on `10.34.x.x` addressing.

**Terminal: east-csw-01**

enable
configure terminal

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

end
write memory


**Why I ran this:** Each VLAN interface needed to be updated to match this network's actual VLSM subnetting, replacing the old placeholder addresses.

**Result:** `show ip interface brief` confirmed all five VLAN interfaces now showing correct `10.20.x.x` addresses and up/up status.

<img width="570" height="118" alt="image" src="https://github.com/user-attachments/assets/22c4a437-bc21-4f09-a20a-d64cac76402c" />

## Configuring DHCP Relay

**Machine:** East-Core-Switch-01, CLI

**Terminal: east-csw-01**

configure terminal

interface vlan 100
ip helper-address 10.20.14.2
exit

interface vlan 110
ip helper-address 10.20.14.2
exit

interface vlan 130
ip helper-address 10.20.14.2
exit

interface vlan 140
ip helper-address 10.20.14.2
exit

end
write memory


**Why I ran this:** DHCP requests are broadcasts and can't cross a router on their own. `ip helper-address` tells East-Core-Switch-01 to forward DHCP broadcasts coming in on each user VLAN to DHCP-01 as a unicast packet instead. VLAN1 didn't need this since it's on the same broadcast domain as the server.

**Result:** Confirmed with `show running-config` that all four VLAN interfaces had the helper-address applied and the config saved successfully.

<img width="452" height="523" alt="image" src="https://github.com/user-attachments/assets/a3ace288-c5bf-42aa-b3b4-54e9ed4c1941" />

## Switching Clients to DHCP

**Machine:** all FacStaff, Student, and Lab PCs/laptops (East and West side)

Went into each device's Desktop → IP Configuration and switched from Static to DHCP.

**Terminal: example client, Command Prompt**

ipconfig /renew


**Why I did this:** Once relay was in place, clients on VLAN100, 110, 130, and 140 needed to actually request their addresses through DHCP instead of using the static config left over from the previous lab.

**Result:** Every client leased a `10.20.x.x` address matching its VLAN's pool, with the correct gateway and subnet mask.

<img width="693" height="267" alt="image" src="https://github.com/user-attachments/assets/721b591a-4282-4232-9df8-53d8314d85f4" />
<img width="696" height="302" alt="image" src="https://github.com/user-attachments/assets/f18d1e86-3f67-49f7-a843-ee2ed05dc2ac" />
<img width="408" height="155" alt="image" src="https://github.com/user-attachments/assets/cf3c03dd-fe62-49bf-abbc-0396169fc0e5" />

Verified connectivity across VLANs:

**Terminal: example client, Command Prompt**

ping 10.20.15.1
ping 10.20.12.1
ping 10.20.16.1
ping 10.20.16.129


**Why I ran this:** Wanted to confirm inter-VLAN routing still worked correctly now that every client had a DHCP-leased address instead of static.

**Result:** All pings succeeded with 0% loss.

<img width="496" height="833" alt="image" src="https://github.com/user-attachments/assets/8bb77f22-467e-42ea-a650-5c422d50eb2f" />

## Troubleshooting

- Found leftover `10.34.x.x` static addresses on VLAN100, 110, 130, and 140 interfaces on East-Core-Switch-01 from the starter file. Caught this with `show ip interface brief` before configuring relay, since the helper-address commands would have pointed at the wrong subnets otherwise.
- Student-01 had a stale ARP or DHCP lease during testing and needed `ipconfig /release` followed by `ipconfig /renew` instead of just `/renew` to pick up the new pool address.

## Reflection

- Learned that `ip helper-address` has to go on the VLAN interface actually receiving the broadcast, not on the server side, and it needs the DHCP server's real IP, not a broadcast or network address.
- Realized `serverPool` can't be deleted, so reusing it for VLAN1 Management instead of trying to remove it saved a step.
- Checking `show ip interface brief` early caught a config issue (leftover starter-file addressing) that would have caused a confusing failure further into the lab.
- Subnet mask mistakes are easy to make with the odd-sized VLANs (/23, /25, /26) and are worth double-checking against the subnet table before saving each pool.