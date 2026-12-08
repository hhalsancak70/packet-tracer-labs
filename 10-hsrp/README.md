# Lab 10: HSRP: First-Hop Redundancy with Two ISP Uplinks

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.1,_2.2,_3.3,_3.5-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

A PC has room for exactly one default gateway. If that router dies, the PC is cut off even though a second router sits on the same LAN. HSRP fixes this: two routers share a **virtual IP** and a **virtual MAC**, and the PCs use the virtual address as their gateway. One router is **Active** and forwards the traffic, the other is **Standby** and takes over when the hellos stop.

In this lab the two routers have separate uplinks to an ISP, so the redundancy actually matters:

- **Load sharing per VLAN:** R1 is Active for VLAN 10 (OFFICE) and VLAN 99 (MGMT), R2 is Active for VLAN 20 (LAB). Both routers carry traffic.
- **HSRP version 2**, with the group number equal to the VLAN ID.
- **Floating static routes** so traffic can still get out when a router loses its ISP link but stays HSRP Active.

![Topology](topology.svg)

## Objectives

- Configure HSRP on router-on-a-stick subinterfaces, one group per VLAN.
- Split the Active role between two routers with priority, and make the choice stick with preempt.
- Point PCs **and** switches at the virtual IP instead of a real router address.
- Write the smallest summary route that covers non-contiguous subnets (10, 20, 99).
- Add floating default routes between the routers for the "ISP link down, router still Active" case.

## Files

| File | What it is |
| --- | --- |
| [`hsrp.pkt`](hsrp.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg` has the commented commands to rebuild each device from scratch. `<HOST>_running-config.txt` is the `show running-config` exported from the lab. |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| ISP | Cisco 2911 | Stand-in for the internet; `8.8.8.8` on Loopback0 |
| R1 | Cisco 2911 | Router-on-a-stick, own ISP link, HSRP Active for VLANs 10 and 99 |
| R2 | Cisco 2911 | Router-on-a-stick, own ISP link, HSRP Active for VLAN 20 |
| SW1, SW2 | Catalyst 2960-24TT | Access switches, trunk to their router and to each other |
| PC-OFFICE-01/-02, PC-LAB-01/-02 | PC-PT | Clients |

## Cabling

| From | To | Cable | Mode |
| --- | --- | --- | --- |
| ISP Gi0/0 | R1 Gi0/0 | Copper cross-over | routed, 203.0.113.0/30 |
| ISP Gi0/1 | R2 Gi0/0 | Copper cross-over | routed, 198.51.100.0/30 |
| R1 Gi0/1 | SW1 Gi0/1 | Copper straight-through | 802.1Q trunk (ROAS) |
| R2 Gi0/1 | SW2 Gi0/1 | Copper straight-through | 802.1Q trunk (ROAS) |
| SW1 Gi0/2 | SW2 Gi0/2 | Copper cross-over | 802.1Q trunk |
| SW1 Fa0/1 · Fa0/2 | PC-OFFICE-01 · PC-LAB-01 | Copper straight-through | access 10 · 20 |
| SW2 Fa0/1 · Fa0/2 | PC-OFFICE-02 · PC-LAB-02 | Copper straight-through | access 10 · 20 |

All trunks: native VLAN 999, allowed VLANs 10, 20 and 99, DTP off (`switchport nonegotiate`). VLAN names: `OFFICE`, `LAB`, `MGMT`, `NATIVE`.

## Addressing

| Segment | VLAN | Network | R1 | R2 | Virtual gateway |
| --- | --- | --- | --- | --- | --- |
| OFFICE | 10 | 10.100.10.0/24 | .2 | .3 | 10.100.10.1 |
| LAB | 20 | 10.100.20.0/24 | .2 | .3 | 10.100.20.1 |
| MGMT | 99 | 10.100.99.0/24 | .2 | .3 | 10.100.99.1 |
| R1 ↔ ISP | — | 203.0.113.0/30 | .2 | — | ISP .1 |
| R2 ↔ ISP | — | 198.51.100.0/30 | — | .2 | ISP .1 |

| Device | Interface | IP / Prefix | Gateway |
| --- | --- | --- | --- |
| ISP | Loopback0 | 8.8.8.8/32 | — |
| SW1 / SW2 | Vlan99 | 10.100.99.11 / .12 /24 | `ip default-gateway 10.100.99.1` |
| PC-OFFICE-01 / -02 | Fa0 | 10.100.10.11 / .12 /24 | 10.100.10.1 |
| PC-LAB-01 / -02 | Fa0 | 10.100.20.11 / .12 /24 | 10.100.20.1 |

## HSRP plan

| VLAN | Group | Virtual IP | R1 priority | R2 priority | Active | Preempt | Virtual MAC (v2) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 10 OFFICE | 10 | 10.100.10.1 | 110 | 100 | R1 | both | 0000.0c9f.f00a |
| 20 LAB | 20 | 10.100.20.1 | 100 | 110 | R2 | both | 0000.0c9f.f014 |
| 99 MGMT | 99 | 10.100.99.1 | 110 | 100 | R1 | both | 0000.0c9f.f063 |

## Static routes

| Router | Destination | Next hop | AD | Purpose |
| --- | --- | --- | --- | --- |
| R1 | 0.0.0.0/0 | 203.0.113.1 (ISP) | 1 | Normal way out |
| R1 | 0.0.0.0/0 | 10.100.99.3 (R2) | 10 | Floating: used only if R1's ISP link is down |
| R2 | 0.0.0.0/0 | 198.51.100.1 (ISP) | 1 | Normal way out |
| R2 | 0.0.0.0/0 | 10.100.99.2 (R1) | 10 | Floating: used only if R2's ISP link is down |
| ISP | 10.100.0.0/17 | 203.0.113.2 (R1) | 1 | Return traffic to the company |
| ISP | 10.100.0.0/17 | 198.51.100.2 (R2) | 10 | Floating backup via R2 |

**Why /17:** the third octets are 10 = `0`0001010, 20 = `0`0010100 and 99 = `0`1100011. Only the first bit is shared, so the summary is 16 + 1 = /17 (`255.255.128.0`), covering 10.100.0.0 to 10.100.127.255.

## Configuration

Full, commented scripts are in [`configs/`](configs/). These are the parts that are new in this lab:

```cisco
! R1: one HSRP group per subinterface, group number = VLAN ID
interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 10.100.10.2 255.255.255.0
 standby version 2                 ! per interface, so it is repeated on every subinterface
 standby 10 ip 10.100.10.1         ! virtual gateway
 standby 10 priority 110           ! higher wins; default is 100
 standby 10 preempt                ! take the Active role back after a reload

interface GigabitEthernet0/1.20
 encapsulation dot1Q 20
 ip address 10.100.20.2 255.255.255.0
 standby version 2
 standby 20 ip 10.100.20.1         ! default priority 100, R2 has 110 here
 standby 20 preempt

! Floating default via the other router's MGMT address
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 0.0.0.0 0.0.0.0 10.100.99.3 10

! SW1 / SW2: the switch is a host on VLAN 99, so it uses the virtual gateway too
ip default-gateway 10.100.99.1
```

Notes:

- **Always give the group number.** `standby ip 10.100.10.1` without a number configures group 0. It still works, but every VLAN then shares the same virtual MAC and the group no longer tells you which VLAN it is.
- **Every `standby` option belongs to a group.** `standby 10 priority 110` changes group 10 only. Changing the group number means rewriting priority and preempt as well.
- **`ip default-gateway` is only for the switch's own traffic** (ping, SSH, management). PC traffic passing through the switch never uses it, so a wrong value only shows up when you try to reach the switch from another VLAN.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | R1 | `show standby brief` | Groups 10 and 99 Active (pri 110, P), group 20 Standby |
| 2 | R2 | `show standby brief` | Group 20 Active (pri 110, P), groups 10 and 99 Standby |
| 3 | PC-OFFICE-01 | `tracert 8.8.8.8` | First hop `10.100.10.2` (R1) |
| 4 | PC-LAB-01 | `tracert 8.8.8.8` | First hop `10.100.20.3` (R2) |
| 5 | SW1, SW2 | `show interfaces trunk` | Gi0/1 and Gi0/2 trunking, native 999, allowed 10,20,99 |
| 6 | ISP | `show ip route static` | `10.100.0.0/17 via 203.0.113.2` |

### Results

**R1.** Active for groups 10 and 99 with priority 110 and preempt (`P`). For group 20 it is Standby at the default 100, and R2 (`10.100.20.3`) is Active.

![R1 show standby brief](images/r1-standby.png)

**R2.** The mirror image: Active for group 20 with priority 110, Standby for 10 and 99. Every group has preempt on both routers.

![R2 show standby brief](images/r2-standby.png)

**Traffic is split between the routers.** Both PCs use `.1` as their gateway, yet OFFICE leaves through R1 and LAB leaves through R2.

![PC-OFFICE-01 tracert 8.8.8.8](images/tracert-office.png)

![PC-LAB-01 tracert 8.8.8.8](images/tracert-lab.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| `show running-config` showed `standby 0 ip ...` on every subinterface | I typed `standby ip <VIP>` without a group number, so all three VLANs used group 0 and the same virtual MAC. Priority and preempt were also attached to group 0. | Removed group 0 (`no standby 0 ip`, `no standby 0 priority`, `no standby 0 preempt`) and recreated groups 10, 20 and 99 with their own priority and preempt |
| Preempt was only on the router with priority 110 | The plan wants it on both routers | Added `standby <group> preempt` on the lower-priority router as well |
| The ISP had no route back to the PC subnets | The ISP's summary was `10.100.0.0/23`. A /23 covers only 10.100.0.x and 10.100.1.x, so replies to 10.100.10/20/99 would have been dropped at the ISP. | Replaced both routes with `10.100.0.0/17` (primary via R1, AD 10 via R2) |
| SW1 used `10.100.99.2` and SW2 `10.100.99.3` as their gateway | I used each switch's own router instead of the virtual IP. If that router failed, the switch would become unreachable from other VLANs. | `ip default-gateway 10.100.99.1` on both switches |
| Trunks were plain `switchport mode trunk` and VLAN 999 didn't exist | Native VLAN, allowed list and DTP settings were never added | Created VLAN 999 `NATIVE`, then set native 999, allowed 10,20,99 and `nonegotiate` on Gi0/1–2 |

## What I learned

- **Why R2 doesn't take over just because its IP is higher.** The election uses priority first and the higher interface IP only as a tiebreaker. But an election only happens when there is no Active router. If R1 is already Active and preempt is off, R2 joining later becomes Standby, even with a higher IP. If both routers came up at the same time with equal priority, R2 would win on the higher IP.
- **The virtual MAC carries the group number.** Version 1 uses `0000.0c07.acXX`, where XX is the group in hex, so group 10 is `0000.0c07.ac0a`. Version 2 uses `0000.0c9f.fXXX`, so group 10 is `...f00a`, group 20 `...f014` and group 99 `...f063`. Version 2 also allows groups 0–4095 instead of 0–255 and sends hellos to 224.0.0.102 instead of 224.0.0.2. After switching versions, the PC keeps the old MAC in its ARP cache until the entry is cleared or ages out.
- **tracert shows the real address, not `.1`.** The virtual IP is only used for ARP, so that frames reach the Active router's virtual MAC. When the TTL runs out, the router answers from its real interface address, so the first hop is `.2` (R1) or `.3` (R2). That is how tracert shows which router is Active.
- **The return path doesn't follow HSRP.** VLAN 20 leaves through R2, but the ISP's primary route to 10.100.0.0/17 points at R1, so the replies come back in through R1. This is asymmetric routing. It works because R1 is directly connected to VLAN 20 as well. If only R1's LAN port (Gi0/1) failed, HSRP would move every group to R2, so outbound traffic would be fine. But R1's ISP link would still be up, so the ISP would keep sending the replies to R1. R1 would no longer have the 10.100.x networks and would send them back to the ISP along its default route, until the TTL ran out. HSRP only protects the first hop, not the path back.
- **Losing the ISP link doesn't move HSRP.** HSRP only watches hellos on the LAN. If R1's Gi0/0 goes down, R1 stays Active because R2 still hears its hellos. R1's normal default route disappears with the interface, and the floating default (AD 10) to `10.100.99.3` takes its place. Traffic goes PC → R1 → R2 → ISP. On the ISP side, the route via R1 also goes away with the link, and the AD 10 route via R2 brings the replies in. Without the floating routes, R1 would have no default route and would drop everything for VLANs 10 and 99. **Interface tracking** solves it another way: `standby 10 track GigabitEthernet0/0 20` drops R1's priority from 110 to 90 when the link goes down. R2 (100, with preempt) becomes Active, and the PCs go straight to R2 without the extra hop.
- **Preempt is what gives the role back.** When R1 comes back with priority 110 and preempt, it takes the Active role back from R2 for groups 10 and 99. Without preempt, R2 would stay Active until it failed itself. For VLAN 20, preempt has to be on R2, because R2 is the router with the higher priority there. Preempt on R1 would never do anything for group 20.
- **When a router fails completely,** the Standby router waits for the hold time (10 s, three missed 3 s hellos) before taking over. A continuous ping loses a few packets in that window and then continues. The PCs don't notice anything else, because their gateway IP and MAC stay the same.

## Next steps

- [ ] Run the failure tests with screenshots: R1's ISP link down, R1 completely down with a continuous ping, and R1 coming back (preempt).
- [ ] Capture `arp -a` on the PCs with version 1 and version 2 to compare the virtual MACs.
- [ ] Try `standby 10 track GigabitEthernet0/0 20` on R1 and repeat the ISP-link test.
- [ ] Replace HSRP with VRRP or GLBP and compare.
