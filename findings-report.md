# Security Misconfiguration Lab Report

## Misconfigurations Identified

| # | Misconfiguration | STRIDE Category | Risk Level | Remediation | Status |
|---|------------------|-----------------|------------|-------------|--------|
| 1 | Public S3 bucket (`BlockPublicAcls=false`, object ACL set to `public-read`) | I – Information Disclosure | Critical | Enable S3 Block Public Access on all four settings; enable AES-256 server-side encryption | ✅ Fixed |
| 2 | Security group allowing SSH (port 22) from `0.0.0.0/0` | S – Spoofing | Critical | Revoke open ingress rule; restrict SSH to corporate VPN CIDR (`203.0.113.0/24`) or bastion host only | ✅ Fixed |
| 3 | IAM role `InsecureAppRole` with `AdministratorAccess` managed policy | E – Elevation of Privilege | Critical | Detach `AdministratorAccess`; attach a least-privilege inline policy limited to required S3 and Secrets Manager actions | ✅ Fixed |

## Detection Methods

| Method | Misconfigurations Detected | Notes |
|--------|---------------------------|-------|
| AWS Config rule `s3-bucket-public-read-prohibited` | #1 – Public S3 bucket | Evaluated automatically; reported NON_COMPLIANT within ~10 minutes of creation |
| AWS Config rule `restricted-ssh` (`INCOMING_SSH_DISABLED`) | #2 – Open SSH | Evaluated automatically; reported NON_COMPLIANT for security group with `0.0.0.0/0` on port 22 |
| Manual IAM policy review / IAM Access Analyzer | #3 – Overly permissive IAM role | AWS Config does not have a built-in managed rule for wildcard IAM policies; manual or Access Analyzer review required |

## Findings Detail

### Finding 1 – Public S3 Bucket
- **Resource:** S3 bucket created with `put-public-access-block` set to all `false` and object ACL `public-read`
- **Risk:** Any unauthenticated internet user could read objects including files containing sensitive data
- **Evidence:** AWS Config rule `s3-bucket-public-read-prohibited` → `NON_COMPLIANT`
- **Remediation applied:**
  - Re-ran `put-public-access-block` with all four settings set to `true`
  - Enabled AES-256 default bucket encryption via `put-bucket-encryption`
- **Post-remediation status:** AWS Config rule → `COMPLIANT`

### Finding 2 – SSH Open to Internet
- **Resource:** Security group `insecure-ssh-sg` with inbound rule TCP/22 from `0.0.0.0/0`
- **Risk:** Exposes all associated instances to brute-force and credential-stuffing attacks from the entire internet
- **Evidence:** AWS Config rule `restricted-ssh` → `NON_COMPLIANT`
- **Remediation applied:**
  - Revoked the `0.0.0.0/0` inbound rule on port 22
  - Added a replacement rule scoped to corporate VPN CIDR `203.0.113.0/24`
- **Post-remediation status:** AWS Config rule → `COMPLIANT`

### Finding 3 – IAM Role with AdministratorAccess
- **Resource:** IAM role `InsecureAppRole` with `arn:aws:iam::aws:policy/AdministratorAccess`
- **Risk:** A compromised EC2 instance using this role could read, modify, or delete any AWS resource in the account
- **Evidence:** Manual review / IAM Access Analyzer (no AWS Config managed rule covers this pattern directly)
- **Remediation applied:**
  - Detached `AdministratorAccess` managed policy
  - Created and attached inline policy `AppLeastPrivilegePolicy` granting only:
    - `s3:GetObject` / `s3:PutObject` on `arn:aws:s3:::my-app-bucket/*`
    - `secretsmanager:GetSecretValue` on production DB secrets
- **Post-remediation status:** Access Analyzer shows no public or cross-account findings; role now follows least-privilege principle

## Lessons Learned

1. **Default-deny is critical.** AWS S3 now blocks public access by default at the account level, but bucket-level overrides can still undo that protection — always validate both levels.
2. **Automated detection closes the gap.** AWS Config rules caught the public bucket and open SSH within minutes; without them these misconfigurations could persist indefinitely.
3. **IAM is a blind spot for Config managed rules.** Wildcard permissions and `AdministratorAccess` require IAM Access Analyzer and manual review; automated Config coverage for IAM is limited.
4. **Environment variables (e.g., `$BUCKET`) ensure consistency** across create → misconfigure → remediate steps and prevent accidental modification of the wrong resource.

## Recommendations

1. **Enable AWS Security Hub** to aggregate findings from Config, GuardDuty, and Inspector into a single prioritized dashboard.
2. **Adopt infrastructure as code (IaC)** (Terraform / CloudFormation) with security policies baked in — prevents misconfigurations from ever reaching production.
3. **Enable S3 Block Public Access at the account level** as a preventive control so individual bucket overrides are blocked by default.
4. **Enable IAM Access Analyzer** organization-wide for continuous detection of overly permissive policies and unintended external access.
5. **Conduct quarterly security reviews** covering IAM roles, security group rules, and S3 bucket policies against the principle of least privilege.
