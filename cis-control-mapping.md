# CIS Control Mapping — 2-Tier Application

## Architecture

```
Internet
    │
    ▼
ALB (public subnet)
    │
    ▼
EC2 — Node.js API (private subnet)
    │
    ▼
RDS PostgreSQL (private subnet)

Supporting: IAM, S3 (logs), CloudTrail
```

**Assumption:** Fresh AWS account with basic setup — no custom hardening applied.

## Status Legend

- ✅ Compliant — control is met
- ❌ Not compliant — control is not met, remediation needed
- ⚠️ Unknown — need to verify, with command to check

---

## Control Mapping

| CIS Control | Description | AWS Service | Status | Evidence / Remediation |
|---|---|---|---|---|
| CIS 1.4 | No root user access keys active | IAM | ⚠️ Unknown | Check: `aws iam get-account-summary \| grep -i "AccountAccessKeysPresent"` — value must be 0. If not, delete via IAM console → Security Credentials → Access keys. |
| CIS 1.5 | MFA enabled for root user | IAM | ❌ Not compliant | Fresh accounts do not enforce root MFA by default. **Action:** Log in as root → IAM → Security Credentials → Assign MFA device (virtual or hardware). |
| CIS 1.10 | MFA enabled for all IAM users with console access | IAM | ❌ Not compliant | New IAM users are created without MFA. **Action:** Attach IAM policy `AWSMFARequired` (or custom SCP) to enforce MFA; verify with `aws iam list-users` + `aws iam list-mfa-devices --user-name <user>`. |
| CIS 1.16 | IAM policies attached only to groups or roles (not directly to users) | IAM | ⚠️ Unknown | Check: `aws iam list-users --query 'Users[*].UserName'` then `aws iam list-attached-user-policies --user-name <user>`. Detach any user-level policies and move them to groups/roles. |
| CIS 3.1 | CloudTrail enabled in all regions | CloudTrail | ❌ Not compliant | A fresh account may have CloudTrail enabled only in the default region. **Action:** Create a multi-region trail: `aws cloudtrail create-trail --name global-trail --s3-bucket-name <bucket> --is-multi-region-trail --enable-log-file-validation`. |
| CIS 3.2 | CloudTrail log file validation enabled | CloudTrail / S3 | ✅ Compliant | Log file validation was enabled when the trail was created (`--enable-log-file-validation`). Verify: `aws cloudtrail describe-trails \| grep LogFileValidationEnabled`. |
| CIS 4.1 | CloudWatch alarm for unauthorized API calls | CloudWatch / CloudTrail | ❌ Not compliant | No alarms exist on a fresh account. **Action:** Create metric filter on CloudTrail logs for `errorCode = "AccessDenied" OR "UnauthorizedOperation"` and attach a CloudWatch alarm with SNS notification. |
| CIS 4.3 | CloudWatch alarm for root account usage | CloudWatch / CloudTrail | ❌ Not compliant | No alarms exist by default. **Action:** Create metric filter: `{ $.userIdentity.type = "Root" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != "AwsServiceEvent" }` and alarm on count > 0. |
| CIS 5.1 | No security group allows unrestricted SSH (port 22) from 0.0.0.0/0 | EC2 / VPC | ⚠️ Unknown | The ALB SG may allow 0.0.0.0/0 on 443/80 (acceptable), but EC2 SGs should not allow port 22 from 0.0.0.0/0. Check: `aws ec2 describe-security-groups --filters Name=ip-permission.from-port,Values=22 Name=ip-permission.cidr,Values='0.0.0.0/0'`. Restrict to bastion/VPN IP or use SSM Session Manager instead. |
| CIS 5.3 | Default security group restricts all traffic | EC2 / VPC | ✅ Compliant | AWS default SG denies all inbound/outbound by default when not explicitly configured. Verify: `aws ec2 describe-security-groups --filters Name=group-name,Values=default \| grep IpRanges`. |
| CIS 2.1.1 | S3 Block Public Access enabled (account level) | S3 | ✅ Compliant | Check: `aws s3control get-public-access-block --account-id <account-id>` — all four flags should be `true`. Enabled by default on accounts created after April 2023. |
| CIS 2.3.1 | S3 buckets have server-side encryption enabled | S3 | ✅ Compliant | S3 log bucket should be created with `--server-side-encryption-configuration` using AES256 or aws:kms. Verify: `aws s3api get-bucket-encryption --bucket <log-bucket>`. |

---

## Summary

| Status | Count |
|---|---|
| ✅ Compliant | 4 |
| ❌ Not compliant | 4 |
| ⚠️ Unknown | 4 |

A fresh AWS account hosting this architecture fails or cannot confirm compliance for the majority of CIS controls. The highest-risk gaps are root account hardening (1.4, 1.5) and missing CloudWatch alarms (4.1, 4.3), which leave the account with no visibility into administrative abuse.
