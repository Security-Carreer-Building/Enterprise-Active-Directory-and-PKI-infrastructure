---
tags:
  - lab
  - hub
  - active-directory
  - pki
status: in-progress
updated: 2026-12-01
---

# Enterprise Active Directory & PKI Infrastructure

> [!abstract] Goal
> Move beyond a single domain controller toward a **resilient, tiered enterprise identity architecture**:
> two domain controllers that back each other up, an internal two-tier PKI, and an administrative
> tiering model with unique local admin passwords.

## Lab at a glance

| | |
|---|---|
| **Servers** | 2 Windows Server 2022 domain controllers (primary + secondary), 1 offline root CA, 1 online issuing CA |
| **Clients** | Employee workstations (Windows 11 / VPCS) |
| **Network** | GNS3: MikroTik CHR (edge) → OPNsense (firewall) → MikroTik CRS328 (switch), 4 VLANs + DMZ |
| **Tooling** | VirtualBox, GNS3, git, Obsidian |
| **Diagram** | [[AD & PKI diagram.canvas]] |

## Practical exercises

### 1. High availability
Configure Active Directory replication between two domain controllers and implement a DHCP failover
cluster, so clients keep receiving IP addresses even if one server becomes unavailable.

→ [[Windows Server Overview]]

### 2. Internal PKI (Certificate Authority)
Deploy Active Directory Certificate Services (AD CS) with a two-tier hierarchy (offline root CA +
online issuing CA). Issue SSL/TLS certificates automatically through Group Policy (GPO) so internal
web applications run over HTTPS without browser warnings.

→ *Not started*

### 3. Tiered security model
Apply Microsoft's administrative tiering model (**Tier 0** domain controllers, **Tier 1** member
servers, **Tier 2** workstations) and use **LAPS** so every workstation has a unique,
automatically rotated local administrator password.

→ *Not started*

## Progress

| Area | Status | Notes |
|---|---|---|
| Network (GNS3, VLANs, routing, firewall) | 🟡 in progress | see [[Network Overview]] — known issues tracked there |
| Domain controllers (AD DS + DNS) | 🟡 in progress | [[02 DC01 - Forest Creation]], [[03 DC02 - Second Domain Controller]] |
| DHCP failover | 🟡 in progress | [[05 DHCP and Failover]] — OPNsense relay and failover test still to do |
| PKI (offline root + issuing CA) | ⚪ planned | VLAN 20 is ready |
| GPO certificate auto-enrolment | ⚪ planned | |
| Tiering model + LAPS | ⚪ planned | |

## Documentation map

### Architecture
- [[Lab Architecture]] — tools, VLAN plan, hosts, diagram

### Windows Server
- [[Windows Server Overview]]
- [[01 Server Preparation]]
- [[02 DC01 - Forest Creation]]
- [[03 DC02 - Second Domain Controller]]
- [[04 DNS Configuration]]
- [[05 DHCP and Failover]]
- [[06 Verification and Failover Test]]

### Network
- [[Network Overview]]
- [[Network Topology]]
- [[VLANs & Subnets]]
- [[IP Addressing Plan]]
- [[Routing and Internet Access]]
- [[OPNsense Firewall]]
- [[MikroTik CHR]]
- [[CRS328 Switch]]
- [[Network Verification and Troubleshooting]]
