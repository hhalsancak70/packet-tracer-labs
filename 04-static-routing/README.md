# Lab 04 — Static Routing

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-3.0_IP_Connectivity-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Three company routers and an ISP, with no routing protocol. Every path is a static route, and the lab uses all four kinds the CCNA asks for: network, default, host and floating. The ISP reaches both company LANs through a single summary route, and a backup link between R1 and R3 takes over when R2 goes away.

![Topology](topology.svg)

## Objectives

- Write network routes with a next hop, and one fully specified route (exit interface + next hop).
- Send all unknown traffic upstream with default routes.
- Calculate the smallest summary that covers both LANs and use it on the ISP.
- Add a /32 host route and see it win over the default route.
- Build a floating static route over a backup link and prove it takes over.

## Files

| File | What it is |
| --- | --- |
| [`static-routing.pkt`](static-routing.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg`: commented commands to rebuild each device from scratch · `<HOST>_running-config.txt`: `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| ISP | Cisco 2911 | Simulated provider; Loopback0 `8.8.8.8` plays the internet |
| R2 | Cisco 2911 | Transit router between the company and the ISP, no LAN |
| R1 | Cisco 2911 | Gateway of LAN1 |
| R3 | Cisco 2911 | Gateway of LAN3 |
| SW1, SW3 | Catalyst 2960-24TT | Plain access switches, hostname only |
| PC1, PC3 | PC-PT | One host per LAN, static IPs |

## Cabling

| From | To | Cable | Subnet |
| --- | --- | --- | --- |
| ISP Gi0/0 | R2 Gi0/0 | Copper cross-over | 203.0.113.0/30 |
| R1 Gi0/1 | R2 Gi0/1 | Copper cross-over | 10.0.12.0/30 |
| R2 Gi0/2 | R3 Gi0/1 | Copper cross-over | 10.0.23.0/30 |
| R1 Gi0/2 | R3 Gi0/2 | Copper cross-over | 10.0.13.0/30 (backup) |
| R1 Gi0/0 | SW1 Gi0/1 | Copper straight-through | 192.168.1.0/24 |
| R3 Gi0/0 | SW3 Gi0/1 | Copper straight-through | 192.168.3.0/24 |
| PC1 Fa0 | SW1 Fa0/1 | Copper straight-through | 192.168.1.0/24 |
| PC3 Fa0 | SW3 Fa0/1 | Copper straight-through | 192.168.3.0/24 |

## Addressing

| Device | Interface | IP / Prefix | Description |
| --- | --- | --- | --- |
| ISP | Gi0/0 | 203.0.113.1/30 | TO-R2 |
| ISP | Lo0 | 8.8.8.8/32 | internet stand-in |
| R2 | Gi0/0 | 203.0.113.2/30 | TO-ISP |
| R2 | Gi0/1 | 10.0.12.2/30 | TO-R1 |
| R2 | Gi0/2 | 10.0.23.1/30 | TO-R3 |
| R1 | Gi0/0 | 192.168.1.1/24 | LAN1 |
| R1 | Gi0/1 | 10.0.12.1/30 | TO-R2 |
| R1 | Gi0/2 | 10.0.13.1/30 | TO-R3-BACKUP |
| R3 | Gi0/0 | 192.168.3.1/24 | LAN3 |
| R3 | Gi0/1 | 10.0.23.2/30 | TO-R2 |
| R3 | Gi0/2 | 10.0.13.2/30 | TO-R1-BACKUP |
| PC1 | Fa0 | 192.168.1.10/24 | gateway 192.168.1.1 |
| PC3 | Fa0 | 192.168.3.10/24 | gateway 192.168.3.1 |

## Static routes

| Router | Destination | Next hop | Kind |
| --- | --- | --- | --- |
| R1 | 192.168.3.0/24 | 10.0.12.2 | Network route (primary) |
| R1 | 0.0.0.0/0 | 10.0.12.2 | Default route |
| R1 | 8.8.8.8/32 | 10.0.12.2 | Host route |
| R1 | 192.168.3.0/24 | 10.0.13.2, AD 10 | Floating static (backup) |
| R2 | 192.168.1.0/24 | Gi0/1 10.0.12.1 | Network route, fully specified |
| R2 | 192.168.3.0/24 | 10.0.23.2 | Network route |
| R2 | 0.0.0.0/0 | 203.0.113.1 | Default route |
| R3 | 192.168.1.0/24 | 10.0.23.1 | Network route (primary) |
| R3 | 0.0.0.0/0 | 10.0.23.1 | Default route |
| R3 | 192.168.1.0/24 | 10.0.13.1, AD 10 | Floating static (backup) |
| ISP | 192.168.0.0/22 | 203.0.113.2 | Summary route |

### The summary route

The ISP needs a way back to both LANs, and one line is enough for that:

| LAN | Third octet in binary |
| --- | --- |
| 192.168.**1**.0/24 | `000000`\|`01` |
| 192.168.**3**.0/24 | `000000`\|`11` |

The first 6 bits of the third octet match, so the prefix is 16 + 6 = **/22**. Keeping those 6 bits and zeroing the rest gives **192.168.0.0/22**, mask `255.255.252.0`. It covers 192.168.0.0 – 192.168.3.255: both LANs, plus 192.168.0.0/24 and 192.168.2.0/24, which nobody uses. A /23 would be too small, because 192.168.0.0/23 stops at .1.255 and 192.168.2.0/23 starts at .2.0, so no /23 holds both.

## Configuration

Full, commented scripts for every device are in [`configs/`](configs/). R1 has all four kinds of route:

```cisco
! Network route to LAN3 through R2 (AD 1, primary)
ip route 192.168.3.0 255.255.255.0 10.0.12.2
! Default route: anything unknown goes to R2
ip route 0.0.0.0 0.0.0.0 10.0.12.2
! Host route: a /32 for one address
ip route 8.8.8.8 255.255.255.255 10.0.12.2
! Floating static: same destination over the backup link, AD 10
ip route 192.168.3.0 255.255.255.0 10.0.13.2 10
```

R2 and the ISP:

```cisco
! R2: fully specified route (exit interface + next hop) to LAN1
ip route 192.168.1.0 255.255.255.0 GigabitEthernet0/1 10.0.12.1
ip route 192.168.3.0 255.255.255.0 10.0.23.2
ip route 0.0.0.0 0.0.0.0 203.0.113.1

! ISP: one summary route covers both company LANs
ip route 192.168.0.0 255.255.252.0 203.0.113.2
```

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | R1 | `show ip route static` | Host route, LAN3 route and default route, all `[1/0] via 10.0.12.2`; the floating route is not listed |
| 2 | PC1 | `ping 8.8.8.8` | Success |
| 3 | PC1 | `tracert 192.168.3.10` | R1 → R2 → R3 → PC3 |
| 4 | R2 | `shutdown` on Gi0/1 and Gi0/2, then `show ip route static` on R1 | Only the floating route is left: `192.168.3.0/24 [10/0] via 10.0.13.2` |
| 5 | PC1 | `tracert 192.168.3.10` (R2 still down) | R1 → R3 → PC3, R2 skipped |

### Results

**R1 static routes.** All three primary routes point at R2 with AD 1. `8.8.8.8` sits under its own `8.0.0.0/32 is subnetted` header because it's a /32. The floating route isn't here, which is the whole point of it.

![R1 show ip route static](images/r1-static-routes.png)

**Ping to the "internet".** PC1 reaches 8.8.8.8. The reply comes back with `TTL=253`: IOS answers pings with TTL 255, and R2 and R1 each take one off on the way back.

![Ping 8.8.8.8](images/ping-internet.png)

**Primary path.** Four hops: R1 (`192.168.1.1`), R2 (`10.0.12.2`), R3 (`10.0.23.2`), then PC3.

![tracert primary](images/tracert-primary.png)

**Failover.** With R2's Gi0/1 and Gi0/2 shut down, R1's next hop 10.0.12.2 is unreachable. The LAN3, default and host routes that used it are gone, and the floating route moves in with `[10/0]`.

![R1 floating route active](images/r1-floating-active.png)

**Backup path.** Three hops now: R1, then R3 over the backup link (`10.0.13.2`), then PC3. The single `*` on hop 2 is the first probe lost while ARP resolved on the new link. After the test, R2's ports were brought back up and the primary routes returned.

![tracert backup](images/tracert-backup.png)

## Troubleshooting notes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| PC1 → 8.8.8.8 times out, but R2 can ping it | The request arrives; the ISP has no route back to 192.168.1.0 | Summary (or specific) route on the ISP pointing to R2 |
| Floating route shows up in the table while the primary path is fine | Its AD is lower than the primary's, or the same | Give the backup a higher AD than 1 |
| Floating route never takes over | The primary's next hop is still reachable, so the primary stays in the table | Static routes only react to local link loss; test by shutting the link next to the router, or use a routing protocol |
| `% Inconsistent address and mask` when adding a route | Host bits set in the destination, e.g. `192.168.1.0 255.255.252.0` | Use the real network address of the prefix (`192.168.0.0` for a /22) |
| Ping works one way only | Route missing on the return path | Check `show ip route` on every router along the way back, not just the way out |

## What I learned

- The ISP had to get the summary route because it knew nothing about the company. All it had was its /30 to R2 and its loopback. Without that route, PC1's ping would still reach 8.8.8.8, since R1's host route and R2's default get it there. The reply is what dies: the ISP looks up 192.168.1.10, finds nothing, and drops it. PC1 just sees "Request timed out", even though half the trip worked.
- R1 has both a default route and a host route for 8.8.8.8. Packets to 8.8.8.8 use the host route. Both have AD 1, but AD only matters when two routes have the same prefix length. The router checks prefix length first, and a /32 is as specific as a route can get, so it beats the /0 every time.
- Shutting both of R2's ports made the test easy. If only the R1–R2 cable broke, PC1 → PC3 would still fail. R1 would lose its primary route and use the floating one, so the request reaches PC3 over the backup link. But R3's link to R2 would still be up, so R3 keeps its primary route and sends the reply to R2. R2 lost its route to LAN1 together with Gi0/1, so it uses its default and hands the reply to the ISP. The ISP's summary sends it straight back to R2, and the packet loops until the TTL runs out. Static routes only see what's broken on their own links. Catching a failure two hops away takes a routing protocol like OSPF.

## Next steps

- [ ] Replace the static routes with single-area OSPF and compare the routing tables.
- [ ] Add NAT on R2 so the private LANs reach the "internet" the way they would for real.
- [ ] Use IP SLA tracking so the floating route reacts to failures that aren't on a directly connected link.
- [x] Routing on IPv6 ([Lab 05](../05-ipv6/)).
