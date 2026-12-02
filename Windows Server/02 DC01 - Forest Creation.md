---
tags:
  - lab
  - windows-server
  - active-directory
status: done
updated: 2026-12-01
---

# 02 DC01 - Forest Creation

Part of [[Windows Server Overview]]. Previous: [[01 Server Preparation]]. Next: [[03 DC02 - Second Domain Controller]].

> [!info] Goal
> Install the roles on DC01 and promote it to create the first domain of a **new forest**
> (`corp.local`).

All steps are on **DC01**.

## Step 1: install the roles

1. **Server Manager** → **Manage** (top right) → **Add Roles and Features**.
2. *Before you begin*: **Next**.
3. *Installation type*: **Role-based or feature-based installation** → **Next**.
4. *Server selection*: select **DC01** → **Next**.
5. *Server roles*:
   - tick **Active Directory Domain Services** → **Add Features** → **Next**
   - tick **DHCP Server** → **Add Features**
   - tick **DNS Server** → **Add Features** → **Next**
6. Click **Next** through *Features*, the AD DS page, the DHCP page and the DNS page.
7. **Install**. Wait for "Installation succeeded", then **Close**.

> [!example]- 📸 Screenshot — `ws-04-roles-selected.png`
> Add Roles wizard with AD DS, DHCP Server and DNS Server ticked.
> Suggested file: `Screenshots/ws-04-roles-selected.png`

## Step 2: promote DC01 (new forest)

1. In Server Manager, click the **yellow flag** at the top → **Promote this server to a domain controller**.
2. *Deployment Configuration*: select **Add a new forest**, Root domain name `corp.local` → **Next**.
3. *Domain Controller Options*:
   - leave the functional levels at the default
   - keep **Domain Name System (DNS) server** and **Global Catalog (GC)** ticked
   - enter a **DSRM password** → **Next**
4. *DNS Options*: a warning about the DNS delegation appears. **Ignore it** (there is no parent zone) → **Next**.
5. *Additional Options*: leave NetBIOS name `CORP` → **Next**.
6. *Paths*: leave the defaults → **Next**.
7. *Review Options*: **Next**.
8. *Prerequisites Check*: wait for "All prerequisite checks passed" (yellow warnings are fine) → **Install**.
9. The server **restarts by itself**. Log in as **`CORP\Administrator`**.

> [!warning] Write down the DSRM password
> The Directory Services Restore Mode password is the only way into the server if Active Directory
> breaks. Store it with your lab credentials.

> [!example]- 📸 Screenshot — `ws-05-new-forest.png`
> Promotion wizard on the *Deployment Configuration* page, "Add a new forest" selected.
> Suggested file: `Screenshots/ws-05-new-forest.png`

> [!example]- 📸 Screenshot — `ws-06-prereq-check.png`
> *Prerequisites Check* page showing "All prerequisite checks passed".
> Suggested file: `Screenshots/ws-06-prereq-check.png`

## Verify

1. **Server Manager** → **Tools** → **Active Directory Users and Computers**. The `corp.local`
   domain is shown, and **Domain Controllers** contains `DC01`.
2. **Tools** → **DNS**. Under **Forward Lookup Zones** you see `corp.local` and `_msdcs.corp.local`.

> [!example]- 📸 Screenshot — `ws-07-dc01-aduc.png`
> Active Directory Users and Computers on DC01, domain `corp.local` expanded.
> Suggested file: `Screenshots/ws-07-dc01-aduc.png`

## Checklist

- [ ] AD DS, DHCP and DNS roles installed
- [ ] DC01 promoted, restarted, logged in as `CORP\Administrator`
- [ ] `corp.local` zone visible in DNS
