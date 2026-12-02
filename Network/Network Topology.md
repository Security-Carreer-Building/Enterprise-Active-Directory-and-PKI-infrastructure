---
tags:
  - lab
  - network
  - gns3
  - topology
status: in-progress
updated: 2026-12-01
---

# Network Topology

Part of [[Network Overview]].

The project is `C:\Users\brend\GNS3\projects\Enterprise-AD-and_PKI\Enterprise-AD-and_PKI.gns3`
(project id `a5b7c728-122d-4d09-9329-31d4a3b314e0`), **12 nodes / 11 links**.

Two compute locations are in play, which matters when troubleshooting:

- **GNS3 VM** (`192.168.18.128`, VMware guest, Ubuntu) runs the qemu appliances, the Docker node
  and every cloud/uplink node.
- **Local host** (`BrendanPC`) runs the VPCS nodes and the VirtualBox domain controllers.

## Nodes

| Node | Type | Compute | Console | Role |
|---|---|---|---|---|
| `MikroTikCHR7.24.6(x86_64)-1` | qemu | GNS3 VM | `192.168.18.128:5003` | edge router / NAT |
| `OPNsense25.7-1` | qemu | GNS3 VM | `192.168.18.128:5006` ⚠ | firewall, VLAN gateway |
| `MikroTikCRS328-24P-4S+7.8-1` | qemu | GNS3 VM | `192.168.18.128:5002` | L2 switch |
| `Internet-Uplink` | cloud | GNS3 VM | — | bound to VM `eth1` (VMnet8) |
| `webterm-1` | docker | GNS3 VM | VNC `192.168.18.128:5900` | troubleshooting shell |
| `DomainController01-1` | virtualbox | host | none | DC01 + DHCP server |
| `DomainController02-1` | virtualbox | host | none | DC02 |
| `Client01` | vpcs | host | `:5006` ⚠ | employee workstation |
| `Client)2` | vpcs | host | `:5008` | employee workstation |
| `RootPKI` | vpcs | host | `:5010` | PKI root |
| `IssuePKI` | vpcs | host | `:5004` | PKI issuing CA |
| `Webserver` | vpcs | host | `:5012` | DMZ web server |

> [!warning] Console port collision
> `OPNsense25.7-1` and `Client01` are both assigned telnet port **5006**. Opening Client01's
> console lands you on the firewall. One of the two must be renumbered.

## Links

| # | Endpoint A | Endpoint B | Carries |
|---|---|---|---|
| 1 | `Internet-Uplink` port `eth1` (port 1) | CHR `ad0` / `ether1` | internet uplink, DHCP + masquerade |
| 2 | CHR `ad1` / `ether2` | OPNsense `ad0` / `vtnet0` | transit `192.168.100.0/30` |
| 3 | OPNsense `ad1` / `vtnet1` | CRS328 `ad0` | **802.1Q trunk** (VLAN 10/20/30/99) |
| 4 | OPNsense `ad2` / `vtnet2` | `Webserver` `ad0` | DMZ `10.0.50.0/24`, untagged |
| 5 | CRS328 `ad1` | `DomainController01-1` `ad0` | SERVER VLAN ⚠ |
| 6 | CRS328 `ad2` | `DomainController02-1` `ad0` | SERVER VLAN ⚠ |
| 7 | CRS328 `ad4` | `RootPKI` `ad0` | PKI VLAN ⚠ |
| 8 | CRS328 `ad5` | `IssuePKI` `ad0` | PKI VLAN ⚠ |
| 9 | CRS328 `ad7` | `Client01` `ad0` | EMPLOYEES VLAN ⚠ |
| 10 | CRS328 `ad8` | `Client)2` `ad0` | **VLAN 30 confirmed by test** |
| 11 | CRS328 `ad10` | `webterm-1` `ad0` | unknown VLAN ⚠ |

⚠ = port VLAN membership not yet read from the switch (see [[CRS328 Switch]]).

## Switch port map (fill in as verified)

| Switch port | Physical port | Connected device | Mode | VLAN | Verified |
|---|---|---|---|---|---|
| ad0 | 1 (SFP+) | OPNsense trunk | trunk | 10, 20, 30, 99 tagged | yes (observed) |
| ad1 | 2 | DomainController01 | access | 10 (assumed) | no |
| ad2 | 3 | DomainController02 | access | 10 (assumed) | no |
| ad4 | 5 | RootPKI | access | 20 (assumed) | no |
| ad5 | 6 | IssuePKI | access | 20 (assumed) | no |
| ad7 | 8 | Client01 | access | 30 (assumed) | no |
| ad8 | 9 | Client)2 | access | **30** | yes (ping test) |
| ad10 | 11 | webterm-1 | access | 99 (assumed) | no |

## Virtual networking on the host

| VMnet | Subnet | VMs | Purpose |
|---|---|---|---|
| VMnet1 (host-only) | `192.168.18.0/24` | GNS3 VM `eth0` = `192.168.18.128` | GNS3 management/proxy traffic |
| VMnet8 (NAT) | `192.168.91.0/24` | GNS3 VM `eth1` = `192.168.91.128`, CHR `ether1` | **internet egress** |
| host Wi-Fi | `192.168.1.0/24` | — | real internet path of the PC |

VMware NAT gateway is `192.168.91.2`, DHCP range `192.168.91.128 – 192.168.91.254`.

## Screenshots

> [!example]- 📸 Screenshot — `03-gns3-nodes.png`
> GNS3 "Nodes" panel / workspace with device names and link labels visible.
> Suggested file: `Screenshots/03-gns3-nodes.png`

> [!example]- 📸 Screenshot — `04-switch-portmap.png`
> GNS3 link dialog or the switch's `/interface bridge port print` output.
> Suggested file: `Screenshots/04-switch-portmap.png`
