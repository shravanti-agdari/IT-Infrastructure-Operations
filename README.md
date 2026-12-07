# IT Infrastructure Operations Portfolio

A hands-on engineering portfolio documenting practical work in **Windows Server, Linux administration, networking, identity and access management, Azure infrastructure, monitoring, troubleshooting, and automation**.

The portfolio is built around an applied 56-day learning programme. Each lab is documented as an operational engineering record—not a learning diary—with reproducible steps, validation, security considerations, troubleshooting notes, and supporting evidence.

---

## Portfolio at a glance

| Workstream | Focus | Status |
|---|---|---|
| [01 · Windows Server Administration](01-Windows-Server-Administration/README.md) | Windows Server operations, services, processes, RDP, diagnostics | In progress |
| [02 · Linux Server Administration](02-Linux-Server-Administration/README.md) | Linux administration, users, groups, permissions, services | Planned |
| [03 · Network Administration](03-Network-Administration/README.md) | IP addressing, subnetting, connectivity, protocols, troubleshooting | Planned |
| [04 · Active Directory](04-Active-Directory/README.md) | Directory services, identity, groups, authentication and access | Planned |
| [05 · DNS and DHCP](05-DNS-and-DHCP/README.md) | Name resolution, address assignment and troubleshooting | Planned |
| [06 · Remote Access Administration](06-Remote-Access-Administration/README.md) | Secure RDP, SSH and remote administration | In progress |
| [07 · System Monitoring](07-System-Monitoring/README.md) | Event logs, service health, resource monitoring, backup and recovery | Planned |
| [08 · Troubleshooting and Incident Management](08-Troubleshooting-and-Incident-Management/README.md) | Diagnostics, incident records, root-cause analysis and runbooks | Planned |

## Current progress

**Programme:** 8-week / 56-day IT Infrastructure Operations curriculum

- Completed: Days 1–5
- Next lesson: Day 6 — Project 1: Windows Server Administration Lab
- Current practical environment: Windows Server 2022 Azure VM and local workstation, selected according to the lab requirements

The Azure-dependent practical exercises are being prioritised ahead of the Azure credit expiry. Remaining topics will use the local workstation and local lab environments wherever technically appropriate.

## Featured practical work

- [Azure Windows Server 2022 Secure RDP Administration Lab](01-Windows-Server-Administration/Azure-Windows-Server-RDP-Lab/README.md)
- [Day 4 — Windows Services and Processes](01-Windows-Server-Administration/Day-04-Windows-Services-and-Processes/README.md)
- [Day 5 — Event Viewer and Server Troubleshooting](01-Windows-Server-Administration/Day-05-Event-Viewer-and-Server-Troubleshooting/README.md)

New labs and project records will be linked here as they are completed and verified.

## Engineering documentation standard

Each substantial lab or project should provide the information needed for another technical person to understand, reproduce, and assess the work:

1. **Problem and objectives** — operational context, scope, assumptions, and intended result.
2. **Environment and architecture** — platform, versions, topology, resources, and dependencies.
3. **Prerequisites** — permissions, tools, access, and required configuration.
4. **Implementation** — ordered steps, commands, scripts, and configuration.
5. **Security** — least privilege, access boundaries, hardening, and sensitive-data handling.
6. **Validation** — test procedure, observed output, and pass/fail result.
7. **Troubleshooting** — symptoms, diagnostics, resolution, and known limitations.
8. **Cost and resource management** — relevant cloud cost considerations and resource usage.
9. **Cleanup and rollback** — safe teardown, restoration, and operational handover.
10. **Outcome and next steps** — evidence-supported results and possible improvements.

## Standard lab structure

Use this structure for new topic or project folders where it fits the work:

```text
Project-or-Day-Name/
├── README.md
├── Lab-Documentation.md
└── Evidence/
    ├── README.md
    ├── screenshots/
    └── evidence.pdf
```

Existing folders will be preserved. New records will be placed in the appropriate existing workstream rather than creating unnecessary top-level folders. File and folder naming will follow the conventions of the parent workstream.

## Evidence quality and security

- Include relevant screenshots, command output, configuration extracts, and test results.
- Redact passwords, private keys, tokens, subscription identifiers, public IP addresses, and other sensitive information where appropriate.
- Never commit credentials or secrets.
- Distinguish **observed and verified results** from user-reported information, assumptions, and pending tests.
- Do not claim a root cause unless diagnostic evidence supports it.
- Record incomplete exercises explicitly rather than marking them complete.

## Change and review workflow

Portfolio updates follow a controlled Git workflow:

1. Inspect the current repository tree and existing files.
2. Confirm the correct workstream and destination path.
3. Create a focused branch and make the documentation or evidence change.
4. Review the changed files and check for accidental duplication or sensitive data.
5. Open a pull request for review.
6. Merge only after the changes have been checked.
7. Verify the final files on the `main` branch.

## Related portfolios

To keep the work clearly separated:

- [Cloud-DevOps-Journey](https://github.com/shravanti-agdari/Cloud-DevOps-Journey) — DevOps, cloud engineering, CI/CD and related work.
- [Azure-Certification-Labs](https://github.com/shravanti-agdari/Azure-Certification-Labs) — AZ-900 and AZ-104 certification preparation and labs.

This repository is dedicated to **IT infrastructure and systems operations**.
