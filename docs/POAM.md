# Plan of Action and Milestones (POA&M)

## System Overview

- Operating System: Red Hat Enterprise Linux 9
- Security Baseline: DISA RHEL 9 STIG
- Assessment Tool: OpenSCAP
- Current Compliance Score: 96.21%
- Outstanding Findings: 14

## Remediation Plan

| Finding | Severity | Planned Action | Milestone |
|---|---|---|---|
| FIPS kernel mode | High | Enable FIPS during installation. | Phase 6 |
| SSH client MACs | Medium | Validate FIPS-approved algorithms. | Phase 6 |
| SSH server MACs | Medium | Validate FIPS-approved algorithms. | Phase 6 |
| Separate /var/tmp partition | Medium | Configure through Kickstart. | Phase 6 |
| Authorized local accounts | Medium | Review and document authorized accounts. | Manual Review |
| Multiple DNS servers | Medium | Configure and validate redundant DNS. | Phase 5 |
| SELinux sudo context | Medium | Review administrative role configuration. | Manual Review |
| Unrestricted mail relaying | Medium | Review mail service configuration. | Manual Review |
| SSSD certificate mapping | Medium | Evaluate authentication requirements. | Manual Review |
| Separate /home partition | Low | Configure through Kickstart. | Phase 6 |
| Separate /tmp partition | Low | Configure through Kickstart. | Phase 6 |
| Separate /var partition | Low | Configure through Kickstart. | Phase 6 |
| Separate /var/log partition | Low | Configure through Kickstart. | Phase 6 |
| Separate /var/log/audit partition | Low | Configure through Kickstart. | Phase 6 |

## Additional Assessment

Ten rules remain marked as not checked and require
manual assessment.

## Risk Management

Outstanding findings remain open until remediation
or manual validation is completed.

This document represents a proposed remediation plan
for a personal security lab, not formally approved
risk acceptance or authorization.