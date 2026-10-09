# Lab 6-2: NAT PAT (Port Address Translation)

## Objective
Configure PAT (Port Address Translation) on Router1 so that all private PCs on the 192.168.0.0/24 network share a single public IP address (30.0.0.120) when communicating with the external server (20.0.0.2). Unlike static NAT (one-to-one) or dynamic NAT (pool of equal size), PAT lets many inside hosts share one outside address by tracking connections with port numbers.

## Topology

| Device | Role | Connects To |
|---|---|---|
| PC0–PC5 | Client PCs | 2960-24TT Switch |
| 2960-24TT Switch | L2 Switch | Router1 Fa0/0 |
| Router1 (1841) | NAT device, 192.168.0.0/24 LAN | Router2 via Serial 0/0/0 |
| Router2 (1841) | Routes to server network | Server0 via Fa0/0 |
| Server0 | External server | Router2 Fa0/0 |

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC0 | NIC | 192.168.0.2 | 255.255.255.0 | 192.168.0.1 |
| PC1 | NIC | 192.168.0.3 | 255.255.255.0 | 192.168.0.1 |
| PC2 | NIC | 192.168.0.4 | 255.255.255.0 | 192.168.0.1 |
| PC3 | NIC | 192.168.0.5 | 255.255.255.0 | 192.168.0.1 |
| PC4 | NIC | 192.168.0.6 | 255.255.255.0 | 192.168.0.1 |
| PC5 | NIC | 192.168.0.7 | 255.255.255.0 | 192.168.0.1 |
| Router1 | Fa0/0 | 192.168.0.1 | 255.255.255.0 | — |
| Router1 | Serial 0/0/0 | 30.0.0.1 | 255.0.0.0 | — |
| Router2 | Serial 0/0/0 | 30.0.0.2 | 255.0.0.0 | — |
| Router2 | Fa0/0 | 20.0.0.1 | 255.0.0.0 | — |
| Server0 | NIC | 20.0.0.2 | 255.0.0.0 | 20.0.0.1 |

## PAT Configuration Summary

| Setting | Value |
|---|---|
| Inside network | 192.168.0.0/24 |
| NAT pool name | test |
| Public (outside) IP | 30.0.0.120 |
| Access list | 1 (permits 192.168.0.0/24) |
| Overload | Yes — allows many inside hosts to share the one public IP |

## Device Configuration

### Router1

```text
enable
configure terminal
hostname R1
interface fastEthernet 0/0
ip address 192.168.0.1 255.255.255.0
no shutdown
exit
interface serial 0/0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

### Router2

```text
enable
configure terminal
hostname R2
interface fastEthernet 0/0
ip address 20.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 30.0.0.2 255.0.0.0
no shutdown
exit
```

Router2 needs no static route — 30.0.0.0/8 is directly connected to it via the serial link, which is where the PAT address (30.0.0.120) lives.

## Setting NAT Interfaces (Router1)

```text
interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
```

## Configuring PAT (Router1)

Create the NAT address pool — just the one public IP, 30.0.0.120:

```text
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

Create an access list defining which inside addresses can use that pool:

```text
access-list 1 permit 192.168.0.0 0.0.0.255
```

Tie it together with `overload` — this is what makes it PAT instead of plain dynamic NAT. It lets all hosts on 192.168.0.0/24 share the single 30.0.0.120 address, distinguished by port number:

```text
ip nat inside source list 1 pool test overload
```

## Verification

**Before PAT configured:**

```text
ping 20.0.0.2
```

Fails — no translation exists yet, so Router2 has no way to route a reply back to a 192.168.0.0 address it doesn't know.

**After PAT configured:**

Opened a browser on multiple PCs to `http://20.0.0.2` — all connected successfully at the same time, sharing the single public IP.

On Router1:

```text
show ip nat translations
```

```text
Pro  Inside global      Inside local       Outside local      Outside global
tcp  30.0.0.120:1024    192.168.0.3:1025   20.0.0.2:80        20.0.0.2:80
tcp  30.0.0.120:1025    192.168.0.2:1025   20.0.0.2:80        20.0.0.2:80
```

This confirms PAT is working — two different inside PCs (192.168.0.2 and 192.168.0.3) are both mapped to the same outside global address (30.0.0.120), distinguished only by port number (1024 vs. 1025).

## Screenshot
<img width="562" height="102" alt="image" src="https://github.com/user-attachments/assets/d4136add-2245-43fe-badb-234bdb323420" />
