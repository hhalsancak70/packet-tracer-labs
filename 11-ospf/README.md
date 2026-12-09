# Lab 11: Single-Area OSPF: DR/BDR, Cost and a Default Route

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-3.1,_3.2,_3.4-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

In Labs 04 and 07 I wrote every route by hand. Here four routers learn the network from each other with **OSPFv2 in a single area (area 0)**. I chose the router IDs, decided who becomes DR on a shared Ethernet segment, steered traffic with interface cost, and let the edge router hand the default route to everyone else. No static route exists inside the company.

- **Two ways to enable OSPF:** `network` commands on EDGE and R-A, `ip ospf 1 area 0` under the interface on R-B and R-C.
- **A shared backbone segment** (172.16.0.0/29) where EDGE is DR, R-A is BDR and R-B never takes part in the election.
- **Two point-to-point links** to R-C, with the R-B link made a backup through cost.

![Topology](topology.svg)

## Objectives

- Set router IDs by hand and enable OSPF both with `network` + wildcard and per interface.
- Make the LAN ports passive: the LANs are advertised, but no hellos go towards the PCs.
- Control the DR/BDR election on a multi-access segment with interface priority.
- Use the point-to-point network type on router-to-router links, so no DR/BDR election takes place.
- Advertise the default route into OSPF with `default-information originate`.
- Raise the reference bandwidth to 1000 Mbps and steer traffic with `ip ospf cost`.

## Files

| File | What it is |
| --- | --- |
| [`ospf.pkt`](ospf.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg` has the commented commands to rebuild each device from scratch. `<HOST>_running-config.txt` is the `show running-config` exported from the lab. |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| ISP | Cisco 2911 | Stand-in for the internet; `8.8.8.8` on Loopback0. No OSPF |
| EDGE | Cisco 2911 | Internet edge, DR on the backbone, advertises the default route |
| R-A, R-B, R-C | Cisco 2911 | One router per building, each with its own LAN |
| SW-BB | Catalyst 2960-24TT | Backbone segment joining EDGE, R-A and R-B |
| SW-A, SW-B, SW-C | Catalyst 2960-24TT | LAN switches (VLAN 1 only, hostname only) |
| PC-A1/-A2, PC-B1/-B2, PC-C1/-C2 | PC-PT | Clients |

## Cabling

| From | To | Cable |
| --- | --- | --- |
| ISP Gi0/0 | EDGE Gi0/0 | Copper cross-over |
| EDGE Gi0/1 · R-A Gi0/0 · R-B Gi0/0 | SW-BB Fa0/1 · Fa0/2 · Fa0/3 | Copper straight-through |
| R-A Gi0/1 | R-C Gi0/0 | Copper cross-over |
| R-B Gi0/1 | R-C Gi0/1 | Copper cross-over |
| R-A / R-B / R-C Gi0/2 | SW-A / SW-B / SW-C Gi0/1 | Copper straight-through |
| PCs Fa0 | their LAN switch Fa0/1 · Fa0/2 | Copper straight-through |

## Addressing

| Device | Interface | IP / Prefix | Connects to |
| --- | --- | --- | --- |
| ISP | Gi0/0 | 203.0.113.1/30 | EDGE |
| ISP | Loopback0 | 8.8.8.8/32 | "internet" |
| EDGE | Gi0/0 | 203.0.113.2/30 | ISP |
| EDGE | Gi0/1 | 172.16.0.1/29 | Backbone (SW-BB) |
| R-A | Gi0/0 · Gi0/1 · Gi0/2 | 172.16.0.2/29 · 172.16.0.9/30 · 172.16.10.1/24 | Backbone · R-C · LAN-A |
| R-B | Gi0/0 · Gi0/1 · Gi0/2 | 172.16.0.3/29 · 172.16.0.13/30 · 172.16.20.1/24 | Backbone · R-C · LAN-B |
| R-C | Gi0/0 · Gi0/1 · Gi0/2 | 172.16.0.10/30 · 172.16.0.14/30 · 172.16.30.1/24 | R-A · R-B · LAN-C |
| PC-A1 / -A2 | Fa0 | 172.16.10.10 / .11 /24 | gw 172.16.10.1 |
| PC-B1 / -B2 | Fa0 | 172.16.20.10 / .11 /24 | gw 172.16.20.1 |
| PC-C1 / -C2 | Fa0 | 172.16.30.10 / .11 /24 | gw 172.16.30.1 |

## OSPF plan

| Router | Router ID | How OSPF is enabled | Backbone priority | Role on backbone | Passive |
| --- | --- | --- | --- | --- | --- |
| EDGE | 1.1.1.1 | `network` | 100 | DR | — |
| R-A | 2.2.2.2 | `network` | 50 | BDR | Gi0/2 |
| R-B | 3.3.3.3 | `ip ospf 1 area 0` | 0 | DROTHER (never elected) | Gi0/2 |
| R-C | 4.4.4.4 | `ip ospf 1 area 0` | — (not on backbone) | — | Gi0/2 |

All four routers: `auto-cost reference-bandwidth 1000`. Links R-A–R-C and R-B–R-C: `ip ospf network point-to-point` on both ends. R-C Gi0/1 (to R-B): `ip ospf cost 10`.

## Configuration

Full, commented scripts are in [`configs/`](configs/). These are the parts that are new in this lab:

```cisco
! EDGE: network commands, exact wildcards, default route into OSPF
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router ospf 1
 router-id 1.1.1.1
 auto-cost reference-bandwidth 1000
 network 172.16.0.0 0.0.0.7 area 0      ! /29 -> wildcard 0.0.0.7
 default-information originate          ! advertise the static default as O*E2
interface GigabitEthernet0/1
 ip ospf priority 100                   ! wins the DR election

! R-C: OSPF enabled per interface, LAN passive, backup link made expensive
router ospf 1
 router-id 4.4.4.4
 auto-cost reference-bandwidth 1000
 passive-interface GigabitEthernet0/2   ! advertise LAN-C, send no hellos there
interface GigabitEthernet0/0
 ip ospf network point-to-point         ! no DR/BDR on a two-router link
 ip ospf 1 area 0
interface GigabitEthernet0/1
 ip ospf network point-to-point
 ip ospf cost 10                        ! R-B path becomes the backup
 ip ospf 1 area 0
interface GigabitEthernet0/2
 ip ospf 1 area 0
```

Notes:

- **`passive-interface` goes under `router ospf`**, not under the interface.
- **The DR election is not preemptive.** Priorities set after the neighbours are already up change nothing until the election runs again. `clear ip ospf process` (on the routers of the segment) forces it.
- **The ISP link is not in OSPF at all.** EDGE reaches the ISP with a static default route and only *advertises* that route.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | R-A | `show ip ospf neighbor` | EDGE `FULL/DR`, R-B `FULL/DROTHER`, R-C `FULL/  -` (point-to-point) |
| 2 | EDGE | `show ip ospf interface brief` | Gi0/1 in area 0, state DR, cost 10 |
| 3 | R-B | `show ip protocols` | Router ID 3.3.3.3, passive Gi0/2, four routing information sources |
| 4 | R-C | `show ip ospf interface brief` | Gi0/0 cost 1 POINT, Gi0/1 cost 10 POINT, Gi0/2 cost 1 |
| 5 | R-C | `show ip route ospf` | `O*E2 0.0.0.0/0 via 172.16.0.9` (R-A only, after the cost change) |
| 6 | PC-C1 | `tracert 8.8.8.8` | R-C → R-A → EDGE → 8.8.8.8 |

### Results

**R-A's neighbours.** EDGE is DR with priority 100, and R-B is DROTHER with priority 0. R-A itself is the BDR, so it doesn't appear in its own list. R-C shows `FULL/  -`: on a point-to-point link there is no DR or BDR, so there is no role to show.

![R-A show ip ospf neighbor](images/ra-neighbors.png)

**EDGE's OSPF interface.** Only Gi0/1 is in OSPF; the ISP link is not. The state is DR. The cost is **10** although the port is gigabit, because the other end is a FastEthernet port on SW-BB, so the link runs at 100 Mbps: 1000 / 100 = 10. Packet Tracer shows `0/0` in the Nbrs F/C column even though the neighbours are FULL (see R-A's output above); that column isn't reliable in PT.

![EDGE show ip ospf interface brief](images/edge-ospf-int.png)

**R-B's protocols.** Router ID 3.3.3.3 and passive Gi0/2. "Routing for Networks" is empty, because R-B has no `network` commands: OSPF is enabled per interface. All four routers appear as routing information sources.

![R-B show ip protocols](images/rb-protocols.png)

**R-C's costs.** Gi0/0 (to R-A) has cost 1, a gigabit link at the new 1000 Mbps reference. Gi0/1 (to R-B) has the manual cost 10. Both are `POINT` (point-to-point). Gi0/2 shows DR because it is alone on LAN-C.

![R-C show ip ospf interface brief](images/rc-ospf-cost.png)

**PC-C1 to the internet.** R-C (172.16.30.1) → R-A (172.16.0.9) → EDGE (172.16.0.1) → 8.8.8.8. The route uses the R-A link, as the cost setting intended.

![PC-C1 tracert 8.8.8.8](images/tracert-normal.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| R-A, R-B and R-C had no default route (no `O*E2` line), so traffic to 8.8.8.8 had nowhere to go | On EDGE I had used `redistribute static subnets`. That redistributes ordinary static routes, but not `0.0.0.0/0`. The default route needs its own command. | `default-information originate` under `router ospf 1` on EDGE. The other routers now show `O*E2 0.0.0.0/0`. |
| `redistribute static` was still in the config after I removed it | `no redistribute static subnets` only removed the `subnets` keyword, not the whole line | `no redistribute static` |
| All four switches were still called `Switch` | Hostnames never set | `hostname SW-BB` / `SW-A` / `SW-B` / `SW-C`, then `write memory` |

## What I learned

- **Why R-B is DROTHER.** Priority 0 means "never elect me", so R-B cannot become DR or BDR whatever its router ID. If R-B had a normal priority and the highest router ID, EDGE would still be DR, because priority is compared first and the router ID only breaks ties. With equal priorities on all three, R-B (3.3.3.3) would win as the highest router ID. Even then, it would only win if the election ran with all three present: the election isn't preemptive, so a better router that arrives later doesn't replace the current DR.
- **`network` versus `ip ospf` on the interface.** The `network` command doesn't advertise a network directly. It says "enable OSPF on every interface whose IP falls in this range", and then the interface's real subnet is advertised. `ip ospf 1 area 0` enables the interface directly, with no matching. On R-A, `network 172.16.0.0 0.0.255.255 area 0` would give the same result today, because all three interfaces are 172.16.x. The difference would appear later: any new 172.16 interface would join OSPF automatically, even one that was never meant to. Exact wildcards keep it under control.
- **Passive interfaces.** A passive interface is still advertised, but it sends no hellos and cannot form a neighbour. Without it, R-A, R-B and R-C would send a hello every 10 seconds onto the LANs for nothing. Worse, anyone who plugged a router or an OSPF-speaking laptop into a LAN could become a neighbour and inject routes. The ISP port on EDGE isn't in OSPF at all: the ISP is another organization, we don't want an adjacency with it, and the company's internal routes shouldn't leak to it. A static default route plus `default-information originate` is all that's needed.
- **Reference bandwidth.** With the default 100 Mbps reference, 100 Mbps, 1 Gbps and 10 Gbps links all get cost 1, so OSPF can't tell them apart. At 1000 Mbps, gigabit links stay at 1 but the 100 Mbps backbone ports (router to FastEthernet switch port) became 10. The setting has to be the same on every router. Each router computes the cost of its own outgoing interfaces, and a path's cost is the sum along the way. With mixed references, some routers would count a link as 1 and others as 10, and the sums would be inconsistent.
- **R-C to LAN-B after the cost change.** Directly through R-B: R-C Gi0/1 (10) + R-B Gi0/2 (1) = **11**. Through R-A and the backbone: R-C Gi0/0 (1) + R-A Gi0/0 (10, 100 Mbps) + R-B Gi0/2 (1) = **12**. So LAN-B is still reached directly through R-B, even though R-B is the "backup" for the internet. For the default route the comparison is different: it is an E2 route, so the metric is the same 20 everywhere, and the tiebreak is the cost to EDGE. Through R-A that is 1 + 10 = 11, through R-B 10 + 10 = 20. Before the cost change both were 11, and R-C used both paths (ECMP).
- **Failover without a single route.** In Lab 07, failover came from floating static routes I wrote in advance. Here nobody prepares a backup route. If R-C's Gi0/0 goes down, R-C loses the neighbour at once (the interface is down, it doesn't wait for the dead timer), floods an updated LSA, and every router runs SPF again. The path through R-B, cost 20 to EDGE, is now the best one and is installed automatically. If the link failed somewhere in the middle without the interface going down, the neighbour would only be dropped when the dead timer (40 s) expired.
- **Why the hello change breaks the adjacency.** Setting `ip ospf hello-interval 5` also changes the dead interval to 20 (four times the hello). OSPF neighbours must agree on both timers, so R-C ignores R-A's hellos, and after the dead time runs out the neighbour is dropped. Two routers also need the same subnet and mask, the same area (and area type), matching authentication, different router IDs, and the same MTU to get past ExStart to FULL. A network-type mismatch (point-to-point on one end, broadcast on the other) also causes problems.

## Next steps

- [ ] Run the hello-interval experiment with a screenshot of the lost neighbour on R-C.
- [ ] Take the "before cost" ECMP screenshot (`show ip route ospf` on R-C with two next hops).
- [ ] Run the failover test: shut R-C Gi0/0 and repeat `tracert 8.8.8.8`, which should go through R-B.
- [ ] Split the network into area 0 and area 1 and look at the `O IA` routes.
