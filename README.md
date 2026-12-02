# Enterprise Active Directory & PKI Infrastructure Lab

A documented home lab that builds a resilient, tiered enterprise identity infrastructure: two Windows Server domain controllers with replication and DHCP failover, a segmented network with a firewall and VLANs, and (planned) an internal two-tier PKI.

> [!NOTE]
> **These files were originally written as [Obsidian](https://obsidian.md) notes.** They are plain Markdown and readable on GitHub, but some Obsidian features display differently here:
> - `[[wikilinks]]` appear as plain text. Use the links in this README or browse the folders.
> - Callouts such as `> [!info]` and `> [!example]-` appear as ordinary quotes.
> - `AD & PKI diagram.canvas` is an Obsidian canvas and does not render on GitHub (the Mermaid diagrams do).
>
> For the best reading experience, clone the repository and open the folder as a vault in Obsidian.

## Lab overview

| | |
|---|---|
| **Servers** | 2 Windows Server 2022 domain controllers, 1 offline root CA, 1 online issuing CA (planned) |
| **Clients** | Employee workstations (Windows 11 / VPCS) |
| **Network** | MikroTik CHR (edge router), OPNsense (firewall), MikroTik CRS328 (switch), 4 VLANs + DMZ |
| **Tooling** | GNS3, VirtualBox, VMware (GNS3 VM), git, Obsidian |

```mermaid
flowchart TB
    INET(("Internet")) --- CHR["MikroTik CHR<br/>edge router · NAT"]
    CHR ---|"192.168.100.0/30"| FW["OPNsense<br/>firewall · DHCP relay"]
    FW ---|"802.1Q trunk"| SW["MikroTik CRS328<br/>switch"]
    FW ---|"untagged"| DMZ["DMZ 10.0.50.0/24<br/>Webserver"]

    SW --- V10
    SW --- V20
    SW --- V30
    SW --- V99

    subgraph V10["VLAN 10 · SERVER · 10.0.10.0/24"]
        DC1["DC01<br/>AD DS · DNS · DHCP active"]
        DC2["DC02<br/>AD DS · DNS · DHCP standby"]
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

## Practical exercises

1. **High availability** – Active Directory replication between two domain controllers and a DHCP failover relationship (hot standby), so clients keep getting IP addresses if one server fails.
2. **Internal PKI** – Active Directory Certificate Services with an offline root CA and an online issuing CA, issuing certificates through Group Policy so internal web apps run over HTTPS without warnings. *(planned)*
3. **Tiered security model** – Microsoft's administrative tiering (Tier 0 / 1 / 2) and LAPS for unique, rotated local administrator passwords. *(planned)*

## Status

| Area | Status |
|---|---|
| Network (GNS3, VLANs, routing, firewall) | in progress |
| Domain controllers (AD DS + DNS) | in progress |
| DHCP failover | in progress |
| PKI | planned |
| GPO certificate auto-enrolment | planned |
| Tiering model + LAPS | planned |

## Repository contents

```
.
├── Enterprise Active Directory & PKI Infrastructure.md   hub note (start here)
├── Lab Architecture.md                                   tools, VLAN plan, diagram
├── AD & PKI diagram.canvas                               Obsidian canvas diagram
├── Windows Server/                                       AD DS, DNS, DHCP failover (step by step)
│   └── Screenshots/
└── Network/                                              topology, VLANs, firewall, routing
    └── Screenshots/
```

### Start here

- [Hub note](Enterprise%20Active%20Directory%20%26%20PKI%20Infrastructure.md)
- [Lab Architecture](Lab%20Architecture.md)

### Windows Server

- [Windows Server Overview](Windows%20Server/Windows%20Server%20Overview.md)
- [01 Server Preparation](Windows%20Server/01%20Server%20Preparation.md)
- [02 DC01 - Forest Creation](Windows%20Server/02%20DC01%20-%20Forest%20Creation.md)
- [03 DC02 - Second Domain Controller](Windows%20Server/03%20DC02%20-%20Second%20Domain%20Controller.md)
- [04 DNS Configuration](Windows%20Server/04%20DNS%20Configuration.md)
- [05 DHCP and Failover](Windows%20Server/05%20DHCP%20and%20Failover.md)
- [06 Verification and Failover Test](Windows%20Server/06%20Verification%20and%20Failover%20Test.md)

### Network

- [Network Overview](Network/Network%20Overview.md)
- [Network Topology](Network/Network%20Topology.md)
- [VLANs & Subnets](Network/VLANs%20%26%20Subnets.md)
- [IP Addressing Plan](Network/IP%20Addressing%20Plan.md)
- [Routing and Internet Access](Network/Routing%20and%20Internet%20Access.md)
- [OPNsense Firewall](Network/OPNsense%20Firewall.md)
- [MikroTik CHR](Network/MikroTik%20CHR.md)
- [CRS328 Switch](Network/CRS328%20Switch.md)
- [Network Verification and Troubleshooting](Network/Network%20Verification%20and%20Troubleshooting.md)

## Notes

- The domain name `corp.local` is a lab value used throughout the Windows Server notes.
- Screenshot callouts (`📸 Screenshot`) name the image file each step expects. Missing screenshots are still being added.
- This is a lab environment. The firewall rules are intentionally permissive at this stage, as documented in the Network notes.
