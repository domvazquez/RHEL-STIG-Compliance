# Phase 3 — Security Remediation

## 3.1 Overview

Manual and automated security remediation were performed
to address security deficiencies identified during the
baseline DISA STIG assessment.

The remediation process focused on improving security
compliance while maintaining system functionality.

## 3.2 Manual Remediation

### Local Package Signature Verification

| Attribute | Details |
|---|---|
| Finding | Ensure gpgcheck Enabled for Local Packages |
| Identifier | CCE-83463-0 |
| Severity | High |
| Configuration File | /etc/dnf/dnf.conf |
| Initial Result | Fail |
| Final Result | Pass |

Local RPM package signature verification was enabled
by updating `/etc/dnf/dnf.conf`.

```ini
gpgcheck=1
localpkg_gpgcheck=1
```

The configuration was validated using an individual
OpenSCAP rule assessment.

```bash
sudo oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_stig \
  --rule xccdf_org.ssgproject.content_rule_ensure_gpgcheck_local_packages \
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
```

![GPG Verification](../screenshots/phase-3/01-gpg-verification.png)

Package signature verification reduces the risk of
installing unsigned or tampered software packages.

## 3.3 Automated Remediation

OpenSCAP automated remediation was used to address
supported STIG findings at scale.

```bash
sudo oscap xccdf eval \
  --remediate \
  --profile xccdf_org.ssgproject.content_profile_stig \
  --results ~/stig-lab/reports/remediation-results.xml \
  --report ~/stig-lab/reports/remediation-report.html \
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
```

The automated remediation process targeted security
controls across the following areas:

- Authentication and password policies
- SSH security
- System auditing and logging
- File permissions and ownership
- Cryptographic configuration
- Kernel and system configuration
- Package security
- System access restrictions

## 3.4 Post-Remediation Validation

Following automated remediation, the system was rebooted
and administrative access was successfully restored.

The following functionality was confirmed:

| Validation Check | Result |
|---|---|
| System Boot | Successful |
| Local Authentication | Successful |
| Remote SSH Access | Successful |
| DoD Login Warning Banner | Implemented |
| OpenSCAP Assessment | Operational |

![DoD Login Banner](../screenshots/phase-3/02-dod-login-banner.png)

## 3.5 Remediation Results

A follow-up OpenSCAP assessment demonstrated significant
improvements in system security compliance.

| Metric | Before | After |
|---|---:|---:|
| Compliance Score | 43.92% | 94.46% |
| Passed Rules | 168 | 410 |
| Failed Rules | 274 | 19 |
| High-Severity Failures | 13 | 3 |

### Key Improvements

- Increased compliance score by 50.54 percentage points.
- Reduced failed security rules by approximately 93%.
- Reduced high-severity failures from 13 to 3.
- Maintained local and remote administrative access.

## 3.6 Outcome

Manual and automated remediation significantly improved
the RHEL 9 security posture while maintaining verified
administrative functionality.

Remaining failed and unchecked rules require further
investigation, manual remediation, or documented exceptions.

Detailed compliance validation is documented in Phase 4.