# Windows 11 Security Audit Checklist

## 1. Initial Audit

- [x] Identify Windows version and edition
- [x] Check Secure Boot status
- [x] Inspect BitLocker and Device Encryption
- [x] Review Microsoft Defender settings
- [x] Inspect Windows Firewall profiles
- [x] Check Windows Update status
- [x] Review User Account Control
- [x] Identify active network profile
- [x] Investigate local accounts and group memberships
- [x] Review password policy

## 2. Remote Access and Services

- [x] Check Remote Desktop status
- [x] Inspect Remote Assistance configuration
- [x] Review Remote Assistance firewall rules
- [x] Disable unused Remote Assistance
- [x] Check WinRM service status
- [x] Attempt WinRM listener inspection (service unavailable)
- [x] Check Remote Registry service

## 3. Security Hardening

- [x] Enable blocked-traffic logging on Public firewall profile
- [x] Enable blocked-traffic logging on Domain and Private profiles
- [x] Verify firewall logging configuration
- [x] Disable unused Remote Assistance
- [x] Change PowerShell execution policy to RemoteSigned
- [x] Enable Account Protection notifications

## 4. Final Verification

- [x] Verify Microsoft Defender protection components
- [x] Check Defender security intelligence update
- [x] Verify Windows Firewall service
- [x] Verify firewall logging across all profiles
- [x] Verify Remote Assistance is disabled
- [x] Verify PowerShell execution policy
- [x] Verify Windows Security notifications

## 5. Outstanding Recommendations

- [ ] Establish recovery-key readiness
- [ ] Enable Device Encryption after recovery preparation
- [ ] Review and strengthen password policy
- [ ] Continue periodic firewall log monitoring

## 6. Documentation

- [x] Organize audit screenshots
- [x] Create security assessment report
- [x] Create GitHub README
- [ ] Review repository for sensitive information
- [ ] Prepare project for GitHub publication

**Assessment Date:** December 17, 2026

**Status:** Technical assessment completed; documentation and publication preparation ongoing.
