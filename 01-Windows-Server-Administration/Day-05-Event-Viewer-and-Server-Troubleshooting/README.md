# Day 5 – Event Viewer and Server Troubleshooting

**Track:** 8-week IT Infrastructure Operations programme  
**Week:** 1 – Windows Server Administration  
**Environment:** Azure Windows Server VM accessed through RDP  
**Date:** 7 December 2026  
**Shell:** Administrator PowerShell for diagnostic commands

## Objectives

- Navigate Windows Event Viewer and identify the main Windows log categories.
- Understand event levels, providers, Event IDs, General and Details views.
- Filter System events by severity.
- Investigate service-state, DCOM, serial-device and Windows Time events.
- Correlate historical event records with current DNS, time-service and service-state checks.
- Follow an evidence-led troubleshooting process without making unnecessary configuration changes.

## Lab files

- [Evidence PDF](Evidence/Day-05-Event-Viewer-and-Server-Troubleshooting-Evidence.pdf)
- [Evidence folder notes](Evidence/README.md)

## 1. Event Viewer overview

Opened Event Viewer using `eventvwr.msc` and reviewed the Windows Logs categories:

- **Application** – application-generated events.
- **Security** – security auditing activity, subject to audit policy.
- **Setup** – Windows setup and installation events.
- **System** – Windows components, drivers and services.
- **Forwarded Events** – events forwarded from other computers.

The initial overview displayed 432 Application events, 15,835 Security events, 0 Setup events and 2,379 System events. Event volume alone is not an indication of a fault.

## 2. Event ID 7036 – Service Control Manager

Inspected an Information-level event stating that `CaptureService_6c11d` entered the stopped state.

The Details view identified the service name in `param1` and the new state (`stopped`) in `param2`.

**Interpretation:** Event ID 7036 records a service state transition. A service entering the Stopped state is not, by itself, proof of a failure. The service's intended startup behaviour, workload and operational impact must be considered.

## 3. Filtered System log

Applied a filter for **Critical**, **Error** and **Warning** levels. Event Viewer displayed **45 matching events** at the time of the exercise.

Reviewed examples visible in the filtered results:

### DistributedCOM – Event ID 10016 (Warning)

The event described an application-specific Local Activation permission condition. This was recorded for investigation; no permission changes were made and application impact was not established.

### Serial – Event ID 36 (Error)

The event described Windows validating `\\Device\\Serial0`, finding that the hardware register checks did not match the expected serial-port values, and treating the device as not being a serial port.

The event was recorded and reviewed. The lab did not establish an operational impact or a confirmed root cause.

### Time-Service – Event ID 134 (Warning)

The event reported that NtpClient could not resolve `time.windows.com` because of a DNS resolution error (`0x80072AF9`). This was treated as a historical event to investigate, not proof that DNS remained unavailable during the later tests.

## 4. Correlated diagnostic checks

The following read-only commands were used after reviewing Event ID 134.

### Network configuration

```powershell
ipconfig /all
```

The output showed the VM's private IPv4 configuration, a default gateway and Azure-provided DNS resolver `168.63.129.16`. The portfolio evidence copy redacts selected environment-specific identifiers.

### DNS lookup

```powershell
nslookup time.windows.com
```

**Observed result:** The lookup succeeded during the test and returned a non-authoritative answer, including an alias through `twc.trafficmanager.net`.

This confirms name resolution at the time of testing only. It does not establish why the earlier Event ID 134 lookup failed.

### Windows Time status

```powershell
w32tm /query /status
```

**Observed result:** Windows Time reported a recent successful synchronization. The reported source was `VM IC Time Synchronization Provider`.

### Windows Time service state

```powershell
Get-Service W32Time
Get-Service W32Time | Format-List Name, DisplayName, Status, StartType
```

**Observed result:** `W32Time` was **Running** and its `StartType` was **Automatic**.

## 5. Findings and assessment

| Investigation | Observed result | Assessment |
|---|---|---|
| Event ID 7036 | CaptureService_6c11d entered Stopped state | State transition recorded; not proof of failure |
| Event ID 10016 | DistributedCOM Local Activation permission warning | Reviewed; impact not established |
| Event ID 36 | Serial device validation error for `\\Device\\Serial0` | Reviewed; impact/root cause not established |
| Event ID 134 | Time-Service DNS resolution warning | Historical warning; cause not established |
| DNS test | `nslookup time.windows.com` succeeded | Name resolution worked at test time |
| Time status | Recent successful sync; VM IC Time Synchronization Provider | Successful synchronization reported at test time |
| W32Time | Running; Automatic startup | Service state and startup configuration verified |

**Troubleshooting conclusion:** The later DNS lookup succeeded and Windows Time reported a recent successful synchronization. These observations indicate that the earlier warning was not preventing successful time synchronization at the time of the later checks. The original cause of Event ID 134 was not determined. No root cause is claimed.

## 6. Operational method demonstrated

The practical followed this sequence:

1. Identify the event and its severity.
2. Inspect provider, Event ID, timestamp and event message.
3. Review General and Details views.
4. Filter related logs and compare relevant records.
5. Run targeted, read-only diagnostic commands.
6. Assess current service state and operational impact.
7. Avoid corrective changes unless evidence justifies them.
8. Record verified observations and limitations.

## 7. Change control and safety

This session was an inspection and diagnostic exercise. No Windows service was restarted, no DCOM permissions were changed, no network settings were modified and no event logs were cleared.

The investigation demonstrates why administrators should not automatically restart a service or modify configuration solely because an Error or Warning appears in Event Viewer.

## 8. Completion status

- [x] Opened Event Viewer and reviewed Windows Logs categories.
- [x] Inspected Event ID 7036 in General and Details views.
- [x] Filtered System log for Critical, Error and Warning events.
- [x] Reviewed DistributedCOM Event ID 10016.
- [x] Reviewed Serial Event ID 36.
- [x] Reviewed Time-Service Event ID 134.
- [x] Inspected network configuration with `ipconfig /all`.
- [x] Tested DNS resolution with `nslookup`.
- [x] Checked Windows Time status with `w32tm`.
- [x] Verified W32Time service status and startup type.
- [x] Applied evidence-led troubleshooting reasoning and avoided unsupported remediation.

**Day 5 status: Completed.** The core lesson and practical investigation were completed and supporting evidence was captured in the PDF.

## 9. Handover

Day 5 establishes the log-inspection and diagnostic workflow used in Windows Server troubleshooting. Continue to Day 6 – Project 1: Windows Server Administration Lab, using the existing server environment and validating each task before documenting it.
