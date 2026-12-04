# Phase 4 — Compliance Validation

## Objective

Validate the effectiveness of automated STIG remediation,
address remaining security findings through manual
configuration, and document outstanding risks.

## Manual Remediation

Additional security hardening was performed following
the automated OpenSCAP remediation.

| Security Control | Remediation |
|---|---|
| User namespaces | Disabled through persistent sysctl configuration. |
| USBGuard | Configured Linux Audit as the logging backend. |
| Chrony | Configured explicit NTP servers and polling intervals. |
| GRUB2 authentication | Configured bootloader password protection. |
| GRUB2 administrator | Replaced the default administrator username. |

## Compliance Results

| Metric | Baseline | Automated | Final |
|---|---:|---:|---:|
| Compliance Score | 43.92% | 94.46% | 96.21% |
| Passed Rules | 168 | 410 | 415 |
| Failed Rules | 274 | 19 | 14 |
| High Severity | 13 | 3 | 1 |
| Medium Severity | 237 | 10 | 8 |
| Low Severity | 21 | 6 | 5 |
| Other Severity | 3 | 0 | 0 |
| Not Checked | 10 | 10 | 10 |

The final assessment demonstrated a 52.29 percentage
point improvement in the OpenSCAP compliance score
and a 94.89% reduction in failed rules.

## Outstanding Findings

Remaining findings primarily involve FIPS configuration,
SSH cryptography, filesystem partitioning, and
environment-specific security requirements.

These findings are documented in the project's Plan
of Action and Milestones (POA&M) for further
investigation and remediation.

Rules marked as not checked require additional
manual assessment.

## Conclusion

Automated and manual remediation significantly improved
the security posture of the RHEL 9 environment.

The resulting configuration provides a hardened
reference system for developing repeatable Ansible
automation and secure Kickstart deployments.

The assessment score does not represent formal
DoD authorization or full STIG compliance.

## Evidence

### Post-Remediation Assessment
![Post-Remediation Assessment](screenshots/phase-4/01-post-remediation-compliance.png)

### Remaining Findings
![Remaining Findings](screenshots/phase-4/02-remaining-findings.png)

### GRUB2 Hardening
![GRUB2 Hardening](screenshots/phase-4/03-grub2-hardening.png)

### Final Compliance Assessment
![Final Compliance Assessment](screenshots/phase-4/04-final-compliance.png)