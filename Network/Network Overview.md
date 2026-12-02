---
tags:
  - lab
  - network
  - gns3
  - opnsense
  - mikrotik
status: in-progress
updated: 2026-12-01
---

# Network Overview

Entry point for the **network** part of the [[Enterprise Active Directory & PKI Infrastructure]] lab.
Everything here was read from the running GNS3 lab (live device consoles), not from assumptions —
gaps are marked **⚠ unverified**.

> [!info] Scope
> This set of notes covers the transport layer of the lab: topology, VLANs, subnets, addressing,
> routing, internet access and the firewall. The Active Directory / PKI services themselves are
> documented separately.

## Design in one paragraph

The lab is a small enterprise edge built entirely in GNS3. A MikroTik CHR acts as the **edge
router** (WAN = internet uplink, LAN = transit network to the firewall). An **OPNsense** firewall
sits behind it as a *router-on-a-stick* and terminates a single 802.1Q trunk carrying four VLANs
(SERVER, PKI, EMPLOYEES, LAN). A MikroTik **CRS328** switch fans those VLANs out to the servers and
clients, with a dedicated DMZ leg hanging directly off the firewall. The domain controllers are
separate VirtualBox VMs joined to the switch; small GNS3 VPCS nodes stand in for employees, PKI
servers and a web server.

## Devices at a glance

| Role | Node | Platform | Runs on | Notes |
|---|---|---|---|---|
| Edge router / internet | `MikroTikCHR7.24.6(x86_64)-1` | RouterOS 7.24.6 (qemu) | GNS3 VM | NAT + port-forward to OPNsense |
| Firewall / inter-VLAN routing | `OPNsense25.7-1` | OPNsense 25.7 (qemu) | GNS3 VM | 4 NICs: WAN, trunk, DMZ, spare |
| Core switch | `MikroTikCRS328-24P-4S+7.8-1` | RouterOS 7.8 (qemu) | GNS3 VM | 28 adapters, 8 in use |
| Internet hand-off | `Internet-Uplink` | GNS3 *cloud* node | GNS3 VM eth1 | bridged into VMware NAT |
| Domain controller 1 | `DomainController01-1` | Windows Server (VirtualBox) | host | also the DHCP server |
| Domain controller 2 | `DomainController02-1` | Windows Server (VirtualBox) | host | |
| PKI root / issuer | `RootPKI`, `IssuePKI` | VPCS | host | |
| Employee clients | `Client01`, `Client)2` | VPCS | host | |
| Web server | `Webserver` | VPCS | host | DMZ |
| Web terminal | `webterm-1` | Docker | GNS3 VM | VNC console |

## Traffic flow

```mermaid
flowchart LR
    INET((Internet)) --- NAT["VMware NAT<br/>VMnet8 · 192.168.91.1"]
    NAT --- CLD["Cloud node<br/>Internet-Uplink"]
    CLD --- CHR["MikroTik CHR<br/>ether1 WAN · DHCP"]
    CHR ---|"192.168.100.0/30"| FW["OPNsense<br/>WAN 192.168.100.2"]
    FW ---|"802.1Q trunk · vtnet1"| SW["CRS328 switch"]
    SW --- SRV["VLAN 10 · SERVER<br/>10.0.10.0/24"]
    SW --- PKI["VLAN 20 · PKI<br/>10.0.20.0/24"]
    SW --- EMP["VLAN 30 · EMPLOYEES<br/>10.0.30.0/24"]
    SW --- LAN["VLAN 99 · LAN<br/>10.0.40.0/24"]
    FW --- DMZ["vtnet2 · DMZ<br/>10.0.50.0/24"]
```

The same path as text:

```
client / server → switch (access VLAN) → OPNsense 10.0.x.1
               → OPNsense WAN 192.168.100.2 → CHR 192.168.100.1
               → CHR ether1 (masquerade) → VMnet8 → internet
```

## Map of these notes

- [[Network Topology]] — nodes, links, switch ports, consoles
- [[VLANs & Subnets]] — the five networks and what lives in each
- [[IP Addressing Plan]] — every address in use, static vs DHCP
- [[Routing and Internet Access]] — route tables, NAT, the internet path
- [[OPNsense Firewall]] — interface assignment, pf rules, DHCP relay, DNS
- [[MikroTik CHR]] — edge router configuration (full export)
- [[CRS328 Switch]] — switching layer, trunk/access ports, open questions
- [[Network Verification and Troubleshooting]] — test commands, results, known issues

## Screenshots

> [!example]- 📸 Screenshot — `01-gns3-workspace.png`
> Full GNS3 workspace: all 12 nodes and their links, names readable.
> Suggested file: `Screenshots/01-gns3-workspace.png`

> [!example]- 📸 Screenshot — `02-lab-canvas.png`
> The Obsidian canvas `AD & PKI diagram.canvas` with the network section expanded.
> Suggested file: `Screenshots/02-lab-canvas.png`
