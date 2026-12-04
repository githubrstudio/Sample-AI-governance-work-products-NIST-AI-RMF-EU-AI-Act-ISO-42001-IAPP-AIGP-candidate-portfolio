# AI Vendor Due Diligence Questionnaire

**Organization:** Meridian Health Plan (fictional) · **Process owner:** AI Governance Lead, with IT Security and Legal
**Required for:** Every vendor AI system before contract signature; renewed annually for high-risk systems (Policy POL-AI-001 §6.2)

**Instructions to vendors:** Answer every question for the specific product and deployment proposed — not for your platform generally. "Roadmap" answers are recorded as *not currently available*. Attach evidence where indicated; marketing material is not evidence.

---

## Section A — Product and model

1. Describe the product's function, the model(s) it uses (provider, name, version), and whether the model is version-pinned for our deployment or updated on your release cadence.
2. What notice period do you contractually provide before model or behavior changes take effect? *(Evidence: contract clause or change-management policy.)*
3. Was the model fine-tuned for healthcare/payer use cases? On what data, and how was that data licensed and de-identified?
4. Which components are provided by subprocessors or third-party model providers? *(Evidence: current subprocessor list.)*

## Section B — Our data

5. Will Meridian data (including PHI) be used to train, fine-tune, or improve models for any customer, including in de-identified or aggregated form? Answer yes or no; if the answer is ever yes, describe the opt-out mechanism.
6. Where is our data stored and processed (regions, cloud providers)? What are your retention periods for inputs, outputs, and logs, and can retention be set to zero or customer-defined?
7. Describe encryption in transit and at rest, tenant isolation, and access controls over customer data, including whether your employees can access it and under what approval process.
8. Will you sign a HIPAA Business Associate Agreement covering this product? *(Evidence: BAA template.)*

## Section C — Security and compliance posture

9. Current certifications and reports: SOC 2 Type II, ISO/IEC 27001, ISO/IEC 42001, HITRUST? *(Evidence: report dates and auditor; summaries acceptable under NDA.)*
10. Most recent penetration test date and executive summary of findings/remediation.
11. Describe your security incident notification commitment: maximum hours to notify us, and what information is provided. *(Evidence: contract clause.)*
12. Do you maintain a vulnerability disclosure / coordinated disclosure process for the AI product itself (e.g., prompt injection, data extraction)?

## Section D — Performance, bias, and evaluation

13. What evaluation has been performed on the model's performance for our use-case class? Provide results, evaluation datasets' provenance, and known performance limitations.
14. Has the system been tested for disparate performance across demographic groups and, for payer use cases, across provider types? Provide methodology and results. *(Evidence: evaluation or fairness report.)*
15. What evaluation will you support during our pilot — access to a test environment, our gold-standard case sets, output logging sufficient for our own stratified testing?
16. What known failure modes (hallucination classes, omission patterns, edge cases) do you document for customers? *(Evidence: model card or system card.)*

## Section E — Transparency and human oversight

17. Can outputs be traced to source inputs (e.g., passage-level citations for summarization)? Describe the mechanism.
18. What logging of inputs, outputs, model version, and user actions is available to us, in what format, and for how long?
19. What configuration controls do we have: disabling features, setting confidence thresholds, routing low-confidence outputs to human review?
20. Does the product support our disclosure obligations (e.g., labeling AI-generated content and AI interactions) without custom development?

## Section F — Regulatory alignment

21. How do you support customers subject to the EU AI Act's high-risk requirements (risk management, data governance, record-keeping, human oversight — Arts. 9, 10, 12, 14), and what documentation do you provide deployers?
22. How do you support US requirements relevant to payers: state AI/insurance laws, Section 1557 non-discrimination, and audit requests from regulators or our Internal Audit function?
23. Have any of your AI products been subject to regulatory action, litigation, or public bias findings? Describe.

## Section G — Contract and exit

24. Will you accept contract terms covering: no training on our data (§B5), model-change notice (§A2), incident notification (§C11), audit rights, and our right to suspend use on governance grounds?
25. On termination, how is our data returned and deleted, on what timeline, and how is deletion certified?
26. What happens to service and our data if you are acquired, discontinue the product, or a third-party model provider changes its terms?

---

## Scoring rubric (internal use — completed by AI Governance Lead)

| Section | Weight | Pass standard |
|---------|--------|---------------|
| B — Our data | **Gate** | Any "trains on customer data without opt-out," no BAA, or unclear retention = **fail**, regardless of total score |
| C — Security | **Gate** | No SOC 2 Type II (or equivalent) and no incident-notification commitment = **fail** |
| A — Product/model | 20% | Version control and change notice adequate for the system's risk tier |
| D — Performance/bias | 30% | Documented, stratified evaluation; supports our independent pilot testing |
| E — Transparency/oversight | 20% | Source traceability and logging sufficient for our monitoring plan |
| F — Regulatory | 15% | Deployer documentation exists; no undisclosed adverse history |
| G — Contract/exit | 15% | Accepts §G24 terms; certified deletion on exit |

**Outcome:** Pass (≥ 75% weighted, all gates passed) · Conditional pass (gates passed; gaps have vendor-committed remediation dates — conditions are written into the impact assessment) · Fail.

**Worked example:** CareLogic AI (AI-001, prior authorization summarization) scored a conditional pass in August 2026: gates passed; conditions were the 60-day model-change notice (contract §8.2) and passage-level source citations, both verified before go-live and recorded in assessment AIA-2026-014.
