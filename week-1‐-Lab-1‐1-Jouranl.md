# Simple Network - Hardware Lab

> **Date:** Aug 31, 2026
> **Environment:** Physical Cisco gear (1841 router, 2960 switches) + Kali Linux bootable workstations

## Intro

This lab had us build a simple two-subnet network using real Cisco hardware: one 1841 router bridging two 2960 switches, each switch connecting to a workstation (a "Foster" laptop and a "Skiff" server, both booted from Kali Linux thumbdrives). The goal was to console into the router over a USB serial cable, configure IP addressing on both FastEthernet interfaces, set static IPs on the two end devices, and confirm end-to-end connectivity with a successful ping across the router.

## Topology

- 1841 CNCS Router - center of the topology, connects the two switches
- 2960-24TT "Foster Switch" - connects to Foster laptop, subnet 192.168.3.0/24
- 2960-24 "Skiff Switch" - connects to Skiff Server, subnet 192.168.1.0/24
- Router interfaces used: FastEthernet0/0 (Foster side) and FastEthernet0/1 (Skiff side), Ethernet only, no serial ports

<img width="791" height="562" alt="{274A31AB-3CA1-4BF6-A95F-F60F1E443F5A}" src="https://github.com/user-attachments/assets/e401fb70-e08f-422b-b587-97167123f0c8" />

## Step 1: Physical Cabling

What I did: Connected all gear with straight-through Ethernet cables per the diagram: laptop to Foster switch, Foster switch to router Fa0/0, router Fa0/1 to Skiff switch, Skiff switch to server.

Why: The lab spec calls for Ethernet-only connections into the router (not the serial ports).

Result: Link lights came up on all connected ports once the switches were powered on.

## Step 2: Console into the 1841

Machine: Workstation to Router (via USB console cable)

What I did:
1. Plugged the light-blue USB serial console cable into the workstation's USB port
2. Opened Device Manager to find the assigned COM port
3. Connected the other end of the cable to the router's console port (also light blue)
4. Powered on the router
5. Opened PuTTY on the workstation
6. Under Connection > Serial, set:
   - Serial line: COM port from step 2
   - Speed: 9600
   - Data bits: 8
   - Parity: none
   - Stop bits: 1
   - Flow control: none
7. Under Session, selected Serial connection type and entered the same COM port
8. Clicked Open, hit Enter, and got a Router> prompt

Why I did this: A brand-new or reset router has no IP configured yet, so the only way in is a direct console connection rather than SSH/Telnet.

Result: Got console access, confirmed with a Router> prompt.

## Step 3: Configure Router Interfaces

Machine: Router (via PuTTY/COM8)

Router>enable
Password:
Router#configure terminal
Enter configuration commands, one per line. End with CNTL/Z.
Router(config)#interface FastEthernet0/0
Router(config-if)#ip address 192.168.3.1 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface FastEthernet0/1
Router(config-if)#ip address 192.168.1.1 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#exit
Router#


Why I ran this: Fa0/0 needed to be gateway for the Foster subnet (192.168.3.0/24) and Fa0/1 needed to be gateway for the Skiff subnet (192.168.1.0/24), so each interface got the .1 address on its own subnet. "no shutdown" was required since interfaces come up administratively down by default.

Result: Router logged "%SYS-5-CONFIG_I: Configured from console by console," confirming the config was accepted. Both interfaces came up.

<img width="694" height="526" alt="{52A7B045-F0D8-48C8-B7B7-474E4F73ABBF}" src="https://github.com/user-attachments/assets/a9d9c148-bf2f-4dbd-93d3-fd1dca9d45bc" />

## Step 4: Configure Workstation IPs

Machine: Foster laptop (Kali)

Set a manual IPv4 address under Wired connection 1 > IPv4 Settings:

| Address | Netmask | Gateway |
|---|---|---|
| 192.168.3.2 | 24 | 192.168.3.1 |

Why: The laptop lives on the Foster subnet, so it needed an address in 192.168.3.0/24 with the router's Fa0/0 as its default gateway.

<img width="862" height="695" alt="{8F8DCFCB-561D-41C1-A790-4F6A1EE5864C}" src="https://github.com/user-attachments/assets/d635a60b-f028-4f55-b21f-8973d9597ab5" />

Machine: Skiff server (Kali)

Set a manual IPv4 address the same way:

| Address | Netmask | Gateway |
|---|---|---|
| 192.168.1.2 | 24 | 192.168.1.1 |

Why: The server lives on the Skiff subnet, so it needed an address in 192.168.1.0/24 with the router's Fa0/1 as its default gateway.

<img width="816" height="565" alt="{0F9D5800-C90A-4337-A4FF-60D97AFEA685}" src="https://github.com/user-attachments/assets/331e2b67-8702-4452-9940-be91867c3efc" />

## Step 5: Verify Connectivity

Machine: Skiff server terminal

$ ping 192.168.1.1 -c3
PING 192.168.1.1 (192.168.1.1) 56(84) bytes of data.
64 bytes from 192.168.1.1: icmp_seq=1 ttl=255 time=2.79 ms
64 bytes from 192.168.1.1: icmp_seq=2 ttl=255 time=0.995 ms
64 bytes from 192.168.1.1: icmp_seq=3 ttl=255 time=0.996 ms
--- 192.168.1.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2004ms

$ ping 192.168.3.2 -c3
PING 192.168.3.2 (192.168.3.2) 56(84) bytes of data.
64 bytes from 192.168.3.2: icmp_seq=1 ttl=63 time=1.63 ms
64 bytes from 192.168.3.2: icmp_seq=2 ttl=63 time=0.888 ms
64 bytes from 192.168.3.2: icmp_seq=3 ttl=63 time=1.08 ms
--- 192.168.3.2 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2004ms


Why I ran this: The first ping confirms the server can reach its own default gateway (Fa0/1). The second confirms full end-to-end routing across the router to the Foster laptop on the other subnet. Note ttl=63 vs ttl=255 for the directly connected router interface, which confirms the packet actually crossed a router hop.

Result: 0% packet loss both ways, connectivity confirmed in both directions.

<img width="789" height="602" alt="{AECDE988-FB99-4812-8A33-1B63CD6577C5}" src="https://github.com/user-attachments/assets/b1d0fdc7-9dde-44b8-831d-3fe5485cecd5" />

Machine: Foster laptop terminal (return traffic check)

$ ping 192.168.3.1
64 bytes from 192.168.3.1: icmp_seq=1 ttl=255 time=0.927 ms
...
$ ping 192.168.1.2
64 bytes from 192.168.1.2: icmp_seq=1 ttl=63 time=0.559 ms
...


Why I ran this: Confirmed the reverse path works too, laptop to its own gateway (Fa0/0) and laptop to the server across the router.

Result: 0% packet loss on both, ttl=63 on the cross-subnet ping again confirms the router hop.

<img width="836" height="711" alt="{48ADE9FE-39C3-4B40-B740-A3B3306E4F32}" src="https://github.com/user-attachments/assets/e043a508-5a4d-463b-a318-2cefd7fb5e38" />

## Troubleshooting

- Typing "configure terminal" from user EXEC mode (Router>) failed. Needed to run "enable" first to reach privileged EXEC (Router#) before "configure terminal" would work.
- "fastEthernet 0/0" and "FastEthernet0/0" (with a space) both threw "Invalid input detected." Correct syntax is "interface FastEthernet0/0" with no space before the slot/port.
- "ip address 192.168.3.1" alone gave "% Incomplete command." IOS requires the subnet mask on the same line: "ip address 192.168.3.1 255.255.255.0."

## Reflection

- Router IOS syntax is picky about spacing and complete commands. Small differences (a stray space, a missing mask) throw errors that look cryptic until you've seen them once.
- Seeing ttl=255 vs ttl=63 in ping output was a good way to visually confirm whether traffic actually routed through a hop or just reached a directly connected device.
- Console access via USB-to-serial is the fallback for a router with zero configuration, since there's no IP to SSH/Telnet into yet.