# Project 1 — Windows Server Administration Lab

**Programme:** IT Infrastructure Operations — 8-week / 56-day curriculum  
**Day:** 6  
**Date:** 8 December 2026  
**Workstream:** Windows Server Administration  
**Status:** Practical assessment completed; screenshot evidence pending upload

## Project overview

This project consolidates routine Windows administration and operational inspection across a local Windows workstation and an Azure-hosted Windows Server 2022 VM. It demonstrates how to establish a baseline, inspect services and processes, review local identities and group membership, inspect NTFS access controls, and examine recent System events using PowerShell.

The work was deliberately read-only. No services were stopped or restarted, no users or groups were changed, no ACLs were modified, and no event logs were cleared.

## Objectives

- Establish and record the operating-system and host identity of each environment.
- Inspect running services and process activity.
- Enumerate local user accounts and local groups.
- Verify local Administrators group membership.
- Inspect the owner and access entries on the workstation lab folder.
- Review a sample of recent System log events on both environments.
- Distinguish an observed state from a fault diagnosis.
- Maintain a reproducible command record and evidence trail.

## Environments

| Attribute | Local workstation | Azure virtual machine |
|---|---|---|
| Hostname | `KIRAN` | `vm-windows-serv` |
| Operating system | Windows 10 Pro | Windows Server 2022 Datacenter Azure Edition |
| Version reported | `2009` | Edition verified with CIM |
| Architecture | 64-bit | Not captured in the final server screenshot |
| Access | Local PowerShell | RDP; elevated PowerShell |
| Purpose | Workstation-side administration practice | Actual Windows Server validation |

The local workstation and Azure VM are separate systems. Results from one environment are not presented as results from the other.

## Project results

### Local workstation

- Computer identity and OS details retrieved successfully.
- **140** services were reported in the Running state at the time of the count.
- Top five processes by accumulated CPU time were retrieved. Chrome appeared in three process entries, followed by Explorer and Microsoft.AAD.BrokerPlugin.
- Local users and local groups were enumerated.
- The current account was `KIRAN\shrav`; the local Administrators group contained `KIRAN\Administrator`, `KIRAN\kiran`, and `KIRAN\shrav`.
- The `C:\Users\shrav\IT-Labs` folder owner was `KIRAN\shrav`. The displayed access entries granted Full Control to SYSTEM, BUILTIN\Administrators, and KIRAN\shrav.
- The latest 10 System events returned by the query were all Information-level in the captured output.

### Azure Windows Server VM

- RDP access and elevated PowerShell session were confirmed.
- Hostname: `vm-windows-serv`.
- OS caption: **Microsoft Windows Server 2022 Datacenter Azure Edition**.
- **82** services were reported in the Running state at the time of the count.
- Top five processes by accumulated CPU time were retrieved: MsMpEng, System, dwm, WindowsAzureGuestAgent, and SearchApp.
- Local accounts `azureuser` and `labuser01` were enabled in the captured output. DefaultAccount, Guest, and WDAGUtilityAccount were disabled.
- The local Administrators group query returned `vm-windows-serv\azureuser`.
- The latest 10 System events returned by the query were Information-level Event ID 7036 (Service Control Manager) and Event ID 1808 (Microsoft-Windows-TPM-WMI) in the captured sample.

Counts and process CPU values are point-in-time observations and may vary on subsequent runs. Accumulated process CPU time is not instantaneous CPU utilization.

## Deliverables

- [Detailed lab documentation and complete command register](Day-06-Lab-Documentation.md)
- [Evidence folder and screenshot upload instructions](Evidence/README.md)

## Scope boundaries and limitations

- This was an inspection and validation project, not a server hardening or configuration-change exercise.
- The workstation ACL was inspected; no ACL was changed.
- Local user and group membership was inspected; no account or group was modified.
- The local workstation and Azure VM were both inspected, but not every check was identical on both systems. In particular, the NTFS ACL inspection was performed on the workstation lab folder.
- Event review was limited to the latest 10 System events returned by the query on each environment. It does not establish that the complete System log contains no warnings or errors.
- The project did not test recovery, service restart, account creation, remote access policy changes, or permission remediation.
- A combined PowerShell reporting attempt produced a pipeline binding error because a heading command received pipeline input. The checks were rerun as separate commands and the final outputs were obtained successfully. This was a command composition issue, not evidence of a server fault.

## Security and operational controls

- All recorded commands were read-only except creation of the local lab directory and changing the current PowerShell location during workspace setup.
- No credentials, tokens, private keys, subscription identifiers, or public IP addresses are included in this documentation.
- Do not upload screenshots containing passwords, tokens, public IPs, subscription IDs, or other sensitive values. Redact before committing.

## Completion

**Day 6 practical assessment: completed.** The documentation is prepared. Screenshot evidence is intentionally left pending so the learner can upload the selected, redacted screenshots into the Evidence folder.

**Next curriculum step:** Day 7 — test/evidence review, final documentation checks, and GitHub evidence completion.
