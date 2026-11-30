# Lab 03 — Inter-VLAN Routing: Three Ways

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.0_Network_Access-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Lab 02 ended with two VLANs that could not reach each other. This lab fixes that three times, in three separate zones of the same file: a router with one port per VLAN, a router-on-a-stick, and a Layer 3 switch. The zones are not connected to each other. Each one solves the same problem on its own, so the methods can be compared side by side.

![Topology](topology.svg)

## Objectives

- Route between VLAN 10 and VLAN 20 with a dedicated router port per VLAN (zone A).
- Do the same over a single 802.1Q trunk with router subinterfaces (zone B).
- Do it inside a Catalyst 3560 with SVIs and `ip routing` (zone C).
- Compare the three methods: port count, where routing happens, weak points.

## Files

| File | What it is |
| --- | --- |
| [`inter-vlan-routing.pkt`](inter-vlan-routing.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg`: commented commands to rebuild each device from scratch · `<HOST>_running-config.txt`: `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Zone | Device | Model | Role |
| --- | --- | --- | --- |
| A | R-LEGACY | Cisco 2911 | Router, one physical port per VLAN |
| A | SW-A | Catalyst 2960-24TT | Access switch, two access uplinks to the router |
| B | R-ROAS | Cisco 2911 | Router-on-a-stick, one subinterface per VLAN |
| B | SW-B | Catalyst 2960-24TT | Access switch, one trunk to the router |
| C | MLS-C | Catalyst 3560-24PS | Layer 3 switch, one SVI per VLAN |
| C | SW-C | Catalyst 2960-24TT | Access switch, one trunk to MLS-C |
| A–C | PC-A10/A20, PC-B10/B20, PC-C10/C20 | PC-PT | One host per VLAN in each zone, static IPs |

## Cabling

| From | To | Cable | Port mode |
| --- | --- | --- | --- |
| SW-A Gi0/1 | R-LEGACY Gi0/0 | Copper straight-through | Access, VLAN 10 |
| SW-A Gi0/2 | R-LEGACY Gi0/1 | Copper straight-through | Access, VLAN 20 |
| SW-B Gi0/1 | R-ROAS Gi0/0 | Copper straight-through | Trunk |
| SW-C Gi0/1 | MLS-C Gi0/1 | Copper cross-over | Trunk |
| PC-x10 / PC-x20 | SW-x Fa0/1 / Fa0/2 | Copper straight-through | Access, VLAN 10 / 20 |

## VLAN plan

The same two VLANs exist in every zone. Only the second octet changes: `10.1` for zone A, `10.2` for B, `10.3` for C.

| VLAN | Name | Zone A | Zone B | Zone C |
| --- | --- | --- | --- | --- |
| 10 | STAFF | 10.1.10.0/24 | 10.2.10.0/24 | 10.3.10.0/24 |
| 20 | GUEST | 10.1.20.0/24 | 10.2.20.0/24 | 10.3.20.0/24 |

## Addressing

| Zone | Device | Interface | IP / Prefix | Gateway |
| --- | --- | --- | --- | --- |
| A | R-LEGACY | Gi0/0 | 10.1.10.1/24 | — |
| A | R-LEGACY | Gi0/1 | 10.1.20.1/24 | — |
| A | PC-A10 | Fa0 | 10.1.10.10/24 | 10.1.10.1 |
| A | PC-A20 | Fa0 | 10.1.20.10/24 | 10.1.20.1 |
| B | R-ROAS | Gi0/0 | no IP (trunk parent) | — |
| B | R-ROAS | Gi0/0.10 | 10.2.10.1/24 | — |
| B | R-ROAS | Gi0/0.20 | 10.2.20.1/24 | — |
| B | PC-B10 | Fa0 | 10.2.10.10/24 | 10.2.10.1 |
| B | PC-B20 | Fa0 | 10.2.20.10/24 | 10.2.20.1 |
| C | MLS-C | Vlan10 | 10.3.10.1/24 | — |
| C | MLS-C | Vlan20 | 10.3.20.1/24 | — |
| C | PC-C10 | Fa0 | 10.3.10.10/24 | 10.3.10.1 |
| C | PC-C20 | Fa0 | 10.3.20.10/24 | 10.3.20.1 |

## Configuration

Full, commented scripts for all six devices are in [`configs/`](configs/). The parts that make each method work:

```cisco
! ---- Zone A: R-LEGACY, one physical port per VLAN ----
interface GigabitEthernet0/0
 ip address 10.1.10.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 10.1.20.1 255.255.255.0
 no shutdown
! SW-A side: Gi0/1 and Gi0/2 are plain access ports (VLAN 10 and 20)

! ---- Zone B: R-ROAS, subinterfaces on one trunk ----
interface GigabitEthernet0/0
 no shutdown
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.2.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.2.20.1 255.255.255.0
! SW-B side: Gi0/1 is "switchport mode trunk"

! ---- Zone C: MLS-C, SVIs + routing on the switch ----
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
ip routing
interface Vlan10
 ip address 10.3.10.1 255.255.255.0
interface Vlan20
 ip address 10.3.20.1 255.255.255.0
```

A few details that are easy to miss:

- **Zone A.** The router never sees a VLAN tag. SW-A strips it on the access port, so each router port simply sits in one subnet.
- **Zone B.** The physical port has no IP but must be up, or every subinterface stays down with it. `encapsulation dot1Q 10` is what binds `.10` to VLAN 10. The subinterface number is only a label, and matching it to the VLAN ID is a convention.
- **Zone C.** The 3560 supports both ISL and 802.1Q, so `switchport mode trunk` is rejected until the encapsulation is set. Routing is off by default on a switch. Without `ip routing`, the SVIs come up but nothing is routed between them.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | PC-A10 | `ping 10.1.20.10` | Success with `TTL=127`: one router hop (R-LEGACY) |
| 2 | PC-B10 | `ping 10.2.20.10` | Success with `TTL=127`: one router hop (R-ROAS) |
| 3 | PC-C10 | `ping 10.3.20.10` | Success with `TTL=127`: one routed hop (MLS-C) |
| 4 | R-ROAS | `show ip interface brief` | Gi0/0 `unassigned` but up/up; Gi0/0.10 and Gi0/0.20 up/up with their IPs |
| 5 | MLS-C | `show ip route` | Two connected routes: 10.3.10.0 via Vlan10, 10.3.20.0 via Vlan20 |
| 6 | MLS-C | `show interfaces trunk` | Gi0/1 mode `on`, encapsulation `802.1q`, trunking |

### Results

**Zone A: router port per VLAN.** PC-A10 reaches PC-A20. The first request times out while the PC and the router resolve ARP; the rest get through. `TTL=127` instead of 128 means exactly one router decremented it.

![Ping zone A](images/ping-zone-a.png)

**Zone B: router-on-a-stick.** Same result over a single cable. The packet goes up the trunk tagged VLAN 10 and comes back down the same trunk tagged VLAN 20.

![Ping zone B](images/ping-zone-b.png)

**Zone C: Layer 3 switch.** Same result again, but no router is involved. MLS-C did the routing, and it still counts as one hop.

![Ping zone C](images/ping-zone-c.png)

**R-ROAS interfaces.** The parent port Gi0/0 has no IP but is up/up, and both subinterfaces are up with their gateway addresses. The unused ports are still administratively down, which is the router default.

![R-ROAS show ip interface brief](images/roas-show-ip-int-brief.png)

**MLS-C routing table.** Two connected routes, one per SVI. This is what `ip routing` turns on. The 3560 runs IOS 12.2, so there are no `L` (local /32) entries like on the 15.x routers.

![MLS-C show ip route](images/mls-show-ip-route.png)

## Comparing the three methods

| Question | A · Router port per VLAN | B · Router-on-a-Stick | C · Layer 3 switch |
| --- | --- | --- | --- |
| Physical router ports for 10 VLANs | 10 (and 10 switch uplinks with 10 cables) | 1 | 0, there's no router at all |
| Where routing happens | On the router, each VLAN on its own physical interface | On the router, on subinterfaces of a single port | Inside the switch, between SVIs |
| Bottleneck / single point of failure | The router, and running out of ports long before running out of VLANs | The one trunk link: every inter-VLAN packet crosses it twice. Lose that cable and every VLAN loses its gateway | MLS-C itself. Bandwidth is fine, but if it dies, so does every gateway |

**Which one I'd pick for a real company:** a Layer 3 switch for routing between internal VLANs, with a router at the edge for the WAN, internet and NAT. The switch routes at wire speed and scales to dozens of VLANs without new cables. In a real network I'd put two of them side by side with a first-hop redundancy protocol, so one failure doesn't take down the gateways. Router-on-a-stick still makes sense in a small branch with one router and little traffic between VLANs. A port per VLAN is mostly a lab exercise now. It works for two VLANs, and it falls apart at the third.

## Troubleshooting notes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Zone C ping worked, but MLS-C Gi0/1 had no config at all (found during review of this lab) | SW-C was set to `switchport mode trunk` and the 3560 port was left at its default `dynamic auto`. DTP negotiated the trunk on its own, so the link depended on negotiation instead of config | Configure the trunk on both ends; `show interfaces trunk` should show mode `on`, not `auto` |
| `Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.` on MLS-C (hit while fixing the row above) | The 3560 supports ISL and 802.1Q and hasn't been told which one to use | `switchport trunk encapsulation dot1q` first, then `switchport mode trunk` |
| Subinterfaces stay down on R-ROAS | Parent Gi0/0 still `administratively down` | `no shutdown` on Gi0/0, the physical port |
| ROAS ping fails for one VLAN only | Wrong VLAN in `encapsulation dot1Q`, or that VLAN is missing on SW-B | Check `show vlans` on the router and `show vlan brief` / `show interfaces trunk` on SW-B |
| SVIs up on MLS-C but VLANs can't reach each other | `ip routing` missing | `ip routing` in global config; `show ip route` should list both subnets |
| An SVI stays down | VLAN not created on MLS-C, or no forwarding port in it (trunk down) | Create the VLAN; bring up the trunk to SW-C |
| Zone A ping fails | SW-A uplink in the wrong VLAN, or the router port is shut | `show vlan brief` on SW-A; `no shutdown` on R-LEGACY |

## What I learned

- In zone A, the router has no idea VLANs exist. SW-A removes the tag on the access port, so R-LEGACY just sees two subnets on two ports. It's the simplest of the three to understand, and also the first to stop working as the number of VLANs goes up.
- Router-on-a-stick is the same router doing the same job, only through one cable. The catch is that inter-VLAN traffic uses that cable twice, up tagged with one VLAN and back down tagged with the other. Fine for a small office, a real bottleneck once traffic grows.
- The Layer 3 switch surprised me the most. A trunk that "works" can still be wrong: my zone C ping succeeded while MLS-C's uplink had no config, because DTP quietly negotiated the trunk for me. I only noticed it during review. Now I check `show interfaces trunk` for mode `on` instead of trusting a successful ping.
- `TTL=127` is the quickest proof of routing. In Lab 02 the same-VLAN ping came back with 128. Here every zone shows 127, whether the hop was a router or a switch.

## Next steps

- [x] Static routes between sites ([Lab 04](../04-static-routing/)).
- [ ] Two Layer 3 switches with HSRP so the gateway survives a failure.
- [ ] Lock down the trunks the way Lab 02 did: native VLAN, allowed list, DTP off.
- [ ] Add a DHCP server and `ip helper-address` on the gateways (ties back to Lab 01).
