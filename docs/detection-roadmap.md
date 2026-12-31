# Attack & Detection Practice Roadmap

Work top to bottom. For each item, run the attack from Kali (or the Windows host), confirm whether Wazuh caught it, and if it didn't, build or tune the detection — then check it off. That **run → check → build** loop is purple teaming, and it's the exact muscle SOC and threat-hunting roles test for.

Install first on Kali: Impacket, NetExec, BloodHound / SharpHound, Responder, and Mimikatz; add Atomic Red Team on the Windows hosts.

## Phase 1 — Foundations and recon (warm-up)

- [ ] Re-run the Nmap scan and confirm the T1046 alert still fires; note which Suricata signatures triggered.
- [ ] Run a fuller service and version scan (`nmap -sV -sC`) and compare the Suricata noise.
- [ ] SharpHound collection, then map the domain in BloodHound; build a detection for bulk LDAP enumeration (T1087).
- [ ] Baseline normal: document what a quiet dashboard looks like so anomalies stand out later.

## Phase 2 — Credential access and AD attacks (the core)

- [ ] Password spray, round two: vary accounts, confirm 4625 and 4740 correlation, tune the threshold (T1110).
- [ ] AS-REP roasting with `GetNPUsers`; detect 4768 requests with no pre-authentication (T1558.004).
- [ ] Kerberoasting with `GetUserSPNs`; detect RC4 ticket requests in 4769 (T1558.003).
- [ ] LSASS dump with Mimikatz; build the Sysmon Event 10 LSASS-access detection (T1003.001). The marquee one.
- [ ] DCSync with `secretsdump`; detect 4662 replication from a non-DC host (T1003.006).
- [ ] Pass-the-Hash with NetExec; detect anomalous NTLM and 4624 type 3 (T1550.002).

## Phase 3 — Endpoint execution and evasion

- [ ] Encoded PowerShell plus a download cradle; enable Script Block Logging (4104) and build a base64 / IEX detection (T1059.001).
- [ ] LOLBin tests (certutil download, mshta, regsvr32); write Sysmon 1 command-line detections (T1218).
- [ ] Simulated malicious macro: Word spawns PowerShell; parent-child detection in Sysmon 1 (T1204).
- [ ] Clear the Security event log; alert on Event 1102 (T1070.001).
- [ ] Attempt to disable Defender; detect the tamper (T1562.001).

## Phase 4 — Persistence and lateral movement

- [ ] Run-key persistence; build a Sysmon 13 autorun detection (T1547.001).
- [ ] Create a scheduled task and a service; detect 4698 and 7045 (T1053 / T1543).
- [ ] WMI event-subscription persistence; detect Sysmon 19-21 (T1546.003).
- [ ] PsExec from Kali to the Windows 11 client; detect 7045 plus 4624 type 3 (T1021.002).
- [ ] RDP lateral movement; detect unusual 4624 type 10 logons (T1021.001).

## Phase 5 — C2, exfiltration, and full-chain emulation

- [ ] Stand up a C2 (Sliver or a Caldera agent) and catch the beacon on Suricata via JA3 and timing (T1071).
- [ ] DNS tunneling with dnscat2; detect query anomalies (T1071.004).
- [ ] Exfiltrate the EICAR test file over HTTP and over DNS; confirm Suricata and Sysmon both fire.
- [ ] Run a full Caldera adversary-emulation chain and trace it end to end across all three telemetry sources.

## Phase 6 — Detection engineering maturity

- [ ] Convert three custom rules to Sigma and keep them in a git repo (detection-as-code).
- [ ] Run Atomic Red Team across one ATT&CK tactic and measure coverage: what fired, what slipped.
- [ ] Build an ATT&CK-tactic dashboard in Wazuh and track coverage over time.
- [ ] Write one attack → detect → respond case study per phase.

---

For anything that slips past, note the gap and the rule you built to close it — that gap-to-detection story is the heart of detection engineering.
