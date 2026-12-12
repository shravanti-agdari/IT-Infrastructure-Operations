# Day 08 — Lab Documentation

## Lab record
**Topic:** Linux Introduction and Architecture  
**Activity type:** Concept review and environment verification  
**Environment:** Windows workstation with Ubuntu on WSL 2

## Procedure and command register

1. Checked WSL configuration from Windows PowerShell using `wsl --status`.
2. Confirmed the default distribution was Ubuntu and the default WSL version was 2.
3. Launched the distribution using `wsl`.
4. Queried kernel and platform information using `uname -a`.

## Captured observations
The terminal displayed a Linux 6.8.58.1 Microsoft WSL2 kernel, x86_64 architecture, and GNU/Linux identifier. The Ubuntu shell prompt appeared successfully.

## Technical interpretation
WSL 2 runs a Linux kernel in a lightweight virtualized environment integrated with Windows. The Linux kernel is responsible for core operating-system resource management. The shell is the command interpreter used to interact with the environment.

## Change control
- Read-only inspection and shell launch.
- No package installation or updates.
- No service, user, permission, or network changes.
- No Azure resources created.

## Validation and limitations
The captured terminal output verifies the commands and values listed above at the time of the exercise. It does not independently establish overall Linux system health or validate services and network connectivity.

## Evidence
See the combined Day 08 and Day 09 evidence PDF referenced in the parent [Evidence README](../Evidence/README.md).
