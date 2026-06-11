# Compliance Framework Recommendations

## Scenario A: Medisync (HealthTech)

**Recommended framework(s):** HIPAA + SOC 2 Type II + CIS AWS Foundations Benchmark

**Why these frameworks:**
Medisync stores Protected Health Information (PHI) — medical records, prescriptions, appointment history — making HIPAA compliance a US federal legal requirement, not optional. SOC 2 Type II is the standard investors and enterprise hospital/clinic procurement teams expect as proof of operational security maturity during a Series A raise. CIS AWS Foundations Benchmark provides the concrete AWS-level controls that satisfy both frameworks at the infrastructure layer (IAM hardening, CloudTrail, encryption at rest/in transit).

**Starting point:**
Start with **CIS AWS Foundations Benchmark** immediately — it takes days, not months, and it closes the most critical infrastructure gaps (root access keys, MFA, CloudTrail, open security groups) that both HIPAA and SOC 2 auditors will check first. Then layer HIPAA compliance controls on top (BAAs with AWS, PHI encryption, access logging), and begin the SOC 2 audit process once the technical controls are documented.

---

## Scenario B: Flowdock (B2B SaaS for EU)

**Recommended framework(s):** ISO 27001 + GDPR (regulatory requirement) + SOC 2 Type II

**Why these frameworks:**
EU enterprise procurement teams — especially in France and Germany — routinely require **ISO 27001 certification** as a vendor onboarding gate; it is the European enterprise standard for information security management and directly answers the "what certifications do you have?" question. **GDPR** is non-negotiable for any company storing or processing EU personal data; it's a legal obligation, not a certification choice. **SOC 2 Type II** covers the US enterprise customer base and shares significant technical control overlap with ISO 27001, so pursuing both in parallel is efficient.

**Starting point:**
Start with **ISO 27001** — it is the single most impactful document for closing EU enterprise deals right now. The gap assessment and remediation work required to achieve ISO 27001 will simultaneously satisfy most GDPR technical and organisational measures, reducing double effort. SOC 2 can follow once ISO 27001 controls are operational.

---

## Scenario C: Spendwise (Fintech, early stage)

**Recommended framework(s):** CIS AWS Foundations Benchmark + PCI DSS (scoped) + SOC 2 Type I (roadmap)

**Why these frameworks:**
Spendwise processes payment data via open banking APIs, placing them squarely within **PCI DSS** scope — any card or payment data handling requires it, and banks/payment processors will contractually mandate it before going live. **CIS AWS Foundations Benchmark** is the right immediate action for a 3-person team: it is prescriptive, free, AWS-native, and deliverable in weeks, not months. **SOC 2 Type I** gives early-stage credibility with US consumers and future enterprise prospects without the timeline of a full Type II audit.

**Starting point:**
Start with **CIS AWS Foundations Benchmark** this week — a 3-person team cannot run a PCI DSS audit in 3 months, but they can harden their AWS account and document the controls in 2–3 weeks. Use that hardened baseline as the foundation for the PCI DSS scoping exercise. Engage a QSA (Qualified Security Assessor) early to define the cardholder data environment scope and avoid building non-compliant architecture that is expensive to remediate later.
