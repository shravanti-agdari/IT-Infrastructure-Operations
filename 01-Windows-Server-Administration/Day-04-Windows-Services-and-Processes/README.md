# Day 4 – Windows Services and Processes

**Track:** 8-week IT Infrastructure Operations roadmap  
**Environment:** Azure VM `vm-windows-server-lab01` – Windows Server 2022 Datacenter Azure Edition  
**Date:** 6 December 2026  
**Session:** Administrator PowerShell

## Objectives
- Inspect Windows services and their current states.
- Read service startup configuration and dependencies.
- Enumerate Windows processes and investigate CPU and memory metrics.
- Inspect a process by PID and name.
- Safely stop a non-critical application process and verify the result.
- Inventory stopped services without assuming that stopped means faulty.

## Lab files
- [Detailed lab documentation](Day-04-Lab-Documentation.md)
- [Evidence folder](Evidence/)

## Practical outcome
Completed read-only service and process investigations, resource inspection, and a controlled Notepad process termination/verification exercise.

## Scope and follow-up
This session did **not** change a Windows service's startup type or start/stop a Windows service. Those configuration-change exercises remain outstanding for a later practical lab. Stopped services were only inventoried; no remediation was performed.
