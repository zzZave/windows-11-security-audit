# Windows 11 Security Audit and Hardening

A practical Windows endpoint security project focused on auditing built-in security controls, identifying configuration weaknesses, implementing selected hardening measures, and verifying security settings using PowerShell and Windows Security tools.

## Project Overview

| Detail | Information |
|---|---|
| Project | Windows 11 Security Audit and Hardening |
| Category | Cybersecurity / Blue Team / Endpoint Security |
| Operating System | Windows 11 Home Single Language |
| Version | 26H2 |
| Tools | PowerShell, Windows Security, Event Viewer, Windows Defender Firewall |
| Date | December 17, 2026 |

## Objectives

- Audit Windows endpoint security configurations.
- Review Microsoft Defender and Windows Firewall.
- Investigate local accounts and group memberships.
- Inspect remote access and management services.
- Identify security weaknesses and hardening opportunities.
- Apply and verify selected security improvements.
- Document findings and supporting evidence.

## Areas Assessed

- Secure Boot and Device Encryption
- Microsoft Defender protection
- Windows Defender Firewall
- Windows Update
- User Account Control
- Local accounts and group memberships
- Password policy
- Remote Desktop and Remote Assistance
- Windows Remote Management (WinRM)
- Remote Registry
- PowerShell execution policy
- Windows Security notifications

## Hardening Performed

- Enabled blocked-traffic logging across Domain, Private, and Public firewall profiles.
- Disabled unused Windows Remote Assistance.
- Changed the CurrentUser PowerShell execution policy from `Unrestricted` to `RemoteSigned`.
- Enabled Account Protection notifications.

## Key Findings

**Positive configurations**
- Secure Boot enabled.
- Microsoft Defender protection components enabled.
- Windows Firewall enabled across all profiles.
- Inbound traffic blocked by default.
- Remote Desktop disabled.
- Remote Registry disabled.
- WinRM service stopped.

**Outstanding recommendations**
- Establish recovery-key readiness before enabling Device Encryption.
- Review password policy settings.
- Continue monitoring firewall logs and endpoint protection status.

## Repository Structure

```text
Windows-11-Security-Audit/
├── screenshots/
│   ├── initial-audit/
│   └── remediation/
├── reports/
│   └── security-assessment.md
├── checklist/
└── README.md
```

## Documentation and Evidence

The detailed security assessment, including initial findings, hardening actions, verification results, limitations, and recommendations, is available in:

`reports/security-assessment.md`

Screenshots documenting the audit and remediation activities are organized under `screenshots/`.

## Limitations

This was a hands-on endpoint configuration assessment using built-in Windows tools. It was not a penetration test, enterprise security assessment, or formal certification audit.

## Skills Demonstrated

- Windows endpoint security auditing
- PowerShell administration
- Windows Defender Firewall configuration
- Microsoft Defender verification
- Local account and group investigation
- Security hardening
- Configuration verification
- Technical documentation and evidence collection