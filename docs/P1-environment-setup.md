# Phase 1 — Environment Setup

## 1.1 Environment Overview

| Component | Configuration |
|---|---|
| Operating System | RHEL 9.9 |
| Hypervisor | Oracle VirtualBox |
| Network | NAT |
| Remote Administration | SSH |
| SELinux | Enforcing |
| Firewall | firewalld |
| Security Auditing | auditd |

## 1.2 System Preparation

- Validated system resources and network connectivity.
- Registered the system with Red Hat.
- Configured BaseOS and AppStream repositories.
- Applied available system updates.
- Configured SSH access through NAT port forwarding.
- Verified system stability following reboot.

Remote access:

```bash
ssh labadmin@127.0.0.1 -p 2222
```

## 1.3 Initial Security Posture

| Security Control | Initial Configuration |
|---|---|
| SELinux | Enforcing |
| Firewall | Active |
| Audit Daemon | Active |
| Audit Rules | None loaded |
| SSH Root Login | Enabled |
| SSH Password Authentication | Enabled |
| SSH Maximum Authentication Attempts | 6 |
| Maximum Password Age | 99999 days |
| Minimum Password Age | 0 days |
| Password Complexity | No explicit configuration identified |
| Account Lockout | Not identified in checked PAM files |
| Cryptographic Policy | DEFAULT |
| FIPS Mode | Disabled |

These configurations will be formally evaluated during
the DISA STIG baseline assessment.

## 1.4 Troubleshooting

A system clock discrepancy of approximately eight days
was identified during Red Hat repository validation.

The issue was resolved using Chrony:

```bash
sudo systemctl enable --now chronyd
sudo chronyc makestep
sudo dnf makecache --refresh
```

Post-reboot validation confirmed successful time
synchronization, repository connectivity, and no
failed system services.

## 1.5 Recovery Snapshot

| Setting | Value |
|---|---|
| Snapshot | RHEL9-Pre-STIG |
| Purpose | Pre-remediation recovery point |
| Status | Pending |

## Outcome

The RHEL 9 environment was successfully configured,
updated, and validated for the upcoming DISA STIG
compliance assessment.