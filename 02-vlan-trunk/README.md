# Lab 02 — VLANs and 802.1Q Trunk

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.0_Network_Access-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Two Catalyst 2960 switches, three user VLANs spread across both, and a hardened 802.1Q trunk between them. There is **no router** on purpose: hosts in the same VLAN talk across the trunk, hosts in different VLANs can't, and that is exactly what the lab proves.

![Topology](topology.svg)

## Objectives

- Create the same VLAN database on two switches without VTP.
- Put each PC port in a fixed access VLAN.
- Build a static 802.1Q trunk: unused native VLAN, explicit allowed list, DTP disabled.
- Manage both switches through an SVI in a dedicated management VLAN.
- Park every unused port in a dead-end VLAN and shut it down.

## Files

| File | What it is |
| --- | --- |
| [`vlan-trunk.pkt`](vlan-trunk.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/SW1.cfg`](configs/SW1.cfg) · [`configs/SW2.cfg`](configs/SW2.cfg) | Commented commands to rebuild each switch from scratch |
| [`configs/SW1_running-config.txt`](configs/SW1_running-config.txt) · [`configs/SW2_running-config.txt`](configs/SW2_running-config.txt) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| SW1, SW2 | Catalyst 2960-24TT | Access switches, joined by an 802.1Q trunk |
| PC-SALES-01/02, PC-HR-01/02, PC-IT-01/02 | PC-PT | One host per VLAN on each switch, static IPs |

## Cabling

| From | To | Cable | Port mode |
| --- | --- | --- | --- |
| SW1 Gi0/1 | SW2 Gi0/1 | Copper cross-over | Trunk |
| PC-SALES-01 / PC-HR-01 / PC-IT-01 | SW1 Fa0/1 / Fa0/2 / Fa0/3 | Copper straight-through | Access |
| PC-SALES-02 / PC-HR-02 / PC-IT-02 | SW2 Fa0/1 / Fa0/2 / Fa0/3 | Copper straight-through | Access |

## VLAN plan

Identical on both switches.

| VLAN | Name | Subnet | Members |
| --- | --- | --- | --- |
| 10 | SALES | 192.168.10.0/24 | Fa0/1 on each switch |
| 20 | HR | 192.168.20.0/24 | Fa0/2 on each switch |
| 30 | IT | 192.168.30.0/24 | Fa0/3 on each switch |
| 99 | MGMT | 192.168.99.0/24 | SVI only (SW1 `.11`, SW2 `.12`) |
| 666 | PARKING | — | Fa0/4–24 and Gi0/2, all shut down |
| 999 | NATIVE | — | Trunk native VLAN, no hosts |

## Addressing

| Device | Interface | IP / Prefix | VLAN |
| --- | --- | --- | --- |
| SW1 | Vlan99 | 192.168.99.11/24 | 99 |
| SW2 | Vlan99 | 192.168.99.12/24 | 99 |
| PC-SALES-01 | Fa0 | 192.168.10.11/24 | 10 |
| PC-HR-01 | Fa0 | 192.168.20.11/24 | 20 |
| PC-IT-01 | Fa0 | 192.168.30.11/24 | 30 |
| PC-SALES-02 | Fa0 | 192.168.10.12/24 | 10 |
| PC-HR-02 | Fa0 | 192.168.20.12/24 | 20 |
| PC-IT-02 | Fa0 | 192.168.30.12/24 | 30 |

The PCs already point to `.1` as their default gateway. Nothing owns that address yet; [Lab 03](../03-inter-vlan-routing/) adds the routing.

## Configuration

Full, commented scripts: [`configs/SW1.cfg`](configs/SW1.cfg) and [`configs/SW2.cfg`](configs/SW2.cfg). The important part, from SW1:

```cisco
! VLAN database (same on SW2, no VTP)
vlan 10
 name SALES
! ... 20 HR, 30 IT, 99 MGMT, 666 PARKING, 999 NATIVE

! Access port: mode fixed, VLAN assigned
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10

! Trunk to SW2
interface GigabitEthernet0/1
 description ## TO SW2 ##
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate

! Management SVI
interface Vlan99
 ip address 192.168.99.11 255.255.255.0

! Unused ports
interface range FastEthernet0/4 - 24
 description ## NOT IN USE ##
 switchport mode access
 switchport access vlan 666
 shutdown
```

The 2960 only supports 802.1Q, so no `switchport trunk encapsulation` command is needed. The VLAN 99 SVI comes up even though no access port is in VLAN 99, because the trunk carries VLAN 99 and is forwarding.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | SW1 | `show vlan brief` | Fa0/1–3 in VLANs 10/20/30; Fa0/4–24 and Gi0/2 in 666; nothing left in VLAN 1 |
| 2 | SW1 | `show interfaces trunk` | Gi0/1 mode `on`, `802.1q`, `trunking`, native `999`, allowed `10,20,30,99` |
| 3 | PC-SALES-01 | `ping 192.168.10.12` | Success: same VLAN, across the trunk |
| 4 | PC-SALES-01 | `ping 192.168.20.12` | Fails: different VLAN, no router |
| 5 | SW1 | `ping 192.168.99.12` | Success: management VLAN reaches SW2 |

### Results

**VLAN membership.** The three PC ports sit in their VLANs, and all 22 unused ports are parked in VLAN 666. VLAN 1 has no ports left.

![show vlan brief](images/show-vlan-brief.png)

**Trunk.** Mode `on` means the trunk is static (DTP is off). The native VLAN is 999, and only the four VLANs that need to cross are allowed and forwarding.

![show interfaces trunk](images/show-interfaces-trunk.png)

**Same VLAN vs. different VLAN.** PC-SALES-01 reaches PC-SALES-02 on the other switch with `TTL=128`, so no router touched the packet. The ping to PC-HR-02 in VLAN 20 times out.

![Ping same VLAN vs. other VLAN](images/ping-same-vs-other-vlan.png)

**Management.** SW1 reaches SW2's VLAN 99 SVI over the trunk.

![Management ping](images/mgmt-ping.png)

## Troubleshooting notes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Unused ports still listed under VLAN 1 in `show vlan brief` (found during review of this lab) | Ports were shut down but never moved out of the default VLAN | `switchport mode access` + `switchport access vlan 666` on the range, keep `shutdown` |
| CDP logs `Native VLAN mismatch` | Native VLAN set on one end of the trunk only | Same `switchport trunk native vlan` on both ends |
| Same-VLAN ping across switches fails | VLAN missing on the other switch, or not in the trunk's allowed list | `show vlan brief` on both; check `show interfaces trunk` |
| `show interfaces trunk` shows nothing | Port negotiated to access, or the link is down | `switchport mode trunk`; check the cable type and `show interfaces status` |
| Vlan99 SVI stays down | VLAN 99 missing from the database or from the trunk's allowed list | Create VLAN 99; allow it on the trunk; `no shutdown` on the SVI |

## What I learned

- PC-SALES-01 and PC-HR-01 sit on the same switch and still can't talk. VLAN 10 and VLAN 20 are separate broadcast domains, and the switch never moves a frame from one into the other. They're also different subnets, so PC-SALES-01 hands the packet to its gateway, 192.168.10.1. Nothing in this lab owns that address, so the ping dies there. Fixing it takes a Layer 3 device, which is the whole point of Lab 03.
- I put the native VLAN on 999 because a trunk drops every untagged frame into the native VLAN. Left on VLAN 1, where every port starts out, it opens the door to double-tagging: the first switch strips the outer tag, and the inner tag carries the frame into a VLAN the sender was never supposed to reach. With 999 empty, untagged traffic has nowhere useful to go. Both ends have to match, too, or CDP starts complaining.
- VLAN 666 is a parking lot for ports nobody uses, and they're all shut down. Nothing in it should ever leave the switch, so it has no business on the trunk. The rule I'm keeping: a trunk carries the VLANs that need it and nothing else. If someone re-enables a parked port by mistake, the problem stays on that one switch.

## Next steps

- [x] Route between the VLANs: router port per VLAN, Router-on-a-Stick and a Layer 3 switch ([Lab 03](../03-inter-vlan-routing/)).
- [ ] Add port security to the access ports.
- [ ] Pick the STP root bridge on purpose instead of leaving it to the lowest MAC.
- [ ] Replace manual VLAN creation with VTP (and learn why many networks keep it off).
