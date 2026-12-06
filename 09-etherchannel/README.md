# Lab 09: EtherChannel with LACP, PAgP and a Layer 3 Port-channel

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.1,_2.2,_2.4,_2.5-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Two cables between the same two switches create a loop, and spanning tree blocks one of them. This lab starts there. First I looked at the blocked port with no bundles configured. Then I built three EtherChannels, so that every pair of cables works as one logical link:

- **Po1:** an L2 trunk bundle to ACC1, negotiated with **LACP** (IEEE 802.3ad).
- **Po2:** an L2 trunk bundle to ACC2, negotiated with **PAgP** (Cisco proprietary).
- **Po3:** a **Layer 3** LACP bundle to the data-centre switch, with the IP address on the Port-channel itself. The far end calls the same bundle Po1.

![Topology](topology.svg)

## Objectives

- See why a second parallel link is wasted without EtherChannel (`show spanning-tree` before and after).
- Bundle two access uplinks with LACP (active/passive) and two with PAgP (desirable/auto).
- Put the trunk settings on the Port-channel and let IOS copy them to the member ports.
- Build a routed EtherChannel between two Layer 3 switches, using different group numbers on each side.
- Route between the campus VLANs and the server VLAN across that bundle with static routes.
- Change the load-balancing hash from the default `src-mac` to `src-dst-ip`, and understand why it matters on a routed bundle.

## Files

| File | What it is |
| --- | --- |
| [`etherchannel.pkt`](etherchannel.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg` has the commented commands to rebuild each device from scratch. `<HOST>_running-config.txt` is the `show running-config` exported from the lab. |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| CORE | Catalyst 3560-24PS | Gateways for VLANs 10/20/99, two L2 bundles to the access switches, L3 bundle to DC-SW |
| DC-SW | Catalyst 3560-24PS | SERVERS gateway (VLAN 50), L3 bundle to CORE |
| ACC1, ACC2 | Catalyst 2960-24TT | Access switches, one STAFF and one SALES PC each |
| SRV-01 | Server-PT | Server in VLAN 50 |
| PC-STAFF-01/-02, PC-SALES-01/-02 | PC-PT | Clients |

## Cabling

| From | To | Cable | Bundle |
| --- | --- | --- | --- |
| CORE Fa0/1 · Fa0/2 | ACC1 Fa0/23 · Fa0/24 | Copper cross-over | Po1 |
| CORE Fa0/3 · Fa0/4 | ACC2 Fa0/23 · Fa0/24 | Copper cross-over | Po2 |
| CORE Gi0/1 · Gi0/2 | DC-SW Gi0/1 · Gi0/2 | Copper cross-over | CORE Po3 = DC-SW Po1 |
| DC-SW Fa0/1 | SRV-01 Fa0 | Copper straight-through | — |
| ACC1 Fa0/1 · Fa0/2 | PC-STAFF-01 · PC-SALES-01 | Copper straight-through | — |
| ACC2 Fa0/1 · Fa0/2 | PC-STAFF-02 · PC-SALES-02 | Copper straight-through | — |

## EtherChannels

| Bundle | Switch A | Mode | Switch B | Mode | Protocol | Type |
| --- | --- | --- | --- | --- | --- | --- |
| Po1 | CORE Fa0/1–2 | active | ACC1 Fa0/23–24 (Po1) | passive | LACP | L2 trunk |
| Po2 | CORE Fa0/3–4 | desirable | ACC2 Fa0/23–24 (Po2) | auto | PAgP | L2 trunk |
| Po3 | CORE Gi0/1–2 | active | DC-SW Gi0/1–2 (**Po1**) | active | LACP | L3, 10.90.255.0/30 |

Both L2 bundles are trunks with native VLAN 999, allowed VLANs 10, 20 and 99, and DTP off (`switchport nonegotiate`). Load balancing on CORE is `src-dst-ip`.

## Addressing

| Segment | VLAN | Network | Gateway |
| --- | --- | --- | --- |
| STAFF | 10 | 10.90.10.0/24 | 10.90.10.1 (CORE Vlan10) |
| SALES | 20 | 10.90.20.0/24 | 10.90.20.1 (CORE Vlan20) |
| MGMT | 99 | 10.90.99.0/24 | 10.90.99.1 (CORE Vlan99) |
| SERVERS | 50 | 10.90.50.0/24 | 10.90.50.1 (DC-SW Vlan50) |
| CORE ↔ DC-SW | — | 10.90.255.0/30 | CORE Po3 .1 · DC-SW Po1 .2 |

| Device | Interface | IP / Prefix | Gateway / Notes |
| --- | --- | --- | --- |
| CORE | Vlan10 / Vlan20 / Vlan99 | 10.90.10.1/24 · 10.90.20.1/24 · 10.90.99.1/24 | VLAN gateways |
| CORE | Port-channel3 | 10.90.255.1/30 | Routed bundle to DC-SW |
| DC-SW | Port-channel1 | 10.90.255.2/30 | Routed bundle to CORE |
| DC-SW | Vlan50 | 10.90.50.1/24 | SERVERS gateway |
| ACC1 | Vlan99 | 10.90.99.11/24 | `ip default-gateway 10.90.99.1` |
| ACC2 | Vlan99 | 10.90.99.12/24 | `ip default-gateway 10.90.99.1` |
| PC-STAFF-01 / -02 | Fa0 | 10.90.10.11 / .12 /24 | 10.90.10.1 |
| PC-SALES-01 / -02 | Fa0 | 10.90.20.11 / .12 /24 | 10.90.20.1 |
| SRV-01 | Fa0 | 10.90.50.10/24 | 10.90.50.1 |

## VLANs and ports

| Switch | Port | Mode | VLAN |
| --- | --- | --- | --- |
| ACC1, ACC2 | Fa0/1 | access | 10 (STAFF) |
| ACC1, ACC2 | Fa0/2 | access | 20 (SALES) |
| ACC1 / ACC2 | Fa0/23–24 → Po1 / Po2 | trunk (member) | native 999, allowed 10,20,99 |
| ACC1, ACC2 | Fa0/3–22, Gi0/1–2 | access, shutdown | 666 (PARKING) |
| CORE | Fa0/1–2 → Po1, Fa0/3–4 → Po2 | trunk dot1q (member) | native 999, allowed 10,20,99 |
| CORE | Gi0/1–2 → Po3 | routed (member) | — |
| CORE | Fa0/5–24 | access, shutdown | 666 (PARKING) |
| DC-SW | Fa0/1 | access | 50 (SERVERS) |
| DC-SW | Gi0/1–2 → Po1 | routed (member) | — |

VLAN names: `STAFF`, `SALES`, `MGMT`, `PARKING` (666) and `NATIVE` (999) on CORE, ACC1 and ACC2; `SERVERS` on DC-SW.

## Static routes

| Switch | Destination | Next hop | Kind |
| --- | --- | --- | --- |
| CORE | 10.90.50.0/24 | 10.90.255.2 (DC-SW, over Po3) | Network route to SERVERS |
| DC-SW | 0.0.0.0/0 | 10.90.255.1 (CORE, over Po1) | Default route |

## Configuration

Full, commented scripts are in [`configs/`](configs/). These are the parts that are new in this lab:

```cisco
! CORE: L2 bundles. The first channel-group command creates the Port-channel.
interface range FastEthernet0/1 - 2
 channel-group 1 mode active          ! LACP, ACC1 side is passive
interface range FastEthernet0/3 - 4
 channel-group 2 mode desirable       ! PAgP, ACC2 side is auto

! Trunk settings on the Port-channel; IOS copies them to the members
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate

! CORE: L3 bundle. Members leave switching mode first, the IP goes on Po3
interface range GigabitEthernet0/1 - 2
 no switchport
 channel-group 3 mode active
interface Port-channel3
 no switchport
 ip address 10.90.255.1 255.255.255.252

! Hash on IP pairs instead of the source MAC
port-channel load-balance src-dst-ip
```

Notes:

- **Order matters on the L3 bundle.** If the members join the group while they are still switchports, the Port-channel is created as a Layer 2 interface. Run `no switchport` on the members first.
- **The 3560 needs `switchport trunk encapsulation dot1q`** on the Port-channel before `switchport mode trunk`. The 2960s only speak 802.1Q and don't have the command.
- **`show interfaces trunk` shows mode `on`**, not `desirable`, because DTP is off (`nonegotiate`). The trunk is static. Only the bundling is negotiated, by LACP/PAgP.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | ACC1 | `show spanning-tree` (before any bundle) | One of Fa0/23 / Fa0/24 is `Altn BLK` |
| 2 | CORE | `show etherchannel summary` | Po1 (SU) LACP, Po2 (SU) PAgP, Po3 (RU) LACP, all members (P) |
| 3 | DC-SW | `show etherchannel summary` | Po1 (RU) LACP, Gi0/1 (P) Gi0/2 (P) |
| 4 | CORE | `show interfaces trunk` | Po1 and Po2 listed, not the physical ports; native 999; 10,20,99 |
| 5 | ACC1 | `show spanning-tree` (after) | Po1 forwarding as one port with a lower cost than a single Fa link |
| 6 | CORE | `show etherchannel load-balance` | `src-dst-ip` |
| 7 | CORE | `show ip route` | `S 10.90.50.0/24 via 10.90.255.2`, `C 10.90.255.0/30 ... Port-channel3` |
| 8 | PC-STAFF-01 | `ping 10.90.50.10` | Replies from SRV-01 |

### Results

**Before EtherChannel.** Only hostnames were set, so everything was still in VLAN 1. The root bridge is DC-SW (`0002.171A.1CD9`, lowest MAC). ACC1 reaches it through Fa0/23 with a cost of 23: 19 for the FastEthernet link to CORE plus 4 for the gigabit link to DC-SW. Fa0/24 reaches the root at the same cost, but it loses the tiebreak on CORE's port ID (Fa0/2 against Fa0/1), so STP blocks it (`Altn BLK`). The second cable carries nothing.

![ACC1 show spanning-tree before](images/stp-before.png)

**CORE bundles.** All three groups are up. `S` marks the two Layer 2 bundles, `R` the routed one, and every member is `(P)`, in the port-channel.

![CORE show etherchannel summary](images/core-summary.png)

**DC-SW bundle.** The same routed bundle is group 1 here, while CORE calls it group 3. It still comes up, because LACP never compares group numbers.

![DC-SW show etherchannel summary](images/dc-summary.png)

**Trunks run over the bundles.** STP and the trunk logic only see Po1 and Po2, not Fa0/1–4. Mode `on` means a static trunk with DTP off.

![CORE show interfaces trunk](images/core-trunk.png)

**After EtherChannel.** This screenshot shows VLAN 1, which is no longer allowed on the trunk. CORE sends no BPDUs for it any more, so ACC1 elects itself root for VLAN 1. What matters is that nothing is blocked now. Po1 is one forwarding port with cost **12**, lower than the 19 of a single FastEthernet link, because STP sees the two links as one faster link. Packet Tracer also lists Fa0/23 and Fa0/24 under the Port-channel; real IOS shows only Po1.

![ACC1 show spanning-tree after](images/stp-after.png)

**Load balancing.** For IPv4, CORE now picks the member link from source XOR destination IP.

![CORE show etherchannel load-balance](images/load-balance.png)

**Routing over the L3 bundle.** The /30 is connected on `Port-channel3`, and the static route to SERVERS points across it.

![CORE show ip route](images/core-routes.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| PCs and access switches can't reach SRV-01. `10.90.50.0/24` is missing from CORE's routing table. | The L3 bundle was addressed `10.99.255.1` / `.2` instead of `10.90.255.x`. The static routes pointed at `10.90.255.2` and `.1`, which were on no connected network. IOS doesn't install a static route whose next hop it can't resolve. | Readdressed CORE Po3 and DC-SW Po1 to `10.90.255.1` / `.2`. Both routes appeared without being retyped. |
| `show etherchannel load-balance` still showed the default | The global command was never entered | `port-channel load-balance src-dst-ip` on CORE |

## What I learned

- **Why the second cable was idle.** Before the bundles, ACC1 had two paths to the same switch, which is a loop. Both paths cost the same, so STP broke the tie on the sender's port ID: Fa0/23 faces CORE Fa0/1, which beats Fa0/2. It kept Fa0/23 and put Fa0/24 in blocking, so half the bandwidth was standing by. After bundling, STP sees one logical port, Po1, with nothing to block. It even gives Po1 a lower cost (12 instead of 19), because the bundle counts as a faster link.
- **Which mode pairs form a channel.** At least one side has to start the negotiation. active–active, active–passive, desirable–auto and on–on all form a bundle. passive–passive and auto–auto never do, because both sides are waiting. on–active doesn't form either: `on` sends no LACP at all, so the active side never gets an answer. on–on is risky because nothing checks the other end. If one side is miscabled or configured differently, the switch still forwards over both links as if they were one, and that can loop traffic or drop it with no warning.
- **Settings go on the Port-channel.** I put the trunk settings on Po1/Po2 once, and IOS copied them to the members. Every member has to match in speed, duplex, mode, native VLAN and allowed VLAN list. If one port differed, it wouldn't join the bundle: it would show up suspended (`s`) or standalone (`I`) while the rest of the channel kept running without it.
- **Group numbers are local.** CORE calls the routed bundle Po3, and DC-SW calls it Po1. The number never leaves the switch. LACP exchanges system and port information, not the group ID, so the two ends only need to agree with each other on the protocol and the settings.
- **Losing a member link.** If one member link goes down, the bundle keeps running on the other link and the Port-channel stays up. Traffic on the dead link moves over with little or no loss, because STP and routing still see the same Po interface. If every member is down, the Port-channel goes down, and the VLANs or routes behind it are lost just as with a single cable.
- **Traffic is spread per flow, not per packet.** The switch hashes address fields and keeps each flow on one link, so its packets can't arrive out of order. The default hash on these switches is the source MAC. On the routed bundle, every frame CORE sends has CORE's own MAC as the source, so `src-mac` would put everything on one link. With `src-dst-ip`, different PC-to-server pairs can land on different links. It is still a hash, so balance isn't guaranteed, and the setting only affects traffic leaving the switch where it's configured. One flow can never go faster than a single member link.

## Next steps

- [ ] Run the failure tests with screenshots: both sides passive, and one member shut during a continuous ping.
- [ ] Set `port-channel load-balance src-dst-ip` on DC-SW as well, so return traffic is spread too.
- [ ] Add a third member to Po1 with a mismatched allowed VLAN list and watch it get suspended.
- [ ] Replace the static routes with OSPF over the routed Port-channel.
