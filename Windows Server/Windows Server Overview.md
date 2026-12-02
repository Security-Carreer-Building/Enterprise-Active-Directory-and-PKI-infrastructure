---
tags:
  - lab
  - windows-server
  - active-directory
  - dns
  - dhcp
status: in-progress
updated: 2026-12-01
---

# Windows Server Overview

Entry point for the **Windows Server** part of the [[Enterprise Active Directory & PKI Infrastructure]] lab.
The network underneath it is documented in [[Network Overview]].

> [!info] Scope
> Two Windows Server 2022 domain controllers on VLAN 10. **DC01** is the primary. **DC02** is the
> fallback: it carries a replica of Active Directory and DNS, and takes over DHCP if DC01 fails.

> [!warning] Replace the placeholder domain name
> These notes use **`corp.local`** (NetBIOS `CORP`). If you chose another domain name, replace it
> everywhere (Find and replace in the vault: `Ctrl+Shift+F`, or `Ctrl+H` in the open note).

## Design in one paragraph

DC01 is promoted first and creates the forest. DC02 joins that domain and is promoted as an
**additional domain controller**, so it is not a copy of DC01: both are writable peers and Active
Directory replicates between them in both directions. DNS zones are stored **inside** Active
Directory, so they replicate for free. DHCP is the only service that needs its own mechanism, the
**DHCP failover** feature, configured in **hot standby** mode (DC01 active, DC02 standby).
Clients in other VLANs reach both servers through the **DHCP relay** on OPNsense.

## Servers

| Server | VLAN | IP | Roles | DHCP state |
|---|---|---|---|---|
| `DC01` (DomainController01) | 10 | `10.0.10.11/24` | AD DS (first DC, forest root), DNS, Global Catalog, DHCP | **active** |
| `DC02` (DomainController02) | 10 | `10.0.10.12/24` | AD DS (additional DC), DNS, Global Catalog, DHCP | **standby** |

Both: Windows Server 2022, Desktop Experience (GUI), VirtualBox, gateway `10.0.10.1`.

## Key values

| Item | Value |
|---|---|
| Domain / NetBIOS | `corp.local` / `CORP` |
| DNS servers handed to clients | `10.0.10.11`, `10.0.10.12` |
| DNS forwarder | `10.0.10.1` (OPNsense Unbound), or `1.1.1.1` / `8.8.8.8` |
| DHCP scope: EMPLOYEE (VLAN 30) | `10.0.30.100 – 10.0.30.200`, router `10.0.30.1` |
| DHCP scope: LAN (VLAN 99) | `10.0.40.100 – 10.0.40.200`, router `10.0.40.1` |
| DHCP failover relationship | `DC01-DC02`, hot standby, 5 % reserve |
| Static addressing (no DHCP) | VLAN 10 SERVER, VLAN 20 PKI, DMZ |

## How the redundancy works

| Service | Mechanism | If DC01 fails |
|---|---|---|
| **Active Directory** | multi-master replication between both DCs | DC02 keeps authenticating logins from its own copy of the directory |
| **DNS** | AD-integrated zones, replicated with AD | clients fall back to the second DNS server in their configuration |
| **DHCP** | DHCP failover, hot standby | DC02 renews existing leases and serves new clients, see [[06 Verification and Failover Test]] |

```mermaid
flowchart LR
    CL["Clients<br/>VLAN 30 / 99"] -->|"DHCP broadcast"| FW["OPNsense<br/>DHCP relay"]
    FW -->|"relay"| DC1
    FW -->|"relay"| DC2
    subgraph V10["VLAN 10 · SERVER · 10.0.10.0/24"]
        DC1["DC01 · 10.0.10.11<br/>AD DS · DNS · DHCP active"]
        DC2["DC02 · 10.0.10.12<br/>AD DS · DNS · DHCP standby"]
        DC1 <-->|"AD + DNS replication"| DC2
        DC1 <-.->|"DHCP failover"| DC2
    end
```

> [!note] What is not redundant
> The five **FSMO roles** (schema master, domain naming master, PDC emulator, RID master,
> infrastructure master) stay on DC01. Daily logins and DNS keep working without it, but for a long
> outage you would transfer or seize them on DC02. See [[06 Verification and Failover Test]].

## Build order

Follow the notes in order; each one assumes the previous one is finished.

| # | Note | Status |
|---|---|---|
| 1 | [[01 Server Preparation]] — static IPs, computer names | ✅ |
| 2 | [[02 DC01 - Forest Creation]] — roles, new forest | ✅ |
| 3 | [[03 DC02 - Second Domain Controller]] — join and promote | ✅ |
| 4 | [[04 DNS Configuration]] — client DNS order, forwarders | ✅ |
| 5 | [[05 DHCP and Failover]] — scopes, failover, OPNsense relay | 🟡 scopes and failover in progress, OPNsense relay to do |
| 6 | [[06 Verification and Failover Test]] — checks and the shutdown test | ⚪ to do |

> [!tip] Keep this table honest
> Change the status icons as you finish each part: ✅ done, 🟡 in progress, ⚪ to do.

## Screenshots

All screenshots for this part are listed in [[Windows Server Screenshots]].
