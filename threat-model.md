# Threat Model: Simple Web Application

## Architecture
- Frontend: React app (S3 + CloudFront)
- Backend: Node.js API (ALB + EC2)
- Database: PostgreSQL (RDS)

## Assets
- Customer PII in database
- User session tokens
- API keys for third-party services

## STRIDE Analysis

### S - Spoofing
**Threat:** Attacker steals user session cookie and impersonates a legitimate user
- **Mitigation:** HttpOnly and Secure cookie flags, short-lived tokens (15-60 min), MFA for sensitive actions, re-authentication on privilege escalation
- **Priority:** High

### T - Tampering
**Threat:** SQL injection attack modifies or deletes data in the PostgreSQL database
- **Mitigation:** Parameterized queries / prepared statements, strict input validation and sanitization, AWS WAF with SQL injection rules, RDS automated backups for recovery
- **Priority:** Critical

### R - Repudiation
**Threat:** User denies placing a fraudulent order or making unauthorized changes
- **Mitigation:** CloudTrail logs for all API calls, application-level audit trail with user ID + timestamp + action, log immutability via S3 Object Lock
- **Priority:** Medium

### I - Information Disclosure
**Threat:** Misconfigured public S3 bucket exposes customer PII or API keys to the internet
- **Mitigation:** S3 Block Public Access enabled at account level, server-side encryption (AES-256 or KMS), secrets stored in AWS Secrets Manager (not S3), Config rule `s3-bucket-public-read-prohibited`
- **Priority:** Critical

### D - Denial of Service
**Threat:** DDoS attack overwhelms the ALB or EC2 instances, making the application unavailable
- **Mitigation:** AWS Shield Standard (automatic) or Shield Advanced for volumetric attacks, CloudFront as a caching layer and traffic absorber, ALB with auto-scaling policies, rate limiting via WAF
- **Priority:** Medium

### E - Elevation of Privilege
**Threat:** Compromised EC2 instance with an overly permissive IAM role (AdministratorAccess) allows attacker to pivot and control all AWS resources
- **Mitigation:** Least-privilege IAM roles scoped to only required actions and resources, IAM Access Analyzer for continuous policy review, no wildcard `*` actions or resources, regular quarterly IAM access reviews
- **Priority:** Critical
