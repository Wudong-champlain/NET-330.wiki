# NAT Lab 3 — Champlain Example Lab

## Objective
Build a multi-router network (Champlain backbone + BT Telecom) and configure two types of NAT on the CC Border Router:
1. **PAT (Port Address Translation)** — so Foster and Skiff PCs (private 192.168.x.x) can share one public IP to reach the BT Telecom Server.
2. **Static NAT** — so the BT Telecom Server can reach the Ireland DC Pub Web Server using a public address instead of its private one.

## Topology

| Device | Role | Connects To |
|---|---|---|
| Burlington Telecom Router | External/ISP router | BT Server, CC Border Router |
| Burlington Telecom Server | External server | BT Router |
| CC Border Router | NAT device | BT Router, CC Core Switch |
| CC Core Switch | L2 switch (backbone) | CC Border, Foster Dist., Ireland DC, Skiff Dist. routers |
| Foster Distribution Router | Edge router | CC Core Switch, Foster Edge SW |
| Ireland DC Router | Edge router | CC Core Switch, Ireland DC Edge SW |
| Skiff Distribution Router | Edge router | CC Core Switch, Skiff Edge SW |
| Foster PC1, PC2 | Client PCs | Foster Edge SW |
| Skiff PC1, PC2 | Client PCs | Skiff Edge SW |
| Internal SRV, Pub Web SRV | Servers | Ireland DC Edge SW |

## Subnet Table

| Network | CIDR |
|---|---|
| BT Server Net | 153.104.18.0/24 |
| CC–BT Net (Champlain Public Network) | 219.93.144.0/24 |
| CC Backbone | 192.168.100.0/24 |
| Skiff | 192.168.1.0/24 |
| Foster | 192.168.3.0/24 |
| IDC | 192.168.7.0/24 |

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Skiff PC1 | NIC | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| Skiff PC2 | NIC | 192.168.1.3 | 255.255.255.0 | 192.168.1.1 |
| Foster PC1 | NIC | 192.168.3.2 | 255.255.255.0 | 192.168.3.1 |
| Foster PC2 | NIC | 192.168.3.3 | 255.255.255.0 | 192.168.3.1 |
| Internal SRV | NIC | 192.168.7.2 | 255.255.255.0 | 192.168.7.1 |
| Pub Web SRV | NIC | 192.168.7.3 | 255.255.255.0 | 192.168.7.1 |
| BT Server | NIC | 153.104.18.2 | 255.255.255.0 | 153.104.18.1 |

## NAT Configuration Summary

| Type | Device | Inside Local | Inside Global |
|---|---|---|---|
| PAT (dynamic, overloaded) | CC Border | 192.168.1.0/24 + 192.168.3.0/24 | 219.93.144.100 (shared) |
| Static NAT | CC Border | 192.168.7.3 (Pub Web SRV) | 219.93.144.101 |

## Device Configuration

### BT Router

```text
enable
configure terminal
hostname BT-Router
interface fastEthernet 0/0
ip address 153.104.18.1 255.255.255.0
no shutdown
exit
interface fastEthernet 0/1
ip address 219.93.144.2 255.255.255.0
no shutdown
exit
exit
show ip interface brief
```

No static routes needed on BT Router — both 153.104.18.0/24 and 219.93.144.0/24 are directly connected.

### CC Border Router

```text
enable
configure terminal
hostname CC-Border
interface fastEthernet 0/0
ip address 192.168.100.1 255.255.255.0
no shutdown
exit
interface fastEthernet 0/1
ip address 219.93.144.1 255.255.255.0
no shutdown
exit
exit
show ip interface brief
```

### Foster Distribution Router

```text
enable
configure terminal
hostname Foster-Dist
interface fastEthernet 0/0
ip address 192.168.100.2 255.255.255.0
no shutdown
exit
interface fastEthernet 0/1
ip address 192.168.3.1 255.255.255.0
no shutdown
exit
exit
show ip interface brief
```

### Ireland DC Router

```text
enable
configure terminal
hostname Ireland-DC
interface fastEthernet 0/0
ip address 192.168.100.3 255.255.255.0
no shutdown
exit
interface fastEthernet 0/1
ip address 192.168.7.1 255.255.255.0
no shutdown
exit
exit
show ip interface brief
```

### Skiff Distribution Router

```text
enable
configure terminal
hostname Skiff-Dist
interface fastEthernet 0/0
ip address 192.168.100.4 255.255.255.0
no shutdown
exit
interface fastEthernet 0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
exit
show ip interface brief
```

## Routing

### Foster-Dist

```text
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.100.1
exit
```

### Ireland-DC

```text
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.100.1
exit
```

### Skiff-Dist

```text
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.100.1
exit
```

### CC-Border

```text
enable
configure terminal
ip route 192.168.1.0 255.255.255.0 192.168.100.4
ip route 192.168.3.0 255.255.255.0 192.168.100.2
ip route 192.168.7.0 255.255.255.0 192.168.100.3
ip route 153.104.18.0 255.255.255.0 219.93.144.2
exit
```

## Goal 2 — PAT on CC-Border (Skiff + Foster → BT Server)

```text
enable
configure terminal
interface fastEthernet 0/0
ip nat inside
exit
interface fastEthernet 0/1
ip nat outside
exit
ip nat pool test 219.93.144.100 219.93.144.100 netmask 255.255.255.0
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.3.0 0.0.0.255
ip nat inside source list 1 pool test overload
exit
```

Note: the access list needs one `permit` line per private network being translated (Skiff and Foster), since both share the same PAT pool.

## Goal 3 — Static NAT on CC-Border (BT Server → Pub Web Server)

```text
enable
configure terminal
ip nat inside source static 192.168.7.3 219.93.144.101
exit
```

Reuses the same `ip nat inside`/`ip nat outside` interfaces already marked for PAT — no need to redefine them.

## Verification

**Routing checkpoint** (before NAT), from Skiff PC1:
```text
ping 192.168.100.1
```
Succeeded — confirms LAN and default-route config.

**PAT checkpoint**, from Skiff PC1:
```text
ping 153.104.18.2
```
Succeeded. On CC-Border:
```text
show ip nat translations
```
```text
Pro  Inside global      Inside local       Outside local      Outside global
icmp 219.93.144.100:5   192.168.1.2:5      153.104.18.2:5     153.104.18.2:5
icmp 219.93.144.100:6   192.168.1.2:6      153.104.18.2:6     153.104.18.2:6
```

**Static NAT checkpoint**, from BT Server:
```text
ping 219.93.144.101
```
Succeeded. Browser test to `http://219.93.144.101` loaded the Pub Web Server's page.

## Troubleshooting Notes

- **Check IP addressing on every PC/server first.** The BT Server's IPv4 address and subnet mask were blank in the starter file, which blocked all testing until it was set manually.
- **`enable` must come before `configure terminal`.** If the prompt shows `Router>` (not `Router#`), `configure terminal` and `ip route` commands will be rejected with "Invalid input detected" — run `enable` first to reach privileged EXEC mode.
- **`show` commands need privileged EXEC mode too, in most cases.** After finishing a `configure terminal` session, `exit` back to the `Router#` prompt before running commands like `show ip interface brief` or `show ip nat translations` — IOS will reject them from inside `(config)#` with "Invalid input detected."
- **A static route's next-hop can't be the router's own interface.** Entering `ip route 153.104.18.0 255.255.255.0 219.93.144.1` on CC-Border failed with "%Invalid next hop address (it's this router)" because 219.93.144.1 is CC-Border's own Fa0/1 address. The correct next hop was BT-Router's interface, 219.93.144.2 — confirmed by checking `show ip interface brief` on BT-Router.
- **A few lost pings right after a NAT/route change is normal.** The first 1–3 ping attempts often time out while ARP resolves and the NAT translation table entry is created; later pings in the same test succeed.

## Screenshot
<img width="1398" height="956" alt="image" src="https://github.com/user-attachments/assets/8414721b-4407-42ef-8366-c9593955af6a" />
<img width="465" height="347" alt="image" src="https://github.com/user-attachments/assets/5aa911be-0c64-4fdb-9976-27d421ca8efe" />

