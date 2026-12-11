# Packet Tracer Labs

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/track-CCNA_200--301-005073)
![Labs](https://img.shields.io/badge/labs-13-2ea44f)

Hands-on Cisco networking labs I build in **Cisco Packet Tracer** while preparing for the **CCNA 200-301**.

Every lab is self-contained and documented the same way:

- a working **`.pkt` file** you can open and test,
- a **topology diagram** and an **addressing plan**,
- **device configs** as plain text (readable on GitHub, no Packet Tracer needed),
- **verification** commands with expected results,
- **troubleshooting notes**: what broke and how I fixed it.

## Labs

| # | Lab | Topics | CCNA domain |
| --- | --- | --- | --- |
| 01 | [DHCP Server with Multiple Pools](01-dhcp-multiple-pools/) | IOS DHCP server, 3 pools, excluded addresses, DNS/domain options, inter-LAN reachability | 4.0 IP Services |
| 02 | [VLANs and 802.1Q Trunk](02-vlan-trunk/) | VLANs across two switches, static trunk, native VLAN, allowed list, DTP off, management SVI, parking VLAN | 2.0 Network Access |
| 03 | [Inter-VLAN Routing: Three Ways](03-inter-vlan-routing/) | Router port per VLAN, router-on-a-stick (802.1Q subinterfaces), Layer 3 switch (SVIs, `ip routing`), side-by-side comparison | 2.0 Network Access |
| 04 | [Static Routing](04-static-routing/) | Network, default, host and floating static routes, fully specified route, summary route (/22), failover over a backup link | 3.0 IP Connectivity |
| 05 | [IPv6: Addressing, SLAAC and Static Routes](05-ipv6/) | Global unicast + manual link-local, SLAAC/EUI-64, static hosts with link-local gateway, `::/0` via link-local + exit interface, global next hop | 1.0 Network Fundamentals · 3.0 IP Connectivity |
| 06 | [Campus Network: VLSM, Voice VLAN and DHCP Relay](06-campus-network/) | VLSM plan for 8 segments, data + voice VLAN on one access port, Layer 3 core with a routed uplink, DHCP relay to a server in another subnet, default and summary static routes | 1.0 · 2.0 · 3.0 · 4.0 |
| 07 | [Two-Site Enterprise: HQ + Branch with WAN Failover](07-hq-branch/) | Review lab built without notes: VLSM over three blocks, voice VLAN, L3 core + DHCP relay at HQ, router-on-a-stick + IOS DHCP + IPv6 SLAAC at the branch, per-site summary routes, WAN failover via default routes | 1.0 · 2.0 · 3.0 · 4.0 |
| 09 | [EtherChannel: LACP, PAgP and a Layer 3 Port-channel](09-etherchannel/) | STP blocking before/after, LACP active/passive and PAgP desirable/auto trunk bundles, routed Port-channel with locally significant group numbers, settings inherited by members, `src-dst-ip` load balancing | 2.0 Network Access |
| 10 | [HSRP: First-Hop Redundancy with Two ISP Uplinks](10-hsrp/) | HSRP v2 on router-on-a-stick subinterfaces, one group per VLAN, Active role split by priority, preempt, virtual IP as gateway for PCs and switches, /17 summary for non-contiguous subnets, floating default routes between the routers | 2.0 Network Access · 3.0 IP Connectivity |
| 11 | [Single-Area OSPF: DR/BDR, Cost and a Default Route](11-ospf/) | OSPFv2 area 0 with manual router IDs, `network` + wildcard vs `ip ospf` per interface, passive LAN ports, DR/BDR priority on a shared segment, point-to-point links, reference bandwidth 1000, cost-based backup path, `default-information originate` | 3.0 IP Connectivity |
| 12 | [ACLs: Standard, Extended, Named and VTY Access Control](12-acl/) | Policy turned into four ACLs, standard ACL near the destination, extended near the source, VTY `access-class` for SSH, line order and match counters, in-place edit with sequence numbers, stateless return traffic | 5.0 Security Fundamentals |
| 13 | [NAT and PAT: Static, Dynamic Pool, Overload and Port Forwarding](13-nat/) | Inside/outside marking, static NAT in both directions, static PAT (port forwarding), dynamic pool exhausted without `overload`, PAT on the outside interface, reading the four columns of the translation table, ISP with no private routes | 4.0 IP Services |
| 14 | [Campus Capstone: OSPF Areas, DHCP Relay, NAT and Policy ACLs](14-campus-nat/) | Review lab: three differently built buildings, two-area OSPF with O / O IA / O E2 / O*E2 and DR priorities, DHCP relay to servers behind an ABR, PAgP and LACP trunks, PAT for 10.0.0.0/8 with port forwarding, guest and web-ban ACLs placed where the traffic is, SSH limited to the IT VLAN | 2.0 · 3.0 · 4.0 · 5.0 |

## How to use a lab

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer). It's free with a Cisco Networking Academy account.
2. Open the lab folder and read its `README.md`.
3. Open the `.pkt` file to explore the finished lab, **or** start from an empty topology and rebuild it with the files in `configs/`.

## Repository layout

```
packet-tracer-labs/
├── 01-dhcp-multiple-pools/
│   ├── README.md          # goal, topology, addressing, config, verification, troubleshooting
│   ├── topology.svg       # diagram
│   ├── *.pkt              # Packet Tracer file
│   └── configs/           # per-device configs (.cfg = commented rebuild script, .txt = show run)
└── templates/
    └── LAB_TEMPLATE.md    # skeleton used for every new lab
```

## License

[MIT](LICENSE). Feel free to use these labs for your own study.
