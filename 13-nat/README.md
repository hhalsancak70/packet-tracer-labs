# Lab 13: NAT and PAT: Static, Dynamic Pool, Overload and Port Forwarding

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-4.1-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

One edge router (R-NAT), a private 192.168.x.x network behind it and an ISP that only knows the company's public /29. All four NAT types run on the same router, each for a different group:

- **Static NAT:** SRV-WEB is always `209.165.200.225`, in both directions.
- **Static PAT (port forwarding):** only `209.165.200.226:8080` reaches SRV-APP's port 80.
- **Dynamic NAT with a pool:** guests share a pool of two public addresses. First without `overload`, so the third guest can't get out, then with it.
- **PAT on the interface:** STAFF shares R-NAT's own outside address.

The lab was built in steps, and after each step I read `show ip nat translations` to see what the router actually wrote into the table. I also broke it on purpose: no NAT at all, an exhausted pool, a missing `ip nat inside`, and a missing ISP route.

![Topology](topology.svg)

## Objectives

- Mark interfaces as `ip nat inside` / `ip nat outside` and see what happens when one is missing.
- Configure static NAT, static PAT, dynamic NAT with a pool, and PAT (overload) on the outside interface.
- Read the four address columns of the translation table: inside local, inside global, outside local, outside global.
- See why dynamic NAT without overload runs out of addresses and how overload fixes it.
- See which translations let a connection come in from outside, and which don't.

## Files

| File | What it is |
| --- | --- |
| [`nat.pkt`](nat.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg` has the commented commands to rebuild each device from scratch. `<HOST>_running-config.txt` is the `show running-config` exported from the lab. |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| R-NAT | Cisco 2911 | Company edge: router-on-a-stick for STAFF/GUEST, DMZ port, every NAT rule |
| ISP | Cisco 2911 | Stand-in for the internet, `8.8.8.8` on Loopback0 |
| SW-LAN | Catalyst 2960-24TT | STAFF and GUEST PCs, trunk to R-NAT |
| SW-DMZ, INET-SW | Catalyst 2960-24TT | Server switch and "internet" switch (VLAN 1 only) |
| PC-STAFF-01, -02 | PC-PT | VLAN 10 |
| PC-GUEST-01, -02, -03 | PC-PT | VLAN 20 |
| SRV-WEB, SRV-APP | Server-PT | HTTP. Each home page shows the server's name, so a test shows which server answered. |
| INET-WEB, INET-PC | Server-PT, PC-PT | A web server and a client "on the internet" |

There is no DNS in this lab. Every test uses IP addresses.

## Cabling

| From | To | Cable | Mode |
| --- | --- | --- | --- |
| ISP Gi0/0 | R-NAT Gi0/0 | Copper cross-over | routed, 203.0.113.0/30, **outside** |
| ISP Gi0/1 | INET-SW Gi0/1 | Copper straight-through | routed, 198.51.100.0/24 |
| R-NAT Gi0/1 | SW-LAN Gi0/1 | Copper straight-through | 802.1Q trunk (native 999, allowed 10,20, DTP off), subinterfaces **inside** |
| R-NAT Gi0/2 | SW-DMZ Gi0/1 | Copper straight-through | routed, 192.168.50.0/24, **inside** |
| SW-LAN Fa0/1 · Fa0/2 | PC-STAFF-01 · -02 | Copper straight-through | access 10 |
| SW-LAN Fa0/11 · 12 · 13 | PC-GUEST-01 · -02 · -03 | Copper straight-through | access 20 |
| SW-DMZ Fa0/1 · Fa0/2 | SRV-WEB · SRV-APP | Copper straight-through | — |
| INET-SW Fa0/1 · Fa0/2 | INET-PC · INET-WEB | Copper straight-through | — |

## Addressing

| Segment | VLAN | Network | Gateway | Hosts |
| --- | --- | --- | --- | --- |
| STAFF | 10 | 192.168.10.0/24 | 192.168.10.1 (Gi0/1.10) | PC-STAFF-01 .11, -02 .12 |
| GUEST | 20 | 192.168.20.0/24 | 192.168.20.1 (Gi0/1.20) | PC-GUEST-01 .11, -02 .12, -03 .13 |
| DMZ | — | 192.168.50.0/24 | 192.168.50.1 (Gi0/2) | SRV-WEB .10, SRV-APP .20 |
| R-NAT ↔ ISP | — | 203.0.113.0/30 | — | ISP .1, R-NAT .2 |
| "Internet" | — | 198.51.100.0/24 | 198.51.100.1 (ISP) | INET-PC .10, INET-WEB .20 |
| Company public block | — | 209.165.200.224/29 | — | .225 SRV-WEB, .226 SRV-APP, .229–.230 GUEST-POOL |

VLAN names: `STAFF`, `GUEST`, `NATIVE` (999). R-NAT has a default route to the ISP. The ISP has exactly one route, `209.165.200.224/29 → 203.0.113.2`, and **no route to any 192.168 network**. A real ISP never learns a customer's private addresses.

## NAT plan

| Who | Type | Translation | Selected by |
| --- | --- | --- | --- |
| SRV-WEB | Static NAT | 192.168.50.10 ↔ 209.165.200.225 | the static line itself |
| SRV-APP | Static PAT | 209.165.200.226 TCP 8080 → 192.168.50.20 TCP 80 | the static line itself |
| GUEST | Dynamic NAT, pool + overload | 192.168.20.0/24 → GUEST-POOL (.229–.230) | standard ACL 20 |
| STAFF | PAT on the interface | 192.168.10.0/24 → 203.0.113.2 (Gi0/0) | standard ACL 10 |

## Configuration

Full, commented scripts are in [`configs/`](configs/). The NAT part of R-NAT:

```cisco
! Which side is which
interface GigabitEthernet0/0
 ip nat outside
interface GigabitEthernet0/1.10
 ip nat inside
interface GigabitEthernet0/1.20
 ip nat inside
interface GigabitEthernet0/2
 ip nat inside

! Static NAT: SRV-WEB, both directions
ip nat inside source static 192.168.50.10 209.165.200.225

! Static PAT: only TCP 8080 on .226 is forwarded to SRV-APP:80
ip nat inside source static tcp 192.168.50.20 80 209.165.200.226 8080

! GUEST: pool of two addresses (first without overload, then with it)
access-list 20 permit 192.168.20.0 0.0.0.255
ip nat pool GUEST-POOL 209.165.200.229 209.165.200.230 netmask 255.255.255.248
ip nat inside source list 20 pool GUEST-POOL overload

! STAFF: PAT on the outside interface's own address
access-list 10 permit 192.168.10.0 0.0.0.255
ip nat inside source list 10 interface GigabitEthernet0/0 overload
```

The marks go on the subinterfaces, not on the physical Gi0/1. Turning the pool into overload means deleting the old line and entering it again with `overload` at the end. While the pool is in use the router refuses to delete the line, so `clear ip nat translation *` comes first.

## Verification

| # | From | Test | Expected |
| --- | --- | --- | --- |
| 1 | PC-STAFF-01 | `ping 8.8.8.8` | ✔ |
| 2 | PC-STAFF-02 | Browser: `http://198.51.100.20` | ✔ INET-WEB |
| 3 | PC-GUEST-01, -02, -03 | `ping 8.8.8.8` | ✔ all three, after overload |
| 4 | INET-PC | Browser: `http://209.165.200.225` | ✔ SRV-WEB |
| 5 | INET-PC | `ping 209.165.200.225` | ✔ |
| 6 | INET-PC | Browser: `http://209.165.200.226:8080` | ✔ SRV-APP |
| 7 | INET-PC | Browser: `http://209.165.200.226` (port 80) | ✖ |
| 8 | INET-PC | `ping 209.165.200.226` | ✖ |
| 9 | INET-PC | `ping 192.168.50.10` | ✖ |
| 10 | INET-PC | `ping 209.165.200.229` | ✖ (see "What I learned") |
| 11 | SRV-WEB | `ping 8.8.8.8` | ✔ |
| 12 | SRV-APP | `ping 8.8.8.8` | ✖ |

### Results

**The static entry before any traffic.** Right after the static line was entered, the table already has one row. Only the two inside columns are filled. There is no conversation yet, so there is no outside address to show.

![show ip nat translations with only the static entry](images/static-entry.png)

**The internet opens SRV-WEB (Test 4).** INET-PC browses to the public address `209.165.200.225`. R-NAT changes the destination to 192.168.50.10, and the page that comes back is SRV-WEB's.

![INET-PC http://209.165.200.225](images/inet-to-web.png)

**The pool runs out (Experiment 2, before overload).** Each guest got a whole public address of its own: GUEST-01 is `.229`, GUEST-02 is `.230`. There is no row for GUEST-03, because without `overload` an address can't be given to a second inside host and the pool only has two. The last row is Test 4 from the table's point of view: INET-PC (`198.51.100.10:1025`) talking to SRV-WEB's port 80, with the outside columns now filled.

![show ip nat translations with the pool exhausted](images/pool-exhausted.png)

**Port forwarding (Test 6).** `209.165.200.226:8080` is translated to `192.168.50.20:80` and SRV-APP's page opens. Only this one port leads to SRV-APP.

![INET-PC http://209.165.200.226:8080](images/port-forward.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| Only one STAFF PC could take part in the PAT step and Test 2 | PC-STAFF-02 had no IP address, mask or gateway. The cable and the switch port (VLAN 10) were correct. | `192.168.10.12/24`, gateway `192.168.10.1` |

## What I learned

- **The four addresses.** In a STAFF row such as `icmp 203.0.113.2:1  192.168.10.11:1  8.8.8.8:1  8.8.8.8:1`: *inside local* is the PC's real address (192.168.10.11), *inside global* is what the internet sees for it (203.0.113.2, R-NAT's Gi0/0), *outside local* is the remote host as the inside sees it, and *outside global* is the remote host's real address. The two outside columns are the same in this lab because only the source is translated (`ip nat inside source`). They would differ only with an `ip nat outside source` rule, which rewrites the outside host's address too.
- **Why the static row exists without traffic.** A static rule is a fixed, permanent mapping, so the router writes it into the table as soon as it is configured. Dynamic and PAT rows are created by the first packet that goes out and removed after a timeout. This is the reason only static entries let a connection *start* from outside: when INET-PC's first packet arrives, a static row is already there to translate it. A dynamic row doesn't exist yet, so the router has nothing to translate the packet with.
- **Why the third guest failed.** Without overload, dynamic NAT is one inside host to one public address. Two addresses means two guests at a time, and the entries stay in the table long after the ping ends (24 hours by default), so the third guest waits even when the others are idle. With overload the router tells hosts apart by port as well, and one address can carry roughly 65,000 ports. Two addresses give about 130,000 simultaneous connections in theory. That is why real companies almost always use PAT: public IPv4 addresses are scarce and expensive.
- **How PAT returns a reply to the right PC.** Both STAFF PCs leave as 203.0.113.2, but each connection gets its own source port on the outside. When the reply comes back to `203.0.113.2:<port>`, the router looks up that port in the table and finds which inside address and port it belongs to. If two PCs pick the same source port, the router changes one of them. Ping has no ports, so the router uses the ICMP query ID in the same way: those are the `:1`, `:2`... numbers after the addresses in the ping rows.
- **Why .225 answers ping and .226 doesn't (Tests 5 and 8).** `.225` is static NAT for every protocol, so ICMP is translated to SRV-WEB too. `.226` only maps TCP port 8080. An ICMP echo to `.226` matches no rule and isn't forwarded to anyone. The same goes for Test 7: TCP 80 on `.226` isn't mapped. **SRV-APP can't get out (Test 12):** its own traffic is matched by no ACL, and its static rule only covers packets from TCP port 80. The ping leaves untranslated with source 192.168.50.20, and the ISP has no route back to it. SRV-WEB gets out because static NAT works in both directions: its outgoing traffic is translated to `.225` too.
- **Test 10: pinging a pool address from outside.** It fails. The pool address only exists in the table while a guest's connection is open, and that row is for that connection: it only lets back in the replies of the connection the guest started. A new connection started from outside matches no row, so nothing is translated. As a side effect PAT and dynamic NAT work like a simple one-way door: inside hosts can start connections, the internet can't start any to them. This is not a firewall and it isn't a replacement for ACLs, but it hides the inside hosts.
- **Why a missing `ip nat inside` gives no error (Experiment 3).** Each line is valid on its own. NAT only happens when a packet enters an *inside* interface and leaves an *outside* one, so without the mark the router just routes the packet untranslated and nothing is "wrong" syntactically. `show ip nat statistics` shows which interfaces are inside and outside. My checklist when "NAT doesn't work": 1) inside/outside marks on the right interfaces, the right way round, 2) the ACL really matches the inside source (wildcard), 3) the `ip nat inside source` line points to the right ACL, pool or interface, and has `overload` if needed. Then the route back from the ISP.
- **Why STAFF survived without the ISP route (Experiment 4).** STAFF leaves as 203.0.113.2, and that address is on the R-NAT ↔ ISP link, which is directly connected on the ISP. The replies don't need a static route. GUEST (.229–.230), SRV-WEB (.225) and SRV-APP (.226) are in the 209.165.200.224/29 block, which the ISP only knows through that one static route. If every public address came from the link subnet itself, the ISP wouldn't need a route at all, but a /30 has only two usable addresses, so the link would have to be bigger (for example a /29 on the link).
- **An ACL on the outside port uses the public address.** To allow only HTTP to SRV-WEB from outside, an inbound ACL on Gi0/0 needs `209.165.200.225` as the destination, not 192.168.50.10. For traffic coming from outside, the inbound ACL is checked before NAT changes the destination address, so the ACL still sees the public one.

## Next steps

- [ ] Take the screenshots I skipped: the Simulation view of the reply lost at the ISP (Experiment 1), GUEST-03's failed ping, the pool statistics and the three guests after overload, the two STAFF PCs on one address with different ports, SRV-WEB's ping leaving as `.225` (Test 11), and Experiments 3 and 4.
- [ ] Add an inbound ACL on Gi0/0 that only allows HTTP to `209.165.200.225` and TCP 8080 to `.226`, and check that it uses the public addresses.
- [ ] Try `ip nat outside source` to see the outside local and outside global columns differ.
