---
tags:
  - lab
  - windows-server
  - verification
  - troubleshooting
status: todo
updated: 2026-12-01
---

# 06 Verification and Failover Test

Part of [[Windows Server Overview]]. Previous: [[05 DHCP and Failover]].

> [!info] Goal
> Prove that replication works, then prove the lab survives the loss of DC01.

## Test matrix

Fill the **Result** column as you go (✅ / ❌).

| # | Test | Where | Expected | Result |
|---|---|---|---|---|
| 1 | `dcdiag /e /q` | DC01 | no failure lines (quiet output) | ⬜ |
| 2 | `repadmin /replsummary` | DC01 | 0 failures, 0 % errors | ⬜ |
| 3 | `netdom query fsmo` | DC01 | all five roles on DC01 | ⬜ |
| 4 | `nslookup corp.local 10.0.10.12` | any DC | returns both DC addresses | ⬜ |
| 5 | `Get-DhcpServerv4Failover` | DC01 | state `Normal`, mode `HotStandby` | ⬜ |
| 6 | scopes visible in DHCP console | DC02 | `VLAN30-EMPLOYEE`, `VLAN99-LAN` | ⬜ |
| 7 | client renews its lease | client VLAN 30 | address in `10.0.30.100–200`, DHCP server `10.0.10.11` | ⬜ |
| 8 | failover test below | client VLAN 30 | lease and DNS still work with DC01 stopped | ⬜ |

> [!example]- 📸 Screenshot — `ws-20-dcdiag-repadmin.png`
> `dcdiag` and `repadmin /replsummary` output on DC01.
> Suggested file: `Screenshots/ws-20-dcdiag-repadmin.png`

## Client lease check

On a **VPCS** client (VLAN 30):

```
ip dhcp
show ip
ping 10.0.30.1
ping google.com
```

On a **Windows 11** client:

```
ipconfig /release
ipconfig /renew
ipconfig /all
```

`ipconfig /all` shows DHCP server `10.0.10.11` and DNS servers `10.0.10.11`, `10.0.10.12`.

> [!example]- 📸 Screenshot — `ws-21-client-lease.png`
> Client output showing the lease, DHCP server and DNS servers.
> Suggested file: `Screenshots/ws-21-client-lease.png`

## Failover test

1. **Baseline:** get a lease on the client (above). Note which DHCP server answered.
2. **Stop DC01:** in GNS3, right-click `DomainController01-1` → **Stop**.
3. **Renew:** on the client, run `ip dhcp` (VPCS) or `ipconfig /renew` (Windows). A lease is granted.
4. **DNS:** `nslookup corp.local 10.0.10.12` still answers.
5. **On DC02:** **Tools → DHCP** → right-click **IPv4** → **Properties** → **Failover** tab. The
   relationship state is `Communication interrupted`.
6. **Restore:** start DC01 again, wait a few minutes, then run on DC01:
   ```
   repadmin /syncall /AdeP
   Get-DhcpServerv4Failover
   ```
   The state returns to `Normal`.

> [!example]- 📸 Screenshot — `ws-22-failover-test.png`
> Client lease obtained while DC01 is stopped.
> Suggested file: `Screenshots/ws-22-failover-test.png`

> [!note] What hot standby does while DC01 is down
> In `Communication interrupted` state, DC02 **renews existing leases** and gives **new** clients
> addresses only from its **5 % reserve** (about 5 addresses in a 101-address pool). It serves the
> whole pool only once it moves to `Partner down`, which is manual by default. To make it
> automatic, on DC01 run:
> ```powershell
> Set-DhcpServerv4Failover -Name "DC01-DC02" -AutoStateTransition $true -StateSwitchInterval 00:10:00
> ```

## FSMO roles

The five FSMO roles stay on DC01. They are not needed for daily logins and DNS, so DC02 keeps the
domain working. For a **planned** shutdown, transfer them first:

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DC02 -OperationMasterRole 0,1,2,3,4
```

If DC01 is **permanently lost**, seize them on DC02 instead (same command with `-Force`) and
never bring DC01 back online with its old directory.

## Known issues

| # | Issue | Impact | Status |
|---|---|---|---|
| 1 | DNS forwarder warning "failed to resolve" | cosmetic if the forwarder answers | explained in [[04 DNS Configuration]] |
| 2 | Inbound ping blocked by Windows Firewall | DC ↔ DC ping fails by default | enable the ICMPv4 echo rule |
| 3 | FSMO roles only on DC01 | long DC01 outage needs a transfer or seize | accepted for the lab |
| 4 | Hot standby gives new clients only the 5 % reserve at first | few new leases until `Partner down` | optional auto transition above |
| 5 | OPNsense relays pointed at the old `10.0.10.2` | VLAN 30/99 got no lease from the new DCs | fixed in [[05 DHCP and Failover]], step 4 |
| 6 | VPCS clients keep no addressing | run `ip dhcp` after every restart | see [[Network Verification and Troubleshooting]] |

## Command cheat sheet

**Active Directory**
```
dcdiag /e /q
repadmin /replsummary
repadmin /showrepl
repadmin /syncall /AdeP
netdom query fsmo
```

**DNS**
```
nslookup corp.local 10.0.10.11
nslookup corp.local 10.0.10.12
ipconfig /flushdns
```

**DHCP (PowerShell)**
```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4Failover
Get-DhcpServerv4Lease -ScopeId 10.0.30.0
Invoke-DhcpServerv4FailoverReplication -ComputerName DC01
```
