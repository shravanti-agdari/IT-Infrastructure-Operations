# Day 11 — Linux Users and Groups

## Objective
Inspect the current Linux account, its numeric identity, primary and supplementary group memberships, account database entry, and sudo authorization.

## Environment
- Host operating system: Windows workstation
- Linux environment: Ubuntu 26.04.1 LTS on WSL 2
- Account inspected: `shrav`

## Concepts covered
- UID identifies a Linux user account numerically.
- GID identifies a group numerically.
- A primary group is associated with the user's default group identity.
- Supplementary groups provide additional group memberships and access.
- `/etc/passwd` contains account metadata; password hashes are stored separately.
- Membership in the `sudo` group can grant permission to run commands through sudo, subject to the system's sudo policy.

## Practical command register

Executed in Ubuntu:

```bash
whoami
id
groups
getent passwd shrav
id -gn
sudo -l
```

## Observed account details

| Attribute | Captured result |
|---|---|
| Username | `shrav` |
| UID | `1000` |
| Primary GID | `1000` |
| Primary group | `shrav` |
| Home directory | `/home/shrav` |
| Login shell | `/bin/bash` |
| Supplementary groups | `adm`, `cdrom`, `sudo`, `dip`, `plugdev`, `users` |

The final `sudo -l` output confirmed that user `shrav` may run the listed commands on host `Kiran`, with policy `(ALL : ALL) ALL`.

## Troubleshooting record — Ubuntu password recovery

Initial sudo authentication attempts failed because the Ubuntu account password was not remembered. The WSL launcher command was first entered inside the Linux shell, where `wsl` was not available as a Linux command.

The recovery was then performed from Windows PowerShell:

```powershell
wsl -u root
```

From the resulting root shell, the Ubuntu account password was reset:

```bash
passwd shrav
```

The terminal reported `password updated successfully`. Ubuntu was then launched normally, and `sudo -l` completed successfully using the new Ubuntu password.

The Windows PowerShell command `wsl -u root` must be run from Windows, not from inside the Ubuntu Bash shell. The Ubuntu password is separate from the Windows or Microsoft account password.

## Validation
- Current username, UID and GID verified.
- Primary and supplementary groups enumerated.
- Account record retrieved with `getent passwd shrav`.
- Sudo policy successfully displayed after password recovery.
- Password value is intentionally excluded from this record and from the evidence package.

## Scope and limitations
This exercise inspected one existing account and its sudo policy. It did not create or modify user accounts or groups, change group memberships, or test access as another user. The password reset changed the Ubuntu account credential only.

## Evidence
The combined Day 10 and Day 11 evidence PDF will be uploaded to the [Linux Administration Evidence folder](../Evidence/README.md).

## Outcome
Day 11 practical objectives completed. The existing Linux account and group configuration were inspected, and sudo authentication was restored and verified.
