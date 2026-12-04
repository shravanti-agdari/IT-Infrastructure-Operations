# Evidence Register — Azure Windows Server 2022 RDP Lab

Evidence recovered from screenshots shared in the user's December 3, 2026 Azure lab conversation. The screenshots were reviewed and sensitive values were redacted before preparing the public evidence appendix.

## Evidence appendix

The redacted evidence PDF is prepared locally as azure-windows-server-rdp-evidence.pdf. It contains these four selected records:

1. Azure VM overview — Windows Server 2022 Datacenter Azure Edition, Canada East, VM size and running state; public IP and subscription ID redacted.
2. Azure Native RDP connection settings — TCP 3389; source/destination IPs and administrator account redacted.
3. Final NSG inbound rule — Allow-RDP-Home-IP, priority 300, TCP 3389, Allow; IP addresses redacted.
4. PowerShell validation and OpenSSH diagnostic — Windows Server build 20348 and OpenSSH capability installation error 0x800f0950.

## Additional reviewed diagnostic screenshots

- Initial NSG state before the custom RDP rule.
- Windows Update service state (wuauserv, BITS, cryptsvc).
- Microsoft endpoint TCP 443 connectivity checks.
- Windows Update policy registry path diagnostics.
- CBS servicing log excerpt showing Features-on-Demand retrieval errors.

These additional screenshots informed the lab documentation but are not all included in the compact PDF appendix.

## Evidence limitations

- The RDP connection pane proves the connection configuration was displayed; it does not prove a successful post-login desktop session. Successful RDP login remains operator-reported.
- The TermService, fDenyTSConnections, and NLA checks were reported as completed, but matching screenshots were not located in the recovered image set.
- The OpenSSH installation root cause remains unknown.
- Public IP addresses, private IP addresses, subscription identifiers, and the administrator account name are redacted from public evidence.

## Public evidence handling

Never upload the unredacted original screenshots. Keep credentials, tokens, subscription IDs, and network identifiers out of the public repository.
