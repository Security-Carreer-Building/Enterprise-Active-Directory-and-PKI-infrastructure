---
tags:
  - lab
  - network
  - firewall
  - opnsense
  - pf
status: in-progress
updated: 2026-12-01
---

# OPNsense Firewall

Part of [[Network Overview]]. Live data: `ifconfig -a`, `netstat -rn`, `pfctl -sr`,
`pfctl -sn`, `ps aux | grep dhcrelay`, `config.xml`.

Version **OPNsense 25.7 (amd64)**, hostname `OPNsense.internal`.

## Interface assignment

| OPNsense name | Device | Address | Assignment |
|---|---|---|---|
| WAN | `vtnet0` | `192.168.100.2/30` | static, default gw `192.168.100.1` |
| LAN | `vtnet1_vlan99` | `10.0.40.1/24` | VLAN 99 on trunk |
| OPT1 | `vtnet1_vlan10` | `10.0.10.1/24` | VLAN 10, SERVER |
| OPT2 | `vtnet1_vlan20` | `10.0.20.1/24` | VLAN 20, PKI |
| OPT3 | `vtnet1_vlan30` | `10.0.30.1/24` | VLAN 30, EMPLOYEES |
| OPT4 | `vtnet2` | `10.0.50.1/24` | DMZ, untagged |
| — | `vtnet1` | no IP | trunk parent |
| — | `vtnet3` | no IP | unused, no carrier |

## Firewall rules (IPv4)

Rendered ruleset, condensed. Everything is stateful.

```
# anti-spoofing, one per segment
block drop in log on ! vtnet1_vlan10 inet from 10.0.10.0/24 to any
block drop in log on ! vtnet1_vlan20 inet from 10.0.20.0/24 to any
block drop in log on ! vtnet1_vlan30 inet from 10.0.30.0/24 to any
block drop in log on ! vtnet1_vlan99 inet from 10.0.40.0/24 to any
block drop in log on ! vtnet2       inet from 10.0.50.0/24 to any
block drop in log on ! vtnet0       inet from 192.168.100.0/30 to any
block drop in log quick on vtnet0 inet from <bogons> to any

# DHCP relay plumbing (LAN only)
pass in  log quick on vtnet1_vlan99 proto udp any port bootpc -> 255.255.255.255:bootps
pass in  log quick on vtnet1_vlan99 proto udp any port bootpc -> (self):bootps
pass out log quick on vtnet1_vlan99 proto udp (self):bootps -> any port bootpc

# firewall GUI, LAN only
pass in log quick on vtnet1_vlan99 proto tcp any -> (self) port {80,443}

# per-segment allow rules — all wide open
pass in quick on vtnet1_vlan99 inet from (vtnet1_vlan99:network) to any
pass in quick on vtnet1_vlan10 inet all
pass in quick on vtnet1_vlan20 inet all
pass in quick on vtnet1_vlan30 inet all
pass in quick on vtnet2       inet all

# global outbound
pass out log all flags S/SA keep state allow-opts
```

*(The real ruleset also contains ~40 IPv6/ICMPv6 boilerplate lines — default policy, not
hand-written.)*

> [!note] Reading
> The rules are permissive by design at this stage: each lab VLAN may reach anything, and the
> firewall itself may reach anything outbound. **Nothing here blocks internet access.** If a
> host cannot reach the internet, the cause is routing/NAT/addressing, not pf.

## NAT

```
config.xml:  <nat><outbound><mode>automatic</mode></outbound></nat>
pfctl -sn:   no nat proto carp all
             no rdr proto carp all
             no rdr on vtnet1_vlan99 ... port 80/443     (reflection exceptions only)
```

**No NAT rules exist.** "Automatic" mode generates rules per interface *that has a gateway*;
this firewall has no gateway object at all (`<gateways>` is absent from `config.xml`), only a
static default route. Consequence: lab traffic is **not translated** on egress.

Internet therefore depends on the CHR's masquerade — see [[Routing and Internet Access]].

> [!warning] Port-forward gap
> The CHR forwards WAN `tcp/80,443` to `192.168.100.2` (OPNsense WAN), but OPNsense has **no
> `rdr` rule** to hand that traffic to the web server at `10.0.50.x`. The web server is
> therefore not reachable from outside today.

## DHCP

No DHCP server on OPNsense. Only relays:

```
dhcrelay -i vtnet1_vlan30 10.0.10.2      # EMPLOYEES  → DC01
dhcrelay -i vtnet1_vlan99 10.0.10.2      # LAN        → DC01
```

- VLAN 10 (SERVER) and VLAN 20 (PKI) have **no relay** → static addressing required.
- `10.0.10.2` is DomainController01, which must be running and configured with a matching
  scope, or clients on VLAN 30/99 get no lease.

## DNS

`unbound` runs on OPNsense (`/usr/local/sbin/unbound -c /var/unbound/unbound.conf`).
Lab hosts should use `10.0.10.1` (OPNsense) or `10.0.10.2` (DC01) as resolver.
`10.0.40.1` is also reachable from any VLAN since inter-VLAN traffic is not filtered.

## Useful commands

```sh
ifconfig -a                     # interfaces, VLANs, addresses
netstat -rn -f inet             # routing table
pfctl -sr                       # rendered firewall rules
pfctl -sn                       # NAT rules (empty = no NAT)
pfctl -ss | grep <ip>           # connection states
configctl filter reload         # rebuild the ruleset after config edits
tcpdump -n -i vtnet0 icmp       # verify what actually leaves the WAN
```

## Screenshots

> [!example]- 📸 Screenshot — `12-opnsense-interfaces.png`
> OPNsense console banner listing every interface and its IPv4 address.
> Suggested file: `Screenshots/12-opnsense-interfaces.png`

> [!example]- 📸 Screenshot — `13-opnsense-rules.png`
> Firewall → Rules → LAN (or `pfctl -sr` output).
> Suggested file: `Screenshots/13-opnsense-rules.png`

> [!example]- 📸 Screenshot — `14-opnsense-nat.png`
> Firewall → NAT → Outbound showing the empty rule table.
> Suggested file: `Screenshots/14-opnsense-nat.png`
