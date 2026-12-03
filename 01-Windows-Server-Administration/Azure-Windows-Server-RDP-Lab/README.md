# Azure Windows Server 2022 - Secure RDP Administration Lab

## 1. Objective

Administer a Windows Server 2022 virtual machine hosted in Azure while restricting Remote Desktop Protocol (RDP) access to an authorized source IP address. The engineering focus is Windows Server administration, secure remote access, service and registry validation, and troubleshooting.

This is documentation of an existing lab. **Do not redeploy the VM or create duplicate Azure resources for this repository.**

## 2. Environment record

Values below are from the user's lab handover and have not yet been independently re-queried from Azure.

| Setting | Recorded value |
|---|---|
| VM name | vm-windows-server-lab01 |
| OS image | Windows Server 2022 Datacenter: Azure Edition |
| Region | Canada East |
| VM size | Standard_B2ts_v2 |
| Reported capacity | 2 vCPU, 1 GiB RAM |
| Resource group | rg-it-infrastructure-labs1 |
| Local administrator | azureuser |
| Remote administration | RDP, TCP 3389 |

Do not commit passwords, public IP addresses, subscription IDs, tokens, or other secrets.

## 3. Logical architecture

Authorized administrator workstation (source IP restricted to /32)
→ Azure Network Security Group inbound rule
→ VM network interface
→ RDP over TCP 3389
→ Windows Server session with Network Level Authentication (NLA)

Reported NSG rule details:
- Protocol: TCP
- Destination port: 3389
- Source: authorized home public IP using /32 CIDR
- Priority: 300

**Security requirement:** Do not expose RDP to 0.0.0.0/0 or unrestricted Internet sources. Confirm the source address and effective NSG rules before access.

## 4. Implementation status

The following tasks were reported completed by the operator:

1. Deployed the Windows Server 2022 Azure VM.
2. Configured an inbound NSG rule for RDP restricted to the authorized home public IP /32.
3. Verified the TermService service was running.
4. Verified fDenyTSConnections = 0.
5. Verified NLA UserAuthentication = 1.
6. Confirmed the administrator username azureuser in the Azure Reset Password workflow.
7. Reset the local administrator password through Azure.
8. Successfully connected using RDP.

These are user-reported outcomes. Supporting screenshots and command output still need to be captured, redacted, and committed before the results are considered portfolio-evidenced.

## 5. Validation checklist

| Validation | Expected result | Current status |
|---|---|---|
| Run winver | Windows Server 2022 edition/build shown | Pending |
| Get-Service TermService | Service status Running | Reported complete; evidence pending |
| Check fDenyTSConnections | Value 0 | Reported complete; evidence pending |
| Check UserAuthentication | Value 1 | Reported complete; evidence pending |
| Review NSG inbound rules | TCP 3389 limited to authorized /32 | Reported complete; evidence pending |
| Test RDP from authorized workstation | Successful login | Reported complete; evidence pending |
| Review effective security rules | No broad/unintended RDP exposure | Pending |

Suggested elevated PowerShell checks:

    Get-Service -Name TermService

    Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections

    Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name UserAuthentication

Capture output only after redacting sensitive values.

## 6. Troubleshooting: OpenSSH Server capability

### Observed symptoms
- OpenSSH Server capability installation failed with error 0x800f0950.
- Windows Update service was started and installation retried.
- The same error persisted.

### Root-cause status
The root cause is unknown. No specific cause (such as update policy, WSUS configuration, image corruption, or missing source files) is confirmed.

### Next diagnostic steps
- Record the exact command and full error output.
- Confirm Windows edition and build.
- Review servicing and capability-installation logs.
- Inspect applicable update-source and policy configuration.
- Identify a supported installation method for this image before retrying.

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

**Reported completed:** VM deployment, restricted RDP rule, RDP service and registry checks, NLA check, administrator password reset, and successful RDP login.

**Pending:** independent Azure configuration review, winver check, redacted screenshots/log evidence, cost review, and further OpenSSH diagnostics.

This status distinction prevents unverified or user-reported results from being presented as independently validated evidence.
