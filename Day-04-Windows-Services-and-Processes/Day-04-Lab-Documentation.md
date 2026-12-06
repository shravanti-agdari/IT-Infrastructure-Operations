# Day 4 Lab Documentation – Windows Services and Processes

## 1. Lab information

| Item | Details |
|---|---|
| Roadmap | Separate 8-week IT Infrastructure Operations roadmap |
| Week | Week 1 – Windows Server |
| Day | Day 4 |
| Topic | Windows Services and Processes |
| VM | `vm-windows-server-lab01` |
| OS | Windows Server 2022 Datacenter Azure Edition |
| Location | Azure Canada East |
| Shell | Administrator: Windows PowerShell |
| Date | 6 December 2026 |

## 2. Learning objectives

1. Enumerate Windows services and inspect service state.
2. Distinguish current service state from configured startup mode.
3. Identify required and dependent services.
4. Enumerate processes and inspect process identifiers.
5. Sort processes by accumulated CPU time and resident memory.
6. Inspect an individual process by PID and process name.
7. Stop a non-critical application process and verify termination.
8. Inventory stopped services and understand why stopped status alone is not proof of a fault.

## 3. Practical work and commands

### 3.1 Enumerate services

Command:

```powershell
Get-Service
```

Purpose: Lists services visible to the PowerShell session, including service status, internal name and display name.

A specific service was inspected:

```powershell
Get-Service -Name Spooler
```

Observed result: `Spooler` (Print Spooler) was **Running**.

### 3.2 Inspect service state and startup mode

Command:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" | Format-List Name, State, StartMode
```

Observed result:

| Property | Value |
|---|---|
| Name | Spooler |
| State | Running |
| StartMode | Auto |

Interpretation:
- **State** describes whether the service is running at the time of inspection.
- **StartMode** describes its configured startup behaviour.
- `Auto` means Windows is configured to start the service automatically.

The knowledge check used the scenario `State = Stopped`, `StartMode = Auto`. Correct interpretation: the service is currently stopped but configured for automatic startup; it is not necessarily disabled or deleted.

### 3.3 Inspect service dependencies

Commands:

```powershell
Get-Service -Name Spooler -DependentServices
Get-Service -Name Spooler -RequiredServices
```

Observed:
- The `-DependentServices` query returned no listed dependent services.
- The `-RequiredServices` query listed `RPCSS` (Remote Procedure Call (RPC)) and `http` (HTTP Service), both shown as Running.

Definitions:
- **RequiredServices:** services that the selected service depends on.
- **DependentServices:** services that depend on the selected service.

### 3.4 Enumerate processes

Command:

```powershell
Get-Process
```

Purpose: Lists running processes and properties such as process name, ID, CPU time and memory-related values.

Examples observed included `System`, `svchost`, `taskhostw`, `wininit`, `winlogon`, `WindowsAzureGuestAgent` and `WmiPrvSE`.

### 3.5 Investigate processes by accumulated CPU time

Command:

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 ProcessName, Id, CPU
```

Purpose: Displays the ten processes with the highest accumulated CPU time.

Examples in the captured output included:
- `System` – PID 4
- `MsMpEng` – PID 2248
- `dwm` – PID 5096
- `WindowsAzureGuestAgent` – PID 2176

**Important:** The `CPU` property from `Get-Process` is accumulated processor time (seconds), not instantaneous CPU utilization percentage. A high cumulative value alone does not prove a current CPU bottleneck.

### 3.6 Investigate memory usage

Command:

```powershell
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 10 ProcessName, Id, @{Name="MemoryMB";Expression={[math]::Round($_.WorkingSet64 / 1MB,2)}}
```

Purpose: Sorts processes by `WorkingSet64` and displays the top ten, converting bytes to megabytes.

The captured output showed `MsMpEng` (Microsoft Defender Antivirus) at approximately 161.3 MB at that measurement. Other processes included `svchost`, `dwm` and `WindowsAzureGuestAgent`.

**Important:** Working set is resident physical memory at the time of measurement. Values can change between measurements. Interpret memory use in the context of total RAM and system performance.

### 3.7 Inspect a process by PID

Command:

```powershell
Get-Process -Id 2248 | Format-List *
```

The process was identified as `MsMpEng` (Microsoft Defender Antivirus). The output reported `Responding = True`. Its WorkingSet64 was also inspected.

Follow-up verification commands:

```powershell
Get-Process -Id 2248
Get-Process -Name MsMpEng
```

Both identified the same process, PID 2248. CPU time and working-set values changed between observations, which is normal for an active process.

### 3.8 Controlled process termination and verification

Notepad was opened as a non-critical test application.

Identify it:

```powershell
Get-Process -Name notepad
```

Observed process: `notepad`, PID 2832.

Stop it:

```powershell
Stop-Process -Name notepad
```

Verify:

```powershell
Get-Process -Name notepad -ErrorAction SilentlyContinue
```

Observed result: no matching process was returned after termination. The controlled process-management exercise passed.

**Safety note:** The lab did not terminate Microsoft Defender, Windows services, or other critical operating-system processes. In operational environments, identify the process, assess impact, obtain appropriate approval and verify service/application dependencies before termination.

### 3.9 Inventory stopped services

Command:

```powershell
Get-Service | Where-Object {$_.Status -eq "Stopped"} | Select-Object Name, DisplayName
```

Purpose: Lists services whose current status is Stopped.

Examples visible in the captured output included `WaaSMedicSvc`, `WbioSrvc`, `Wecsvc`, `WSearch`, `WmiApSrv` and `WMPNetworkSvc`.

**Operational interpretation:** A stopped service is not automatically a fault. Some services are manual, trigger-start or not required in the current workload. Before remediation, inspect startup configuration, dependencies, workload requirements and relevant Event Viewer entries.

## 4. Key concepts learned

| Concept | Meaning |
|---|---|
| Service State | Current running/stopped state |
| StartMode | Configured service startup behaviour |
| RequiredServices | Services required by the selected service |
| DependentServices | Services that require the selected service |
| Process ID (PID) | Identifier used to target a specific process |
| CPU time | Accumulated processor time, not current CPU percentage |
| WorkingSet64 | Resident physical memory used by a process |
| Process verification | Re-checking that the target process is present or absent after an action |

## 5. Completion status

### Completed in this session
- [x] Enumerated Windows services.
- [x] Inspected Print Spooler status.
- [x] Inspected Print Spooler startup mode.
- [x] Checked required and dependent services.
- [x] Enumerated processes.
- [x] Sorted processes by accumulated CPU time.
- [x] Sorted processes by working-set memory.
- [x] Inspected Microsoft Defender by PID and process name.
- [x] Identified Notepad and recorded its PID.
- [x] Stopped Notepad and verified that it was no longer running.
- [x] Listed stopped Windows services.
- [x] Passed the service State/StartMode knowledge check.

### Not completed – carry forward
- [ ] Practise starting and stopping a suitable non-critical Windows service.
- [ ] Practise changing a suitable service startup type and restoring its original setting.
- [ ] Review service and process-related events in Event Viewer.

These items are intentionally marked outstanding; no service configuration changes were made during this session.

## 6. Troubleshooting approach

When investigating a service or process issue:
1. Confirm the affected service/process name and identifier.
2. Capture current state and configuration before making changes.
3. Check required/dependent services where relevant.
4. Review CPU, memory and other resource indicators over time.
5. Check Event Viewer and application-specific logs.
6. Assess operational impact and authorization before changing or terminating anything.
7. Make one controlled change at a time and verify the result.
8. Record the change, outcome and any rollback performed.

## 7. Evidence

The accompanying evidence PDF contains screenshots captured during the practical session, including service inspection, dependency checks, process enumeration, CPU/memory analysis, PID investigation, Notepad termination and stopped-service inventory.

## 8. Conclusion

Day 4 completed the core investigation exercises for Windows Services and Processes using Administrator PowerShell on the Azure Windows Server VM. The session emphasized observation, interpretation and safe process management. Service start/stop and startup-type modification exercises remain for a follow-up lab.
