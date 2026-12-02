---
tags:
  - lab
  - network
  - addressing
status: in-progress
updated: 2026-12-01
---

# IP Addressing Plan

Part of [[Network Overview]]. Values marked **⚠** are inferred, not read from the device.

## Infrastructure addresses

| Device | Interface | Address | Method |
|---|---|---|---|
| OPNsense | `vtnet0` (WAN) | `192.168.100.2/30` | static |
| OPNsense | `vtnet1_vlan10` | `10.0.10.1/24` | static |
| OPNsense | `vtnet1_vlan20` | `10.0.20.1/24` | static |
| OPNsense | `vtnet1_vlan30` | `10.0.30.1/24` | static |
| OPNsense | `vtnet1_vlan99` | `10.0.40.1/24` | static |
| OPNsense | `vtnet2` (DMZ) | `10.0.50.1/24` | static |
| OPNsense | `vtnet3` | — | unconnected |
| CHR | `ether2` | `192.168.100.1/30` | static |
| CHR | `ether1` | `192.168.91.131/24` | DHCP from VMware NAT |
| CRS328 | management | **⚠ unknown** | not verified |

## Hosts

| Host | VLAN | Address | Method | Notes |
|---|---|---|---|---|
| DomainController01 | 10 | `10.0.10.2` | static (assumed) | also the **DHCP server** — the relay target |
| DomainController02 | 10 | `10.0.10.x` ⚠ | static | |
| RootPKI | 20 | `10.0.20.x` ⚠ | static | |
| IssuePKI | 20 | `10.0.20.x` ⚠ | static | |
| Client01 | 30 | DHCP ⚠ | via relay → `10.0.10.2` | VPCS startup file has **no** IP configured |
| Client)2 | 30 | DHCP ⚠ | via relay → `10.0.10.2` | VPCS startup file has **no** IP configured |
| Webserver | DMZ | `10.0.50.x` ⚠ | static | published through CHR dstnat → OPNsense |
| webterm-1 | ? | DHCP ⚠ | | Docker node, VLAN unknown |

> [!warning] The VPCS nodes have no saved addressing
> Every `startup.vpc` file contains only `set pcname <name>`; the `dhcp` and `ip` lines are
> commented out. On a fresh start the VPCs come up with `0.0.0.0` and depend entirely on
> DHCP — which today means DC01 must be running and serving leases.

## Address families in use

| Range | Where | Comment |
|---|---|---|
| `10.0.10.0/24` | SERVER | DCs, DNS, DHCP |
| `10.0.20.0/24` | PKI | isolated CAs |
| `10.0.30.0/24` | EMPLOYEES | clients |
| `10.0.40.0/24` | LAN | admin |
| `10.0.50.0/24` | DMZ | web server |
| `192.168.100.0/30` | transit | CHR ↔ OPNsense |
| `192.168.91.0/24` | uplink | VMware NAT |
| `192.168.18.0/24` | host-only | GNS3 VM management |
| `192.168.1.0/24` | physical Wi-Fi | the PC's real LAN |

## Suggested conventions (to complete)

| Kind | Suggestion |
|---|---|
| Gateways | `.1` of each subnet (already the case) |
| Domain controllers | `10.0.10.10`, `10.0.10.11` |
| PKI | `10.0.20.10` (root), `10.0.20.11` (issuer) |
| DHCP pool | `10.0.30.100 – 10.0.30.200` |
| Static / infrastructure | below `.100` |
| Web server | `10.0.50.10` |

## Screenshots

> [!example]- 📸 Screenshot — `07-dc-ipconfig.png`
> `ipconfig /all` on DomainController01 showing static IP, gateway `10.0.10.1`, DNS.
> Suggested file: `Screenshots/07-dc-ipconfig.png`

> [!example]- 📸 Screenshot — `08-dhcp-scope.png`
> Windows Server DHCP console with the scope for `10.0.30.0/24`.
> Suggested file: `Screenshots/08-dhcp-scope.png`
