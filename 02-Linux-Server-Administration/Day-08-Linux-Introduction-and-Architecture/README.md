# Day 08 — Linux Introduction and Architecture

## Objective
Understand Linux as an operating system, identify common Linux distributions, and describe the major layers of Linux architecture. Verify access to the existing Ubuntu environment through Windows Subsystem for Linux (WSL 2).

## Environment
- Host: Windows workstation
- Linux environment: Ubuntu through WSL 2
- Default WSL distribution: Ubuntu
- Default WSL version: 2

## Concepts covered
- Linux is an open-source, Unix-like operating system built around the Linux kernel.
- Linux distributions package the kernel with system libraries, utilities, package management, and applications.
- Common distributions include Ubuntu, Debian, Red Hat Enterprise Linux, SUSE Linux Enterprise, and Rocky Linux.
- The kernel manages processes, memory, devices, filesystems, and networking.
- The shell provides a command interface between the user and operating-system services.
- Linux is widely used for servers, cloud infrastructure, containers, networking, and DevOps.

## Practical verification

Commands executed:

```powershell
wsl --status
wsl
```

Inside Ubuntu:

```bash
uname -a
```

## Observed results
- Default distribution: Ubuntu
- Default WSL version: 2
- Kernel reported by `uname -a`: Linux 6.8.58.1-microsoft-standard-WSL2
- Architecture: x86_64
- Operating-system identifier: GNU/Linux
- Ubuntu shell launched successfully.

## Validation
The screenshot evidence confirms that WSL reports Ubuntu as its default distribution with WSL version 2, that the Ubuntu shell starts, and that `uname -a` returns Linux kernel and architecture information.

## Scope and limitations
This was an introductory and read-only environment verification exercise. No Linux packages, services, users, or system configuration were changed. The commands do not constitute a full operating-system health assessment.

## Evidence
The combined Day 08 and Day 09 screenshot record is maintained in [Linux Days 08–09 Evidence](../Evidence/README.md).

## Outcome
Day 08 objectives completed. Existing Ubuntu-on-WSL 2 environment is available for subsequent Linux administration exercises.
