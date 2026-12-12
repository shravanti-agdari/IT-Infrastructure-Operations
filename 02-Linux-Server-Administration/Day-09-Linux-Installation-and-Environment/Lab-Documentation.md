# Day 09 — Lab Documentation

## Lab record
**Topic:** Linux Installation and Environment  
**Activity type:** Environment inspection  
**Environment:** Ubuntu 26.04.1 LTS through WSL 2

## Procedure and command register

| Command | Purpose |
|---|---|
| `cat /etc/os-release` | Reads distribution and release identification |
| `whoami` | Displays the effective current username |
| `hostname` | Displays the system hostname |
| `echo $SHELL` | Displays the shell path held in the SHELL environment variable |
| `pwd` | Displays the current working directory |

## Captured observations
- Distribution: Ubuntu 26.04.1 LTS
- Codename: resolute
- User: shrav
- Hostname: Kiran
- Shell: /bin/bash
- Working directory: /mnt/c/Users/shrav

## Technical interpretation
The Linux username identifies the account running the shell, while the hostname identifies the system. Bash is the command interpreter in use. The `/mnt/c` path exposes the Windows C: drive within the WSL filesystem integration.

## Change control
All commands were informational. No configuration changes or installations were performed.

## Validation and limitations
The supplied screenshot records successful execution and visible output for all five commands. It does not verify package update status, network connectivity, service health, or persistence after a restart.

## Evidence
See the combined Day 08 and Day 09 evidence PDF referenced in the parent [Evidence README](../Evidence/README.md).
