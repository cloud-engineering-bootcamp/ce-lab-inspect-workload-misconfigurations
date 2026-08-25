
# Security Misconfiguration Lab Report

## Misconfigurations Identified

| # | Misconfiguration        | Risk Level | Remediation                            | Status   |
| - | ----------------------- | ---------- | -------------------------------------- | -------- |
| 1 | Public S3 bucket        | Critical   | Enable Block Public Access, encryption | ✅ Fixed |
| 2 | SSH open to 0.0.0.0/0   | Critical   | Restrict to corporate VPN              | ✅ Fixed |
| 3 | IAM AdministratorAccess | Critical   | Apply least privilege                  | ✅ Fixed |

## Detection Methods

- AWS Config rules (automated)
- Manual review (IAM policies)

## Lessons Learned

1. Default-deny is critical (Block Public Access)
2. Regular Config rule evaluation catches misconfigurations
3. IAM Access Analyzer should be enabled for ongoing monitoring

## Recommendations

1. Enable Security Hub for centralized findings
2. Implement infrastructure as code to enforce secure baselines
3. Conduct quarterly security reviews
