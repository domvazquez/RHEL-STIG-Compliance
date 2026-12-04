# Phase 2 — Baseline STIG Assessment

## 2.1 Overview

An initial security compliance assessment was performed
on RHEL 9.9 using OpenSCAP and the DISA STIG profile.

The objective was to identify security configuration
deficiencies and establish a measurable baseline before
implementing security hardening.

## 2.2 Assessment Tools

| Technology | Purpose |
|---|---|
| OpenSCAP | Automated security compliance assessment |
| SCAP Security Guide | Security benchmarks and remediation content |
| DISA STIG | Department of Defense security requirements |
| XCCDF / OVAL | Security assessment and configuration evaluation |

### Installation

```bash
sudo dnf install -y openscap-scanner scap-security-guide
```

### Security Profile

The available security profiles were reviewed using:

```bash
oscap info /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
```

Selected profile:

`xccdf_org.ssgproject.content_profile_stig`

## 2.3 Baseline Assessment

The initial assessment was performed without automated
remediation to preserve the original security baseline.

```bash
mkdir -p ~/stig-lab/reports

sudo oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_stig \
  --results ~/stig-lab/reports/baseline-results.xml \
  --report ~/stig-lab/reports/baseline-report.html \
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
```

## 2.4 Baseline Results

| Metric | Result |
|---|---:|
| Compliance Score | 43.92% |
| Passed Rules | 168 |
| Failed Rules | 274 |
| High Severity | 13 |
| Medium Severity | 237 |
| Low Severity | 21 |
| Other Severity | 3 |
| Not Checked | 10 |

![Baseline Compliance Results](../screenshots/phase-2/02-baseline-compliance.png)

## 2.5 High-Severity Findings

The assessment identified 13 high-severity findings
across six security categories.

| Security Category | Failed Rules |
|---|---:|
| Cryptography | 3 |
| Desktop Security | 3 |
| Package Security | 1 |
| System Security | 2 |
| Authentication and SSH | 2 |
| Boot Security | 2 |
| **Total** | **13** |

![High-Severity Findings](../screenshots/phase-2/03-high-severity-findings.png)

## 2.6 Outcome

The baseline assessment established an initial compliance
score of 43.92%, with 274 failed security rules.

The results were used to prioritize security remediation
and establish a reference point for measuring subsequent
compliance improvements.