---
tags:
  - lab
  - network
  - mikrotik
  - routing
  - switch
status: in-progress
updated: 2026-12-01
---

# CRS328 Switch

Part of [[Network Overview]]. Node `MikroTikCRS328-24P-4S+7.8-1`, RouterOS **7.8 (stable)**,
qemu on the GNS3 VM, console `192.168.18.128:5002`.

## Role

Layer-2 core. Carries one 802.1Q trunk to OPNsense and provides access ports for every lab
host. The device template exposes **28 adapters**; 8 are used.

## What is verified

| Fact | Evidence |
|---|---|
| `ad0` is the trunk to OPNsense `vtnet1` | GNS3 link + tagged VLANs working end to end |
| `ad8` is an access port in **VLAN 30** | VPC with `10.0.30.50/24` reached `10.0.30.1` and the internet |
| The switch is VLAN-configured | untagged VPC traffic reached a tagged OPNsense sub-interface |
| RouterOS 7.8, login required | console banner `MikroTik 7.8 (stable)` |

## What is NOT verified

The switch requires a login; `admin` with a blank password is rejected, and no credentials are
stored in the GNS3 project or server config. Therefore **unknown**:

- bridge name and bridge-VLAN-filtering state
- per-port PVIDs / tagged-untagged membership for `ad1, ad2, ad4, ad5, ad7, ad10`
- switch management IP and whether a DHCP server runs on it
- STP / RSTP state
- whether `ad0` really carries 10, 20, 30, 99 or a subset

## How to fill the gap

Log in on `console 5002` and run:

```
/interface bridge print
/interface bridge vlan print
/interface bridge port print
/interface ethernet print
/ip address print
/ip dhcp-server print
/system identity print
```

Then paste the output here and complete the table in [[Network Topology]].

A one-shot export that captures everything:

```
/export
```

## Expected configuration (to confirm)

Typical RouterOS bridge-with-VLAN-filtering setup for this lab:

```
/interface bridge
add name=bridge1 vlan-filtering=yes

/interface bridge port
add bridge=bridge1 interface=ether1   pvid=10
add bridge=bridge1 interface=ether2   pvid=10
add bridge=bridge1 interface=ether3   pvid=20
add bridge=bridge1 interface=ether4   pvid=20
add bridge=bridge1 interface=ether7   pvid=30
add bridge=bridge1 interface=ether8   pvid=30
add bridge=bridge1 interface=ether10  pvid=99
add bridge=bridge1 interface=sfp-sfpplus1  pvid=1   # trunk to OPNsense

/interface bridge vlan
add bridge=bridge1 tagged=sfp-sfpplus1 vlan-ids=10,20,30,99
add bridge=bridge1 untagged=ether1,ether2          vlan-ids=10
add bridge=bridge1 untagged=ether3,ether4          vlan-ids=20
add bridge=bridge1 untagged=ether7,ether8          vlan-ids=30
add bridge=bridge1 untagged=ether10                vlan-ids=99
```

⚠ This is an *example of a correct pattern*, not a dump of the device.



## Screenshots

> [!example]- 📸 Screenshot — `17-switch-bridge.png`
> `/interface bridge print` and `/interface bridge vlan print` on the CRS328.
> Suggested file: `Screenshots/17-switch-bridge.png`

> [!example]- 📸 Screenshot — `18-switch-ports.png`
> `/interface bridge port print` showing PVIDs per port.
> Suggested file: `Screenshots/18-switch-ports.png`
