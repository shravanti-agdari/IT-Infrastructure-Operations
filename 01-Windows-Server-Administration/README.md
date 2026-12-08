# Windows Server Administration

This workstream documents practical Windows Server deployment, configuration, administration, security, maintenance, and troubleshooting.

## Scope

- Windows Server architecture, editions, and administration tools
- Local users, groups, permissions, and security controls
- Windows services, processes, and resource inspection
- Remote Desktop administration and secure access
- Event Viewer, Windows logs, and PowerShell diagnostics
- Server maintenance, operational validation, and troubleshooting

## Lab and project records

| Record | Focus | Status |
|---|---|---|
| [Azure Windows Server 2022 Secure RDP Administration Lab](Azure-Windows-Server-RDP-Lab/README.md) | Azure-hosted Windows Server access and administration | Documented |
| [Day 4 — Windows Services and Processes](Day-04-Windows-Services-and-Processes/README.md) | Service state, startup configuration, dependencies, process inspection and safe process management | Completed; follow-up items recorded |
| [Day 5 — Event Viewer and Server Troubleshooting](Day-05-Event-Viewer-and-Server-Troubleshooting/README.md) | Windows logs, event filtering, event investigation, DNS and Windows Time diagnostics | **Completed** |
| [Day 6 — Project 1: Windows Server Administration Lab](Day-06-Project-01-Windows-Server-Administration-Lab/README.md) | Workstation and Azure Windows Server baseline, services, processes, users, groups, NTFS ACL inspection and System events | Practical completed; screenshots pending |

## Operational documentation expectations

Each lab should include:

- Environment details and learning objectives
- Commands and configuration steps actually performed
- Expected versus observed results
- Validation and troubleshooting procedures
- Security and operational impact considerations
- Evidence with sensitive information redacted
- Outstanding work and follow-up actions

Use PowerShell for repeatable inspection and administration where appropriate. Record whether a command was read-only or changed system configuration, and document rollback steps for changes.

## Safe administration

Do not stop critical services, terminate operating-system processes, or change server configuration without understanding the impact. Capture the initial state, assess dependencies, make one controlled change at a time, and verify the result.

See the [portfolio root](../README.md) for the overall programme, documentation standard, evidence policy, and Git workflow.
