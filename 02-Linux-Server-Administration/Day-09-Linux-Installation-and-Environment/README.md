# Day 09 — Linux Installation and Environment

## Objective
Understand common Linux deployment environments and inspect the installed Ubuntu environment, user identity, hostname, shell, and current working directory.

## Environment
- Host operating system: Windows workstation
- Linux deployment model: Windows Subsystem for Linux (WSL 2)
- Distribution: Ubuntu 26.04.1 LTS
- Release codename shown by the system: resolute
- Kernel observed previously: Linux 6.8.58.1 WSL2
- Architecture: x86_64

## Concepts covered
Linux can run directly on physical hardware, inside a virtual machine, on a cloud virtual machine, or through WSL 2. WSL 2 provides a Linux kernel environment integrated with Windows.

## Practical command register

Executed in the Ubuntu Bash shell:

```bash
cat /etc/os-release
whoami
hostname
echo $SHELL
pwd
```

## Observed results

| Check | Captured result |
|---|---|
| Distribution | Ubuntu |
| Version | 26.04.1 LTS |
| Codename | resolute |
| Linux user | shrav |
| Hostname | Kiran |
| Shell | /bin/bash |
| Current directory | /mnt/c/Users/shrav |

The current directory is within the Windows C: drive mounted in WSL at `/mnt/c`.

## Validation
All five commands executed and returned the displayed output in the supplied terminal screenshot.

## Scope and limitations
This was a read-only inspection. No installation, package update, user change, hostname change, or shell configuration change was performed. The release and environment values are point-in-time observations.

## Evidence
The combined Day 08 and Day 09 screenshot record is maintained in [Linux Days 08–09 Evidence](../Evidence/README.md).

## Outcome
Day 09 objectives completed. The existing Ubuntu environment and basic user/session context have been identified for the next Linux administration exercises.
