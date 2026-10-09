# Lab 6-1: Static NAT

## Objective
Configure static NAT on R1 to translate a web server's private IP address (10.0.0.2) to a public address (50.0.0.1), making it reachable from the 30.0.0.0/8 network.

## Topology

| Device | Role | Connects To |
|---|---|---|
| PC0, PC1, PC2 | Client PCs | 2960-24TT Switch |
| 2960-24TT Switch | L2 Switch | R0 Fa0/0 |
| R0 (1841) | Edge router, 30.0.0.0/8 LAN | R1 via Serial 0/0/0 |
| R1 (1841) | Edge router, 10.0.0.0/8 LAN + NAT | Server-PT via Fa0/0 |
| Server-PT ("Us") | Web server | R1 Fa0/0 |

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC0 | NIC | 30.0.0.2 | 255.0.0.0 | 30.0.0.1 |
| PC1 | NIC | 30.0.0.3 | 255.0.0.0 | 30.0.0.1 |
| PC2 | NIC | 30.0.0.4 | 255.0.0.0 | 30.0.0.1 |
| R0 | Fa0/0 | 30.0.0.1 | 255.0.0.0 | — |
| R0 | Serial 0/0/0 | 20.0.0.1 | 255.0.0.0 | — |
| R1 | Serial 0/0/0 | 20.0.0.2 | 255.0.0.0 | — |
| R1 | Fa0/0 | 10.0.0.1 | 255.0.0.0 | — |
| Server-PT (Us) | NIC | 10.0.0.2 | 255.0.0.0 | 10.0.0.1 |

## Static NAT Mapping

| Inside Local (Private) | Inside Global (Public/NAT) |
|---|---|
| 10.0.0.2 | 50.0.0.1 |

## Device Configuration

### R1

```text
enable
configure terminal
hostname R1
interface fastEthernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
exit
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

### R0

```text
enable
configure terminal
hostname R0
interface fastEthernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown
exit
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

## Setting NAT Interfaces (R1)

```text
interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
```

## Commands for Static NAT (R1)

```text
ip nat inside source static 10.0.0.2 50.0.0.1
```


This maps the server's private address (10.0.0.2) to the public address (50.0.0.1) so PCs on the 30.0.0.0/8 network can reach it without knowing the real internal IP.

## Verification

**Before NAT:**
- `ping 20.0.0.1` from a PC → success
- `ping 30.0.0.1` from a PC → success
- `ping 10.0.0.2` from a PC → fails (no route to inside private address)

**After NAT:**
- `ping 50.0.0.1` from a PC → success
- Browser → `http://50.0.0.1` → loads the web page hosted on Server-PT

## Screenshot
<img width="621" height="507" alt="image" src="https://github.com/user-attachments/assets/2abf9123-dbc8-4585-8ff8-55a1cd360fb2" />
