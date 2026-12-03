# IT Infrastructure Operations Portfolio

A practical engineering portfolio focused on enterprise IT infrastructure, Windows and Linux server administration, networking, secure remote access, systems monitoring, and operational troubleshooting.

## Portfolio structure

| Area | Scope |
|---|---|
| [01 - Windows Server Administration](01-Windows-Server-Administration/README.md) | Windows Server deployment, administration, remote access, roles, services, and maintenance |
| [02 - Linux Server Administration](02-Linux-Server-Administration/README.md) | Linux users, permissions, services, packages, storage, SSH, and shell administration |
| [03 - Network Administration](03-Network-Administration/README.md) | IP addressing, routing, switching concepts, connectivity, and network troubleshooting |
| [04 - Active Directory](04-Active-Directory/README.md) | Identity, users, groups, organizational units, and Group Policy |
| [05 - DNS and DHCP](05-DNS-and-DHCP/README.md) | Name resolution, address assignment, scopes, records, and troubleshooting |
| [06 - Remote Access Administration](06-Remote-Access-Administration/README.md) | RDP, SSH, secure administration paths, and access controls |
| [07 - System Monitoring](07-System-Monitoring/README.md) | Logs, service health, resource monitoring, alerting, and operational checks |
| [08 - Troubleshooting and Incident Management](08-Troubleshooting-and-Incident-Management/README.md) | Incident records, diagnostics, root-cause analysis, and runbooks |

## Engineering project standard

Each substantial project should include:
1. Real-world problem statement, objectives, scope, and assumptions
2. Architecture and environment details
3. Prerequisites and implementation steps
4. Exact configuration with secrets excluded
5. Security controls and operational considerations
6. Validation procedures, results, and redacted evidence
7. Troubleshooting, known limitations, and root-cause status
8. Cost considerations where hosted resources are used
9. Cleanup, rollback, and operational handover
10. Outcomes and possible improvements

## Current project

- [Azure Windows Server 2022 Secure RDP Administration Lab](01-Windows-Server-Administration/Azure-Windows-Server-RDP-Lab/README.md)

This lab is documented here because its primary learning outcomes are Windows Server administration and secure remote access. Azure is the hosting platform; the VM is not redeployed as part of this repository setup.

## Evidence and security

Never commit passwords, private keys, access tokens, subscription IDs, or other secrets. Redact public IP addresses and sensitive account/resource identifiers from screenshots and logs. Record whether a result is independently evidenced, user-reported, or still pending verification. Do not claim a root cause until diagnostic evidence supports it.

## Relationship to the Cloud & DevOps portfolio

Cloud platform engineering, Terraform, CI/CD, containerization, and DevSecOps projects are maintained separately in the [Cloud-DevOps-Journey](https://github.com/shravanti-agdari/Cloud-DevOps-Journey) repository. This repository focuses on IT infrastructure and systems operations to keep the two career portfolios clear and non-duplicative.
