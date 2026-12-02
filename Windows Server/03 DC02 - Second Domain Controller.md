---
tags:
  - lab
  - windows-server
  - active-directory
  - replication
status: done
updated: 2026-12-01
---

# 03 DC02 - Second Domain Controller

Part of [[Windows Server Overview]]. Previous: [[02 DC01 - Forest Creation]]. Next: [[04 DNS Configuration]].

> [!info] Goal
> Make DC02 a **second domain controller of the same domain**. It is not a copy of DC01: it is a
> writable peer, and Active Directory replicates between the two automatically.

All steps are on **DC02**.

## Step 1: join the domain

1. Log in locally. First check that DC02 can find the domain: **Win + R** → `cmd` →
   `nslookup corp.local`. It must answer `10.0.10.11`.
2. **Server Manager** → **Local Server** → click the **Computer name** → **Change...**.
3. Select **Domain**, type `corp.local` → **OK**.
4. Enter `CORP\Administrator` and its password → **OK**.
5. A "Welcome to the corp.local domain" message appears → **OK** → **OK** → **Restart Now**.
6. Log in as **`CORP\Administrator`**.

> [!bug] `nslookup` does not return 10.0.10.11?
> Check the DNS server in the NIC settings (it must be `10.0.10.11`), then check the connection
> to DC01 (see the ICMP warning in [[01 Server Preparation]]).

> [!example]- 📸 Screenshot — `ws-08-dc02-join-domain.png`
> "Welcome to the corp.local domain" message.
> Suggested file: `Screenshots/ws-08-dc02-join-domain.png`

## Step 2: install the roles

Repeat **Add Roles and Features** exactly as in [[02 DC01 - Forest Creation]] (step 1): select
**Active Directory Domain Services**, **DHCP Server** and **DNS Server**.

## Step 3: promote DC02

1. Click the **yellow flag** → **Promote this server to a domain controller**.
2. *Deployment Configuration*: select **Add a domain controller to an existing domain**.
   Domain `corp.local`; credentials `CORP\Administrator` → **Next**.
3. *Domain Controller Options*:
   - keep **DNS server** and **Global Catalog (GC)** ticked
   - site: `Default-First-Site-Name`
   - enter the DSRM password → **Next**
4. *DNS Options*: **Next**.
5. *Additional Options*: leave **Replicate from: Any domain controller** → **Next**.
6. *Paths* and *Review Options*: **Next**.
7. *Prerequisites Check* passes → **Install**.
8. The server restarts. Log in as **`CORP\Administrator`**.

> [!example]- 📸 Screenshot — `ws-09-dc02-promotion.png`
> Promotion wizard on *Deployment Configuration*, "Add a domain controller to an existing domain".
> Suggested file: `Screenshots/ws-09-dc02-promotion.png`

## Verify

On **DC01**: **Tools** → **Active Directory Users and Computers** → **Domain Controllers**.
Both `DC01` and `DC02` are listed.

> [!example]- 📸 Screenshot — `ws-10-domain-controllers-ou.png`
> ADUC → Domain Controllers showing DC01 and DC02.
> Suggested file: `Screenshots/ws-10-domain-controllers-ou.png`

## Checklist

- [ ] DC02 joined `corp.local`
- [ ] DC02 promoted as an additional domain controller
- [ ] Both DCs listed in **Domain Controllers**
