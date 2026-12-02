---
tags:
  - lab
  - architecture
status: in-progress
updated: 2026-12-01
---

# Lab Architecture

Part of [[Enterprise Active Directory & PKI Infrastructure]].

## Tools

| Purpose | Tool |
|---|---|
| Hypervisor (Windows VMs) | VirtualBox |
| Hypervisor (GNS3 VM) | VMware |
| Network simulation | GNS3 |
| Versioning | git |
| Documentation | Obsidian |

## Operating system images

| Image | Used for |
|---|---|
| Windows Server 2022 (Desktop Experience) | domain controllers, PKI servers |
| Windows 11 | employee clients |
| Ubuntu | GNS3 VM, utility hosts |
| MikroTik RouterOS | edge router (CHR), switch (CRS328) |
| OPNsense | firewall and inter-VLAN routing |

## Network design

The network is split into segments so each kind of system sits in its own trust zone.

| Segment | VLAN | Subnet | Gateway | Purpose |
|---|---|---|---|---|
| **SERVER** | 10 | `10.0.10.0/24` | `10.0.10.1` | domain controllers: AD DS, DNS, DHCP |
| **PKI** | 20 | `10.0.20.0/24` | `10.0.20.1` | root CA and issuing CA |
| **EMPLOYEE** | 30 | `10.0.30.0/24` | `10.0.30.1` | internal employees' workstations |
| **LAN (admin)** | 99 | `10.0.40.0/24` | `10.0.40.1` | administration and firewall GUI |
| **DMZ** | — | `10.0.50.0/24` | `10.0.50.1` | web server, untagged |

> [!warning] PKI segment
> The PKI segment holds the most sensitive servers of the lab (especially the offline root CA).
> It must be protected by proper security measures: no path from user VLANs except through the
> firewall, and the root CA powered off when not in use.

## Diagram

```mermaid
flowchart TB
    INET(("☁️ Internet")) --- CHR["MikroTik CHR<br/>edge router · NAT"]
    CHR ---|"192.168.100.0/30"| FW["OPNsense<br/>firewall · DHCP relay"]
    FW ---|"802.1Q trunk"| SW["MikroTik CRS328<br/>switch"]
    FW ---|"untagged"| DMZ["DMZ 10.0.50.0/24<br/>Webserver"]

    SW --- V10
    SW --- V20
    SW --- V30
    SW --- V99

    subgraph V10["VLAN 10 · SERVER · 10.0.10.0/24"]
        DC1["DC01 · 10.0.10.11<br/>AD DS · DNS · DHCP active"]
        DC2["DC02 · 10.0.10.12<br/>AD DS · DNS · DHCP standby"]
    end
    subgraph V20["VLAN 20 · PKI · 10.0.20.0/24"]
        ROOT["RootPKI<br/>offline root CA"]
        ISS["IssuePKI<br/>issuing CA"]
    end
    subgraph V30["VLAN 30 · EMPLOYEE · 10.0.30.0/24"]
        C1["Client01"]
        C2["Client02"]
    end
    subgraph V99["VLAN 99 · LAN · 10.0.40.0/24"]
        WT["Webterm / admin"]
    end

    DC1 <-->|"replication + DHCP failover"| DC2
```

The same layout, drawn as a canvas: [[AD & PKI diagram.canvas]].

## Where each part is documented

| Topic | Note |
|---|---|
| Topology, switch ports, consoles | [[Network Topology]] |
| VLANs and subnets | [[VLANs & Subnets]] |
| Every address in use | [[IP Addressing Plan]] |
| Firewall, NAT, DHCP relay | [[OPNsense Firewall]] |
| AD DS, DNS, DHCP failover | [[Windows Server Overview]] |
