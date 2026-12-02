# Lab 06 — Campus Network: VLSM, Voice VLAN and DHCP Relay

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.6,_2.1,_3.3,_4.6-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

A small company network that brings the earlier labs together. I worked out the addressing myself with VLSM from a list of requirements. Each desk has an IP phone with a PC plugged into it, and both share one switch port: the phone goes into a voice VLAN, the PC into its department's data VLAN. A Layer 3 core switch routes between the VLANs and relays DHCP requests to a server that sits behind a different router. Static default and summary routes carry traffic out to an "internet" loopback on the ISP.

![Topology](topology.svg)

## Objectives

- Build a VLSM plan for eight segments from host counts and growth, with no overlap.
- Put a phone and a PC on the same access port with `switchport voice vlan`.
- Route between VLANs on a 3560 (SVIs + `ip routing`) and connect it to the edge router with a routed port (`no switchport`).
- Relay DHCP from four VLANs to a Server-PT in another subnet with `ip helper-address`.
- Size Server-PT pools with *Start IP* and *Maximum Users*, keeping the first five addresses of every subnet free for static devices.
- Write default, network and summary static routes, and check that longest-prefix match still picks the more specific one.

## Files

| File | What it is |
| --- | --- |
| [`campus-network.pkt`](campus-network.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg`: commented commands to rebuild each device from scratch · `<HOST>_running-config.txt`: `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| ISP | Cisco 2911 | Provider router; Loopback0 `1.1.1.1/32` plays the internet |
| R-HQ | Cisco 2911 | Edge router: ISP uplink, CORE and R-DC |
| R-DC | Cisco 2911 | Data-centre router, gateway of the SERVERS subnet |
| CORE | Catalyst 3560-24PS | Layer 3 core: SVI gateways, DHCP relay, routed uplink |
| ACC1, ACC2 | Catalyst 2960-24TT | Access switches: phone + PC on Fa0/1–3, trunk to CORE |
| SW-DC | Catalyst 2960-24TT | Server switch, everything in VLAN 50 |
| DHCP-SRV | Server-PT | DHCP server for VOICE, ENG, FIN and HR |
| PH-ENG/FIN/HR-01, -02 | Cisco 7960 IP phone | One per desk, powered by the phone's power adapter (the 2960-24TT has no PoE) |
| PC-ENG/FIN/HR-01, -02 | PC-PT | Plugged into the PC port of the phone in front of it |

## Cabling

| From | To | Cable |
| --- | --- | --- |
| ISP Gi0/0 | R-HQ Gi0/0 | Copper cross-over |
| R-HQ Gi0/1 | CORE Gi0/1 | Copper straight-through |
| R-HQ Gi0/2 | R-DC Gi0/0 | Copper cross-over |
| R-DC Gi0/1 | SW-DC Gi0/1 | Copper straight-through |
| SW-DC Fa0/1 | DHCP-SRV Fa0 | Copper straight-through |
| CORE Fa0/1 | ACC1 Gi0/1 | Copper cross-over |
| CORE Fa0/2 | ACC2 Gi0/1 | Copper cross-over |
| ACC1 / ACC2 Fa0/1 | PH-ENG-01 / -02 Switch port | Copper straight-through |
| ACC1 / ACC2 Fa0/2 | PH-FIN-01 / -02 Switch port | Copper straight-through |
| ACC1 / ACC2 Fa0/3 | PH-HR-01 / -02 Switch port | Copper straight-through |
| PH-xxx PC port | PC-xxx Fa0 | Copper straight-through |

## Address plan (VLSM)

Requirements: block `10.50.0.0/16`, largest segment first, 25 % growth on the three client VLANs (rounded up), gateway on the first usable address.

| Segment | VLAN | Need | Prefix | Network | Mask | Gateway | Last usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| VOICE | 150 | 300 phones | /23 (510) | 10.50.0.0 | 255.255.254.0 | 10.50.0.1 | 10.50.1.254 | 10.50.1.255 |
| ENG | 10 | 180 + 25 % = 225 | /24 (254) | 10.50.2.0 | 255.255.255.0 | 10.50.2.1 | 10.50.2.254 | 10.50.2.255 |
| FIN | 20 | 45 + 25 % = 56.25 → 57 | /26 (62) | 10.50.3.0 | 255.255.255.192 | 10.50.3.1 | 10.50.3.62 | 10.50.3.63 |
| HR | 30 | 20 + 25 % = 25 | /27 (30) | 10.50.3.64 | 255.255.255.224 | 10.50.3.65 | 10.50.3.94 | 10.50.3.95 |
| MGMT | 99 | 10 devices | /28 (14) | 10.50.3.96 | 255.255.255.240 | 10.50.3.97 | 10.50.3.110 | 10.50.3.111 |
| SERVERS | 50 | 5 servers | /29 (6) | 10.50.3.112 | 255.255.255.248 | 10.50.3.113 | 10.50.3.118 | 10.50.3.119 |
| LINK-CORE | — | 2 | /30 (2) | 10.50.4.0 | 255.255.255.252 | R-HQ .1 · CORE .2 | 10.50.4.2 | 10.50.4.3 |
| LINK-DC | — | 2 | /30 (2) | 10.50.5.0 | 255.255.255.252 | R-HQ .1 · R-DC .2 | 10.50.5.2 | 10.50.5.3 |

The six LAN segments fill `10.50.0.0 – 10.50.3.119` back to back. I gave the two router-to-router links their own ranges, `10.50.4.0/30` and `10.50.5.0/30`, outside that block. Because of that, the single summary on the ISP has to be a /21 (see [Static routes](#static-routes)).

## Device addressing

| Device | Interface | IP / Prefix | Gateway / Notes |
| --- | --- | --- | --- |
| ISP | Gi0/0 | 203.0.113.2/30 | — |
| ISP | Lo0 | 1.1.1.1/32 | "internet" |
| R-HQ | Gi0/0 | 203.0.113.1/30 | TO-ISP |
| R-HQ | Gi0/1 | 10.50.4.1/30 | TO-CORE |
| R-HQ | Gi0/2 | 10.50.5.1/30 | TO-R-DC |
| R-DC | Gi0/0 | 10.50.5.2/30 | TO-R-HQ |
| R-DC | Gi0/1 | 10.50.3.113/29 | SERVERS gateway |
| CORE | Gi0/1 (routed) | 10.50.4.2/30 | TO-R-HQ |
| CORE | Vlan150 / 10 / 20 / 30 / 99 | 10.50.0.1 / 10.50.2.1 / 10.50.3.1 / 10.50.3.65 / 10.50.3.97 | VLAN gateways |
| ACC1 | Vlan99 | 10.50.3.98/28 | `ip default-gateway 10.50.3.97` |
| ACC2 | Vlan99 | 10.50.3.99/28 | `ip default-gateway 10.50.3.97` |
| DHCP-SRV | Fa0 | 10.50.3.114/29 | 10.50.3.113 (static) |
| Phones, PCs | — | DHCP | see [Results](#results) |

## VLANs and ports

| Switch | Port | Mode | VLAN |
| --- | --- | --- | --- |
| ACC1, ACC2 | Fa0/1 | access + voice | data 10 (ENG), voice 150 |
| ACC1, ACC2 | Fa0/2 | access + voice | data 20 (FIN), voice 150 |
| ACC1, ACC2 | Fa0/3 | access + voice | data 30 (HR), voice 150 |
| ACC1, ACC2 | Gi0/1 | trunk | native 999, allowed 10,20,30,99,150, `nonegotiate` |
| ACC1, ACC2 | Fa0/4–24, Gi0/2 | access, shutdown | 666 (PARKING) |
| CORE | Fa0/1, Fa0/2 | trunk (dot1q) | native 999, allowed 10,20,30,99,150, `nonegotiate` |
| CORE | Gi0/1 | routed port | — |
| CORE | Fa0/3–24, Gi0/2 | access, shutdown | 666 (PARKING) |
| SW-DC | Fa0/1, Gi0/1 | access | 50 (SERVERS) |
| SW-DC | Fa0/2–24, Gi0/2 | access, shutdown | 666 (PARKING) |

VLAN names: `ENG`, `FIN`, `HR`, `MGMT`, `VOICE`, `SERVERS`, `PARKING`, `NATIVE`.

## DHCP pools (Server-PT)

Server-PT has no "excluded addresses" option, so the first five usable addresses of each subnet (gateway included) are kept out of the pool by moving *Start IP Address* past them. I sized each pool with *Maximum Number of Users* to the planned head count (growth included), not to the whole subnet.

| Pool | Network | Default gateway | Start IP | Max users | Range |
| --- | --- | --- | --- | --- | --- |
| VOICE | 10.50.0.0/23 | 10.50.0.1 | 10.50.0.6 | 300 | 10.50.0.6 – 10.50.1.49 |
| ENG | 10.50.2.0/24 | 10.50.2.1 | 10.50.2.6 | 225 | 10.50.2.6 – 10.50.2.230 |
| FIN | 10.50.3.0/26 | 10.50.3.1 | 10.50.3.6 | 57 | 10.50.3.6 – 10.50.3.62 |
| HR | 10.50.3.64/27 | 10.50.3.65 | 10.50.3.70 | 25 | 10.50.3.70 – 10.50.3.94 |

For FIN and HR the planned need equals what's left of the subnet after the five reserved addresses, so those two pools run to the last usable address. VOICE and ENG leave the top of their subnets unleased (`10.50.1.50 – .1.254` and `10.50.2.231 – .2.254`) for later. The server's built-in `serverPool` is left untouched; no DHCP client lives in VLAN 50.

## Static routes

| Router | Destination | Next hop | Kind |
| --- | --- | --- | --- |
| R-HQ | 0.0.0.0/0 | 203.0.113.2 (ISP) | Default route |
| R-HQ | 10.50.3.112/29 | 10.50.5.2 (R-DC) | Network route to SERVERS |
| R-HQ | 10.50.0.0/22 | 10.50.4.2 (CORE) | Summary of VOICE, ENG, FIN, HR and MGMT |
| CORE | 0.0.0.0/0 | 10.50.4.1 (R-HQ) | Default route |
| R-DC | 0.0.0.0/0 | 10.50.5.1 (R-HQ) | Default route |
| ISP | 10.50.0.0/21 | 203.0.113.1 (R-HQ) | Summary of every company address |

**R-HQ summary.** The five VLANs behind CORE run from `10.50.0.0` to `10.50.3.111`. In binary the third octet goes from `000000|00` to `000000|11`, so the first 22 bits match and the summary is `10.50.0.0/22`. That range also contains SERVERS (`10.50.3.112/29`), which lives behind R-DC, not CORE. It still works because of the separate /29 route: see [What I learned](#what-i-learned).

**ISP summary.** Everything the company uses lies between `10.50.0.0` and `10.50.5.3`. The third octet goes from `00000|000` to `00000|101`, so 21 bits match: `10.50.0.0/21` (`255.255.248.0`). A /22 would stop at `10.50.3.255` and leave the two link subnets unreachable from the ISP.

## Configuration

Full, commented scripts are in [`configs/`](configs/). The core switch is where most of the lab happens:

```cisco
! Trunks to the access switches: dot1q first, the 3560 also supports ISL
interface FastEthernet0/1
 description ## TO-ACC1 ##
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99,150
 switchport nonegotiate

! Routed uplink to R-HQ
interface GigabitEthernet0/1
 description ## TO-R-HQ ##
 no switchport
 ip address 10.50.4.2 255.255.255.252

! Gateways + DHCP relay (no helper on MGMT: static addresses only)
ip routing
interface Vlan150
 ip address 10.50.0.1 255.255.254.0
 ip helper-address 10.50.3.114
interface Vlan10
 ip address 10.50.2.1 255.255.255.0
 ip helper-address 10.50.3.114
interface Vlan99
 ip address 10.50.3.97 255.255.255.240

ip route 0.0.0.0 0.0.0.0 10.50.4.1
```

A phone + PC port on the access switches:

```cisco
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 150
```

Notes:

- **Phones need power.** The 2960-24TT has no PoE, so each 7960 gets its power adapter (*Physical* tab). Until then the phone and the PC behind it stay dark.
- **Phones only ask for an address when they boot.** If the relay or the pools are fixed afterwards, unplug and replug the power adapter so the phone sends a new DHCP request.
- **Server-PT pools**: fill in the fields and press *Add*. *Save* overwrites the selected pool.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | CORE | `show ip interface brief` | Five SVIs and Gi0/1 (10.50.4.2) up/up; parked ports administratively down |
| 2 | CORE | `show ip route` | Six connected subnets + `S* 0.0.0.0/0 via 10.50.4.1` |
| 3 | R-HQ | `show ip route static` | Default, /29 to R-DC and /22 summary to CORE |
| 4 | ACC1 | `show interfaces trunk` | Gi0/1 trunking, mode `on`, native 999, VLANs 10,20,30,99,150 |
| 5 | ACC1 | `show interfaces fa0/1 switchport` | Static access, access VLAN 10, voice VLAN 150 |
| 6 | DHCP-SRV | *Services → DHCP* | Four pools with the values above |
| 7 | PH-ENG-01 | hover | Vlan150 address from 10.50.0.0/23 |
| 8 | PC-ENG-01 | `ipconfig` · `ping 1.1.1.1` | ENG address, gateway 10.50.2.1, ping succeeds |
| 9 | PC-HR-02 | `tracert 1.1.1.1` | 10.50.3.65 → 10.50.4.1 → 1.1.1.1 |
| 10 | DHCP-SRV | `ping 10.50.3.99` | ACC2 management SVI answers |

### Results

Every client got its address from the right pool (leases read from the saved `.pkt` and matched to each device's MAC):

| Device | Address | Pool | | Device | Address | Pool |
| --- | --- | --- | --- | --- | --- | --- |
| PH-ENG-01 | 10.50.0.9 | VOICE | | PC-ENG-01 | 10.50.2.7 | ENG |
| PH-FIN-01 | 10.50.0.11 | VOICE | | PC-FIN-01 | 10.50.3.7 | FIN |
| PH-HR-01 | 10.50.0.10 | VOICE | | PC-HR-01 | 10.50.3.71 | HR |
| PH-ENG-02 | 10.50.0.8 | VOICE | | PC-ENG-02 | 10.50.2.6 | ENG |
| PH-FIN-02 | 10.50.0.6 | VOICE | | PC-FIN-02 | 10.50.3.6 | FIN |
| PH-HR-02 | 10.50.0.7 | VOICE | | PC-HR-02 | 10.50.3.70 | HR |

**CORE interfaces.** Gi0/1 carries an IP address like a router port, and all five SVIs are up. They stay up because each VLAN has an active trunk carrying it. Fa0/3–24 and Gi0/2 are parked and shut.

![CORE show ip interface brief](images/core-ip-int-brief.png)

**CORE routing table.** Six connected subnets: five VLANs and the link to R-HQ. Everything else, SERVERS and the internet included, follows the default route to R-HQ.

![CORE show ip route](images/core-routes.png)

**R-HQ static routes.** The three static routes: default to the ISP, the /29 to R-DC and the /22 summary to CORE.

![R-HQ show ip route static](images/rhq-static-routes.png)

**ACC1 trunk.** Mode `on` (static trunk, DTP off), 802.1Q, native VLAN 999, and only the five VLANs that are needed allowed and forwarding.

![ACC1 show interfaces trunk](images/acc1-trunk.png)

**Voice VLAN.** Fa0/1 is a plain static access port in VLAN 10 (ENG), with `Voice VLAN: 150` on top. One port, two VLANs, no trunk.

![ACC1 show interfaces fa0/1 switchport](images/acc1-voice-vlan.png)

**DHCP pools.** The four pools on DHCP-SRV, each starting at the sixth usable address with the gateway of its own VLAN.

![DHCP-SRV pools](images/dhcp-pools.png)

**Phone address.** PH-ENG-01 has its address, `10.50.0.9/23`, on a logical `Vlan150` interface, with gateway `10.50.0.1`. Its *Switch* and *PC* ports are the two physical ports of the phone's built-in switch and carry no IP.

![PH-ENG-01 IP](images/phone-ip.png)

**PC to the internet.** PC-ENG-01 got `10.50.2.7/24` with gateway `10.50.2.1` from the ENG pool and reaches `1.1.1.1`. Replies arrive with TTL 253: the ISP starts at 255, and R-HQ and CORE each take one off.

![PC-ENG-01 ipconfig and ping](images/pc-dhcp-ping.png)

**Path to the internet.** From PC-HR-02 the path is the HR gateway on CORE (`10.50.3.65`), R-HQ's CORE-facing port (`10.50.4.1`), then `1.1.1.1` on the ISP.

![PC-HR-02 tracert](images/tracert-internet.png)

**Management from the data centre.** DHCP-SRV pings ACC2's management SVI across the whole network. TTL 252 = 255 minus CORE, R-HQ and R-DC. The reply only gets back because ACC2 has `ip default-gateway` pointing at CORE.

![DHCP-SRV ping ACC2 MGMT](images/mgmt-ping.png)

## Troubleshooting notes

Mistakes found and fixed while building this lab, with the symptom each one causes:

| Symptom | Cause | Fix |
| --- | --- | --- |
| No phone or PC gets an address | `ip helper-address 10.50.3.113` pointed at R-DC's gateway, not the DHCP server | `ip helper-address 10.50.3.114` on Vlan10/20/30/150 |
| All three PCs on a switch land in HR | Fa0/1, Fa0/2 and Fa0/3 were all `switchport access vlan 30` | Access VLANs 10 / 20 / 30 |
| Switch management SVI unreachable from other subnets | `ip default-gateway` left at an old `192.168.x.2` address | `ip default-gateway 10.50.3.97` |
| `switchport voice vlan 150` on CORE's trunk ports | Voice VLAN is an access-port feature; on a trunk it does nothing useful | `no switchport voice vlan` on Fa0/1–2 |
| CORE or R-HQ, sourcing from a link address, can't reach 1.1.1.1 while PCs can | ISP summary was `/22`, which ends at 10.50.3.255 and misses 10.50.4.0/30 and 10.50.5.0/30 | Summary widened to `10.50.0.0/21` |
| VOICE pool would hand out the wrong mask | Pool mask typed as 255.255.248.0 (/21) while the SVI is /23 | Pool mask 255.255.254.0 |
| Phones still without an address after every fix | A phone only sends DHCP Discover at boot | Unplug and replug each phone's power adapter |
| PCs have no address | PCs were still on *Static* | *Desktop → IP Configuration → DHCP* |

## What I learned

- **HR is a /27, and the pool fits exactly.** HR needs 20 × 1.25 = 25 addresses. A /28 only has 14 usable, so the next size up is a /27 with 30. Keeping the first five (`.65`–`.69`, gateway included) for static devices leaves `.70`–`.94`, which is 25 addresses: exactly the requirement, with nothing to spare. One more HR desk beyond the plan would mean re-addressing.
- **Why the relay is needed, and why not on MGMT.** A DHCP Discover is a broadcast, and CORE doesn't forward broadcasts out of the VLAN they came from. Without `ip helper-address`, PC-ENG-01's request would never leave VLAN 10, nobody would answer, and the PC would fall back to a `169.254.x.x` (APIPA) address. With the helper, CORE catches the broadcast and sends it as a unicast to `10.50.3.114`, writing its own VLAN 10 address (`10.50.2.1`) into the request. The server uses that address to pick the ENG pool. VLAN 99 only holds the switches, and their addresses are typed in by hand. Nothing there asks for DHCP, so there's nothing to relay.
- **The summary covers SERVERS, but server traffic still goes to R-DC.** For a packet to `10.50.3.114`, R-HQ has two matching routes: `10.50.0.0/22` towards CORE and `10.50.3.112/29` towards R-DC. The router always uses the longest match, and the /29 matches 29 bits against the /22's 22, so the packet goes to R-DC. The summary only catches what nothing more specific claims.
- **How one port carries a phone and a PC.** The 7960 has a small three-port switch inside: one port to the wall, one to the PC, one for the phone itself. The access switch tells the phone its voice VLAN over CDP, and the phone tags its own frames with 802.1Q VLAN 150. The PC's frames pass through the phone untouched and untagged, so the switch puts them in the access VLAN (10 on Fa0/1). That's why `show interfaces fa0/1 switchport` shows a static access port with both an access VLAN and a voice VLAN.
- **Without the ISP route the ping would go out but never come back.** R-HQ's default route would still deliver the echo request to the ISP, which owns `1.1.1.1`. The reply, though, is addressed to `10.50.2.7`, and the ISP only knows its own connected networks. It has no route to 10.50.x.x, so it drops the reply. Private addresses aren't routed on the real internet either. There, R-HQ would use NAT to swap the source for its public `203.0.113.1`, which the ISP already reaches as a connected network.

## Next steps

- [ ] Replace the static routes with OSPF between R-HQ, R-DC and CORE.
- [ ] Add NAT/PAT on R-HQ and remove the 10.50.0.0/21 route from the ISP.
- [ ] Turn on DHCP snooping on ACC1/ACC2 so only the uplink can answer DHCP.
- [ ] Add a second core switch with HSRP for gateway redundancy.
