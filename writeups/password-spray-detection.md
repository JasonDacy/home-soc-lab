# Case Study: Detecting a Password Spray Against Active Directory

**Technique:** T1110.003 (Password Spraying) · **Telemetry:** Windows Security log + Wazuh
**Goal:** run the attack, catch it in the SIEM, and demonstrate the response.

---

## 1. Setup

- **Target:** `DC01` (Windows Server 2025, domain `lab.internal`), Wazuh agent + Sysmon installed.
- **Attacker:** `Kali`, on the lab segment.
- **Test accounts:** a handful of standard domain users seeded for the exercise.
- **Policy:** account lockout at 5 bad attempts / 15-minute window (so the spray is slowed, not free).

## 2. Attack

Rather than hammer one account (which trips lockout fast), a spray tries **one password across many accounts**, then rotates. NetExec against Server 2025 hit Impacket timeouts on the authenticated path, so the attack was driven with a simple `smbclient` loop instead:

```bash
# Illustrative - one password across a user list
while read user; do
  echo "<password>" | smbclient -L //10.10.10.30 -U "lab.internal\\${user}" 2>&1 \
    | grep -q "NT_STATUS_LOGON_FAILURE" && echo "[-] ${user}: bad"
done < users.txt
```

Each failed attempt produces a **4625** (failed logon) on DC01 with logon type 3 (network).

## 3. Detection

The Wazuh agent forwards the Security channel to the manager, which correlates the pattern:

| Event ID | Meaning | Signal |
| --- | --- | --- |
| 4625 | Failed logon | Burst across *many distinct accounts* from one source |
| 4740 | Account locked out | Threshold crossed |
| 4767 | Account unlocked | Part of the response / recovery |

The tell for spraying (vs. a single brute-force) is **many usernames, few attempts each, one source IP** in a short window. Wazuh's built-in authentication-failure rules fire on the 4625 burst; the 4740 lockouts raise the severity.

## 4. Response

- The **lockout policy** (5 / 15 min) blunts the attack automatically — the sprayer can only make a few attempts per account per window.
- Recovery ran through a **break-glass `Administrator`** account that was *never* included in the spray list, used to `Unlock-ADAccount` the affected users.
- Lesson learned the hard way: the daily-driver Domain Admin account got swept into the spray and locked out too — a good argument for a separate, protected break-glass account and for keeping admin accounts out of sprayable name lists.

## 5. Takeaways

- Host logs catch what network sensors can't here: the spray *authenticates*, so it lands squarely in the Windows Security log — the opposite of the Nmap case, where only Suricata saw it.
- Correlation beats raw volume: the detection isn't "many 4625s," it's "many 4625s across distinct users from one origin."
- Response is part of detection engineering: a good rule points at the lockout/unlock events and the break-glass path, not just the failures.
