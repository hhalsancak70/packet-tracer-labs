# Lab 01 — DHCP Server with Multiple Pools

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-IP_Services-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

One Cisco router acts as the **DHCP server for three separate LANs**. Each LAN has its own address pool, its own default gateway, and a block of **excluded addresses** reserved for static devices. All six PCs get their IP settings automatically and can reach each other across the three subnets.

![Topology](topology.svg)

## Objectives

- Configure a Cisco IOS router as a DHCP server with **three pools** (`LAN1`, `LAN2`, `LAN3`).
- Hand out the default gateway, DNS server and domain name with each lease.
- Reserve the low part of every subnet with `ip dhcp excluded-address`.
- Verify that every PC gets a lease from the **right** pool, and that inter-LAN routing works.

## Files

| File | What it is |
| --- | --- |
| [`dhcp-multiple-pools.pkt`](dhcp-multiple-pools.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/DHCP-SERVER.cfg`](configs/DHCP-SERVER.cfg) | Commented commands to rebuild the router from scratch |
| [`configs/DHCP-SERVER_running-config.txt`](configs/DHCP-SERVER_running-config.txt) | `show running-config` exported from the lab |
| [`configs/Switch-LAN1.cfg`](configs/Switch-LAN1.cfg) … [`Switch-LAN3.cfg`](configs/Switch-LAN3.cfg) | Switch configs (hostname) |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots (DHCP bindings, `ipconfig`, ping) |

## Devices

| Device | Model | Role |
| --- | --- | --- |
| DHCP-SERVER | Router-PT | Default gateway for all 3 LANs + DHCP server |
| Switch-LAN1 / Switch-LAN2 / Switch-LAN3 | Catalyst 2960-24TT | Access switch for LAN1 / LAN2 / LAN3 (hostname only, default config) |
| PC0 – PC5 | PC-PT | DHCP clients, two per LAN |

## Cabling

| Router port | Connects to | PCs on that switch |
| --- | --- | --- |
| Gi2/0 | Switch-LAN1 Gi0/1 | PC0 (Fa0/1), PC1 (Fa0/2) |
| Gi3/0 | Switch-LAN2 Gi0/1 | PC2 (Fa0/1), PC3 (Fa0/2) |
| Gi4/0 | Switch-LAN3 Gi0/1 | PC4 (Fa0/1), PC5 (Fa0/2) |

## Addressing plan

Every LAN is a `/24`. The router interface is always `.254`, so the gateway is easy to remember.

| LAN | Subnet | Gateway (router) | Excluded | Leased by DHCP | Usable leases |
| --- | --- | --- | --- | --- | --- |
| LAN1 | 192.168.1.0/24 | 192.168.1.254 (Gi2/0) | .1 – .30, .254 | .31 – .253 | 223 |
| LAN2 | 192.168.2.0/24 | 192.168.2.254 (Gi3/0) | .1 – .40, .254 | .41 – .253 | 213 |
| LAN3 | 192.168.3.0/24 | 192.168.3.254 (Gi4/0) | .1 – .50, .254 | .51 – .253 | 203 |

All pools also hand out **DNS `8.8.8.8`** and the domain **`cisco.local`**.

**Why exclude addresses?** Servers, printers, access points and switch management interfaces need fixed IPs. Excluding `.1–.30` (or `.40`, `.50`) keeps that block free for them, so DHCP never gives a PC an address that a static device is already using. The gateway `.254` is excluded too, so it can never be leased by mistake.

## How DHCP works here (DORA)

```mermaid
sequenceDiagram
    participant PC as PC0 (no IP yet)
    participant R as DHCP-SERVER (Gi2/0 192.168.1.254)
    PC->>R: DHCPDISCOVER (broadcast, src 0.0.0.0)
    Note over R: Arrived on Gi2/0 → 192.168.1.0/24 → pool LAN1
    R->>PC: DHCPOFFER  192.168.1.31, gw .254, DNS 8.8.8.8
    PC->>R: DHCPREQUEST (broadcast: "I take 192.168.1.31")
    R->>PC: DHCPACK (lease confirmed)
```

The router has **no per-interface DHCP command**. It decides which pool to use by matching the IP address of the interface that received the DISCOVER against each pool's `network` statement. That is why the three pools and the three interface subnets must line up exactly.

## Configuration

The full, commented script is in [`configs/DHCP-SERVER.cfg`](configs/DHCP-SERVER.cfg). The important part:

```cisco
! Interfaces: one gateway per LAN
interface GigabitEthernet2/0
 ip address 192.168.1.254 255.255.255.0
 no shutdown
! (same for Gi3/0 -> 192.168.2.254 and Gi4/0 -> 192.168.3.254)

! Excluded addresses: set these BEFORE creating the pools
ip dhcp excluded-address 192.168.1.1 192.168.1.30
ip dhcp excluded-address 192.168.1.254
ip dhcp excluded-address 192.168.2.1 192.168.2.40
ip dhcp excluded-address 192.168.2.254
ip dhcp excluded-address 192.168.3.1 192.168.3.50
ip dhcp excluded-address 192.168.3.254

! One pool per LAN
ip dhcp pool LAN1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.254
 dns-server 8.8.8.8
 domain-name cisco.local
! (LAN2 and LAN3 follow the same pattern)
```

**PCs:** *Desktop → IP Configuration → DHCP*.
**Switches:** only a hostname (`Switch-LAN1`, `Switch-LAN2`, `Switch-LAN3`). With the default config they forward the DHCP broadcasts inside their LAN.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | Router | `show ip interface brief` | Gi2/0, Gi3/0, Gi4/0 are `up/up` with `.254` addresses |
| 2 | Router | `show ip dhcp pool` | 3 pools; *Leased addresses* = 2 in each |
| 3 | Router | `show ip dhcp binding` | 6 bindings, each IP inside its own LAN's lease range |
| 4 | PC0 | `ipconfig /all` | IP from `192.168.1.31–.253`, gateway `192.168.1.254`, DNS `8.8.8.8` |
| 5 | PC0 | `ping 192.168.1.254` | Replies from the gateway |
| 6 | PC0 | `ping <PC5's IP>` | Replies across LANs (LAN1 → LAN3 via the router) |

PCs in different LANs can reach each other because all three subnets are **directly connected** to the same router. No static routes or routing protocol are needed.

### Results

**All 6 PCs got a lease from the correct pool.** Every PC received the first free address after its LAN's excluded block (`.31`, `.41`, `.51`), so the exclusions work as intended.

![show ip dhcp binding](images/show-ip-dhcp-binding.png)

| PC | MAC address | Leased IP | Pool |
| --- | --- | --- | --- |
| PC0 | 0060.5C55.5384 | 192.168.1.31 | LAN1 |
| PC1 | 0001.425A.36BD | 192.168.1.32 | LAN1 |
| PC2 | 0090.2B86.6B39 | 192.168.2.41 | LAN2 |
| PC3 | 000C.CFC7.706E | 192.168.2.42 | LAN2 |
| PC4 | 0005.5EBB.3E89 | 192.168.3.51 | LAN3 |
| PC5 | 0001.C9B9.83B6 | 192.168.3.52 | LAN3 |

**PC1 received the full set of options:** IP `192.168.1.32/24`, gateway `192.168.1.254` and DNS suffix `cisco.local`.

![PC1 ipconfig](images/pc1-ipconfig.png)

**Inter-LAN reachability:** a LAN1 host pings PC2 (LAN2) and PC4 (LAN3) with 0% loss. `TTL=127` (128 − 1) shows each reply crossed exactly one router hop.

![Ping from LAN1 to LAN2 and LAN3](images/ping-lan1-to-lan2-lan3.png)

## Troubleshooting notes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| PC shows `169.254.x.x` (APIPA) | No DHCP reply: interface is shut, or the pool `network` doesn't match the interface subnet | `no shutdown` on the interface; check `show run \| section dhcp` |
| PC gets an IP from the wrong subnet | Cable is on the wrong router port | Compare the cabling table with `show ip interface brief` |
| PC got `.1` instead of `.31+` | Excluded range was missing or added after the lease | Add the exclusion, then `clear ip dhcp binding *` and renew on the PC |
| First ping has a timeout, the rest succeed | ARP resolution on the first packet | Normal. Ping again |
| Gateway ping works, other LAN doesn't | Wrong `default-router` in the pool | Gateway in the pool must equal the router interface IP |

## What I learned

- A single router can serve many subnets. Pool selection is based on the **receiving interface's subnet**, not on a manual binding.
- `ip dhcp excluded-address` is **global**. It isn't configured inside a pool, and one line can cover any subnet.
- Putting the gateway at `.254` and reserving the low range is a clean, predictable addressing convention.

## Next steps

- [ ] Move DHCP to a **central server** and use `ip helper-address` (DHCP relay) on the router.
- [ ] Replace the 3 physical ports with **VLANs + Router-on-a-Stick** on one trunk.
- [ ] Add **DHCP snooping** on the switches to block rogue DHCP servers.
- [ ] Give a printer a fixed address with a **manual binding** (`host` + `client-identifier`).
- [ ] Basic hardening: `enable secret`, console/VTY passwords, SSH.
