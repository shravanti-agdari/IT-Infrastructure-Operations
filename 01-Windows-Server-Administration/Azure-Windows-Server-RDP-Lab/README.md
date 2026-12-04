# Azure Windows Server 2022 - Secure RDP Administration Lab

## 1. Objective

Administer an existing Windows Server 2022 virtual machine hosted in Azure while restricting Remote Desktop Protocol (RDP) access to an authorized source IP address. The engineering focus is Windows Server administration, secure remote access, service and registry validation, and troubleshooting.

This is documentation of an existing lab. **Do not redeploy the VM or create duplicate Azure resources for this repository.**

## 2. Environment record

The VM details below are visible in the recovered Azure Portal screenshots from December 3, 2026. Sensitive subscription and IP details have been excluded from this public repository.

| Setting | Verified / recorded value |
|---|---|
| VM name | vm-windows-server-lab01 |
| OS image | Windows Server 2022 Datacenter: Azure Edition |
| OS build | 20348 (PowerShell Get-ComputerInfo output) |
| Region | Canada East |
| VM size | Standard_B2ts_v2 |
| Reported capacity | 2 vCPU, 1 GiB RAM |
| Resource group | rg-it-infrastructure-labs1 |
| Local administrator | Account configured; username omitted from public evidence |
| Remote administration | RDP, TCP 3389 |

## 3. Logical architecture

Authorized administrator workstation (source IP restricted to /32)
→ Azure Network Security Group inbound rule
→ VM network interface
→ RDP over TCP 3389
→ Windows Server session with Network Level Authentication (NLA)

The final NSG screenshot shows:
- Rule name: Allow-RDP-Home-IP
- Priority: 300
- Protocol: TCP
- Destination port: 3389
- Action: Allow
- Source: a specific authorized IPv4 address using /32 notation (redacted in the public evidence package)

**Security requirement:** Do not expose RDP to 0.0.0.0/0 or unrestricted Internet sources. Confirm the source address and effective NSG rules before access.

## 4. Implementation status

The following tasks were reported completed by the operator and are now supported by recovered screenshots where indicated:

1. Deployed the Windows Server 2022 Azure VM — Azure Portal overview screenshot recovered.
2. Configured an inbound NSG rule for RDP restricted to the authorized home public IP /32 — final NSG screenshot recovered; source address redacted.
3. Verified the TermService service was running — previously reported by operator; separate supporting screenshot not located in this evidence set.
4. Verified fDenyTSConnections = 0 — previously reported by operator; screenshot not located in this evidence set.
5. Verified NLA UserAuthentication = 1 — previously reported by operator; screenshot not located in this evidence set.
6. Reset the local administrator password through Azure — previously reported by operator; no password or reset details are included in the public evidence.
7. Successfully connected using RDP — reported by operator. The recovered Azure Native RDP connection screenshot documents connection settings, not the post-login desktop session.

Do not commit passwords, public IP addresses, subscription IDs, tokens, or other secrets.

## 5. Validation and evidence status

| Validation | Result | Evidence status |
|---|---|---|
| VM deployment and environment | VM shown Running in Canada East; Windows Server 2022 Datacenter Azure Edition; Standard_B2ts_v2 | Screenshot recovered; identifiers redacted |
| OS version/build | Windows Server 2022 Datacenter Azure Edition, build 20348 | PowerShell output screenshot recovered |
| NSG RDP rule | Allow-RDP-Home-IP, priority 300, TCP 3389, Allow; source restricted to one authorized /32 | Final NSG screenshot recovered; IP redacted |
| RDP connection settings | Native RDP pane shows destination port 3389 | Screenshot recovered; IPs/account redacted |
| Successful interactive RDP login | Reported successful by operator | User-reported; post-login screenshot not located |
| TermService | Reported Running | User-reported; screenshot not located |
| RDP enabled registry setting | Reported fDenyTSConnections = 0 | User-reported; screenshot not located |
| NLA registry setting | Reported UserAuthentication = 1 | User-reported; screenshot not located |
| Windows Update service state | wuauserv Running, cryptsvc Running, BITS Stopped at capture time | PowerShell output screenshot recovered |
| Microsoft endpoint connectivity | TCP 443 succeeded for the tested Microsoft update and Microsoft endpoints | Run Command screenshot recovered |
| Effective NSG rules review | Final inbound rules visible; custom RDP rule plus default platform rules | Screenshot recovered; IP redacted |

Suggested elevated PowerShell checks for a future verification pass:

    Get-Service -Name TermService

    Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections

    Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name UserAuthentication

    Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber

## 6. Troubleshooting: OpenSSH Server capability

### Observed symptoms

- OpenSSH Server capability installation failed with error 0x800f0950.
- Windows Update service was started and installation was retried.
- The same error persisted.
- A CBS log screenshot records Features-on-Demand / Windows Update retrieval failures, including 0x80070002 and CBS_E_INVALID_WINDOWS_UPDATE_COUNT messages.
- A diagnostic capture showed wuauserv and cryptsvc running while BITS was stopped.
- Connectivity checks to the captured Microsoft endpoints over TCP 443 succeeded.

### Root-cause status

The root cause has not been established. The evidence does not prove a specific cause such as WSUS policy, update-source configuration, image corruption, or missing package files. The policy diagnostic screenshot showed the queried policy paths as not configured; this alone does not establish the root cause.

### Next diagnostic steps

- Record the exact capability-installation command and full error output.
- Review the CBS and DISM logs around the failure timestamp.
- Confirm Windows Update source and servicing configuration using supported diagnostic methods.
- Identify a supported OpenSSH Server installation method for this VM image before retrying.

OpenSSH Server installation is not required to meet the RDP administration objective. Keep this as a separate unresolved issue.

## 7. Security controls

- Keep RDP restricted to a trusted source IP /32.
- Never create an unrestricted TCP 3389 rule.
- Keep Network Level Authentication enabled.
- Use a strong, unique local administrator password; never store it in Git.
- Use least privilege for Azure administration.
- Redact IP addresses, subscription identifiers, credentials, and account details from evidence.
- Remove temporary access rules when no longer required.
- Consider Just-in-Time VM access or a managed administrative access path for future production-style deployments.

## 8. Cost considerations

Actual charges have not been verified. Compute, managed disks, public IP resources, and associated services may incur costs. Deallocating a VM can stop compute charges, but disks and some network resources may continue to incur charges.

Before making changes:
- Review the VM and related resources in Azure Cost Management.
- Record the actual resource inventory.
- Confirm whether resources are shared with other labs.

## 9. Cleanup and rollback

When the lab is no longer required:
1. Save final redacted evidence.
2. Remove the temporary RDP NSG rule if it is no longer needed.
3. Identify the VM, disks, NIC, public IP, and dependencies.
4. Delete only resources confirmed to be dedicated to this lab and safe to remove.
5. Verify the resulting resource inventory and cost view.

Do not delete the resource group blindly if it contains resources used by another workload or lab.

## 10. Outcomes and remaining work

**Screenshot-supported:** VM overview and OS image, Windows Server build, RDP connection settings, final restricted NSG rule, Windows Update service state, Microsoft endpoint connectivity, and OpenSSH/CBS failure diagnostics.

**Operator-reported:** successful RDP login, TermService running, RDP enabled registry value, NLA registry value, and password reset.

**Still pending:** screenshot evidence for the service/registry checks and post-login desktop, an independent effective-rule review, Azure cost review, and further OpenSSH diagnostics.

The public evidence appendix is redacted. The original screenshots contained sensitive IP and subscription details, which are not reproduced in this repository.
