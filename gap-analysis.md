# Compliance Gap Analysis

## Summary

- **Total controls checked:** 12
- **Passed:** 5 (42%)
- **Failed:** 7 (58%)
- **Current score:** 52 / 100

### Scan Output (fictional Security Hub CIS v1.4.0 result)

```
CIS AWS Foundations Benchmark v1.4.0
────────────────────────────────────
Overall score: 52 / 100

CRITICAL (3 failed):
  ✗ [CIS 1.4] Root user has access keys active
  ✗ [CIS 5.1] Security group allows SSH from 0.0.0.0/0
  ✗ [CIS 3.1] CloudTrail is not enabled in all regions

HIGH (4 failed):
  ✗ [CIS 1.5] MFA not enabled for root user
  ✗ [CIS 1.10] MFA not enabled for 2 IAM users
  ✗ [CIS 4.3] No alarm for root account usage
  ✗ [CIS 4.1] No alarm for unauthorized API calls

PASSED (5):
  ✓ [CIS 3.2] CloudTrail log file validation enabled
  ✓ [CIS 5.2] No RDP (3389) open to 0.0.0.0/0
  ✓ [CIS 5.3] Default SG restricts all traffic
  ✓ [CIS 2.1.1] S3 Block Public Access enabled
  ✓ [CIS 2.3.1] S3 buckets encrypted
```

---

## Critical Gaps (fix immediately)

### 1. [CIS 1.4] Root user has access keys active

- **Risk:** Root access keys grant unrestricted, programmatic access to every AWS service and resource with no permission boundary. If these keys are leaked — via a committed `.env` file, a compromised developer machine, or a phishing attack — an attacker can delete all resources, exfiltrate all data, or rack up a six-figure bill with no way to stop them short of full account takeover recovery. The root user bypasses all IAM policies and SCPs.
- **Remediation:**
  1. Log in to the AWS Console as root.
  2. Navigate to IAM → Security Credentials (top-right menu, "My Security Credentials").
  3. Under "Access keys", click **Delete** for every active key.
  4. Confirm deletion — there is no undo.
  5. Any automation that used these keys must be migrated to an IAM role with least-privilege permissions.
- **Estimated effort:** 15 minutes

---

### 2. [CIS 5.1] Security group allows SSH (port 22) from 0.0.0.0/0

- **Risk:** An open port 22 exposes the EC2 instance to brute-force SSH attacks, credential stuffing, and exploitation of any SSH daemon vulnerability from the entire internet. Even with key-based auth, this is an unnecessary attack surface; automated scanners probe port 22 continuously and can exploit misconfigurations within minutes of a key leak.
- **Remediation:**
  1. Identify the offending security group:
     ```bash
     aws ec2 describe-security-groups \
       --filters Name=ip-permission.from-port,Values=22 \
                 Name=ip-permission.cidr,Values='0.0.0.0/0' \
       --query 'SecurityGroups[*].{ID:GroupId,Name:GroupName}'
     ```
  2. Remove the open rule:
     ```bash
     aws ec2 revoke-security-group-ingress \
       --group-id <sg-id> \
       --protocol tcp --port 22 --cidr 0.0.0.0/0
     ```
  3. **Preferred alternative:** Enable AWS Systems Manager Session Manager and remove all SSH inbound rules entirely. No open ports, full audit log, no key management.
  4. If SSH access is truly needed (e.g., for CI/CD agents), restrict the source CIDR to your VPN or bastion host IP only.
- **Estimated effort:** 15 minutes (rule removal) / 1–2 hours (SSM Session Manager setup)

---

### 3. [CIS 3.1] CloudTrail not enabled in all regions

- **Risk:** Without multi-region CloudTrail, API activity in any region other than the primary one is completely invisible. An attacker who launches resources in `us-west-2` (while your account is in `us-east-1`) leaves no trace. This also means compliance auditors cannot confirm what happened, and incident response is blind — you cannot reconstruct what occurred before or during a breach.
- **Remediation:**
  1. Create a multi-region trail with log file validation:
     ```bash
     aws cloudtrail create-trail \
       --name global-audit-trail \
       --s3-bucket-name <your-cloudtrail-bucket> \
       --is-multi-region-trail \
       --enable-log-file-validation \
       --include-global-service-events
     ```
  2. Start logging:
     ```bash
     aws cloudtrail start-logging --name global-audit-trail
     ```
  3. Verify it is active across all regions:
     ```bash
     aws cloudtrail describe-trails --include-shadow-trails \
       --query 'trailList[*].{Name:Name,MultiRegion:IsMultiRegionTrail,Logging:HasCustomEventSelectors}'
     ```
- **Estimated effort:** 30 minutes

---

## High Priority Gaps

### 4. [CIS 1.5] MFA not enabled for root user

- **Risk:** Without MFA, the root account is protected only by a password. Credential stuffing, phishing, or a compromised email account can grant full account access. Even with a strong password, the absence of a second factor is a single point of failure for the most privileged account in the organization.
- **Remediation:**
  1. Log in as root.
  2. IAM → Security Credentials → "Assign MFA device".
  3. Choose a virtual MFA app (Google Authenticator, Authy) or hardware token (YubiKey).
  4. Scan the QR code, enter two consecutive TOTP codes to confirm, save.
  5. Store the MFA device recovery codes in a secure location (password manager, sealed envelope in a safe).
- **Estimated effort:** 15 minutes

---

### 5. [CIS 1.10] MFA not enabled for 2 IAM users

- **Risk:** IAM users with console access and no MFA are vulnerable to credential theft. Unlike root, these users may be shared among developers, making attribution of actions impossible and increasing the blast radius of a credential compromise.
- **Remediation:**
  1. List users and check MFA status:
     ```bash
     aws iam generate-credential-report
     aws iam get-credential-report --output text --query Content \
       | base64 -d | awk -F',' 'NR>1 {print $1, $8}'
     ```
  2. Enforce MFA via an IAM policy that denies all actions except `iam:EnableMFADevice` and `iam:ListMFADevices` when MFA is not present:
     ```json
     {
       "Effect": "Deny",
       "NotAction": ["iam:EnableMFADevice", "iam:GetUser", "iam:ListMFADevices"],
       "Resource": "*",
       "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
     }
     ```
  3. Attach this policy to all IAM users or the `AllUsers` group.
  4. Notify the 2 affected users to enroll their MFA device at next login.
- **Estimated effort:** 1 hour (policy + user notification + verification)

---

### 6. [CIS 4.3] No alarm for root account usage

- **Risk:** Root account usage for day-to-day operations is a red flag for both insider threats and external attackers. Without an alarm, root account activity can go undetected for days or weeks — enough time for an attacker to establish persistence, exfiltrate data, or modify audit trails.
- **Remediation:**
  1. Create a CloudWatch log metric filter on the CloudTrail log group:
     ```bash
     aws logs put-metric-filter \
       --log-group-name CloudTrail/DefaultLogGroup \
       --filter-name RootAccountUsage \
       --filter-pattern '{ $.userIdentity.type = "Root" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != "AwsServiceEvent" }' \
       --metric-transformations metricName=RootAccountUsageCount,metricNamespace=CISBenchmark,metricValue=1
     ```
  2. Create a CloudWatch alarm:
     ```bash
     aws cloudwatch put-metric-alarm \
       --alarm-name CIS-RootAccountUsage \
       --metric-name RootAccountUsageCount \
       --namespace CISBenchmark \
       --statistic Sum --period 300 --threshold 1 \
       --comparison-operator GreaterThanOrEqualToThreshold \
       --evaluation-periods 1 \
       --alarm-actions <sns-topic-arn>
     ```
- **Estimated effort:** 30 minutes

---

### 7. [CIS 4.1] No alarm for unauthorized API calls

- **Risk:** Unauthorized API calls (AccessDenied, UnauthorizedOperation) are early indicators of credential misuse, misconfigured IAM, or active reconnaissance by an attacker probing for permissions. Without visibility into these events, a low-and-slow attack or privilege escalation attempt goes completely unnoticed.
- **Remediation:**
  1. Create a CloudWatch metric filter for unauthorized calls:
     ```bash
     aws logs put-metric-filter \
       --log-group-name CloudTrail/DefaultLogGroup \
       --filter-name UnauthorizedAPICalls \
       --filter-pattern '{ ($.errorCode = "AccessDenied") || ($.errorCode = "UnauthorizedOperation") }' \
       --metric-transformations metricName=UnauthorizedAPICallsCount,metricNamespace=CISBenchmark,metricValue=1
     ```
  2. Create the CloudWatch alarm:
     ```bash
     aws cloudwatch put-metric-alarm \
       --alarm-name CIS-UnauthorizedAPICalls \
       --metric-name UnauthorizedAPICallsCount \
       --namespace CISBenchmark \
       --statistic Sum --period 300 --threshold 5 \
       --comparison-operator GreaterThanOrEqualToThreshold \
       --evaluation-periods 1 \
       --alarm-actions <sns-topic-arn>
     ```
  3. Tune the threshold (default 5 per 5 minutes) based on normal application activity to reduce alert fatigue.
- **Estimated effort:** 30 minutes

---

## Remediation Roadmap

| Week | Actions |
|---|---|
| **Week 1** | **Day 1 (< 2h):** Delete root access keys (CIS 1.4), enable MFA on root (CIS 1.5), restrict SSH security group or migrate to SSM Session Manager (CIS 5.1). **Day 2–3:** Enable multi-region CloudTrail (CIS 3.1), create CloudWatch metric filters and alarms for root usage (CIS 4.3) and unauthorized API calls (CIS 4.1). |
| **Week 2** | Enforce MFA for all IAM users via policy (CIS 1.10), notify and verify enrollment for the 2 non-compliant users. Review IAM policies for direct user attachments and migrate to groups/roles (CIS 1.16). Run a second Security Hub scan to confirm all CRITICAL and HIGH items are resolved. |

---

## What would the score be after fixing all Critical items?

**Current state:**
- Passed: 5 controls
- Failed Critical: 3 controls (CIS 1.4, 5.1, 3.1)
- Failed High: 4 controls

**After fixing all 3 CRITICAL items:**
- The 3 critical controls move from failed → passed.
- New passed count: 5 + 3 = **8 controls**
- Score calculation: Each control in this 12-control scan is worth approximately 100/12 ≈ **8.3 points**.
- New score: **52 + (3 × 8.3) ≈ 77 / 100**

Fixing all 3 critical gaps in under 2 hours would raise the compliance score from **52 to approximately 77**, moving the account from a failing posture to a solid baseline. Fixing all 7 failed controls would bring the score to **~100/100**.
