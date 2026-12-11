# Lab 14: Campus Capstone: OSPF Areas, DHCP Relay, NAT and Policy ACLs

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.0_%7C_3.0_%7C_4.0_%7C_5.0-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

A review lab that puts most of what I have learned so far into one network: three buildings, a data center and a real way out to the internet. It is modelled on a lab I did at school (six identical buildings, no internet), but here every building is built differently, and the internet is only reachable through NAT:

- **Building A:** Layer 3 switch with SVIs, a static route on R-A, redistributed into OSPF.
- **Building B:** router-on-a-stick on R-B, its VLANs directly in OSPF.
- **Building C:** Layer 3 switch plus an access switch on a PAgP EtherChannel, redistributed like A.
- **Data center (OSPF area 1):** two DHCP servers and a web/DNS server behind an ABR, on a LACP EtherChannel.
- **Internet edge:** the ISP has no route to any company network, so PAT is the only way out, and the intranet site is published with port forwarding.
- **Policy ACLs:** a guest ACL in every building, a web ban for one building's staff, and SSH to the edge router only from the IT VLAN.

![Topology](topology.svg)

## Objectives

- Run OSPF in two areas and see four route codes (O, O IA, O E2, O*E2) in one routing table.
- Control the DR/BDR election on a shared segment with interface priorities.
- Relay DHCP from three different gateway types (SVI, subinterface, SVI behind an EtherChannel) to servers in another area.
- Build PAT for the whole 10.0.0.0/8 and a static PAT (port forwarding) to an inside server, with the right inside/outside roles.
- Turn a written company policy into extended, named and standard ACLs, and put each one where it can actually see the traffic.

## Files

| File | What it is |
| --- | --- |
| [`campus-nat.pkt`](campus-nat.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg` has the commented commands to rebuild each device from scratch. `<HOST>_running-config.txt` is the `show running-config` exported from the lab. |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| ISP | Cisco 2911 | Stand-in for the internet, `8.8.8.8` on Loopback0, no routes to the company |
| R-EDGE | Cisco 2911 | Edge router: backbone DR, default route into OSPF, PAT, port forwarding, SSH |
| R-DC | Cisco 2911 | Area border router, router-on-a-stick for the three data-center VLANs |
| R-A, R-B, R-C | Cisco 2911 | One router per building on the shared backbone |
| L3-SW-A, L3-SW-C | Catalyst 3560-24PS | Building gateways (SVIs, `ip routing`, routed uplink) |
| SW-B, ACC-C | Catalyst 2960-24TT | Access switches in buildings B and C |
| DC-CORE, DC-ACC | Catalyst 2960-24TT | Data-center switches |
| BB-SW, INET-SW | Catalyst 2960-24TT | Backbone segment and "internet" segment (VLAN 1, hostname only) |
| A-STAFF, A-GUEST, A-IT, B-STAFF, B-GUEST, C-STAFF, C-GUEST | PC-PT | One PC per building VLAN, all on DHCP |
| SRV-DHCP1, SRV-DHCP2, SRV-WEB | Server-PT | DHCP for STAFF/IT, DHCP for GUEST, HTTP + DNS |
| INET-PC, INET-WEB | PC-PT, Server-PT | A client and a web server "on the internet" |

## Cabling

| From | To | Cable | Mode |
| --- | --- | --- | --- |
| ISP Gi0/0 | R-EDGE Gi0/0 | Copper cross-over | routed, 203.0.113.0/30, **NAT outside** |
| ISP Gi0/1 | INET-SW Gi0/1 | Copper straight-through | routed, 198.51.100.0/24 |
| R-EDGE Gi0/1 · R-A · R-B · R-C Gi0/0 | BB-SW Fa0/1 · 0/2 · 0/3 · 0/4 | Copper straight-through | routed, 172.16.0.0/24, OSPF area 0 |
| R-EDGE Gi0/2 | R-DC Gi0/0 | Copper cross-over | routed, 172.16.255.0/30, OSPF area 0 |
| R-A Gi0/1 | L3-SW-A Gi0/1 | Copper straight-through | routed /30 (routed port on the switch) |
| R-B Gi0/1 | SW-B Gi0/1 | Copper straight-through | 802.1Q trunk, native 999, allowed 10,20 |
| R-C Gi0/1 | L3-SW-C Gi0/1 | Copper straight-through | routed /30 (routed port on the switch) |
| L3-SW-C Fa0/1–2 | ACC-C Fa0/23–24 | Copper cross-over ×2 | Po1, PAgP desirable/auto, trunk, native 999, allowed 10,20 |
| R-DC Gi0/1 | DC-CORE Gi0/1 | Copper straight-through | 802.1Q trunk, native 999, allowed 201–203 |
| DC-CORE Fa0/23–24 | DC-ACC Fa0/23–24 | Copper cross-over ×2 | Po1, LACP active/passive, trunk, native 999, allowed 201–203 |
| L3-SW-A Fa0/1 · 0/2 · 0/3 | A-STAFF · A-GUEST · A-IT | Copper straight-through | access 10 · 20 · 30 |
| SW-B / ACC-C Fa0/1 · 0/2 | B- / C-STAFF · GUEST | Copper straight-through | access 10 · 20 |
| DC-ACC Fa0/1 · 0/2 · 0/3 | SRV-DHCP1 · SRV-DHCP2 · SRV-WEB | Copper straight-through | access 201 · 202 · 203 |
| INET-SW Fa0/1 · 0/2 | INET-PC · INET-WEB | Copper straight-through | VLAN 1 |

## Addressing

| Segment | VLAN | Network | Gateway |
| --- | --- | --- | --- |
| A STAFF · GUEST · IT | 10 · 20 · 30 | 10.11.10.0/24 · 10.11.20.0/24 · 10.11.30.0/24 | .1 on L3-SW-A Vlan10/20/30 |
| B STAFF · GUEST | 10 · 20 | 10.12.10.0/24 · 10.12.20.0/24 | .1 on R-B Gi0/1.10/.20 |
| C STAFF · GUEST | 10 · 20 | 10.13.10.0/24 · 10.13.20.0/24 | .1 on L3-SW-C Vlan10/20 |
| Backbone | — | 172.16.0.0/24 | R-EDGE .1, R-A .11, R-B .12, R-C .13 |
| R-A ↔ L3-SW-A · R-C ↔ L3-SW-C | — | 172.16.11.0/30 · 172.16.13.0/30 | router .1, switch .2 |
| LINK-DC | — | 172.16.255.0/30 | R-EDGE .1, R-DC .2 |
| DHCP1 · DHCP2 · WEB | 201 · 202 · 203 | 172.30.1.0/24 · 172.30.2.0/24 · 172.30.3.0/24 | .1 on R-DC Gi0/1.201/.202/.203, servers .10 |
| R-EDGE ↔ ISP | — | 203.0.113.0/30 | ISP .1, R-EDGE .2 |
| "Internet" | — | 198.51.100.0/24 | ISP .1, INET-PC .10, INET-WEB .20 |

VLAN names: `STAFF`, `GUEST`, `IT`, `DHCP1`, `DHCP2`, `WEB`, `NATIVE` (999).

## OSPF plan (process 1)

| Router | Router ID | Area | What it adds |
| --- | --- | --- | --- |
| R-EDGE | 1.1.1.1 | 0 | backbone + LINK-DC, priority 100, `default-information originate` (O*E2) |
| R-DC | 2.2.2.2 | 0 and 1 (ABR) | the three server VLANs in area 1, passive (O IA elsewhere) |
| R-A | 11.11.11.11 | 0 | static `10.11.0.0/16` + `redistribute static subnets` (O E2), priority 50 |
| R-B | 12.12.12.12 | 0 | both VLAN subnets with `network`, passive subinterfaces (O), priority 0 |
| R-C | 13.13.13.13 | 0 | static `10.13.0.0/16` + `redistribute static subnets` (O E2), priority 0 |

The Layer 3 switches don't run OSPF. Each has one default route to its building router. The ISP link is not in OSPF and the ISP has no route to 10.x or 172.x.

## DHCP

| Server | Pools | Relay from |
| --- | --- | --- |
| SRV-DHCP1 172.30.1.10 | A-STAFF, A-IT, B-STAFF, C-STAFF | `ip helper-address 172.30.1.10` on every STAFF/IT gateway |
| SRV-DHCP2 172.30.2.10 | A-GUEST, B-GUEST, C-GUEST | `ip helper-address 172.30.2.10` on every GUEST gateway |

Every pool: gateway `.1`, first address `.11`, 100 users (`.11`–`.110`), DNS `172.30.3.10`. SRV-WEB's DNS has two A records: `intranet.lab14.local → 172.30.3.10` and `www.internet.test → 198.51.100.20`.

## Policy

| Name | Type, where | Rule |
| --- | --- | --- |
| NAT | R-EDGE | All of 10.0.0.0/8 leaves as 203.0.113.2 (PAT). `203.0.113.2:8080` from the internet reaches SRV-WEB:80. No routes on the ISP. |
| GUEST-IN | extended, named; every GUEST gateway, inbound | Guests get DHCP, DNS from SRV-WEB, web (80/443) and ping to the internet. Nothing in 10.0.0.0/8 or 172.16.0.0/12. |
| C-STAFF-WEB | extended, named; L3-SW-C Vlan10, inbound | Building C staff can open the intranet but no web site on the internet (HTTP and HTTPS). Everything else is allowed. |
| VTY-IT | standard; R-EDGE `line vty 0 15` | Only building A's IT VLAN (10.11.30.0/24) can SSH to R-EDGE. |

## Configuration

Full, commented scripts are in [`configs/`](configs/). The parts that do the most work:

```cisco
! R-EDGE: default route into OSPF, PAT, port forwarding
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router ospf 1
 router-id 1.1.1.1
 network 172.16.0.0 0.0.0.255 area 0
 network 172.16.255.0 0.0.0.3 area 0
 default-information originate
interface GigabitEthernet0/0
 ip nat outside
interface GigabitEthernet0/1
 ip nat inside
interface GigabitEthernet0/2
 ip nat inside
ip access-list standard FROM-LAN
 permit 10.0.0.0 0.255.255.255
ip nat inside source list FROM-LAN interface GigabitEthernet0/0 overload
ip nat inside source static tcp 172.30.3.10 80 203.0.113.2 8080

! R-A (R-C is the same with 10.13): one static route covers the building
ip route 10.11.0.0 255.255.0.0 172.16.11.2
router ospf 1
 redistribute static subnets

! R-DC: area border router, server VLANs in area 1 and passive
router ospf 1
 passive-interface GigabitEthernet0/1.201
 passive-interface GigabitEthernet0/1.202
 passive-interface GigabitEthernet0/1.203
 network 172.16.255.0 0.0.0.3 area 0
 network 172.30.1.0 0.0.0.255 area 1
 network 172.30.2.0 0.0.0.255 area 1
 network 172.30.3.0 0.0.0.255 area 1

! GUEST-IN (building C shown; A and B use 10.11.20.0 and 10.12.20.0)
ip access-list extended GUEST-IN
 permit udp any any eq bootps
 permit udp 10.13.20.0 0.0.0.255 host 172.30.3.10 eq domain
 deny ip 10.13.20.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip 10.13.20.0 0.0.0.255 172.16.0.0 0.15.255.255
 permit tcp 10.13.20.0 0.0.0.255 any eq www
 permit tcp 10.13.20.0 0.0.0.255 any eq 443
 permit icmp 10.13.20.0 0.0.0.255 any
interface Vlan20
 ip access-group GUEST-IN in

! C-STAFF-WEB on L3-SW-C
ip access-list extended C-STAFF-WEB
 permit udp any any eq bootps
 permit tcp 10.13.10.0 0.0.0.255 host 172.30.3.10 eq www
 deny tcp 10.13.10.0 0.0.0.255 any eq www
 deny tcp 10.13.10.0 0.0.0.255 any eq 443
 permit ip any any
interface Vlan10
 ip access-group C-STAFF-WEB in

! VTY-IT on R-EDGE
ip access-list standard VTY-IT
 permit 10.11.30.0 0.0.0.255
line vty 0 15
 access-class VTY-IT in
 login local
 transport input ssh
```

## Verification

| # | From | Test | Expected |
| --- | --- | --- | --- |
| 1 | all 7 PCs | `ipconfig` | an address from the right pool, `.11` or higher |
| 2 | A-STAFF | Browser: `intranet.lab14.local` | ✔ opens |
| 3 | A-STAFF | Browser: `www.internet.test` | ✔ opens |
| 4 | B-STAFF | `ping 8.8.8.8` | ✔ |
| 5 | B-GUEST | Browser: `www.internet.test` | ✔ opens |
| 6 | B-GUEST | Browser: `intranet.lab14.local` | ✖ |
| 7 | A-GUEST | `ping` A-STAFF | ✖ |
| 8 | C-STAFF | Browser: `intranet.lab14.local` | ✔ opens |
| 9 | C-STAFF | Browser: `www.internet.test` | ✖ |
| 10 | C-STAFF | `ping 198.51.100.20` | ✔ |
| 11 | C-GUEST | Browser: `www.internet.test` | ✔ opens |
| 12 | INET-PC | Browser: `http://203.0.113.2:8080` | ✔ intranet page |
| 13 | INET-PC | `ping 172.30.3.10` | ✖ |
| 14 | A-IT | `ssh -l admin 172.16.0.1` | ✔ logs in to R-EDGE |
| 15 | A-STAFF | `ssh -l admin 172.16.0.1` | ✖ refused |

### Results

**Both EtherChannels are up.** PAgP between L3-SW-C and ACC-C, and LACP between DC-CORE and DC-ACC. Both show `Po1(SU)`: Layer 2, in use, with both member ports bundled `(P)`.

![L3-SW-C show etherchannel summary](images/etherchannel-pagp.png)
![DC-CORE show etherchannel summary](images/etherchannel-lacp.png)

**R-EDGE has four OSPF neighbors, all FULL.** R-B and R-C are `FULL/DROTHER` with priority 0, and R-DC is FULL on LINK-DC. In this capture **R-A is the DR**, not R-EDGE. It was taken after the file had been closed and reopened, and the election came out differently from the plan. See "What I learned".

![R-EDGE show ip ospf neighbor](images/ospf-neighbors.png)

**R-DC is the ABR.** `It is an area border router`, two normal areas, and three external LSAs: R-A's and R-C's redistributed /16s and R-EDGE's default route.

![R-DC show ip ospf](images/rdc-abr.png)

**DHCP across areas (Test 1).** B-GUEST got `10.12.20.12` from SRV-DHCP2 through R-B's subinterface, and C-STAFF got `10.13.10.11` from SRV-DHCP1 through the SVI behind the EtherChannel. Both have the right `.1` gateway. The link-local addresses match the PCs' MACs (`000C.CF33.ADA8` and `0001.C780.BE7E`).

![B-GUEST ipconfig](images/dhcp-b-guest.png)
![C-STAFF ipconfig](images/dhcp-c-staff.png)

**PAT and port forwarding in one table.** B-GUEST (`10.12.20.12`), A-STAFF (`10.11.10.11`) and C-GUEST (`10.13.20.11`) all leave as `203.0.113.2`, each with its own port. The static `203.0.113.2:8080 ↔ 172.30.3.10:80` entry is always there. The last row is INET-PC's connection through it (Test 12).

![R-EDGE show ip nat translations](images/nat-translations.png)
![INET-PC http://203.0.113.2:8080](images/port-forward.png)

**Guests reach the internet but not the intranet (Tests 5 and 6).** `www.internet.test` opens for B-GUEST. `intranet.lab14.local` gives "Request Timeout", not "Host Name Unresolved". That means the DNS query was allowed and answered, and the HTTP request to 172.30.3.10 was dropped by the `172.16.0.0/12` deny line.

![B-GUEST www.internet.test](images/guest-internet.png)
![B-GUEST intranet.lab14.local](images/guest-intranet-blocked.png)

**ACL counters on L3-SW-C.** GUEST-IN shows matches on the DNS line (9) and the web line (10) from C-GUEST's tests. C-STAFF-WEB has no matches yet: this capture was taken right after it was rebuilt (see Troubleshooting).

![L3-SW-C show access-lists](images/acl-counters.png)

**SSH from the IT VLAN (Test 14).** A-IT logs in to R-EDGE with the local user.

![A-IT ssh to R-EDGE](images/ssh-it.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| B and C PCs got no address. In Simulation, R-B relayed the DHCP Discover to 172.30.1.10 and then dropped it: "the routing table does not have a route to the destination". | R-B and R-C had no OSPF routes. Later R-B also had `passive-interface GigabitEthernet0/0`, its backbone interface, so it sent no hellos at all. | Removed the passive line from Gi0/0 and made the subinterfaces passive instead. |
| Neighbors `FULL` everywhere, but R-B and R-C still had only C and L routes | After several priority changes and `clear ip ospf process`, the routers didn't compute routes from the database. This looks like a Packet Tracer problem: the configs were correct. | Saved, closed and reopened the file. All O, O IA, O E2 and O*E2 routes appeared and the PCs got addresses. |
| Deviations from the plan | R-A and R-C used `/19` static routes, `default-information originate` was on R-A, R-C and R-DC too, R-EDGE and R-DC had `redistribute static subnets` with nothing to redistribute, the ISP link was in OSPF, VLAN 203 was named `DHCP3`, pools had 200 users, C-GUEST was static. | Fixed one by one: `/16` routes, the extra commands removed, VLAN names and pool sizes corrected. |
| Building traffic not translated | `ip nat inside` was only on Gi0/2. The buildings come in on Gi0/1. | `ip nat inside` on Gi0/1 too. |
| Port forwarding didn't work | `ip nat inside source static tcp 203.0.113.2 8080 172.30.3.10 80`: outside and inside the wrong way round. | Deleted it and entered `... tcp 172.30.3.10 80 203.0.113.2 8080`. |
| GUEST-IN would not have blocked A-GUEST → A-STAFF | It was written on R-A, and never applied. A-GUEST to A-STAFF is routed inside L3-SW-A and never reaches R-A. Also `172.0.0.0 0.240.255.255` instead of `172.16.0.0 0.15.255.255`, no DHCP line, and web allowed to one host only. | Rewritten on all three GUEST gateways (L3-SW-A Vlan20, R-B Gi0/1.20, L3-SW-C Vlan20) and applied inbound. |
| C-STAFF-WEB too strict and too narrow | No DHCP line, so the implicit deny would drop the next Discover. Only `host 198.51.100.20` was denied, and there was no final permit. | Rebuilt: DHCP, intranet HTTP, deny 80 and 443 to any, `permit ip any any`. |
| Any PC could SSH to R-EDGE | VTY-IT was not written. | Standard ACL `permit 10.11.30.0 0.0.0.255` with `access-class VTY-IT in` on `line vty 0 15`. |

## What I learned

- **Four OSPF codes in one table.** On R-A: `10.11.0.0/16` is **S** (R-A's own static route, which it redistributes), `10.12.10.0/24` is **O** (R-B put it into area 0 with `network`), `10.13.0.0/16` is **O E2** (R-C redistributed it from outside OSPF), `172.30.1.0/24` is **O IA** (it comes from area 1 through the ABR), `172.16.255.0/30` is **O** (an area 0 link) and `0.0.0.0/0` is **O\*E2** (R-EDGE's `default-information originate`). On R-B, `10.12.10.0/24` is **C**, because it is R-B's own connected subnet.
- **Why `subnets` matters.** `redistribute static` without `subnets` only takes classful networks. `10.11.0.0/16` is a subnet of the class A 10.0.0.0/8, so it would be skipped and building A would disappear from OSPF.
- **`default-information originate` needs a default route.** It only advertises 0.0.0.0/0 if the router has one in its own table. On R-A, R-C and R-DC it did nothing, which is why it belongs only on R-EDGE.
- **Passive is per interface.** A passive interface still has its network advertised but sends no hellos. Making the backbone interface passive cut R-B off from every neighbor. Making the physical Gi0/1 passive does not cover Gi0/1.10 and Gi0/1.20: each subinterface is named separately.
- **The DR election is not preemptive.** The routers elect a DR and BDR when the segment comes up, and a router with a higher priority that joins later does not take over. My final capture shows R-A as DR although R-EDGE has priority 100: after the file was reopened, R-A was most likely the first to finish the election. `clear ip ospf process` on R-A would make the BDR (R-EDGE) the DR and R-A the new BDR. Priority 0 on R-B and R-C keeps them out of the election in every case.
- **Why NAT was needed at all (Experiment 2).** Without NAT, a ping from A-STAFF to 8.8.8.8 reaches the ISP with source 10.11.10.11. The ISP answers, but it has no route to 10.x, so the reply is dropped at the ISP. PAT replaces the source with 203.0.113.2, which the ISP knows as a connected network.
- **Inside means every interface the translated traffic crosses.** The buildings come in on Gi0/1, and the port-forwarded request leaves toward SRV-WEB on Gi0/2. Both have to be inside, or that traffic just isn't translated, with no error. In a static rule the inside address and port come first.
- **Put the ACL where the traffic is.** Building A's VLANs are routed inside L3-SW-A, so only an ACL on its SVI sees A-GUEST → A-STAFF. Extended ACLs go close to the source: C-STAFF-WEB on Vlan10 of L3-SW-C catches only staff traffic and leaves C-GUEST alone.
- **Why DHCP needs its own line.** A client's first Discover has source 0.0.0.0 and destination 255.255.255.255. It matches none of the 10.x deny lines, but it also matches no permit unless one says `any`, so the implicit deny drops it. `permit udp any any eq bootps` (67) keeps DHCP working. Return traffic (DNS answers, web pages, ping replies) goes *out* of the SVI, so an inbound ACL never sees it.
- **Wildcards are the inverse of the mask.** 172.16.0.0/12 has mask 255.240.0.0, so the wildcard is 0.15.255.255. `0.240.255.255` checks the wrong bits of the second octet and misses 172.17–172.31, including the 172.30.x data center.
- **One single point of failure (Experiment 3).** Every building reaches the data center through R-EDGE Gi0/2. With it shut, the O IA 172.30.x routes and LINK-DC disappear from R-A, and DHCP stops for every building, because the relay has nowhere to send the request.

## Next steps

- [ ] Take the experiment screenshots I skipped: R-A's routing table with all codes (Experiment 1), the reply lost at the ISP before NAT (Experiment 2), and R-A's table with R-EDGE Gi0/2 shut (Experiment 3).
- [ ] Run `clear ip ospf process` on R-A so that R-EDGE becomes the DR again, and retake the neighbor table.
- [ ] Add `no ip domain-lookup` on the eleven devices that don't have it yet (only R-EDGE has it).
- [ ] Remove the single point of failure: a second link from R-DC to the backbone.
