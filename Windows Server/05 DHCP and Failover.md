---
tags:
  - lab
  - windows-server
  - dhcp
  - failover
status: in-progress
updated: 2026-12-01
---

# 05 DHCP and Failover

Part of [[Windows Server Overview]]. Previous: [[04 DNS Configuration]]. Next: [[06 Verification and Failover Test]].

> [!info] Goal
> DC01 serves DHCP for the employee and admin VLANs. DC02 holds a replica of the scopes and takes
> over when DC01 stops. OPNsense relays client requests to **both** servers.

## Design

| | |
|---|---|
| Failover mode | **Hot standby**: DC01 active, DC02 standby |
| Relationship name | `DC01-DC02` |
| Reserve for standby | 5 % of each pool |
| Scopes | VLAN 30 EMPLOYEE, VLAN 99 LAN |
| No scope | VLAN 10 SERVER, VLAN 20 PKI, DMZ: static addressing by design |

| Scope | Range | Router (003) | DNS (006) | Domain (015) |
|---|---|---|---|---|
| `VLAN30-EMPLOYEE` | `10.0.30.100 – 10.0.30.200` | `10.0.30.1` | `10.0.10.11`, `10.0.10.12` | `corp.local` |
| `VLAN99-LAN` | `10.0.40.100 – 10.0.40.200` | `10.0.40.1` | `10.0.10.11`, `10.0.10.12` | `corp.local` |

## Step 1: authorize the DHCP servers

On **both** DCs:

1. **Server Manager** → click the **yellow flag** → **Complete DHCP configuration**.
2. **Next** → **Commit** → **Close**.

This creates the DHCP security groups and authorizes the server in Active Directory. An
unauthorized DHCP server on a domain refuses to hand out leases.

> [!example]- 📸 Screenshot — `ws-14-dhcp-authorized.png`
> DHCP console (**Tools → DHCP**) showing the server with a green arrow.
> Suggested file: `Screenshots/ws-14-dhcp-authorized.png`

## Step 2: create the scopes (DC01 only)

Repeat for each scope in the table above.

1. **Tools** → **DHCP**. Expand `dc01.corp.local`.
2. Right-click **IPv4** → **New Scope...** → **Next**.
3. Name: `VLAN30-EMPLOYEE` → **Next**.
4. Start IP, End IP and Length `24` from the table → **Next**.
5. *Add Exclusions*: skip → **Next**. *Lease Duration*: leave 8 days → **Next**.
6. Select **Yes, I want to configure these options now** → **Next**.
7. *Router*: enter the router IP → **Add** → **Next**.
8. *Domain Name and DNS Servers*: parent domain `corp.local`; add `10.0.10.11` → **Add**, then
   `10.0.10.12` → **Add** → **Next**.
9. *WINS*: leave blank → **Next**.
10. **Yes, I want to activate this scope now** → **Next** → **Finish**.

> [!example]- 📸 Screenshot — `ws-15-dhcp-scope-vlan30.png`
> DHCP console with the `10.0.30.0/24` scope active.
> Suggested file: `Screenshots/ws-15-dhcp-scope-vlan30.png`

> [!example]- 📸 Screenshot — `ws-16-dhcp-scope-options.png`
> Scope Options showing 003 Router, 006 DNS Servers, 015 DNS Domain Name.
> Suggested file: `Screenshots/ws-16-dhcp-scope-options.png`

## Step 3: configure DHCP failover (DC01 only)

1. In the DHCP console, right-click **IPv4** → **Configure Failover...**.
2. Make sure **all scopes** are selected → **Next**.
3. *Partner Server*: **Add Server...** → **Browse...** → type `DC02` → **OK** → **OK**. **Next**.
4. *Create a new failover relationship*:
   - Relationship Name: `DC01-DC02`
   - Maximum Client Lead Time: leave the default
   - Mode: **Hot standby**
   - **Role of Partner Server: Standby** (this is the default; DC01 automatically becomes Active)
   - Addresses reserved for standby server: `5`
   - tick **Enable Message Authentication** and enter a shared secret
5. **Next** → **Finish**. Every step shows **Successful** → **Close**.

> [!note] "Role of partner server"
> The wizard asks for the role of the **partner** (DC02), not of the local server. Leave it on
> **Standby**.

> [!example]- 📸 Screenshot — `ws-17-failover-wizard.png`
> *Create a new failover relationship* page with hot standby selected.
> Suggested file: `Screenshots/ws-17-failover-wizard.png`

**Verify on DC02:** open **Tools → DHCP**, right-click **IPv4** → **Refresh**. The scopes now exist
on DC02.

> [!example]- 📸 Screenshot — `ws-18-failover-on-dc02.png`
> DC02 DHCP console with the replicated scopes.
> Suggested file: `Screenshots/ws-18-failover-on-dc02.png`

## Step 4: point the OPNsense relay at both DCs

Clients in VLAN 30 and 99 are on different subnets from the DCs, so OPNsense forwards their
broadcasts. Today the relays still target the old single server `10.0.10.2` (see
[[OPNsense Firewall]]).

1. OPNsense GUI → **Services** → **DHCRelay** (the menu name can differ slightly in 25.7).
2. **Destinations** tab → edit or add the destination `DCs` with servers `10.0.10.11` and `10.0.10.12`.
3. **Relays** tab: make sure there is one relay each for the **VLAN 30** and **VLAN 99**
   interfaces, both using destination `DCs` → **Save** → **Apply changes**.
4. Check that the OPNsense DHCP server stays **disabled** on those interfaces.

> [!example]- 📸 Screenshot — `ws-19-opnsense-dhcrelay.png`
> OPNsense DHCP relay with both DC addresses as destinations.
> Suggested file: `Screenshots/ws-19-opnsense-dhcrelay.png`

> [!note] Firewall rules
> The current OPNsense rules are wide open (`any → any`), so nothing needs to change. If you tighten
> them later, VLAN 30/99 must still reach VLAN 10 on **UDP 67/68** (DHCP), **53** (DNS) and the AD
> ports.

## Checklist

- [ ] DHCP authorized on DC01 and DC02
- [ ] Scopes `VLAN30-EMPLOYEE` and `VLAN99-LAN` created and active on DC01
- [ ] Failover `DC01-DC02` created, hot standby, scopes visible on DC02
- [ ] OPNsense relays point to `10.0.10.11` and `10.0.10.12`
