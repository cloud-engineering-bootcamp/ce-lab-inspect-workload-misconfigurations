# SOLUTION.md - Lab M8.02: Inspect Workload Misconfiguration Examples

## Overview

This solution documents the implementation of AWS workload security
misconfiguration detection, threat modelling, and remediation.

The lab objectives were achieved by:

- Creating intentional AWS misconfigurations
- Detecting issues using AWS Config rules
- Performing STRIDE threat modelling
- Applying security remediation controls
- Documenting findings and lessons learned

---

# Step 1: Create Intentional Misconfigurations

## 1. Public S3 Bucket

### Implementation

A test S3 bucket was created with Block Public Access disabled. A bucket
policy was applied allowing anonymous users to read objects.

### Security Risk

- Threat: Information Disclosure
- STRIDE Category: Information Disclosure (I)
- Risk Level: Critical
- Impact: Sensitive files can be accessed by unauthorized internet
  users.
- Detection Method: AWS Config rule `s3-bucket-public-read-prohibited`

### Evidence

![Public S3 Bucket
Misconfiguration](screenshots/01-intentional-misconfigurations-public-s3-bucket.png)

---

## 2. Overly Permissive Security Group

### Implementation

A security group was created allowing SSH access from `0.0.0.0/0`.

### Security Risk

- Threat: Unauthorized Access
- STRIDE Category: Spoofing (S)
- Risk Level: Critical
- Impact: Attackers can perform brute-force attacks against exposed
  SSH services.
- Detection Method: AWS Config rule `restricted-ssh`

### Evidence

![Open SSH Security
Group](screenshots/01-intentional-misconfigurations-overly-permissive-security-group.png)

---

## 3. IAM Role with Administrator Access

### Implementation

An IAM role was created and attached with the AWS managed
`AdministratorAccess` policy.

### Security Risk

- Threat: Excessive Privilege
- STRIDE Category: Elevation of Privilege (E)
- Risk Level: Critical
- Impact: A compromised application could access and modify all AWS
  resources.
- Detection Method: IAM Access Analyzer and policy review

### Evidence

![IAM Administrator
Access](screenshots/01-intentional-misconfigurations-iam-role-with-administrator-access.png)

---

# Step 2: Detect Misconfigurations Using AWS Config

## AWS Config Enabled

AWS Config was configured with:

- Configuration recorder
- Delivery channel
- S3 configuration storage bucket
- Service-linked role

### Evidence

![AWS Config
Enabled](screenshots/02-delete-misconfigurations-with-aws-configs-enabled.png)

---

## Config Rules Added

The following AWS managed Config rules were created:

1. `s3-bucket-public-read-prohibited`
2. `restricted-ssh`

These rules automatically evaluate AWS resources against security best
practices.

### Evidence

![AWS Config
Rules](screenshots/02-delete-misconfigurations-with-aws-configs-add-config-rules.png)

---

## Compliance Detection

AWS Config successfully detected the intentionally created security
issues as:

- NON_COMPLIANT S3 bucket
- NON_COMPLIANT SSH security group

### Evidence

![Config Compliance
Check](screenshots/02-delete-misconfigurations-with-aws-configs-check-compliance.png)

---

# Step 3: STRIDE Threat Model

## Architecture

- Frontend: React application hosted using S3 and CloudFront
- Backend: Node.js API running on ALB and EC2
- Database: PostgreSQL on RDS

## Assets

- Customer personal information
- Authentication tokens
- Application API keys
- Database records

## STRIDE Analysis

---

  Category          Threat            Mitigation        Priority

---

  Spoofing          Session token     MFA, secure       High
                    theft             cookies,
                                      short-lived
                                      tokens

  Tampering         SQL injection     Parameterized     Critical
                    modifying records queries,
                                      validation, WAF

  Repudiation       Users denying     CloudTrail and    Medium
                    transactions      application audit
                                      logs

  Information       Public S3 data    Block Public      Critical
  Disclosure        exposure          Access and
                                      encryption

  Denial of Service DDoS against      AWS Shield,       Medium
                    application       CloudFront, rate
                    endpoint          limiting

Elevation of      Excessive IAM     Least privilege   Critical
  Privilege         permissions       IAM policies
--------------------------------------------------

---

# Step 4: Remediation

## 1. Secure S3 Bucket

Actions performed:

- Removed public bucket policy
- Enabled S3 Block Public Access
- Enabled server-side encryption
- Verified anonymous access was blocked

Expected result:

- Public access removed
- AWS Config compliance improved

### Evidence

![Secure S3 Bucket](screenshots/03-remediate-misconfigurations-secure-s3-bucket.png)

---

## 2. Restrict Security Group

Actions performed:

- Removed SSH access from `0.0.0.0/0`
- Restricted SSH access to approved network range

Expected result:

- Internet-wide SSH exposure removed

### Evidence

![Restricted Security
Group](screenshots/03-remediate-misconfigurations-restrict-security-group.png)

---

## 3. Apply Least Privilege IAM

Actions performed:

- Detached AdministratorAccess policy
- Created a limited custom IAM policy
- Allowed only required application permissions

Permissions were restricted to:

- S3 object access
- Secrets Manager database secret retrieval

### Evidence

![Least Privilege
IAM](screenshots/03-remediate-misconfigurations-apply-least-privilege-iam.png)

---

# Step 5: Findings Report

---

  No.            Misconfiguration      Risk Level     Remediation    Status

---

  1              Public S3 bucket      Critical       Block Public   Fixed
                                                      Access and
                                                      encryption
                                                      enabled

  2              SSH open to internet  Critical       Restricted SSH Fixed
                                                      source CIDR

3              IAM                   Critical       Least          Fixed
                 AdministratorAccess                  privilege
                                                      policy applied
-----------------------------------------------------------------------------------------------------------------------------------

---

# Lessons Learned

1. Cloud resources should follow secure-by-default principles.
2. AWS Config provides continuous compliance monitoring.
3. IAM permissions should always follow the principle of least
   privilege.
4. Public exposure of storage and network services creates significant
   security risk.
5. Regular security reviews help identify configuration drift.

---

# Recommendations

- Enable AWS Security Hub for centralized findings.
- Use Infrastructure as Code with security controls.
- Perform regular IAM permission reviews.
- Implement automated compliance monitoring.
- Maintain documented threat models for critical applications.

---

# Verification Checklist

- [X] Three intentional misconfigurations created
- [X] AWS Config detected security issues
- [X] STRIDE threat model completed
- [X] Remediation actions applied
- [X] Security risks documented
