# Day 6 — Project 1: Windows Server Administration Lab

## 1. Lab record

| Field | Value |
|---|---|
| Programme | IT Infrastructure Operations |
| Curriculum day | Day 6 |
| Project | Project 1 — Windows Server Administration Lab |
| Date | 8 December 2026 |
| Workstream | Windows Server Administration |
| Local environment | Windows 10 Pro, 64-bit |
| Server environment | Azure VM running Windows Server 2022 Datacenter Azure Edition |
| Remote access | RDP |
| Shell | Windows PowerShell; elevated PowerShell on the Azure VM |
| Change type | Primarily read-only inspection |
| Practical status | Completed; screenshots pending upload |

## 2. Purpose

Perform a structured administration baseline across a local Windows workstation and an Azure Windows Server VM. The assessment covers host identity, operating-system information, services, processes, local accounts, local groups, administrator membership, NTFS permissions on the workstation lab folder, and recent System events.

The goal is to practise a repeatable inspection workflow and produce evidence-based operational notes. This is not a configuration-hardening or remediation exercise.

## 3. Environment and architecture

### 3.1 Local workstation

- Hostname: `KIRAN`
- OS: Windows 10 Pro
- Version reported by `Get-ComputerInfo`: `2009`
- Architecture: 64-bit
- Permanent lab workspace created: `C:\Users\shrav\IT-Labs`

### 3.2 Azure server

- Hostname: `vm-windows-serv`
- OS caption: Microsoft Windows Server 2022 Datacenter Azure Edition
- Connection: Remote Desktop Protocol (RDP)
- PowerShell title confirmed an Administrator session.
- Server-side checks were performed on the Azure VM, not inferred from the workstation results.

No new Azure resources were deployed for this project.

## 4. Procedure and observed results

### 4.1 Workspace preparation — workstation

Created a shared working directory for the programme and moved the current PowerShell session into it:

```powershell
New-Item -ItemType Directory -Path "C:\Users\shrav\IT-Labs" -Force
Set-Location "C:\Users\shrav\IT-Labs"
```

**Observed:** The directory was created and the PowerShell prompt changed to `C:\Users\shrav\IT-Labs`. This is a local workstation path, not an Azure VM path.

### 4.2 Host and operating-system baseline — workstation

Commands:

```powershell
hostname
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsArchitecture
```

**Observed:** Hostname `KIRAN`; Windows 10 Pro; version `2009`; 64-bit.

### 4.3 Running services — workstation

Command:

```powershell
Get-Service |
Where-Object {$_.Status -eq "Running"} |
Measure-Object
```

**Observed:** `Count : 140` in the captured run.

The count is a point-in-time baseline. A different count on a later run is not, by itself, evidence of a fault; service states can change during normal operation.

### 4.4 Process inspection — workstation

Command:

```powershell
Get-Process |
Sort-Object CPU -Descending |
Select-Object -First 5 Name, Id, CPU
```

**Observed top entries:**

| Process | PID in captured output | Accumulated CPU time |
|---|---:|---:|
| chrome | 15724 | 9489.03125 |
| chrome | 9056 | 1817.84375 |
| chrome | 26500 | 1553.03125 |
| explorer | 11224 | 732.15625 |
| Microsoft.AAD.BrokerPlugin | 1980 | 376.1875 |

The `CPU` property represents accumulated processor time in seconds, not a real-time percentage. Process IDs and CPU totals are transient.

### 4.5 Local identity and user accounts — workstation

Commands:

```powershell
whoami
Get-LocalUser
```

**Observed:** Current identity was `kiran\shrav`. The captured local-account listing included Administrator (disabled), CodexSandboxOffline (enabled), CodexSandboxOnline (enabled), DefaultAccount (disabled), Guest (disabled), jiana (enabled), kiran (enabled), shrav (enabled), WDAGUtilityAccount (disabled), and WsiAccount (disabled).

The account listing is an observation of this workstation at the time of the lab. Account names are not reproduced in screenshots unless needed for the evidence.

### 4.6 Local groups and security-token group membership — workstation

Commands:

```powershell
Get-LocalGroup
whoami /groups
Get-LocalGroupMember -Group "Administrators"
```

**Observed:** The local group listing included standard Windows groups such as Administrators, Users, Guests, Event Log Readers, Remote Desktop Users, and other built-in groups. The `whoami /groups` output showed BUILTIN\Administrators and BUILTIN\Users among the current logon token's group entries.

The Administrators group membership query returned:

- `Kiran\Administrator` — Local
- `Kiran\kiran` — MicrosoftAccount
- `KIRAN\shrav` — MicrosoftAccount

**Security interpretation:** Group membership is not identical to proof that a particular PowerShell process is elevated. User Account Control (UAC) can affect the token used by a process. The later RDP session on the Azure VM was explicitly shown as Administrator PowerShell.

### 4.7 NTFS permissions — workstation lab folder

Command:

```powershell
Get-Acl "C:\Users\shrav\IT-Labs" |
Format-List Path, Owner, AccessToString
```

**Observed:**

- Path: `C:\Users\shrav\IT-Labs`
- Owner: `KIRAN\shrav`
- `NT AUTHORITY\SYSTEM` — Allow, FullControl
- `BUILTIN\Administrators` — Allow, FullControl
- `Kiran\shrav` — Allow, FullControl

**Interpretation:** The output displayed Full Control for these entries. No ACL modification or access-denial test was performed. This inspection does not establish effective access for every possible user or inherited ACE beyond the displayed result.

### 4.8 Recent System events — workstation

Command:

```powershell
Get-WinEvent -LogName System -MaxEvents 10 |
Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

**Observed:** The 10 events displayed in the captured output were Information-level events. Providers included Microsoft-Windows-WindowsUpdateClient, Service Control Manager, and Microsoft-Windows-Kernel-General. Event IDs visible included 19, 43, 44, 7040, 16, 1, and 24.

**Interpretation:** The latest 10 returned events were Information-level. This limited sample does not prove that the entire System log has no warnings or errors.

## 5. Azure Windows Server validation over RDP

### 5.1 Confirm server identity

Commands:

```powershell
hostname
(Get-CimInstance Win32_OperatingSystem).Caption
```

**Observed:**

- Hostname: `vm-windows-serv`
- OS: `Microsoft Windows Server 2022 Datacenter Azure Edition`

The PowerShell window title showed `Administrator: Windows PowerShell`.

### 5.2 Running services — Azure VM

Command:

```powershell
(Get-Service | Where-Object Status -eq Running).Count
```

**Observed:** `82` running services in the captured run.

This is a point-in-time count, not a service health verdict.

### 5.3 Top processes — Azure VM

Command:

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
```

**Observed top entries:**

| Process | PID in captured output | Accumulated CPU time |
|---|---:|---:|
| MsMpEng | 2204 | 10.6875 |
| System | 4 | 6.71875 |
| dwm | 2816 | 2.765625 |
| WindowsAzureGuestAgent | 2184 | 2.671875 |
| SearchApp | 4816 | 2.34375 |

**Interpretation:** MsMpEng is associated with Microsoft Defender Antivirus. WindowsAzureGuestAgent is an Azure VM guest agent process. The CPU figures are accumulated time, not instantaneous CPU utilization.

### 5.4 Local users — Azure VM

Command:

```powershell
Get-LocalUser | Select-Object Name, Enabled
```

**Observed in the captured output:**

| Account | Enabled |
|---|---|
| azureuser | True |
| DefaultAccount | False |
| Guest | False |
| labuser01 | True |
| WDAGUtilityAccount | False |

The query enumerated accounts only. No account was created, disabled, enabled, or modified.

### 5.5 Local Administrators group — Azure VM

Command:

```powershell
Get-LocalGroupMember -Group Administrators
```

**Observed:** The query returned `vm-windows-serv\azureuser` as a local user member of the Administrators group.

The output records group membership; it does not establish that no other account can obtain administrative rights through other mechanisms or nested groups.

### 5.6 Recent System events — Azure VM

Command:

```powershell
Get-WinEvent -LogName System -MaxEvents 10 | Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

**Observed:** The 10 events returned in the captured sample were Information-level. The output showed Event ID 7036 from Service Control Manager and Event ID 1808 from Microsoft-Windows-TPM-WMI.

**Interpretation:** The sample contains Information-level events. It is not a complete audit of the System log and does not establish the absence of warnings or errors elsewhere in the log.

## 6. Complete command register

This section consolidates every distinct PowerShell command used during the practical, including workspace setup. Commands are grouped by environment. Commands shown above are repeated here as a single reference list.

### 6.1 Workstation — workspace setup

```powershell
New-Item -ItemType Directory -Path "C:\Users\shrav\IT-Labs" -Force
Set-Location "C:\Users\shrav\IT-Labs"
```

### 6.2 Workstation — identity, operating system and services

```powershell
hostname
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsArchitecture
Get-Service | Where-Object {$_.Status -eq "Running"} | Measure-Object
```

### 6.3 Workstation — processes, users and groups

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
whoami
Get-LocalUser
Get-LocalGroup
whoami /groups
Get-LocalGroupMember -Group "Administrators"
```

### 6.4 Workstation — NTFS ACL and event log

```powershell
Get-Acl "C:\Users\shrav\IT-Labs" | Format-List Path, Owner, AccessToString
Get-WinEvent -LogName System -MaxEvents 10 | Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

### 6.5 Azure Windows Server — identity and operating system

```powershell
hostname
(Get-CimInstance Win32_OperatingSystem).Caption
```

### 6.6 Azure Windows Server — services, processes, users, groups and events

```powershell
(Get-Service | Where-Object Status -eq Running).Count
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
Get-LocalUser | Select-Object Name, Enabled
Get-LocalGroupMember -Group Administrators
Get-WinEvent -LogName System -MaxEvents 10 | Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

### 6.7 Command execution note

During the Azure checks, an initial multi-section command block produced a PowerShell pipeline-binding error because a `Write-Host` heading received pipeline input. The incomplete command was cancelled with `Ctrl+C`; the individual inspection commands were then run separately and produced the results recorded above. The error was a command composition issue, not a diagnosed server fault.

## 7. Operational interpretation

| Area | What was verified | What was not established |
|---|---|---|
| Host identity | Workstation and server names and OS captions | Full hardware inventory |
| Services | Running-service counts at capture time | Whether every service is configured as intended |
| Processes | Top five by accumulated CPU time | Real-time CPU saturation or performance bottleneck |
| Users | Local account names and enabled state | Whether each account is required or compliant |
| Groups | Local Administrators membership | Complete effective rights analysis |
| NTFS | Owner and displayed access entries on workstation lab folder | Effective access for every identity; server-side ACL validation |
| Event logs | Latest 10 System events in each environment | Full log health or absence of earlier warnings/errors |

## 8. Security, change control and cost

- The inspection commands were read-only.
- The only local filesystem changes were creation of the shared `IT-Labs` directory and changing the PowerShell working location.
- No services were stopped, started, restarted, or reconfigured.
- No processes were terminated.
- No user accounts or group memberships were changed.
- No NTFS permissions were changed.
- No event logs were cleared.
- No new Azure resources were deployed.
- The existing Azure VM was reused. Review VM, disk, public IP, and other billable resource state after the lab; stop/deallocate compute when it is not required, while remembering that some attached resources may continue to incur charges.
- Screenshots must be reviewed and redacted before publication. Do not commit credentials, tokens, passwords, private keys, public IP addresses, subscription IDs, or other sensitive information.

## 9. Validation checklist

- [x] Workstation hostname and OS baseline inspected.
- [x] Workstation running services counted.
- [x] Workstation top processes inspected.
- [x] Workstation local users and groups enumerated.
- [x] Workstation Administrators group membership inspected.
- [x] Workstation lab-folder owner and ACL inspected.
- [x] Workstation latest 10 System events inspected.
- [x] Azure VM identity and Windows Server edition verified over RDP.
- [x] Azure VM running services counted.
- [x] Azure VM top processes inspected.
- [x] Azure VM local users inspected.
- [x] Azure VM Administrators group membership inspected.
- [x] Azure VM latest 10 System events inspected.
- [ ] Screenshot evidence uploaded and reviewed.
- [ ] Day 7 evidence review and final portfolio verification.

## 10. Conclusion and handover

The practical successfully established a read-only administration baseline on a Windows 10 workstation and an Azure Windows Server 2022 VM. The results are recorded separately by environment and are limited to the commands and outputs actually observed.

**Day 6 practical checks: completed.** Evidence upload and review remain pending. Continue with Day 7 to add redacted screenshots, verify the final evidence set, and close the project record.
