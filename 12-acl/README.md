# Lab 12: ACLs: Standard, Extended, Named and VTY Access Control

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-5.3,_5.6-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

A small HQ with three user VLANs (STAFF, GUEST, IT), a server subnet and an internet connection. I wasn't given the ACLs. I was given a written **company policy** and had to turn it into four ACLs, decide where each one goes, and test every rule:

- **ACL 10 (standard, numbered):** only IT may open SSH to the router.
- **ACL 20 (standard, numbered):** STAFF may not reach the IT VLAN.
- **GUEST-IN (extended, named):** guests get web and DNS, nothing internal.
- **SERVERS-OUT (extended, named):** one ACL that controls every path to the servers.

At the end a **change request** came in, and I added one line in the middle of a live ACL with a sequence number, without deleting it.

![Topology](topology.svg)

## Objectives

- Translate a written policy into ACL lines and put them in the right order.
- Place standard ACLs close to the destination and extended ACLs close to the source (or at the one port that every path goes through).
- Protect the router's own VTY lines with `access-class`.
- Read `show access-lists` match counters to see which line a packet actually hit.
- Edit a named ACL in place with sequence numbers.
- See that ACLs are stateless: return traffic is filtered like any other packet.

## Files

| File | What it is |
| --- | --- |
| [`acl.pkt`](acl.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/`](configs/) | `<HOST>.cfg` has the commented commands to rebuild each device from scratch. `<HOST>_running-config.txt` is the `show running-config` exported from the lab. |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

The SSH password in this lab is `Cisco123`, the practice password given in the lab instructions.

## Devices

| Device | Model | Role |
| --- | --- | --- |
| R-HQ | Cisco 2911 | Router-on-a-stick for VLANs 10/20/30, routed SERVERS port, all ACLs, SSH |
| ISP | Cisco 2911 | Stand-in for the internet |
| SW-LAN | Catalyst 2960-24TT | STAFF, GUEST and IT PCs, trunk to R-HQ |
| SW-SRV, SW-INET | Catalyst 2960-24TT | Server switch and "internet" switch (VLAN 1 only) |
| PC-STAFF-01, PC-GUEST-01, PC-IT-01 | PC-PT | One PC per VLAN, DNS 10.120.50.10 |
| SRV-WEB | Server-PT | HTTP, HTTPS and DNS (`intranet.sirket.local`, `web.internet.test`) |
| SRV-FILE | Server-PT | FTP (`cisco` / `cisco`) |
| INET-WEB, INET-PC | Server-PT, PC-PT | A web server and a client "on the internet" |

## Cabling

| From | To | Cable | Mode |
| --- | --- | --- | --- |
| ISP Gi0/0 | R-HQ Gi0/0 | Copper cross-over | routed, 198.51.100.0/30 |
| ISP Gi0/1 | SW-INET Gi0/1 | Copper straight-through | routed, 203.0.113.0/24 |
| R-HQ Gi0/1 | SW-LAN Gi0/1 | Copper straight-through | 802.1Q trunk (native 999, allowed 10,20,30, DTP off) |
| R-HQ Gi0/2 | SW-SRV Gi0/1 | Copper straight-through | routed, 10.120.50.0/24 |
| SW-LAN Fa0/1 · Fa0/2 · Fa0/3 | PC-STAFF-01 · PC-GUEST-01 · PC-IT-01 | Copper straight-through | access 10 · 20 · 30 |
| SW-SRV Fa0/1 · Fa0/2 | SRV-WEB · SRV-FILE | Copper straight-through | — |
| SW-INET Fa0/1 · Fa0/2 | INET-WEB · INET-PC | Copper straight-through | — |

## Addressing

| Segment | VLAN | Network | Gateway | Hosts |
| --- | --- | --- | --- | --- |
| STAFF | 10 | 10.120.10.0/24 | 10.120.10.1 (Gi0/1.10) | PC-STAFF-01 .11 |
| GUEST | 20 | 10.120.20.0/24 | 10.120.20.1 (Gi0/1.20) | PC-GUEST-01 .11 |
| IT | 30 | 10.120.30.0/24 | 10.120.30.1 (Gi0/1.30) | PC-IT-01 .11 |
| SERVERS | — | 10.120.50.0/24 | 10.120.50.1 (Gi0/2) | SRV-WEB .10, SRV-FILE .20 |
| R-HQ ↔ ISP | — | 198.51.100.0/30 | — | ISP .1, R-HQ .2 |
| "Internet" | — | 203.0.113.0/24 | 203.0.113.1 (ISP) | INET-WEB .10, INET-PC .20 |

VLAN names: `STAFF`, `GUEST`, `IT`, `NATIVE` (999). R-HQ has a default route to the ISP. The ISP has `10.120.0.0/16` back to R-HQ.

## Policy and the ACLs built from it

| ACL | Policy | Type | Where | Why there |
| --- | --- | --- | --- | --- |
| 10 | SSH to R-HQ only from IT | standard, numbered | `access-class 10 in` on VTY 0–15 | Protects the router itself, whichever of its addresses is used |
| 20 | STAFF may not reach IT; everyone else may | standard, numbered | Gi0/1.30 **out** | Standard ACLs only see the source, so they go next to the destination |
| GUEST-IN | Guests: web (HTTP/HTTPS) on the internet, DNS to SRV-WEB, nothing else internal | extended, named | Gi0/1.20 **in** | Extended ACL next to the source: unwanted traffic dies at the first hop |
| SERVERS-OUT | IT: anything to the servers. Everyone inside: DNS to SRV-WEB. STAFF: HTTPS to SRV-WEB, FTP to SRV-FILE. Anyone, internet included: HTTP to SRV-WEB. Nothing else. | extended, named | Gi0/2 **out** | Every path to the servers, from the LAN or the internet, leaves through this one port |

## Configuration

Full, commented scripts are in [`configs/`](configs/). The ACL part of R-HQ:

```cisco
! SSH only from IT, on every VTY line
access-list 10 permit 10.120.30.0 0.0.0.255
line vty 0 15
 access-class 10 in

! STAFF -> IT blocked, close to the destination
access-list 20 deny 10.120.10.0 0.0.0.255
access-list 20 permit any                       ! without it the implicit deny blocks everyone
interface GigabitEthernet0/1.30
 ip access-group 20 out

! Guests: exceptions first, then the block, then the general permits
ip access-list extended GUEST-IN
 10 permit udp 10.120.20.0 0.0.0.255 host 10.120.50.10 eq domain
 15 permit tcp 10.120.20.0 0.0.0.255 host 10.120.50.10 eq www   ! change request, inserted later
 20 deny   ip  10.120.20.0 0.0.0.255 10.120.0.0 0.0.255.255
 30 permit tcp 10.120.20.0 0.0.0.255 any eq www
 40 permit tcp 10.120.20.0 0.0.0.255 any eq 443
interface GigabitEthernet0/1.20
 ip access-group GUEST-IN in

! Everything that reaches the servers passes here
ip access-list extended SERVERS-OUT
 10 permit udp 10.120.0.0 0.0.255.255 host 10.120.50.10 eq domain
 20 permit tcp any host 10.120.50.10 eq www
 30 permit tcp 10.120.10.0 0.0.0.255 host 10.120.50.10 eq 443
 40 permit tcp 10.120.10.0 0.0.0.255 host 10.120.50.20 eq ftp
 50 permit ip 10.120.30.0 0.0.0.255 10.120.50.0 0.0.0.255
 60 deny ip any any
interface GigabitEthernet0/2
 ip access-group SERVERS-OUT out
```

The change request (guests may now see SRV-WEB over HTTP, nothing else changes) was a single line, added without deleting the ACL:

```cisco
ip access-list extended GUEST-IN
 15 permit tcp 10.120.20.0 0.0.0.255 host 10.120.50.10 eq www
```

It has to sit before line 20, otherwise the deny catches the packet first. The numbers 10, 20, 30 leave room for exactly this.

## Verification

| # | From | Test | Expected |
| --- | --- | --- | --- |
| 1 | PC-GUEST-01 | Browser: `web.internet.test` | ✔ |
| 2 | PC-GUEST-01 | `ping 203.0.113.10` | ✖ |
| 3 | PC-GUEST-01 | Browser: `http://10.120.50.10` | ✖ before the change request, ✔ after |
| 4 | PC-GUEST-01 | `ping 10.120.10.11` | ✖ |
| 5 | PC-STAFF-01 | Browser: `intranet.sirket.local` | ✔ |
| 6 | PC-STAFF-01 | Browser: `https://10.120.50.10` | ✔ |
| 7 | PC-STAFF-01 | `ftp 10.120.50.20` (cisco/cisco) | ✔ |
| 8 | PC-STAFF-01 | `ping 10.120.50.20` | ✖ |
| 9 | PC-STAFF-01 | `ping 10.120.30.11` | ✖ |
| 10 | PC-STAFF-01 | `ssh -l admin 10.120.10.1` | ✖ refused |
| 11 | PC-IT-01 | `ping 10.120.50.20` | ✔ |
| 12 | PC-IT-01 | `ssh -l admin 10.120.30.1` | ✔ |
| 13 | INET-PC | Browser: `http://10.120.50.10` | ✔ |
| 14 | INET-PC | `ftp 10.120.50.20` | ✖ |
| 15 | PC-IT-01 | `ping 10.120.10.11` | ✖ (see "What I learned") |

### Results

**SSH from IT (Test 12).** PC-IT-01 gets into R-HQ. The second attempt in the screenshot shows one mistyped password (`% Login invalid`) before the login went through.

![PC-IT-01 SSH to R-HQ](images/ssh-it.png)

**SSH from STAFF (Test 10).** ACL 10 on the VTY lines refuses the connection.

![PC-STAFF-01 SSH refused](images/ssh-staff-denied.png)

**Guest on the internet (Test 1).** DNS (GUEST-IN line 10) resolves the name, and HTTP to the internet (line 30) opens the page.

![PC-GUEST-01 web.internet.test](images/guest-browser.png)

**STAFF: FTP yes, ping no (Tests 7 and 8).** FTP matches SERVERS-OUT line 40. The ping falls through to line 60. R-HQ drops it and sends back an ICMP unreachable, which the PC shows as "Destination host unreachable" from its gateway.

![PC-STAFF-01 FTP and ping to SRV-FILE](images/staff-ftp.png)

**The internet reaches the intranet site (Test 13).** SERVERS-OUT line 20 permits HTTP to SRV-WEB from any source.

![INET-PC http://10.120.50.10](images/inet-web.png)

**Counters after the test round.** This was taken before two last fixes: SERVERS-OUT line 10 still had `any` as the source, and line 15 of GUEST-IN didn't exist yet. Every line with a counter is a rule a test actually used. For example, `60 deny ip any any (20 matches)` counts the traffic the policy blocks, such as STAFF's ping to SRV-FILE.

![show access-lists after the tests](images/acl-counters.png)

**Final ACLs (change request and Test 15).** Line 15 now sits between 10 and 20 in GUEST-IN, and SERVERS-OUT line 10 only allows DNS from inside. ACL 20 line 10 shows **4 matches** from Test 15: those are PC-STAFF-01's four echo replies to PC-IT-01, dropped on their way into the IT VLAN.

![Final show access-lists](images/acl-final.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| No ACLs yet, but no PC could open `intranet.sirket.local` | The DNS server field on the PCs was empty, so the names were never resolved. The A records on SRV-WEB were fine. | DNS server `10.120.50.10` on PC-STAFF-01, PC-GUEST-01 and PC-IT-01 |
| One GUEST-IN test didn't give the expected result: the guest's web traffic to SRV-WEB was allowed (Test 3 should fail) | In GUEST-IN, `permit tcp ... any eq www` came before the `deny ... 10.120.0.0 0.0.255.255` line. The router stops at the first match, and `any` includes SRV-WEB. | Rewrote GUEST-IN in the right order: DNS exception, internal deny, then the web permits |
| The guest DNS line allowed all UDP to SRV-WEB | The port was missing | Added `eq domain` (53) |
| ACL 20 would have cut STAFF off from everything | It was on Gi0/1.10 **in** with only a deny line, so the implicit deny blocked all STAFF traffic: web, FTP, internet | Moved it to Gi0/1.30 **out** and added `permit any` |
| SERVERS-OUT let the internet query SRV-WEB's DNS | The DNS line used `any` as the source, but the policy allows the internet HTTP only | Replaced line 10 with source `10.120.0.0 0.0.255.255` (same sequence number) |
| VLANs showed as `VLAN0010`/`0020`/`0030`, no VLAN 999 | Names and the native VLAN were never created | Named STAFF/GUEST/IT and created 999 `NATIVE` |

## What I learned

- **Where ACL 20 goes.** I put it outbound on Gi0/1.30, the port where traffic enters the IT VLAN. A standard ACL can only check the source. Inbound on STAFF's port (Gi0/1.10), `deny 10.120.10.0` matches every single STAFF packet, whatever its destination, so STAFF would lose the servers, the internet and everything else, not just IT.
- **Why the order in GUEST-IN matters.** The router reads an ACL from the top and stops at the first line that matches. In my first version the general "HTTP to anywhere" permit was above the internal deny, so a guest's request to SRV-WEB matched the permit and never reached the deny. The fix is to put exceptions first, the block next, and broad permits last. `show access-lists GUEST-IN` shows it directly: the counter grows on the line the packet actually hits.
- **Can guests ping their own gateway (10.120.20.1)?** No. GUEST-IN is inbound on Gi0/1.20, and an inbound ACL checks every packet that enters the port, including packets addressed to the router itself. 10.120.20.1 is inside 10.120.0.0/16, so line 20 drops it. (The rule that router traffic escapes ACLs is about traffic the router *generates*, and only for outbound ACLs.)
- **Test 15 and "stateless".** PC-IT-01's echo request to STAFF goes out Gi0/1.10, where there is no ACL, so it arrives. PC-STAFF-01 answers, and its echo reply is routed out Gi0/1.30, where ACL 20 sees source 10.120.10.11 and drops it. The 4 matches on `deny 10.120.10.0` are those replies. The ACL doesn't remember that IT started the conversation: every packet is judged on its own. That is what stateless means. A standard ACL can't fix it, because it only sees the source address and can't tell a reply from a new connection. An extended ACL can: `permit icmp 10.120.10.0 0.0.0.255 10.120.30.0 0.0.0.255 echo-reply` for ping, or `established` for TCP replies. A stateful firewall solves it in general.
- **Redundant lines in SERVERS-OUT.** `60 deny ip any any` adds nothing, because every ACL already ends with an invisible `deny any`. I kept it because an explicit line has a counter, so the dropped packets become visible (20 matches in the screenshot). Moving "IT reaches everything" (line 50) to another position among the permits would change nothing, since no deny comes before the end. It would only break if it were placed after line 60.
- **Why ACL 10 is on the VTY lines.** SSH is traffic *to* the router, and it can arrive on any interface for any of the router's addresses. One `access-class` on the VTY lines covers all of them at once. If STAFF tried `ssh 10.120.30.1`, ACL 20 wouldn't stop it: the packet enters on Gi0/1.10 and is delivered to the router itself, so it never leaves through Gi0/1.30 where ACL 20 sits. ACL 10 on the VTY lines refuses it instead.

## Next steps

- [ ] Take the missing screenshot of Test 3 before the change request (guest blocked from `http://10.120.50.10`).
- [ ] Let IT ping STAFF by allowing echo-replies with an extended ACL, and compare with the standard ACL 20.
- [ ] Repeat the policy with IPv6 ACLs (`ipv6 traffic-filter`).
