---
tags:
  - lab
  - windows-server
  - dns
status: done
updated: 2026-12-01
---

# 04 DNS Configuration

Part of [[Windows Server Overview]]. Previous: [[03 DC02 - Second Domain Controller]]. Next: [[05 DHCP and Failover]].

> [!info] Goal
> Make each DC resolve names through its partner first, and give both a way to resolve internet
> names (forwarders).

The `corp.local` zone is **AD-integrated**, so it already replicates to DC02 with no extra work.
This note only sets the client-side order and the forwarders.

## Step 1: final DNS order on each DC

Now that both servers are promoted, change the NIC DNS settings (`ncpa.cpl` → **Ethernet** →
**Properties** → **IPv4 Properties**):

| | Preferred DNS | Alternate DNS |
|---|---|---|
| **DC01** | `10.0.10.12` | `127.0.0.1` |
| **DC02** | `10.0.10.11` | `127.0.0.1` |

> [!note] Why the partner first
> Pointing at the partner first, and at itself second, keeps a DC from becoming isolated (an
> "island") if it boots before its own DNS service is ready. It is the commonly recommended
> pattern for two DCs.

## Step 2: forwarders

Repeat on **both** DCs.

1. **Server Manager** → **Tools** → **DNS**.
2. Right-click the server name → **Properties** → **Forwarders** tab.
3. Click **Edit...**, type `10.0.10.1` (OPNsense), press **Enter** → **OK** → **OK**.

> [!bug] "The gateway address failed to resolve"
> Seen on the first attempt. DNS Manager tries to turn the IP into a *name* and `10.0.10.1` has no
> reverse (PTR) record, so it shows a warning. The forwarder is still saved, but it only works if:
>
> 1. `ping 10.0.10.1` answers from the DC (VLAN 10 interface of OPNsense is up).
> 2. `nslookup google.com 10.0.10.1` answers. If it times out, enable **Services → Unbound DNS →
>    General** in OPNsense (listen on all interfaces) and allow TCP/UDP 53 from VLAN 10.
>
> Fallback: replace `10.0.10.1` with public forwarders `1.1.1.1` and `8.8.8.8`.

> [!example]- 📸 Screenshot — `ws-12-dns-forwarders.png`
> DNS server Properties → Forwarders tab.
> Suggested file: `Screenshots/ws-12-dns-forwarders.png`

## Step 3: confirm the zone replicated

On **DC02**: **Tools** → **DNS** → expand **Forward Lookup Zones**. `corp.local` and
`_msdcs.corp.local` are there.

> [!example]- 📸 Screenshot — `ws-11-dns-zone-dc02.png`
> DNS Manager on DC02 showing the `corp.local` zone.
> Suggested file: `Screenshots/ws-11-dns-zone-dc02.png`

## Verify

```
nslookup corp.local 10.0.10.11
nslookup corp.local 10.0.10.12
nslookup google.com
```

The first two return the IPs of both DCs. The third proves the forwarder works.

> [!example]- 📸 Screenshot — `ws-13-nslookup.png`
> `nslookup` output against both DCs and an internet name.
> Suggested file: `Screenshots/ws-13-nslookup.png`

> [!tip] Optional: remove the warning for good
> In DNS Manager, right-click **Reverse Lookup Zones** → **New Zone...** → Primary, AD-integrated,
> IPv4, Network ID `10.0.10` → finish. Then add a PTR record for `10.0.10.1` (name `opnsense`).

## Checklist

- [ ] DNS order set on DC01 and DC02
- [ ] Forwarder added on both DCs
- [ ] `corp.local` visible on DC02
- [ ] `nslookup google.com` works
