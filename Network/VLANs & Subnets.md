---
tags:
  - lab
  - network
  - vlan
  - subnetting
status: in-progress
updated: 2026-12-01
---

# VLANs & Subnets

Part of [[Network Overview]]. Source: `ifconfig -a` and `netstat -rn` on OPNsense, plus the
config.xml interface assignment.

## The five networks

| Segment | VLAN | Subnet | Gateway | OPNsense interface | Purpose |
|---|---|---|---|---|---|
| SERVER | 10 | `10.0.10.0/24` | `10.0.10.1` | `vtnet1_vlan10` (opt1) | domain controllers, DNS, DHCP |
| PKI | 20 | `10.0.20.0/24` | `10.0.20.1` | `vtnet1_vlan20` (opt2) | root CA + issuing CA, isolated |
| EMPLOYEES | 30 | `10.0.30.0/24` | `10.0.30.1` | `vtnet1_vlan30` (opt3) | user workstations |
| LAN | 99 | `10.0.40.0/24` | `10.0.40.1` | `vtnet1_vlan99` (lan) | management / admin network |
| DMZ | — | `10.0.50.0/24` | `10.0.50.1` | `vtnet2` (opt4) | web server, untagged |

Plus two transit networks:

| Segment | Subnet | Addresses | Purpose |
|---|---|---|---|
| WAN transit | `192.168.100.0/30` | CHR `.1`, OPNsense `.2` | edge router ↔ firewall |
| Internet uplink | `192.168.91.0/24` | VMware NAT `.1`/`.2`, DHCP `.128–.254` | CHR WAN to the real world |

## Trunk

A single 802.1Q trunk runs from `OPNsense vtnet1` to `CRS328 ad0`.
Four VLAN tags ride on it: **10, 20, 30, 99**. OPNsense's parent interface `vtnet1` has **no IP
address** — it exists only as the tagged parent.

```
vtnet1            no IP                 (trunk parent)
├─ vlan 10  SERVER    10.0.10.1/24
├─ vlan 20  PKI       10.0.20.1/24
├─ vlan 30  EMPLOYEES 10.0.30.1/24
└─ vlan 99  LAN       10.0.40.1/24
```

## Why the networks are split

- **SERVER** holds the identity infrastructure. It is the only segment allowed to be a DHCP
  source (`dhcrelay` points here), and it is where DNS lives.
- **PKI** is deliberately separate: the root CA should never be reachable from user VLANs.
  In this lab both CA nodes sit on their own VLAN with no path from EMPLOYEES other than the
  firewall.
- **EMPLOYEES** is the untrusted-ish user segment, where DHCP is expected and users generate
  the traffic.
- **LAN** is the admin/management segment. OPNsense's own web GUI listens here (rules for
  `(self) port 80/443` exist only on `vlan99`).
- **DMZ** hosts the web server and is *not* behind the trunk — it hangs directly off
  `vtnet2`, so DMZ traffic never touches the switch.

## Security posture per segment (as built)

| Segment | Firewall rule on OPNsense | DHCP |
|---|---|---|
| SERVER (10) | `pass in quick ... inet all` — wide open | none (no relay) → static |
| PKI (20) | `pass in quick ... inet all` — wide open | none → static |
| EMPLOYEES (30) | `pass in quick ... inet all` — wide open | relay → `10.0.10.2` |
| LAN (99) | `pass in from (lan:network) to any` + GUI ports | relay → `10.0.10.2` |
| DMZ (50) | `pass in quick ... inet all` — wide open | none → static |

> [!warning] Not a security design yet
> Every VLAN can reach every other VLAN and the internet. All rules are `any → any` with
> state. Segmentation exists at layer 2 only; there is **no inter-VLAN filtering** today.
> Isolating PKI properly (and stopping EMPLOYEES → SERVER except DNS/DHCP/Kerberos) is the
> next step if this lab is meant to demonstrate segmentation.

## Anti-spoofing rules

OPNsense blocks packets claiming a lab address on the wrong interface:

```
block drop in log on ! vtnet1_vlan10 inet from 10.0.10.0/24 to any
block drop in log on ! vtnet1_vlan20 inet from 10.0.20.0/24 to any
block drop in log on ! vtnet1_vlan30 inet from 10.0.30.0/24 to any
block drop in log on ! vtnet1_vlan99 inet from 10.0.40.0/24 to any
block drop in log on ! vtnet2       inet from 10.0.50.0/24 to any
block drop in log on ! vtnet0       inet from 192.168.100.0/30 to any
```

## Screenshots

> [!example]- 📸 Screenshot — `05-opnsense-vlans.png`
> OPNsense → Interfaces → Assignments, or `ifconfig -a` showing the four `vtnet1_vlanXX`.
> Suggested file: `Screenshots/05-opnsense-vlans.png`

> [!example]- 📸 Screenshot — `06-vlan-diagram.png`
> Hand-drawn or Excalidraw diagram of the VLAN layout (one box per VLAN, gateway, hosts).
> Suggested file: `Screenshots/06-vlan-diagram.png`
