---
tags:
  - lab
  - network
  - troubleshooting
  - verification
status: in-progress
updated: 2026-12-01
---

# Network Verification and Troubleshooting

Part of [[Network Overview]]. Last full verification: **2026-12-01 ~17:55**.

## Test matrix

| # | Test | Where | Result |
|---|---|---|---|
| 1 | CHR has uplink address | CHR `/ip address print` | `192.168.91.131/24` on ether1 ✅ |
| 2 | CHR has default route | CHR `/ip route print` | `0.0.0.0/0 via 192.168.91.2` ✅ |
| 3 | CHR reaches internet | `/ping 8.8.8.8` | 3/3 ✅ |
| 4 | CHR resolves names | `/ping google.com` | ✅ |
| 5 | VPC (VLAN 30) reaches gateway | `ping 10.0.30.1` | ✅ |
| 6 | VPC (VLAN 30) reaches internet | `ping 8.8.8.8` | 3/3, 21–36 ms ✅ |
| 7 | VPC resolves + pings by name | `ping google.com` | ✅ |
| 8 | SERVER subnet exits | OPNsense `ping -S 10.0.10.1 8.8.8.8` | 2/2 ✅ |
| 9 | LAN subnet exits | OPNsense `ping -S 10.0.40.1 8.8.8.8` | 2/2 ✅ |
| 10 | Windows DC to internet | not tested — VM stopped ⚠ |

## Diagnostic ladder

Work *up* from the bottom; each step assumes the previous one passed.

```
5. DNS        nslookup google.com            → resolver 10.0.10.1 / 10.0.10.2
4. Internet   ping 8.8.8.8                   → CHR masquerade + return route
3. Gateway    ping <vlan-gateway>            → VLAN tagging / access port / switch
2. Local IP   ipconfig /all / show ip        → DHCP or static config
1. Link       GNS3 link present + "started"  → is the port even connected?
```

## Command cheat sheet

**GNS3**
```
# project state
Get-Content "C:\Users\brend\GNS3\projects\Enterprise-AD-and_PKI\Enterprise-AD-and_PKI.gns3"
# server API (auth required)
http://127.0.0.1:3080/v2/projects/a5b7c728-122d-4d09-9329-31d4a3b314e0/nodes
```

**CHR (console 5003)**
```
/ip address print
/ip route print
/ip dhcp-client print detail
/ip firewall nat print stats
/ip arp print
/tool sniffer quick interface=ether2 ip-protocol=icmp
```

**OPNsense (console 5006 → option 8 shell)**
```sh
ifconfig -a
netstat -rn -f inet
pfctl -sr
pfctl -sn
pfctl -ss | grep 10.0.30
arp -an
tcpdump -n -i vtnet0 icmp
configctl filter reload
```

**Switch (console 5002, login required)**
```
/interface bridge print
/interface bridge vlan print
/interface bridge port print
```

**VPCS**
```
show ip
ip dhcp
ip 10.0.30.50 255.255.255.0 10.0.30.1
ping 10.0.30.1 -c 2
```

## Known issues

| # | Issue | Impact | Status |
|---|---|---|---|
| 1 | OPNsense has **no NAT** (automatic mode, no gateway object) | return traffic depends on a CHR static route | workaround in place ✅ / design fix pending |
| 2 | CHR needed `10.0.0.0/8 → 192.168.100.2` | without it the lab is one-way (out only) | added ✅ |
| 3 | No DHCP server running (DC01 stopped) | VLAN 30/99 clients get no lease | open |
| 4 | VLAN 10 and 20 have no DHCP relay | those hosts must be static | by design |
| 5 | `Client01` and OPNsense share console port **5006** | opening Client01 shows the firewall | open |
| 6 | CRS328 credentials unknown | VLAN membership unverified | open |
| 7 | OPNsense has no port-forward to `10.0.50.x` | web server not reachable from outside despite CHR dstnat | open |
| 8 | DC nodes have `console_type = none` | no console window from GNS3 (VirtualBox VRDE disabled) | open |
| 9 | Uplink is VMware **NAT**, not bridged | lab cannot be reached from the physical LAN | by design |
| 10 | VPC `startup.vpc` files carry no addressing | every restart needs `ip dhcp` or a static `ip` | open |

## Adding a new device — checklist

1. Attach it to an access port and note the **VLAN** of that port.
2. Give it an address in the matching subnet (`10.0.<vlan>.x/24`).
3. Gateway = `.1` of that subnet.
4. DNS = `10.0.10.1` (OPNsense) or `10.0.10.2` (DC01).
5. Test in order: `ping gateway` → `ping 8.8.8.8` → `nslookup`.
6. If it is a switch port that is not yet documented, add it to [[CRS328 Switch]].

## Screenshots

> [!example]- 📸 Screenshot — `19-test-matrix.png`
> Terminal window with the successful ping / traceroute run used as evidence.
> Suggested file: `Screenshots/19-test-matrix.png`

> [!example]- 📸 Screenshot — `20-troubleshooting.png`
> A `tcpdump` or `/tool sniffer` capture showing traffic crossing the WAN.
> Suggested file: `Screenshots/20-troubleshooting.png`
