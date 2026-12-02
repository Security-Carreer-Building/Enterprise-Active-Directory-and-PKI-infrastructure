---
tags:
  - lab
  - network
  - routing
  - nat
  - internet
status: in-progress
updated: 2026-12-01
---

# Routing and Internet Access

Part of [[Network Overview]]. Companion notes: [[MikroTik CHR]], [[OPNsense Firewall]].

## Topology of the path

```
host / client           OPNsense                CHR                     VMware
10.0.x.0/24  ──▶  10.0.x.1 ──▶ 192.168.100.2 ──▶ 192.168.100.1 ──▶ 192.168.91.131 ──▶ 192.168.91.1 ──▶ internet
                                                        (masquerade out ether1)
```

## OPNsense routing table

```
default            192.168.100.1   UGS  vtnet0
10.0.10.0/24       link#9          U    vtnet1_vlan10
10.0.20.0/24       link#10         U    vtnet1_vlan20
10.0.30.0/24       link#11         U    vtnet1_vlan30
10.0.40.0/24       link#12         U    vtnet1_vlan99
10.0.50.0/24       link#3          U    vtnet2
192.168.100.0/30   link#1          U    vtnet0
```

Default route points at the CHR. There are **no static routes and no gateway objects** in the
config — the WAN gateway `192.168.100.1` exists only as that default route.

## CHR routing table

```
DAd  0.0.0.0/0         192.168.91.2     distance 1     (from DHCP)
As   10.0.0.0/8        192.168.100.2    distance 1     (static, added 2026-12-01)
DAc  192.168.91.0/24   ether1
DAc  192.168.100.0/30  ether2
```

## NAT

| Device | Rule | Status |
|---|---|---|
| CHR | `chain=srcnat action=masquerade out-interface=ether1` | active — does the internet NAT |
| CHR | `chain=dstnat dst-port=80,443 in-interface=ether1 → 192.168.100.2` | active — publishes the web server toward OPNsense |
| OPNsense | outbound mode = `automatic`, **zero generated rules** | effectively **no NAT** |

> [!warning] Why this matters
> OPNsense does **not** translate lab addresses. A packet from `10.0.30.50` leaves the WAN
> still sourced `10.0.30.50` (confirmed with `tcpdump -i vtnet0`). The CHR masquerades it to
> `192.168.91.131`, so the internet sees the CHR — but the **reply** comes back to the CHR
> addressed to `10.0.30.50`, and the CHR only knows how to return it because of the
> `10.0.0.0/8 via 192.168.100.2` route.
>
> Remove that route and the lab becomes **one-way**: outbound works, replies are dropped
> into the default route toward the internet.

## The two faults that were fixed

**1. No uplink at all.** `CHR ether1` had a DHCP client configured (`add-default-route=yes`)
but the port was connected to nothing, so the client sat in `status=stopped` ("Interface not
active") and no default route existed.

*Fix:* an `Internet-Uplink` **cloud node** bound to the GNS3 VM's `eth1` (VMware NAT), linked
to `CHR ad0`. CHR obtained `192.168.91.131/24`, gateway `192.168.91.2`, automatically.

**2. No return path.** Because OPNsense does not NAT (see above), the CHR had no route to the
lab subnets and sent replies back out its WAN.

*Fix:* `/ip route add dst-address=10.0.0.0/8 gateway=192.168.100.2 comment=lab-subnets-via-OPNsense`

## Two valid designs

| | A — routed edge (current) | B — firewall NAT (recommended long term) |
|---|---|---|
| Internet NAT | on the CHR | on OPNsense |
| OPNsense needs | nothing extra | a **WAN gateway object** so automatic outbound NAT generates rules |
| CHR needs | the `10.0.0.0/8` return route | no lab route |
| Wire source address | `10.0.x.y` until the CHR | `192.168.100.2` |
| Realism | router on a stick, router does NAT | classic edge firewall |

To move to **B**: System → Gateways → add `WAN_GW` = `192.168.100.1` on `wan`, then
Firewall → NAT → Outbound = Automatic (rules appear), then delete the CHR route.

## Verification (2026-12-01, 17:55)

| Test | Command | Result |
|---|---|---|
| CHR → internet | `/ping 8.8.8.8 count=3` | 3/3, ~16 ms |
| CHR → DNS | `/ping google.com count=2` | resolves, ~110 ms |
| VPC on VLAN 30 | `ping 8.8.8.8` | 3/3, 21–36 ms |
| VPC name resolution | `ping google.com` | resolves + replies |
| SERVER subnet source | OPNsense `ping -S 10.0.10.1 8.8.8.8` | 2/2, 14–26 ms |
| LAN subnet source | OPNsense `ping -S 10.0.40.1 8.8.8.8` | 2/2, 18–21 ms |

## Quick test recipe

```
# from any lab host
ping 8.8.8.8
ping google.com

# from the CHR
/ip address print          → ether1 should hold 192.168.91.x
/ip route print            → 0.0.0.0/0 via 192.168.91.2
/ip dhcp-client print      → status=bound
```

## Screenshots

> [!example]- 📸 Screenshot — `09-chr-routes.png`
> CHR terminal showing `/ip route print` with the DHCP default route and the static `/8`.
> Suggested file: `Screenshots/09-chr-routes.png`

> [!example]- 📸 Screenshot — `10-ping-internet.png`
> A successful `ping 8.8.8.8` + `ping google.com` from a lab client.
> Suggested file: `Screenshots/10-ping-internet.png`

> [!example]- 📸 Screenshot — `11-cloud-node.png`
> GNS3 cloud node properties showing it bound to the GNS3 VM's `eth1`.
> Suggested file: `Screenshots/11-cloud-node.png`
