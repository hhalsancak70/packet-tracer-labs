# Lab 07: Two-Site Enterprise, HQ and Branch with WAN Failover

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.6,_1.8,_2.1,_3.3,_4.3,_4.6-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

This lab is a review round with no new topics. Everything from Labs 01–06 comes back in one company that has two sites, and I built it without notes.

- **HQ:** a Layer 3 core switch, IP phones on a voice VLAN, and DHCP relayed to a server.
- **Branch:** router-on-a-stick, the router as its own DHCP server, and dual-stack IPv6 with SLAAC.
- **Between the sites:** a private WAN link. Each site also has its own line to the ISP. When the WAN link goes down, traffic between the sites reroutes over the ISP without any extra configuration.

![Topology](topology.svg)

## Objectives

- Plan three address blocks with VLSM (HQ, branch, point-to-point links). DHCP segments keep 10 static addresses on top of their growth.
- Run voice + data on the same access ports and route the HQ VLANs on a 3560 with a routed uplink.
- Relay DHCP to a server that is plugged straight into the core but sits in a different VLAN.
- Route the branch VLANs with 802.1Q subinterfaces and serve them DHCP from the router (`ip dhcp excluded-address` + pools).
- Give the branch staff VLAN IPv6 by SLAAC, with a `::/0` route via a manual link-local next hop.
- Summarise each site with one static route, and make WAN failover work with default routes alone.

## Files

| File | What it is |
| --- | --- |
| [`hq-branch.pkt`](hq-branch.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg` has the commented commands to rebuild each device from scratch. `<HOST>_running-config.txt` is the `show running-config` exported from the lab. |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| ISP | Cisco 2911 | Provider for both sites. Loopback0 `8.8.8.8` / `2001:db8:ffff::8` plays the internet. |
| R-HQ | Cisco 2911 | HQ edge router: ISP uplink, CORE, and the WAN link to the branch |
| R-BR | Cisco 2911 | Branch router: router-on-a-stick, DHCP server, IPv6 gateway, own ISP line |
| CORE | Catalyst 3560-24PS | HQ Layer 3 core: SVI gateways, DHCP relay, routed uplink, server port |
| ACC1, ACC2 | Catalyst 2960-24TT | HQ access: phone + PC on Fa0/1–2, trunk to CORE |
| SW-BR | Catalyst 2960-24TT | Branch access switch, trunk to R-BR |
| DHCP-SRV | Server-PT | DHCP server for VOICE, SALES and IT |
| PH-SALES/IT-01, -02 | Cisco 7960 IP phone | One per desk, on its power adapter (no PoE on the 2960-24TT) |
| PC-SALES/IT-01, -02 | PC-PT | Behind the phone's PC port |
| PC-STAFF-01, -02, PC-GUEST-01 | PC-PT | Branch clients |

## Cabling

| From | To | Cable |
| --- | --- | --- |
| ISP Gi0/0 | R-HQ Gi0/0 | Copper cross-over |
| ISP Gi0/1 | R-BR Gi0/1 | Copper cross-over |
| R-HQ Gi0/1 | CORE Gi0/1 | Copper straight-through |
| R-HQ Gi0/2 | R-BR Gi0/0 | Copper cross-over |
| CORE Fa0/1 · Fa0/2 | ACC1 Gi0/1 · ACC2 Gi0/1 | Copper cross-over |
| CORE Fa0/3 | DHCP-SRV Fa0 | Copper straight-through |
| ACC1 / ACC2 Fa0/1 · Fa0/2 | PH-SALES / PH-IT Switch port | Copper straight-through |
| PH-xxx PC port | PC-xxx Fa0 | Copper straight-through |
| R-BR Gi0/2 | SW-BR Gi0/1 | Copper straight-through |
| SW-BR Fa0/1 · Fa0/2 · Fa0/3 | PC-STAFF-01 · PC-STAFF-02 · PC-GUEST-01 | Copper straight-through |

## Address plan (VLSM)

The plan follows these rules:
- **Three blocks:** HQ starts at `10.70.0.0`, the branch at `10.70.8.0`, and the /30 links at `10.70.255.0`.
- **Order:** inside each block, largest segment first, packed back to back.
- **DHCP segments:** must hold the clients after growth (rounded up) **plus 10 reserved static addresses**, gateway included. The gateway is the first usable address.
- **Static segments:** must hold their devices plus the gateway.

| Segment | VLAN | Need | Prefix | Network | Mask | Gateway | Last usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| VOICE | 120 | 220 phones + 10 = 230 | /24 (254) | 10.70.0.0 | 255.255.255.0 | 10.70.0.1 | 10.70.0.254 | 10.70.0.255 |
| SALES | 10 | 150 × 1.2 = 180, + 10 = 190 | /24 (254) | 10.70.1.0 | 255.255.255.0 | 10.70.1.1 | 10.70.1.254 | 10.70.1.255 |
| IT | 20 | 45 × 1.2 = 54, + 10 = 64 | /25 (126) | 10.70.2.0 | 255.255.255.128 | 10.70.2.1 | 10.70.2.126 | 10.70.2.127 |
| MGMT | 99 | 12 devices + gateway = 13 | /28 (14) | 10.70.2.128 | 255.255.255.240 | 10.70.2.129 | 10.70.2.142 | 10.70.2.143 |
| SERVERS | 50 | 6 servers + gateway = 7 | /28 (14) | 10.70.2.144 | 255.255.255.240 | 10.70.2.145 | 10.70.2.158 | 10.70.2.159 |
| STAFF | 30 | 90 × 1.2 = 108, + 10 = 118 | /25 (126) | 10.70.8.0 | 255.255.255.128 | 10.70.8.1 | 10.70.8.126 | 10.70.8.127 |
| GUEST | 40 | 40 + 10 = 50 | /26 (62) | 10.70.8.128 | 255.255.255.192 | 10.70.8.129 | 10.70.8.190 | 10.70.8.191 |
| BR-MGMT | 98 | 3 devices + gateway = 4 | /29 (6) | 10.70.8.192 | 255.255.255.248 | 10.70.8.193 | 10.70.8.198 | 10.70.8.199 |
| LINK-CORE | — | 2 | /30 (2) | 10.70.255.0 | 255.255.255.252 | R-HQ .1 · CORE .2 | 10.70.255.2 | 10.70.255.3 |
| WAN | — | 2 | /30 (2) | 10.70.255.4 | 255.255.255.252 | R-HQ .5 · R-BR .6 | 10.70.255.6 | 10.70.255.7 |

IPv6 is used only in the branch:

| Segment | Prefix | Addresses |
| --- | --- | --- |
| STAFF (VLAN 30) | 2001:db8:70:30::/64 | R-BR `::1`, PCs by SLAAC (EUI-64) |
| R-BR ↔ ISP | 2001:db8:ff:2::/64 | ISP `::1` / `FE80::1`, R-BR `::2` / `FE80::2` |
| ISP Loopback0 | 2001:db8:ffff::8/128 | "internet" |

## Device addressing

| Device | Interface | IP / Prefix | Gateway / Notes |
| --- | --- | --- | --- |
| ISP | Gi0/0 | 203.0.113.1/30 | TO-R-HQ |
| ISP | Gi0/1 | 198.51.100.1/30 · 2001:db8:ff:2::1/64 | TO-R-BR, link-local FE80::1 |
| ISP | Lo0 | 8.8.8.8/32 · 2001:db8:ffff::8/128 | "internet" |
| R-HQ | Gi0/0 | 203.0.113.2/30 | TO-ISP |
| R-HQ | Gi0/1 | 10.70.255.1/30 | TO-CORE |
| R-HQ | Gi0/2 | 10.70.255.5/30 | TO-R-BR (WAN) |
| R-BR | Gi0/0 | 10.70.255.6/30 | TO-R-HQ (WAN) |
| R-BR | Gi0/1 | 198.51.100.2/30 · 2001:db8:ff:2::2/64 | TO-ISP, link-local FE80::2 |
| R-BR | Gi0/2.30 | 10.70.8.1/25 · 2001:db8:70:30::1/64 | STAFF gateway |
| R-BR | Gi0/2.40 | 10.70.8.129/26 | GUEST gateway |
| R-BR | Gi0/2.98 | 10.70.8.193/29 | BR-MGMT gateway |
| CORE | Gi0/1 (routed) | 10.70.255.2/30 | TO-R-HQ |
| CORE | Vlan120 / 10 / 20 / 99 / 50 | 10.70.0.1/24 · 10.70.1.1/24 · 10.70.2.1/25 · 10.70.2.129/28 · 10.70.2.145/28 | VLAN gateways |
| ACC1 | Vlan99 | 10.70.2.130/28 | `ip default-gateway 10.70.2.129` |
| ACC2 | Vlan99 | 10.70.2.131/28 | `ip default-gateway 10.70.2.129` |
| SW-BR | Vlan98 | 10.70.8.194/29 | `ip default-gateway 10.70.8.193` |
| DHCP-SRV | Fa0 | 10.70.2.146/28 | 10.70.2.145 (static) |
| Phones, PCs | — | DHCP (+ SLAAC on STAFF) | see [Results](#results) |

## VLANs and ports

| Switch | Port | Mode | VLAN |
| --- | --- | --- | --- |
| ACC1, ACC2 | Fa0/1 | access + voice | data 10 (SALES), voice 120 |
| ACC1, ACC2 | Fa0/2 | access + voice | data 20 (IT), voice 120 |
| ACC1, ACC2 | Gi0/1 | trunk | native 999, allowed 10,20,99,120, `nonegotiate` |
| ACC1, ACC2 | Fa0/3–24, Gi0/2 | access, shutdown | 666 (PARKING) |
| CORE | Fa0/1, Fa0/2 | trunk (dot1q) | native 999, allowed 10,20,99,120, `nonegotiate` |
| CORE | Fa0/3 | access | 50 (SERVERS) |
| CORE | Gi0/1 | routed port | — |
| CORE | Fa0/4–24, Gi0/2 | access, shutdown | 666 (PARKING) |
| SW-BR | Fa0/1, Fa0/2 | access | 30 (STAFF) |
| SW-BR | Fa0/3 | access | 40 (GUEST) |
| SW-BR | Gi0/1 | trunk | native 999, allowed 30,40,98, `nonegotiate` |
| SW-BR | Fa0/4–24, Gi0/2 | access, shutdown | 666 (PARKING) |

VLAN names:
- **HQ:** `SALES`, `IT`, `SERVERS`, `MGMT`, `VOICE`
- **Branch:** `STAFF`, `GUEST`, `BR-MGMT`
- **Every switch:** `PARKING` (666) and `NATIVE` (999)

## DHCP

**HQ (Server-PT on CORE Fa0/3).** Server-PT has no exclusion list. Each pool therefore starts at the 11th usable address and uses *Maximum Users* to run to the last usable address.

| Pool | Network | Default gateway | Start IP | Max users | Range |
| --- | --- | --- | --- | --- | --- |
| VOICE | 10.70.0.0/24 | 10.70.0.1 | 10.70.0.11 | 244 | 10.70.0.11 – 10.70.0.254 |
| SALES | 10.70.1.0/24 | 10.70.1.1 | 10.70.1.11 | 244 | 10.70.1.11 – 10.70.1.254 |
| IT | 10.70.2.0/25 | 10.70.2.1 | 10.70.2.11 | 116 | 10.70.2.11 – 10.70.2.126 |

The server's built-in `serverPool` is left alone, because no DHCP client lives in VLAN 50. Relay (`ip helper-address 10.70.2.146`) is on Vlan10, Vlan20 and Vlan120 only.

**Branch (IOS DHCP on R-BR).**

```cisco
ip dhcp excluded-address 10.70.8.1 10.70.8.10
ip dhcp excluded-address 10.70.8.129 10.70.8.138
ip dhcp pool STAFF
 network 10.70.8.0 255.255.255.128
 default-router 10.70.8.1
 dns-server 8.8.8.8
ip dhcp pool GUEST
 network 10.70.8.128 255.255.255.192
 default-router 10.70.8.129
 dns-server 8.8.8.8
```

## Static routes

| Router | Destination | Next hop | Kind |
| --- | --- | --- | --- |
| CORE | 0.0.0.0/0 | 10.70.255.1 (R-HQ) | Default route |
| R-HQ | 0.0.0.0/0 | 203.0.113.1 (ISP) | Default route |
| R-HQ | 10.70.0.0/22 | 10.70.255.2 (CORE) | Summary of the five HQ subnets |
| R-HQ | 10.70.8.0/24 | 10.70.255.6 (R-BR) | Summary of the three branch subnets, over the WAN |
| R-BR | 0.0.0.0/0 | 198.51.100.1 (ISP) | Default route |
| R-BR | 10.70.0.0/22 | 10.70.255.5 (R-HQ) | HQ summary, over the WAN |
| ISP | 10.70.0.0/22 | 203.0.113.2 (R-HQ) | HQ summary |
| ISP | 10.70.8.0/24 | 198.51.100.2 (R-BR) | Branch summary |
| R-BR | ::/0 | Gi0/1 FE80::1 (ISP) | IPv6 default, link-local next hop + exit interface |
| ISP | 2001:db8:70:30::/64 | 2001:db8:ff:2::2 (R-BR) | IPv6 route to STAFF |

**HQ summary.** HQ runs from `10.70.0.0` to `10.70.2.159`. The third octet goes from `000000|00` to `000000|10`, so the first 22 bits match: `10.70.0.0/22`.

**Branch summary.** The branch runs from `10.70.8.0` to `10.70.8.199`, all inside one third-octet value, so the summary is `10.70.8.0/24`.

**No floating static routes.** Failover comes from longest-prefix match plus the default routes. When the WAN link is down, the /22 and /24 routes over the WAN disappear, and the default route through the ISP takes over (see [What I learned](#what-i-learned)).

## Configuration

Full, commented scripts are in [`configs/`](configs/). The branch router carries most of this lab's new combinations:

```cisco
! Router-on-a-stick: one subinterface per VLAN, tag first, then the IP
interface GigabitEthernet0/2
 description ## TO-SW-BR ##
 no shutdown
interface GigabitEthernet0/2.30
 encapsulation dot1Q 30
 ip address 10.70.8.1 255.255.255.128
 ipv6 address 2001:DB8:70:30::1/64
interface GigabitEthernet0/2.40
 encapsulation dot1Q 40
 ip address 10.70.8.129 255.255.255.192

! Dual-stack ISP line with a fixed link-local
ipv6 unicast-routing
interface GigabitEthernet0/1
 ip address 198.51.100.2 255.255.255.252
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:FF:2::2/64

ip route 0.0.0.0 0.0.0.0 198.51.100.1
ip route 10.70.0.0 255.255.252.0 10.70.255.5
ipv6 route ::/0 GigabitEthernet0/1 FE80::1
```

Notes:

- **Phones need power and only ask for DHCP at boot.** Plug in each 7960's power adapter. After any DHCP fix, unplug and replug it.
- **Changing DHCP-SRV's own mask cleared its lease table.** All HQ clients had to be renewed (*IP Configuration → Static → DHCP*) after the SERVERS subnet went from /29 to /28.
- **The 3560 needs `switchport trunk encapsulation dot1q`** before `switchport mode trunk`. The 2960s only speak 802.1Q and don't have the command.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | CORE | `show ip interface brief` | Gi0/1 10.70.255.2 and five SVIs up/up, parked ports administratively down |
| 2 | R-HQ | `show ip route` | Three connected /30s, `/22` via 10.70.255.2, `/24` via 10.70.255.6, default via 203.0.113.1 |
| 3 | R-BR | `show ip interface brief` | Gi0/2.30, .40 and .98 up with the three branch gateways |
| 4 | R-BR | `show ip dhcp binding` | STAFF and GUEST clients from the 11th address up |
| 5 | ACC2 | `show interfaces trunk` | Gi0/1 mode `on`, native 999, VLANs 10,20,99,120 |
| 6 | DHCP-SRV | *Services → DHCP* | Three pools, max 244 / 244 / 116 |
| 7 | PC-SALES-01 | `ipconfig` · `ping 8.8.8.8` | SALES address, ping succeeds |
| 8 | PC-STAFF-01 | `ipv6config` · `ping 2001:db8:ffff::8` | SLAAC address in 2001:db8:70:30::/64, ping succeeds |
| 9 | PC-STAFF-01 | `tracert 10.70.2.146` | Over the WAN: 10.70.8.1 → 10.70.255.5 → 10.70.255.2 → server |
| 10 | PC-STAFF-01 | `tracert 10.70.2.146` with R-HQ Gi0/2 shut | Over the ISP: 10.70.8.1 → 198.51.100.1 → 203.0.113.2 → 10.70.255.2 → server |

### Results

Every client got its address from the right pool. I read the leases from the saved `.pkt` and matched each one to the device's MAC.

| Device | Address | Pool | | Device | Address | Pool |
| --- | --- | --- | --- | --- | --- | --- |
| PH-SALES-01 | 10.70.0.11 | VOICE | | PC-SALES-01 | 10.70.1.11 | SALES |
| PH-SALES-02 | 10.70.0.12 | VOICE | | PC-SALES-02 | 10.70.1.12 | SALES |
| PH-IT-01 | 10.70.0.13 | VOICE | | PC-IT-01 | 10.70.2.13 | IT |
| PH-IT-02 | 10.70.0.14 | VOICE | | PC-IT-02 | 10.70.2.11 | IT |
| PC-STAFF-01 | 10.70.8.11 · 2001:db8:70:30:204:9aff:fe24:772a | STAFF | | PC-GUEST-01 | 10.70.8.139 | GUEST |
| PC-STAFF-02 | 10.70.8.12 | STAFF | | | | |

**CORE interfaces.** The routed uplink and all five SVIs are up, and every unused port is parked and shut.

![CORE show ip interface brief](images/core-ip-int-brief.png)

**R-HQ routing table.** R-HQ has one route per site: `/22` to CORE and `/24` over the WAN. A default route goes to the ISP. Both /30 links sit in `10.70.255.0/24`, outside the HQ summary.

![R-HQ show ip route](images/rhq-routes.png)

**R-BR subinterfaces.** The physical Gi0/2 has no address. Each VLAN's gateway sits on its own 802.1Q subinterface.

![R-BR show ip interface brief](images/rbr-subinterfaces.png)

**Branch DHCP bindings.** The two STAFF PCs got `.11` and `.12`, and the guest got `.139`. These are the first free addresses after the ten excluded in each subnet.

![R-BR show ip dhcp binding](images/rbr-dhcp-binding.png)

**ACC2 trunk.** The trunk is static (mode `on`) and uses 802.1Q with native VLAN 999. Only the four HQ access VLANs are allowed on it.

![ACC2 show interfaces trunk](images/acc2-trunk.png)

**HQ pools.** The three pools on DHCP-SRV run from the 11th usable address to the last one.

![DHCP-SRV pools](images/dhcp-pools.png)

**HQ PC to the internet.** PC-SALES-01 has `10.70.1.11`. Its link-local `FE80::207:ECFF:FE9D:C203` is built from its MAC `0007.EC9D.C203`, which matches the lease. TTL 253 means three hops: the ISP answers with 255, then R-HQ and CORE each subtract one.

![PC-SALES-01 ipconfig and ping](images/hq-pc-ping.png)

**IPv6 by SLAAC.** PC-STAFF-01 built `2001:DB8:70:30:204:9AFF:FE24:772A` from the router's /64 and its own MAC (EUI-64). Its gateway is R-BR's link-local. The hop limit is 254 because only R-BR sits in between.

![PC-STAFF-01 ipv6config and ping](images/ipv6-ping.png)

**Branch to server, WAN up.** The path is four hops: the STAFF gateway, R-HQ's WAN port, CORE's routed port, then the server.

![tracert over the WAN](images/tracert-wan.png)

**Branch to server, WAN down.** With R-HQ Gi0/2 shut, the same trace goes through the ISP (`198.51.100.1`) and into R-HQ's ISP port (`203.0.113.2`). Nothing was reconfigured.

![tracert after failover](images/tracert-failover.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| With the WAN shut, branch → HQ traffic dies (tracert only times out) | Links were numbered `10.70.2.152/30` and `.156/30`, inside the HQ `/22`. With Gi0/2 down, R-HQ still resolved next hop `10.70.2.158` through the `/22` route to CORE, and replies looped R-HQ ↔ CORE until the TTL ran out. | Links moved to `10.70.255.0/30` and `10.70.255.4/30`; the four routes using them were re-pointed |
| PC-IT can't reach DHCP-SRV or MGMT | IT pool mask was `/24`, so PCs believed `10.70.2.128–255` was on their own LAN and ARPed for it | Pool mask `255.255.255.128` |
| Pools stop one address short | *Max Users* 243 / 115 ends at `.253` / `.125` | 244 / 116 |
| SERVERS can't hold 6 servers + gateway | Planned as `/29` (6 usable) | `/28`, on CORE Vlan50 and on DHCP-SRV |
| ACC2's management address conflicts | ACC2 Vlan99 had `10.70.2.130`, the same as ACC1 | `10.70.2.131` |
| SW-BR unreachable from outside VLAN 98 | No `ip default-gateway` | `ip default-gateway 10.70.8.193` |
| IPv6 default route didn't follow the plan | Next hop was the ISP's global address and no link-locals were set | `FE80::1` / `FE80::2` link-local, `ipv6 route ::/0 Gi0/1 FE80::1` |
| HQ clients lost their leases | Changing the server's own mask reset its lease table | Renew every HQ client and power-cycle the phones |

## What I learned

- **"Fits in /26" has to include the reserved addresses.** IT has 54 clients after growth, and a /26 has 62 usable addresses, so it looks fine. But the ten reserved addresses come first, and 54 + 10 = 64 > 62, so IT needs a /25. SERVERS is the same trap: six servers plus the gateway is 7, and a /29 has only 6 usable addresses. I first got SERVERS wrong as a /29, which shows how easy it is to forget the gateway.
- **A server on the same switch still needs the relay.** DHCP-SRV is plugged straight into CORE, but it's in VLAN 50. PC-IT-01's Discover is a broadcast in VLAN 20, and CORE never forwards a broadcast out of its own VLAN. Without `ip helper-address`, the request never reaches the server. Being on the same box doesn't matter; being in the same broadcast domain does.
- **One ISP route can't cover both sites.** `10.70.0.0/20` would cover HQ and the branch as one prefix, but a route has only one next hop. HQ is behind R-HQ (`203.0.113.2`) and the branch is behind R-BR (`198.51.100.2`). So the ISP needs two summaries: `/22` to R-HQ and `/24` to R-BR.
- **Failover without a floating route.** With the WAN up, R-BR has `10.70.0.0/22` via R-HQ. That /22 beats `0.0.0.0/0`, so HQ traffic takes the WAN. When I shut Gi0/2, the connected `10.70.255.4/30` disappears. The /22's next hop can't be reached any more, so the route drops out, and the default route to the ISP is the best match left. R-HQ does the same for the branch /24 on the way back. My first attempt failed because the WAN subnet sat inside the HQ /22: R-HQ could still "reach" `10.70.2.158` through CORE, kept the route, and looped the replies. Link subnets belong outside the summaries they serve.
- **Local DHCP at the branch survives a WAN outage.** If the branch relayed to DHCP-SRV at HQ, every renewal would cross the WAN. During the WAN test the requests would detour through the ISP, and if the ISP path were also down, new clients would end up with no address at all. With R-BR as the server, the branch hands out addresses on its own, and only traffic that actually goes to HQ needs the link.
- **SVI vs router-on-a-stick.** HQ has five VLANs and the most traffic, so a Layer 3 switch routes them in hardware, and every VLAN gets its own gateway inside the switch. The branch is small: one router port carries all three VLANs as subinterfaces, so no extra box is needed. But every inter-VLAN packet crosses that one link twice. I'd pick SVIs whenever there's real traffic between VLANs, and ROAS for a small site where cost matters more.

## Next steps

- [ ] Add NAT/PAT on R-HQ and R-BR and remove the company routes from the ISP.
- [ ] Replace the static routes with single-area OSPF and compare the failover time.
- [ ] Put an ACL on Gi0/2.40 so GUEST can reach the internet but not the HQ subnets.
- [ ] Turn on DHCP snooping on ACC1/ACC2 and SW-BR.
