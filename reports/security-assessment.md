# Windows 11 Security Audit and Hardening

## 1. Project Overview

This project involved conducting a security audit and performing selected hardening activities on a Windows 11 personal computer.

The assessment focused on reviewing built-in Windows security controls, identifying potential configuration weaknesses, applying appropriate improvements, and verifying the resulting configurations.

**Project Type:** Endpoint Security / Blue Team  
**Operating System:** Windows 11 Home Single Language  
**Version:** 26H2  
**OS Build:** 26300.10251  
**Assessment Date:** December 17, 2026

## 2. Objectives

- Review Windows security configurations and protection mechanisms.
- Assess Microsoft Defender and Windows Defender Firewall.
- Investigate local accounts and group memberships.
- Review remote access and management services.
- Identify security configuration weaknesses.
- Apply selected hardening measures.
- Document findings and verification evidence.

## 3. Initial Security Assessment

### 3.1 System Security

| Security Control | Initial Finding |
|---|---|
| Secure Boot | Enabled |
| BitLocker / Device Encryption | Disabled |
| UAC | Default notification level |
| Windows Update | Reported up to date |
| Microsoft Defender | Protection components enabled |
| Windows Firewall | Enabled on all profiles |

### 3.2 Microsoft Defender

The following protection components were enabled:

- Antivirus protection
- Real-time protection
- Behavior monitoring
- IOAV protection
- Network Inspection System
- Cloud-delivered protection
- Automatic sample submission
- Tamper Protection

Security intelligence was updated on December 17, 2026.

### 3.3 Windows Firewall

All three firewall profiles were enabled:

- Domain
- Private
- Public

The effective firewall policy showed inbound traffic blocked by default and outbound traffic allowed by default.

Initially, blocked-traffic logging was disabled across all profiles.

### 3.4 Local Account Investigation

Two local accounts, `CodexSandboxOffline` and `CodexSandboxOnline`, were investigated.

Findings:

- Both accounts were enabled.
- Both had blank descriptions.
- Both belonged to the `Users` group.
- Both belonged to a dedicated group named `CodexSandboxUsers`.
- The dedicated group's description identified it as a managed Codex sandbox internal group.
- Neither account appeared in the local Administrators group.
- A search for Security Event ID 4720 returned no matching records.

The group description and membership strongly suggest that these accounts are associated with a Codex sandbox configuration. Their original creation history was not independently verified.

No accounts were disabled or deleted.

### 3.5 Remote Access and Management

| Component | Initial Finding |
|---|---|
| Remote Desktop | Disabled |
| Remote Assistance | Enabled |
| WinRM | Stopped; Manual startup |
| Remote Registry | Stopped; Disabled startup |

Remote Assistance firewall rules included enabled inbound rules for Domain and Private profiles. The active network profile was Public.

WinRM listener enumeration could not be completed because the WinRM service was stopped. The service was not started or configured solely for this audit.

### 3.6 PowerShell Execution Policy

The initial CurrentUser execution policy was `Unrestricted`, while LocalMachine was `Restricted`.

PowerShell execution policies are not a security boundary, but they provide a useful layer of protection against accidental script execution.

### 3.7 Windows Security Notifications

Initially:

- Virus & threat protection notifications: Enabled
- Account protection notifications: Disabled
- Firewall & network protection notifications: Enabled

### 3.8 Password Policy

The local security policy inspection identified the following configuration:

| Policy | Observed Configuration |
|---|---|
| Minimum password length | 0 characters |
| Password complexity | Disabled |
| Password history | None |
| Maximum password age | 42 days |
| Account lockout threshold | 10 attempts |
| Account lockout duration | 10 minutes |

The absence of an enforced minimum password length, complexity requirement, and password history represents an opportunity to strengthen local account security.

These findings should be interpreted within the context of Windows account types. Local policy inspection does not necessarily describe the complete authentication requirements of Microsoft account sign-ins.

## 4. Hardening Activities Performed

The following configuration improvements were implemented.

| Hardening Activity | Result |
|---|---|
| Enabled blocked-traffic logging for Public profile | Completed |
| Enabled blocked-traffic logging for Domain and Private profiles | Completed |
| Disabled Remote Assistance | Completed |
| Changed CurrentUser PowerShell execution policy to RemoteSigned | Completed |
| Enabled Account Protection notifications | Completed |

### 4.1 Windows Firewall Logging

Blocked-traffic logging was enabled on all three firewall profiles.

Configuration:
- LogBlocked: True
- LogAllowed: False
- LogMaxSizeKilobytes: 4096

Allowed-traffic logging remained disabled to avoid unnecessary log volume.

The firewall log was inspected and contained dropped multicast traffic, including SSDP and mDNS traffic. These entries were not treated as evidence of malicious activity.

### 4.2 Remote Assistance

Remote Assistance was disabled by setting:

`fAllowToGetHelp = 0`

The change was verified through PowerShell.

This feature was disabled because it was not needed by the computer's user.

### 4.3 PowerShell Execution Policy

The CurrentUser execution policy was changed from:

`Unrestricted`

to:

`RemoteSigned`

The updated configuration was verified using `Get-ExecutionPolicy -List`.

### 4.4 Windows Security Notifications

Account Protection notifications were enabled.

A final check confirmed that all three reviewed notification categories were enabled.

## 5. Final Verification

The following configurations were verified after hardening:

| Security Control | Final Result |
|---|---|
| Microsoft Defender protections | Enabled |
| Windows Firewall profiles | Enabled |
| Blocked-traffic logging | Enabled on all profiles |
| Firewall service | Running; Automatic |
| Remote Assistance | Disabled |
| Remote Desktop | Disabled |
| WinRM | Stopped; Manual |
| Remote Registry | Stopped; Disabled |
| PowerShell CurrentUser policy | RemoteSigned |
| Account Protection notifications | Enabled |

## 6. Outstanding Recommendations

The following items require further attention:

1. **Device Encryption:** BitLocker / Device Encryption remains disabled. Before enabling encryption, establish a secure recovery-key storage and recovery process. Do not enable encryption until recovery readiness is confirmed.
2. **Password Policy:** The inspected local security policy did not enforce a minimum password length or password complexity. Review appropriate account security settings.
3. **Account Protection:** Continue reviewing account security and sign-in configurations.
4. **WinRM:** Listener configuration remains unverified because the service was stopped. It was intentionally left stopped.
5. **Ongoing Monitoring:** Periodically review Windows Firewall logs, Defender status, and Windows Update activity.

## 7. Limitations

- This assessment used built-in Windows tools and configuration interfaces.
- No enterprise endpoint detection platform or centralized SIEM was deployed.
- No penetration test or external vulnerability scan was conducted.
- WinRM listener enumeration could not be completed.
- The origin of the investigated sandbox accounts was not independently established.
- The assessment represents the observed configuration on December 17, 2026, and does not guarantee that the system is free from compromise or vulnerabilities.

## 8. Conclusion

The assessment identified several positive security configurations, including enabled Secure Boot, active Microsoft Defender protections, and enabled Windows Firewall profiles.

Selected hardening activities improved firewall logging, reduced unnecessary remote assistance exposure, applied a more restrictive PowerShell execution policy, and enabled additional security notifications.

Device encryption remains an outstanding recommendation because recovery-key readiness has not yet been established.

This project provided practical experience in Windows endpoint security auditing, PowerShell-based configuration inspection, security hardening, verification, and technical documentation.
