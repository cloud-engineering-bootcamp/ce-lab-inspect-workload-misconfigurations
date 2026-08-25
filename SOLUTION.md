# Lab Solution

Bucket name: my-insecure-test-bucket-1787646608

## Misconfiguration 1: Public S3 Bucket
- **Threat:** Information Disclosure (STRIDE: I)
- **Risk Level:** Critical
- **Impact:** Customer PII exposed to internet
- **Detection:** AWS Config rule s3-bucket-public-read-prohibited

## Misconfiguration 2: SSH Open to Internet
- **Threat:** Unauthorized Access (STRIDE: S - Spoofing)
- **Risk Level:** Critical
- **Impact:** Brute force attacks, potential instance compromise
- **Detection:** AWS Config rule restricted-ssh

## Misconfiguration 3: Overly Permissive IAM Role
- **Threat:** Elevation of Privilege (STRIDE: E)
- **Risk Level:** Critical
- **Impact:** Compromised application can access all AWS resources
- **Detection:** IAM Access Analyzer, manual review