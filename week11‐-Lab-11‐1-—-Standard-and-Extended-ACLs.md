> **Date:** November 9, 2026
> **Course:** NET-330
> **Lab:** 11-1 — Standard and Extended ACLs
> **File:** EXT-ACL.pka

This lab configures named standard and extended ACLs across a three-router topology to restrict traffic between specific networks and to specific services on the internal servers.

## Topology

```
ISP ---- R1 ---- R2 ---- SW2 ---- PC1, PC2 (192.168.10.0/24)
          |        \---- SW3 ---- PC3, PC4 (192.168.11.0/24)
          |---- R3 ---- SW4 ---- PC5 (192.168.30.0/24)
          |---- SW1 ---- Mail Server, Web Server, File Server (192.168.20.0/24)
```

## Addressing Table

| Device | Interface | IP Address | Connects To |
|---|---|---|---|
| ISP | Serial0/0/0 | 200.200.200.2 | R1 Se0/2/0 |
| R1 | FastEthernet0/0 | 192.168.20.1 | SW1 (servers) |
| R1 | Serial0/0/0 | 10.1.1.2 | R2 Se0/0/0 |
| R1 | Serial0/1/0 | 10.2.2.1 | R3 Se0/0/0 |
| R1 | Serial0/2/0 | 200.200.200.1 | ISP Se0/0/0 |
| R2 | FastEthernet0/0 | 192.168.10.1 | SW2 (PC1, PC2) |
| R2 | FastEthernet0/1 | 192.168.11.1 | SW3 (PC3, PC4) |
| R2 | Serial0/0/0 | 10.1.1.1 | R1 Se0/0/0 |
| R3 | FastEthernet0/0 | 192.168.30.1 | SW4 (PC5) |
| R3 | Serial0/0/0 | 10.2.2.2 | R1 Se0/1/0 |

Servers: Mail Server 192.168.20.200, Web Server 192.168.20.201, File Server 192.168.20.210
Key PCs: PC3 192.168.11.10, PC5 192.168.30.10
Enable password used throughout: `cisco`

## Standard ACL on R3

Blocks the 192.168.11.0/24 network from reaching anything on R3's local network.

**R3**
```
enable
configure terminal
ip access-list standard STND-1
 deny 192.168.11.0 0.0.0.255
 permit any
exit
interface Serial0/0/0
 ip access-group STND-1 in
exit
end
copy running-config startup-config
```

Why I ran this: the activity requires a standard named ACL on R3 that denies traffic sourced from 192.168.11.0/24 and permits everything else, applied inbound on R3's Serial0/0/0 so the deny takes effect as traffic coming from R1 arrives at R3.

Result: PC3 (192.168.11.10) can no longer ping PC5 (192.168.30.10). PC1 (192.168.10.0/24) can still ping PC5.

## Extended ACL on R2

Blocks the 192.168.10.0/24 network from reaching the ISP host 200.200.200.1, while permitting everything else from that network.

**R2**
```
enable
configure terminal
ip access-list extended EXTEND-1
 deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
 permit ip any any
exit
interface Serial0/0/0
 ip access-group EXTEND-1 out
exit
end
copy running-config startup-config
```

Why I ran this: an extended ACL is needed because the filter has to match both source network and a specific destination host, which a standard ACL cannot do. Applied outbound on R2's Serial0/0/0, close to the source network, per the activity's instructions.

Result: PC1 cannot ping 200.200.200.1, but can still reach every other destination, including PC5.

## Bonus Extended ACL on R1

Blocks web (TCP 80) access to the Web Server and mail (TCP 25) access to the Mail Server, while leaving ping and all other traffic unaffected.

**R1**
```
enable
configure terminal
ip access-list extended BLOCK-WEB-MAIL
 deny tcp any host 192.168.20.201 eq 80
 deny tcp any host 192.168.20.200 eq 25
 permit ip any any
exit
interface FastEthernet0/0
 ip access-group BLOCK-WEB-MAIL out
exit
end
copy running-config startup-config
```

Why I ran this: applying the ACL outbound on R1's FastEthernet0/0 catches all traffic heading toward the servers regardless of which router it originated from, so one ACL on R1 covers both bonus conditions.

Result: ping to both servers still succeeds. The web browser fails to load 192.168.20.201, and a Telnet to 192.168.20.200 on port 25 fails to connect.

## Troubleshooting

Issue uncovered: the activity sheet's wording for the standard ACL said "inbound (serial 0/0/0) on Router 3" but also had a handwritten correction claiming that was a typo for R2. I built the first version of the ACL on R2 instead, applied inbound on FastEthernet0/1:

```
enable
configure terminal
ip access-list standard BLOCK-NET11
 deny 192.168.11.0 0.0.0.255
 permit any
exit
interface FastEthernet0/1
 ip access-group BLOCK-NET11 in
exit
end
```

Running Check Results showed Router2's ACL and Router3's ACL items both marked incorrect, with the assessment tree expecting a standard ACL named STND-1 on Router3, applied inbound on Serial0/0/0. Opening the activity's own instruction pages (through the in-Packet-Tracer PT Activity window) confirmed the ACL belongs on R3, not R2, and must be named STND-1.

Fix applied on R2 (remove the incorrect ACL):
```
enable
configure terminal
interface FastEthernet0/1
 no ip access-group BLOCK-NET11 in
exit
no ip access-list standard BLOCK-NET11
end
copy running-config startup-config
```

Then the standard ACL was built correctly on R3 as shown above. After the fix, Check Results marked both the Router2 (EXTEND-1) and Router3 (STND-1) ACL and Ports items as correct.

## Verification

| Test | Source | Destination | Expected Result | Observed |
|---|---|---|---|---|
| Standard ACL | PC3 | PC5 (192.168.30.10) | Fail | Fail |
| Standard ACL | PC1 | PC5 (192.168.30.10) | Succeed | Succeed |
| Extended ACL | PC1 | 200.200.200.1 | Fail | Fail |
| Extended ACL | PC1 | Any other host | Succeed | Succeed |
| Bonus Web | Any PC | Web Server (192.168.20.201), browser | Fail | Fail |
| Bonus Web | Any PC | Web Server (192.168.20.201), ping | Succeed | Succeed |
| Bonus Mail | Any PC | Mail Server (192.168.20.200), Telnet 25 | Fail | Fail |
| Bonus Mail | Any PC | Mail Server (192.168.20.200), ping | Succeed | Succeed |

Step 4 (VTY line restriction with ACL STND-2) was skipped per lab instructions and is not covered in this journal.

## Reflection

- The activity sheet's own correction note turned out to be wrong, and the only way to confirm the real requirement was to check the grading tool's Assessment Items tree and the activity's built-in instruction pages directly rather than trusting the printed sheet.
- Standard ACLs only match source address, so placement matters a lot. Putting STND-1 on R3 inbound filters traffic right as it reaches the destination network, which is the recommended placement for standard ACLs.
- Extended ACLs can match source and destination together, which is why EXTEND-1 on R2 could target one specific host (200.200.200.1) instead of blocking the whole ISP network.
- Applying the bonus ACL on R1's LAN-facing interface, rather than scoping it by source network, meant one ACL covered PCs from both R2 and R3 without needing a copy on each router.
