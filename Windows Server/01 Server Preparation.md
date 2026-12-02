---
tags:
  - lab
  - windows-server
  - ip-addressing
status: done
updated: 2026-12-01
---

# 01 Server Preparation

Part of [[Windows Server Overview]]. Next: [[02 DC01 - Forest Creation]].

> [!info] Goal
> Give both servers a fixed IP and a proper name **before** installing Active Directory. A domain
> controller must never change its IP or name after promotion.

## Values

| | DC01 | DC02 |
|---|---|---|
| Computer name | `DC01` | `DC02` |
| IP address | `10.0.10.11` | `10.0.10.12` |
| Subnet mask | `255.255.255.0` | `255.255.255.0` |
| Default gateway | `10.0.10.1` | `10.0.10.1` |
| Preferred DNS (for now) | `127.0.0.1` | `10.0.10.11` |

> [!note] Why these DNS values
> DC01 has no domain yet, so it points to itself (DNS will be installed during promotion). DC02
> points to DC01 so it can find the domain when it joins. The final order is set in
> [[04 DNS Configuration]].

## Steps: set the static IP

Do this on **DC01**, then repeat on **DC02** with its own values.

1. Press **Win + R**, type `ncpa.cpl`, press **Enter**.
2. Right-click **Ethernet** → **Properties**.
3. Double-click **Internet Protocol Version 4 (TCP/IPv4)**.
4. Select **Use the following IP address** and fill in the table above.
5. Select **Use the following DNS server addresses** and enter the *Preferred DNS* from the table.
6. Click **OK**, then **Close**.

> [!example]- 📸 Screenshot — `ws-01-dc01-ipv4.png`
> DC01 IPv4 properties window, filled in.
> Suggested file: `Screenshots/ws-01-dc01-ipv4.png`

> [!example]- 📸 Screenshot — `ws-02-dc02-ipv4.png`
> DC02 IPv4 properties window, filled in.
> Suggested file: `Screenshots/ws-02-dc02-ipv4.png`

## Steps: rename the computer

1. Open **Server Manager** → **Local Server**.
2. Click the blue **Computer name** value.
3. In *System Properties*, click **Change...**.
4. Type the new name (`DC01` or `DC02`) → **OK** → **OK**.
5. Click **Restart Now**.

## Verify

Open **cmd** and run:

```
ipconfig /all
ping 10.0.10.1
ping 8.8.8.8
```

- `ipconfig /all` shows the right name, IP, gateway and DNS.
- Ping to the gateway proves VLAN 10 reaches OPNsense. Ping to `8.8.8.8` proves routing and NAT
  (see [[Routing and Internet Access]]).

> [!example]- 📸 Screenshot — `ws-03-ipconfig-all.png`
> `ipconfig /all` on a DC showing name, static IP, gateway and DNS.
> Suggested file: `Screenshots/ws-03-ipconfig-all.png`

> [!warning] Pinging the other DC fails by default
> Windows Server blocks inbound ping out of the box. To test DC01 ↔ DC02 connectivity, enable
> the rule **File and Printer Sharing (Echo Request - ICMPv4-In)** in
> **Windows Defender Firewall with Advanced Security → Inbound Rules** (`wf.msc`) on both servers.

## Checklist

- [ ] DC01: static IP set, renamed, restarted
- [ ] DC02: static IP set, renamed, restarted
- [ ] Both ping the gateway `10.0.10.1`
