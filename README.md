# Lab M8.06 — Compliance Framework Selector

![AWS Security Hub](https://img.shields.io/badge/AWS-Security%20Hub-DD344C?logo=amazonaws&logoColor=white)
![CIS Benchmark](https://img.shields.io/badge/CIS-AWS%20Foundations%20v1.4-0075A8?logo=ciscowebex&logoColor=white)
![IAM](https://img.shields.io/badge/AWS-IAM-DD344C?logo=amazonaws&logoColor=white)
![CloudTrail](https://img.shields.io/badge/AWS-CloudTrail-FF9900?logo=amazonaws&logoColor=white)

Compliance framework selection exercise covering framework recommendations for three company scenarios, CIS AWS Foundations Benchmark control mapping for a 2-tier AWS architecture, and a compliance gap analysis based on a fictional Security Hub scan.

## Contents

| File | Description |
|---|---|
| [framework-recommendations.md](framework-recommendations.md) | Part 1 — Framework selection for 3 company scenarios |
| [cis-control-mapping.md](cis-control-mapping.md) | Part 2 — CIS control mapping for a 2-tier AWS architecture |
| [gap-analysis.md](gap-analysis.md) | Part 3 — Compliance gap analysis and remediation roadmap |
| [bonus-decision-tree.md](bonus-decision-tree.md) | Bonus — Framework selection decision tree |

## Architecture Assessed (Parts 2 & 3)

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

## Key Takeaways

- Compliance framework choice is a **business decision**, not just a technical one — driven by market, industry, and customers.
- CIS AWS Foundations Benchmark is the most actionable starting point for any AWS-hosted workload.
- A fresh AWS account fails roughly 58% of CIS controls out of the box; the most critical gaps (root access keys, open SSH, missing CloudTrail) can be fixed in under an hour.
