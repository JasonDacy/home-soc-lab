# Sysmon

The Windows hosts (DC01 and the Windows 11 client) run **Sysmon** with the
[SwiftOnSecurity sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config)
as the baseline, which gives Wazuh process-level visibility the default Windows
logs never reach.

## Install / update

```powershell
# From an elevated PowerShell prompt
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
# Update an existing install after editing the config
.\Sysmon64.exe -c sysmonconfig-export.xml
```

Events land on the **Microsoft-Windows-Sysmon/Operational** channel, which the
Wazuh agent forwards (see [`../wazuh/ossec-snippets.conf`](../wazuh/ossec-snippets.conf)).

## Events that matter most here

| Sysmon ID | What it captures | Used to detect |
| --- | --- | --- |
| 1  | Process creation (full command line, parent) | LOLBins, encoded PowerShell, Office→shell |
| 3  | Network connection | C2 callbacks, lateral movement |
| 8  | CreateRemoteThread | Process injection (T1055) |
| 10 | ProcessAccess | LSASS credential dumping (T1003.001) |
| 11 | File create | Dropped payloads |
| 13 | Registry value set | Run-key persistence (T1547.001) |
| 19-21 | WMI event subscription | WMI persistence (T1546.003) |

> Note: the config is upstream (SwiftOnSecurity) and is not redistributed here —
> pull it from the link above. Any lab-specific tweaks are documented in this file.
