# OPNsense configuration notes (Box 1)

OPNsense 26.7 on ZFS. Firewall, router, DHCP (Dnsmasq), DNS (Unbound), and the
NUT server for coordinated UPS shutdown.

## Interfaces

| Interface | Device | Address |
| --- | --- | --- |
| WAN | `em0` (onboard) | DHCP from the apartment gateway |
| LAN | `igb0` (82576 NIC, port B) | `10.10.10.1/24` |
| LAB_WIFI | `igb0_vlan20` (VLAN 20 on LAN) | `10.10.20.1/24` |

## DHCP (Dnsmasq)

| Scope | Range |
| --- | --- |
| LAN (`10.10.10.0/24`) | `10.10.10.100 – 10.10.10.199` |
| LAB_WIFI (`10.10.20.0/24`) | `10.10.20.100 – 10.10.20.199` |

> Gotcha worth recording: Dnsmasq's **Interface** binding (Services → Dnsmasq →
> General) must include `LAB_WIFI`, or VLAN 20 clients get no DHCP and the join
> silently fails.

## VLAN 20 isolation (personal Wi-Fi)

The TP-Link EAP653 tags its SSID onto VLAN 20. Switch ports 1 (OPNsense) and 4
(AP) are 802.1Q trunks: VLAN 1 untagged + VLAN 20 tagged, all PVIDs left at 1.

Firewall rules on the **LAB_WIFI** interface (first match wins):

1. **Block** `LAB_WIFI net` → `10.10.10.0/24` (logged) — keeps personal devices off the lab.
2. **Pass** `LAB_WIFI net` → `any` — internet + DNS.

Result: personal devices reach the internet but cannot touch the lab segment, and
because OPNsense's uplink is a mirror source, their traffic is still visible to Suricata.

## NUT (coordinated shutdown)

- OPNsense runs the NUT **server** bound to the UPS (USB HID).
- Every other box runs a NUT **client** (`upsmon`) pointed at `cyberpower@10.10.10.1`.
- On low battery, each host runs `/sbin/shutdown -h +0`; hypervisors take their VMs
  down gracefully via the guest agents first.
- All boxes are set to **AC Recovery → Power On**, so the lab reboots itself when
  wall power returns.
