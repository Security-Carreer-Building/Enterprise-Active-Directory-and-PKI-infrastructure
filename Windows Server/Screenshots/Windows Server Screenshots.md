---
tags:
  - lab
  - windows-server
  - screenshots
updated: 2026-12-01
---

# Windows Server Screenshots

Drop the captured images in this folder (`Windows Server/Screenshots/`) with the filename shown.
Each Windows Server note contains a `📸 Screenshot` callout with the exact filename it expects.

> [!tip] Attachments
> To make Obsidian save pasted images here, set **Settings → Files and links → Default location
> for new attachments** to `Windows Server/Screenshots` (adjust the path to where this folder sits
> in your vault).

> [!tip] Showing a screenshot
> Open the callout and paste the image inside it, or add `![[ws-01-dc01-ipv4.png]]` on a new line
> in the callout body.

| # | Filename | Capture | Used in |
|---|---|---|---|
| 01 | `ws-01-dc01-ipv4.png` | DC01 IPv4 properties window | [[01 Server Preparation]] |
| 02 | `ws-02-dc02-ipv4.png` | DC02 IPv4 properties window | [[01 Server Preparation]] |
| 03 | `ws-03-ipconfig-all.png` | `ipconfig /all` on a DC | [[01 Server Preparation]] |
| 04 | `ws-04-roles-selected.png` | Add Roles wizard with AD DS, DHCP, DNS ticked | [[02 DC01 - Forest Creation]] |
| 05 | `ws-05-new-forest.png` | promotion wizard, "Add a new forest" page | [[02 DC01 - Forest Creation]] |
| 06 | `ws-06-prereq-check.png` | prerequisites check passed | [[02 DC01 - Forest Creation]] |
| 07 | `ws-07-dc01-aduc.png` | Active Directory Users and Computers on DC01 | [[02 DC01 - Forest Creation]] |
| 08 | `ws-08-dc02-join-domain.png` | "Welcome to the corp.local domain" message | [[03 DC02 - Second Domain Controller]] |
| 09 | `ws-09-dc02-promotion.png` | promotion wizard, "Add a domain controller to an existing domain" | [[03 DC02 - Second Domain Controller]] |
| 10 | `ws-10-domain-controllers-ou.png` | ADUC → Domain Controllers showing DC01 and DC02 | [[03 DC02 - Second Domain Controller]] |
| 11 | `ws-11-dns-zone-dc02.png` | DNS Manager on DC02 showing the `corp.local` zone | [[04 DNS Configuration]] |
| 12 | `ws-12-dns-forwarders.png` | DNS server Properties → Forwarders | [[04 DNS Configuration]] |
| 13 | `ws-13-nslookup.png` | `nslookup` against both DCs | [[04 DNS Configuration]] |
| 14 | `ws-14-dhcp-authorized.png` | DHCP console showing the server authorized | [[05 DHCP and Failover]] |
| 15 | `ws-15-dhcp-scope-vlan30.png` | scope for `10.0.30.0/24` | [[05 DHCP and Failover]] |
| 16 | `ws-16-dhcp-scope-options.png` | scope options (003, 006, 015) | [[05 DHCP and Failover]] |
| 17 | `ws-17-failover-wizard.png` | Configure Failover wizard, hot standby page | [[05 DHCP and Failover]] |
| 18 | `ws-18-failover-on-dc02.png` | DC02 DHCP console with the replicated scopes | [[05 DHCP and Failover]] |
| 19 | `ws-19-opnsense-dhcrelay.png` | OPNsense DHCP relay with both DCs | [[05 DHCP and Failover]] |
| 20 | `ws-20-dcdiag-repadmin.png` | `dcdiag` and `repadmin /replsummary` output | [[06 Verification and Failover Test]] |
| 21 | `ws-21-client-lease.png` | client lease showing DHCP server and DNS servers | [[06 Verification and Failover Test]] |
| 22 | `ws-22-failover-test.png` | lease obtained while DC01 is stopped | [[06 Verification and Failover Test]] |
