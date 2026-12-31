# Home Security Operations Lab

A self-contained home SOC built from repurposed hardware — a miniature enterprise network with a firewall, virtualized servers, a Windows Active Directory domain, a dedicated attacker machine, and a SIEM that ties it all together. Built for hands-on detection engineering: safely launch an attack, watch exactly how (and whether) it trips the defenses, and own the whole chain from raw packet to correlated alert.

> **Stack:** OPNsense · Proxmox VE · Wazuh · Suricata · Sysmon · Windows Server (Active Directory) · Windows 11 · Kali Linux · NUT

---

## Why I built it

I wanted detection-engineering reps that are hard to get on the job — a place I own, where I can run an attack, see how it surfaces across network, Windows, and endpoint telemetry, and build or tune the detection myself. The whole lab sits behind its own firewall, fully isolated from my home network.

## Design goals

- A realistic enterprise topology: perimeter firewall, segmented networks, a real AD domain, and separate attacker and victim systems.
- Full-spectrum visibility: network, Windows, and endpoint telemetry correlated in one place.
- Safe isolation: the lab cannot reach — or be reached from — my household network.
- Resilience: clean automatic recovery from a power outage, with no babysitting.
- Low cost: built almost entirely from repurposed or free hardware.

## Hardware

| Device | Model | Role |
| --- | --- | --- |
| Box 1 | Dell Precision 3420 (i7-6700) | Firewall / router |
| Box 2 | Dell OptiPlex Micro 7020 | Virtualization host (lab VMs) |
| Box 3 | Dell Precision 3420 | SIEM / monitoring |
| Box 4 | Dell Precision 3420 | Second virtualization host |
| Switch | TP-Link TL-SG108PE | 8-port managed: 802.1Q VLANs, port mirroring, PoE+ on ports 1-4 |
| Access point | TP-Link EAP653 | Wi-Fi 6, powered over Ethernet |
| UPS | CyberPower 1500 VA pure sine wave | Battery backup and coordinated shutdown |
| Add-in NICs | Intel 82576 dual-port | In Boxes 1 and 3 (WAN/LAN and sniffing) |

## What runs on each box

| Host | OS / platform | Key software | Address | Role |
| --- | --- | --- | --- | --- |
| Box 1 | OPNsense 26.7 | Firewall, NAT, VLANs, Dnsmasq DHCP, Unbound DNS, NUT server | 10.10.10.1 (LAN) | Perimeter and routing |
| Box 2 | Proxmox VE 9.2 | KVM hypervisor | 10.10.10.10 | Hosts the lab VMs |
| Box 3 | Ubuntu Server 24.04 | Wazuh 4.14 (manager, indexer, dashboard); Suricata | 10.10.10.20 | SIEM and network IDS |
| Box 4 | Proxmox VE 9.2 | KVM hypervisor | 10.10.10.11 | Second lab host / capacity |

Lab virtual machines:

| VM | OS | Role | Instrumentation |
| --- | --- | --- | --- |
| DC01 | Windows Server 2025 | Active Directory domain controller (`lab.internal`) and DNS | Sysmon (SwiftOnSecurity) + Wazuh agent |
| WIN11-01 | Windows 11 | Domain-joined workstation | Wazuh agent |
| Kali | Kali Linux | Attacker / red-team box | Impacket, NetExec, and more |

## Network design and traffic flow

![Network topology diagram](docs/network-diagram.png)

Two subnets behind the OPNsense firewall:

- `10.10.10.0/24` — the lab segment (all boxes, servers, and the attacker).
- `10.10.20.0/24` — a separate VLAN (VLAN 20) carrying personal Wi-Fi only, firewalled off from the lab.

OPNsense sits behind the apartment gateway (double NAT on the WAN side), so the lab never touches the household network.

| Switch port | Device |
| --- | --- |
| 1 | Box 1 (OPNsense) — LAN uplink, VLAN trunk, mirror source |
| 2 | Box 2 (Proxmox) — lab VMs, mirror source |
| 3 | Box 3 management |
| 4 | Access point — VLAN trunk, PoE+ |
| 5 | Admin laptop |
| 6 | Box 3 sniffing NIC — port-mirror destination (Suricata) |
| 7 | Box 4 (Proxmox) — mirror source |
| 8 | free |

Ports 1 (OPNsense) and 4 (AP) are 802.1Q trunks carrying the lab network untagged on VLAN 1 plus VLAN 20 tagged. The switch mirrors traffic from ports 1, 2, and 7 to port 6, where a dedicated sniffing NIC on the SIEM box feeds Suricata.

## The telemetry pipeline

Detections are only as good as the data behind them, so the lab collects from three angles at once:

1. **Network** — Suricata on the SIEM box reads the mirrored traffic and writes a structured event for every signature match.
2. **Windows event logs** — authentication, lockout, and audit events (4624, 4625, 4740, 4769, 1102, …) from the DC and client.
3. **Endpoint** — Sysmon (SwiftOnSecurity config) records process creation, network connections, image loads, and registry changes.

Wazuh agents on the Windows hosts ship their event and Sysmon channels to the Wazuh manager; on the SIEM box, Wazuh ingests the Suricata output locally. The manager decodes each event, runs it through built-in and custom rules, tags matches with the relevant MITRE ATT&CK technique, and surfaces everything in a single dashboard.

## How detection works — two worked examples

**Network reconnaissance (Nmap).** A scan from Kali crosses a mirrored switch port, so Suricata sees it even though nothing is installed on the target. It trips ET SCAN signatures, and a custom Wazuh rule (`100100`) raises a level-10 alert mapped to **T1046**. The lesson: a port scan never authenticates, so it leaves no host-log trace — without the network sensor it would be invisible.

**Password spray against the DC.** A spray generates a burst of failed logons (4625) and, past the lockout threshold, lockout events (4740). Wazuh correlates the pattern and alerts. The response side is real too: an account lockout policy slows the attack, and recovery runs through a break-glass admin account that is never exposed to the spray. See [`writeups/password-spray-detection.md`](writeups/password-spray-detection.md).

## Repository layout

```
home-soc-lab/
├── README.md
├── docs/
│   └── detection-roadmap.md        # phased attack/detection practice plan
├── detections/
│   ├── wazuh/local_rules.xml        # custom Wazuh rules (100100 ET SCAN → T1046, etc.)
│   ├── wazuh/ossec-snippets.conf    # localfile blocks for Suricata + Sysmon
│   ├── suricata/suricata-lab.yaml   # interface + HOME_NET config
│   ├── suricata/disable.conf        # tuned-out noise
│   └── sysmon/README.md             # Sysmon config notes
├── config/
│   ├── netplan/01-lab.yaml          # SIEM box dual-NIC (mgmt + sniffing)
│   └── opnsense-notes.md            # VLANs, firewall rules, NUT
└── writeups/
    └── password-spray-detection.md  # attack → detect → respond case study
```

## Resilience and hardening

- **Coordinated power protection** — OPNsense runs a NUT server tied to the UPS, and every box is a NUT client. On a sustained outage the lab rides the battery, then each host shuts down cleanly on its own, hypervisors taking their VMs down gracefully first.
- **Automatic recovery** — every machine powers on by itself when wall power returns.
- **Boot-chain hardening** — Secure Boot revocation (UEFI dbx) kept current via firmware updates.
- **Defense-in-depth** — VLAN segmentation and least-privilege firewall rules isolate the vulnerable lab, the monitoring plane, and personal devices from one another.

## Roadmap

Ongoing: live adversary emulation, custom detection development, and purple-team tuning. The full phased plan is in [`docs/detection-roadmap.md`](docs/detection-roadmap.md).

---

*Everything here started as hardware headed for e-waste. Turning it into a working, monitored, resilient security lab has been the best way I've found to build real blue-team instincts.*
