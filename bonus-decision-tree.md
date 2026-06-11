# Bonus: Compliance Framework Decision Tree

Start with the question: **"What is your primary market or industry?"**

---

```
What is your primary market or industry?
│
├── Healthcare / stores patient data (PHI)?
│     └── YES → HIPAA (mandatory, US federal law)
│                 └── Also pursuing enterprise deals?
│                       ├── YES → Add SOC 2 Type II
│                       └── NO  → CIS Benchmark as technical baseline
│
├── Financial services / processes payment or card data?
│     └── YES → PCI DSS (mandatory for card data)
│                 └── Also serves EU customers?
│                       ├── YES → Add GDPR + ISO 27001
│                       └── NO  → CIS Benchmark as technical baseline
│
├── B2B SaaS / targets enterprise customers?
│     └── YES → Who are your customers?
│                 ├── EU enterprises → ISO 27001 (market gate-opener) + GDPR (legal)
│                 ├── US enterprises → SOC 2 Type II (market expectation)
│                 └── Both → ISO 27001 + SOC 2 Type II + GDPR
│
├── Consumer app / individual end users only?
│     └── YES → What data do you store?
│                 ├── Sensitive (health, finance, PII) → NIST CSF + SOC 2 Type I (roadmap)
│                 └── Non-sensitive → CIS Benchmark is sufficient to start
│
└── Government / public sector?
      └── US federal → FedRAMP (mandatory for cloud SaaS)
            └── State/local → NIST CSF + FISMA
```

---

## Quick Reference Table

| Scenario | Framework | Driver |
|---|---|---|
| US healthcare (PHI) | HIPAA | Federal law |
| Card / payment data | PCI DSS | Contractual (card brands) |
| EU personal data | GDPR | EU regulation |
| EU enterprise SaaS | ISO 27001 | Market expectation |
| US enterprise SaaS | SOC 2 Type II | Market expectation |
| US federal government | FedRAMP | Federal mandate |
| Any AWS workload | CIS AWS Foundations | Technical baseline (always start here) |
| General risk management | NIST CSF | Flexible, maps to all others |

---

## Key Decision Factors (When Stuck)

1. **Is there a legal mandate?** → Start there. Non-compliance = fines or loss of license.
   - US healthcare = HIPAA
   - EU data = GDPR
   - Card data = PCI DSS
   - US federal = FedRAMP

2. **Is this blocking a deal?** → Prioritize what the customer asks for.
   - EU enterprise asking → ISO 27001
   - US enterprise asking → SOC 2 Type II

3. **Do you have < 6 months and a small team?** → Start with CIS AWS Foundations Benchmark.
   - Free, prescriptive, AWS-native, completable in weeks.
   - It is the technical foundation every other framework builds on.

4. **Do you need a framework that maps to everything?** → NIST CSF.
   - It is a meta-framework; controls map to HIPAA, PCI DSS, ISO 27001, and SOC 2.
   - Good for organizations that must satisfy multiple frameworks simultaneously.
