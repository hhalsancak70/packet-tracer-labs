# Lab 05 — IPv6: Addressing, SLAAC and Static Routes

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.8,_1.9,_3.3_IPv6-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Lab 04's routing rebuilt on IPv6 only, with no IPv4 anywhere. Two routers, two LANs, and a loopback that plays the internet. Two PCs get their address from SLAAC and two are configured by hand. The routers use hand-picked link-local addresses, and the two static routes use the two kinds of IPv6 next hop: a link-local address with an exit interface, and a global address.

![Topology](topology.svg)

## Objectives

- Enable IPv6 routing and assign global unicast and manual link-local addresses.
- Let hosts configure themselves with SLAAC, and check the EUI-64 interface ID they build.
- Configure static hosts with a link-local default gateway.
- Write an IPv6 default route with a link-local next hop, and a network route with a global next hop.

## Files

| File | What it is |
| --- | --- |
| [`ipv6.pkt`](ipv6.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg`: commented commands to rebuild each device from scratch · `<HOST>_running-config.txt`: `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| R1 | Cisco 2911 | Gateway of LAN1 |
| R2 | Cisco 2911 | Gateway of LAN2; Loopback0 `2001:db8:ffff::1` plays the internet |
| SW1, SW2 | Catalyst 2960-24TT | Plain access switches, hostname only |
| PC1, PC3 | PC-PT | SLAAC hosts |
| PC2, PC4 | PC-PT | Static IPv6 hosts |

## Cabling

| From | To | Cable | Prefix |
| --- | --- | --- | --- |
| R1 Gi0/1 | R2 Gi0/1 | Copper cross-over | 2001:db8:acad:12::/64 |
| R1 Gi0/0 | SW1 Gi0/1 | Copper straight-through | 2001:db8:acad:1::/64 (LAN1) |
| R2 Gi0/0 | SW2 Gi0/1 | Copper straight-through | 2001:db8:acad:2::/64 (LAN2) |
| PC1 Fa0 | SW1 Fa0/1 | Copper straight-through | LAN1 |
| PC2 Fa0 | SW1 Fa0/2 | Copper straight-through | LAN1 |
| PC3 Fa0 | SW2 Fa0/1 | Copper straight-through | LAN2 |
| PC4 Fa0 | SW2 Fa0/2 | Copper straight-through | LAN2 |

## Addressing

| Device | Interface | Global unicast | Link-local | Gateway |
| --- | --- | --- | --- | --- |
| R1 | Gi0/0 | 2001:db8:acad:1::1/64 | fe80::1 | — |
| R1 | Gi0/1 | 2001:db8:acad:12::1/64 | fe80::1 | — |
| R2 | Gi0/0 | 2001:db8:acad:2::1/64 | fe80::2 | — |
| R2 | Gi0/1 | 2001:db8:acad:12::2/64 | fe80::2 | — |
| R2 | Lo0 | 2001:db8:ffff::1/128 | — | — |
| PC1 | Fa0 | 2001:db8:acad:1:201:96ff:fee6:48a6/64 (SLAAC) | fe80::201:96ff:fee6:48a6 | fe80::1 (from RA) |
| PC2 | Fa0 | 2001:db8:acad:1::10/64 | fe80::290:21ff:fe70:cc1d | fe80::1 |
| PC3 | Fa0 | 2001:db8:acad:2:206:2aff:fea4:d0a1/64 (SLAAC) | fe80::206:2aff:fea4:d0a1 | fe80::2 (from RA) |
| PC4 | Fa0 | 2001:db8:acad:2::10/64 | fe80::20a:41ff:fe67:3be1 | fe80::2 |

Router link-locals are set by hand so they're easy to read and type. The PCs keep the link-local they generate themselves from their MAC (EUI-64).

## Static routes

| Router | Prefix | Next hop | Kind |
| --- | --- | --- | --- |
| R1 | ::/0 | Gi0/1 fe80::2 | Default route, link-local next hop + exit interface |
| R2 | 2001:db8:acad:1::/64 | 2001:db8:acad:12::1 | Network route, global next hop |

R2 has no default route and doesn't need one. LAN2, the R1–R2 link and its loopback are all directly connected, so the only thing it has to learn is LAN1.

## Configuration

Full, commented scripts are in [`configs/`](configs/). R1:

```cisco
ipv6 unicast-routing

interface GigabitEthernet0/0
 description ## LAN1 ##
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fe80::1 link-local
 no shutdown
interface GigabitEthernet0/1
 description ## TO-R2 ##
 ipv6 address 2001:db8:acad:12::1/64
 ipv6 address fe80::1 link-local
 no shutdown

! Default route: link-local next hop, so the exit interface is mandatory
ipv6 route ::/0 GigabitEthernet0/1 fe80::2
```

R2's route back to LAN1:

```cisco
! Global next hop: resolved through the routing table, no exit interface needed
ipv6 route 2001:db8:acad:1::/64 2001:db8:acad:12::1
```

Notes:

- **`ipv6 unicast-routing`** is off by default. Without it the router won't forward IPv6, and it won't send the Router Advertisements that SLAAC depends on. Addresses on the interfaces still work, which makes this one easy to miss.
- **Link-local addresses** take no prefix length; the `link-local` keyword replaces it. Using `fe80::1` on both of R1's ports is fine, because a link-local only has to be unique on its own link.
- **PCs** are set under *Desktop → IP Configuration → IPv6*: *Automatic* for PC1/PC3, *Static* for PC2/PC4.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | R1 | `show ipv6 interface brief` | Gi0/0 and Gi0/1 up/up, each with `FE80::1` and its global address |
| 2 | R1 | `show ipv6 route` | `S ::/0 [1/0] via FE80::2, GigabitEthernet0/1` |
| 3 | R2 | `show ipv6 route` | `S 2001:DB8:ACAD:1::/64 [1/0] via 2001:DB8:ACAD:12::1`; Lo0 as connected /128 |
| 4 | PC1 | `ipconfig` | SLAAC address in `2001:db8:acad:1::/64`, gateway `FE80::1` |
| 5 | PC1 | `ping 2001:db8:acad:2::10` · `ping 2001:db8:ffff::1` | Both succeed |

### Results

**R1 interfaces.** Both used ports are up/up and show the manual link-local `FE80::1` above their global address. Gi0/2 was never configured and is still administratively down.

![R1 show ipv6 interface brief](images/r1-ipv6-int-brief.png)

**R1 routing table.** The default route shows its link-local next hop together with the exit interface. Every connected /64 has a matching `L` /128 for the router's own address, and `FF00::/8` (multicast) points to Null0.

![R1 show ipv6 route](images/r1-ipv6-route.png)

**R2 routing table.** The static route to LAN1 points to R1's global address with no interface. The loopback is a connected /128, so R2 answers for `2001:db8:ffff::1` without any extra route.

![R2 show ipv6 route](images/r2-ipv6-route.png)

**SLAAC.** PC1 built `2001:DB8:ACAD:1:201:96FF:FEE6:48A6` on its own: the /64 prefix from R1's Router Advertisement, plus an interface ID made from its MAC. It also learned `FE80::1` as its default gateway from the same RA. There's no IPv4 address, as planned.

![PC1 ipconfig](images/pc1-slaac.png)

**End to end.** PC1 reaches the static PC4 in LAN2 and R2's loopback. PC4's replies arrive with a hop limit of 126: it starts at 128, and R2 and R1 each take one off. The loopback replies come back with 254, one hop below the 255 the router starts with.

![PC1 pings](images/ping.png)

## Troubleshooting notes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `show ip route` is empty on both routers (hit while taking the screenshots for this lab) | `show ip route` is the IPv4 table, and this lab has no IPv4 | `show ipv6 route` |
| SLAAC PC stays without a global address | `ipv6 unicast-routing` missing, so the router sends no RAs | Enable it in global config; switch the PC to Static and back to Automatic |
| `% Interface has to be specified for a link-local nexthop` | Static route with a link-local next hop but no exit interface | `ipv6 route ::/0 GigabitEthernet0/1 fe80::2` |
| Static PC can ping its gateway but nothing beyond | Gateway typed as a global address from another link, or a typo in the link-local | Use the router's link-local on that LAN (`fe80::1` / `fe80::2`) |
| PC1 → PC4 fails, but R1 can ping PC4 | Return route missing on R2 | Route to `2001:db8:acad:1::/64` on R2 |

## What I learned

- PC1's address is EUI-64, and I can rebuild it by hand from the MAC, `0001.96E6.48A6`. Cut the MAC in half (`0001.96` | `E6.48A6`) and put `FFFE` in the middle, which gives `0001:96FF:FEE6:48A6`. Then flip the 7th bit of the first byte, the universal/local bit: `00` becomes `02`. The interface ID is `0201:96FF:FEE6:48A6`, and with the leading zero dropped and R1's `/64` prefix in front, it's `2001:DB8:ACAD:1:201:96FF:FEE6:48A6`. PC3 follows the same rule: MAC `0006.2AA4.D0A1` gives `206:2AFF:FEA4:D0A1`.
- The static PCs use the router's link-local as their gateway because that's the address IPv6 itself uses for the job. Routers send their Router Advertisements from their link-local, which is why the SLAAC PCs ended up with `FE80::1` and `FE80::2` without being told. A link-local also never changes: if the company renumbers its global prefix, `fe80::1` stays put and no PC has to be touched. And since every IPv6 interface always has exactly one link-local, the gateway is never ambiguous.
- The exit interface on R1's default route is required because a link-local address means nothing outside its own link. Every link uses the same `fe80::/10` range, so `fe80::2` could exist behind any port. R1 itself has `fe80::1` on two ports. Link-locals aren't in the routing table either, so the router can't do a recursive lookup to find the right port. Without the interface, IOS rejects the command. R2's route has a global next hop, which the routing table does resolve, so it doesn't need one.

## Next steps

- [ ] Replace the static routes with OSPFv3.
- [ ] Hand out addresses with stateless and stateful DHCPv6 and compare them with SLAAC.
- [ ] Run IPv4 and IPv6 side by side (dual stack) on the Lab 04 topology.
