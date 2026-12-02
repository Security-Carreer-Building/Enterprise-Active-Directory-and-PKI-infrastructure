---
tags:
  - lab
  - network
  - mikrotik
  - routeros
  - router
status: in-progress
updated: 2026-12-01
---

# MikroTik CHR

Part of [[Network Overview]]. Node `MikroTikCHR7.24.6(x86_64)-1`, RouterOS **7.24.6 (long-term)**,
qemu on the GNS3 VM, console `192.168.18.128:5003`.

## Role

The CHR is the **edge router**: it takes the internet hand-off from the GNS3 cloud node, NATs the
lab behind it, and connects to the firewall over a `/30` transit network. It also publishes
`tcp/80,443` toward OPNsense.

```
ether1 ── Internet-Uplink (cloud, VMnet8)    192.168.91.131/24 DHCP
ether2 ── OPNsense WAN                       192.168.100.1/30 static
ether3-8  unused
```

## Full export (verbatim, 2026-12-01)

```
# by RouterOS 7.24.6
/interface ethernet
set [ find default-name=ether1 ] disable-running-check=no
set [ find default-name=ether2 ] disable-running-check=no
... (ether3-8, all default)

/ip address
add address=192.168.100.1/30 interface=ether2 network=192.168.100.0

/ip dhcp-client
add interface=ether1 name=client1

/ip firewall nat
add action=masquerade chain=srcnat out-interface=ether1
add action=dst-nat chain=dstnat dst-port=80,443 in-interface=ether1 protocol=tcp \
    to-addresses=192.168.100.2

/ip route
add comment=lab-subnets-via-OPNsense dst-address=10.0.0.0/8 gateway=192.168.100.2
```

Dynamic state (not in the export because it comes from DHCP):

```
/ip address   1 D 192.168.91.131/24  ether1
/ip route     DAd 0.0.0.0/0          gateway 192.168.91.2   distance 1
              DAc 192.168.91.0/24    ether1
```

`/ip firewall filter` is **empty** — no filtering on the router.

## What each rule does

| Config | Purpose |
|---|---|
| `dhcp-client interface=ether1` | obtains uplink address + default route from VMware NAT |
| `srcnat masquerade out=ether1` | NAT for everything leaving to the internet |
| `dstnat 80,443 → 192.168.100.2` | publishes the web service toward OPNsense's WAN |
| `dst=10.0.0.0/8 via 192.168.100.2` | **return path into the lab** — required because OPNsense does not NAT |

## Verification commands

```
/ip address print
/ip route print
/ip dhcp-client print detail      → status=bound
/ip firewall nat print stats      → masquerade counters should climb
/ping 8.8.8.8 count=3
/tool sniffer quick interface=ether2 ip-protocol=icmp     (live packet view)
```

## Notes / gotchas

- The uplink is **DHCP**, so the CHR's WAN address can change (`192.168.91.131` at the time of
  writing). Nothing in the lab pins it, which is fine because the firewall reaches it as
  `192.168.100.1` on the static side.
- The console now asks for a login (`admin` + password). At the time of the configuration dump
  the session was already open, so the password was never needed; record it here when known.
- `ether1` and `ether2` are the only ports that ever showed `R` (running).

## Screenshots

> [!example]- 📸 Screenshot — `15-chr-interfaces.png`
> CHR terminal: `/interface print` and `/ip address print`.
> Suggested file: `Screenshots/15-chr-interfaces.png`

> [!example]- 📸 Screenshot — `16-chr-nat.png`
> CHR terminal: `/ip firewall nat print` (masquerade + dst-nat).
> Suggested file: `Screenshots/16-chr-nat.png`
