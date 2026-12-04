# AI Impact Assessment — AIA-2026-014

**System:** Prior Authorization Clinical Summary Assistant (Register ID: AI-001)
**Vendor:** CareLogic AI · **Business owner:** VP Utilization Management · **Assessor:** AI Governance Lead
**Assessment date:** September 2026 · **Decision:** Approved with conditions · **Next review:** January 2027 (quarterly monitoring cycle)

---

## 1. System description

The assistant ingests clinical notes, imaging reports, and claims history submitted with a prior authorization request and produces a structured summary (diagnoses, relevant history, guideline criteria present/absent) for the nurse reviewer. The reviewer makes the authorization decision. The system **does not** auto-approve, auto-deny, or rank requests.

- **Users:** 46 nurse reviewers, Utilization Management
- **Volume:** ~9,000 requests/month
- **Data:** PHI — clinical notes, imaging reports, claims history. No data leaves Meridian's HIPAA-covered environment; the vendor processes under a signed BAA and contractually may not train models on Meridian data.
- **Model:** Vendor LLM, version-pinned; vendor must give 60 days' notice of model changes (contract §8.2).

## 2. Risk classification

**Tier: High.** The system operates inside a process that determines members' access to care. Even with a human decision-maker, summary framing can influence outcomes at scale, and errors are not equally distributed — they concentrate on complex, poorly documented cases, which correlate with members who have fragmented care and fewer resources to appeal.

## 3. Risk identification

| # | Risk | Who is harmed | Likelihood | Severity | Notes |
|---|------|---------------|-----------|----------|-------|
| R1 | **Omission bias** — summary omits a criterion that supports approval; reviewer anchors on the summary | Member (delayed/denied care) | Medium | High | Primary risk. Summaries are lossy by design. |
| R2 | **Automation bias** — reviewers defer to summary under time pressure | Member | Medium | High | Grows with workload and reviewer trust in the tool. |
| R3 | **Disparate performance** — summary quality degrades for notes from safety-net providers with different documentation styles | Members of specific provider populations | Medium | Medium | Testable; included in monitoring plan. |
| R4 | **PHI exposure** — vendor breach or misdirected output | Members | Low | High | Mitigated by BAA, encryption, access logging; vendor SOC 2 Type II reviewed. |
| R5 | **Silent model drift** — vendor update changes summary behavior | Members, reviewers | Medium | Medium | Version pinning + change notice + regression test set. |
| R6 | **Function creep** — pressure to use summaries for auto-denial triage | Members | Low now | High | Explicitly prohibited in approval conditions; any such change requires a new assessment. |

## 4. Controls and mitigations

Controls are mapped to the NIST AI RMF functions and the EU AI Act articles they anticipate, even though Meridian is a US payer — the Act's high-risk requirements are used as the design benchmark.

| Risk | Control | Framework mapping |
|------|---------|-------------------|
| R1 | Summary UI displays a **"criteria not found in submitted notes"** section separately from "criteria absent," and links every summary statement to the source passage. Reviewers see source notes side-by-side by default. | AI Act Art. 13 (transparency); RMF *Map* |
| R1, R2 | **Independent-review rule:** for any adverse determination, the reviewer must document review of the source notes; the summary alone is not a sufficient basis. Audited monthly (see §5). | AI Act Art. 14 (human oversight); RMF *Govern* |
| R2 | No productivity quota credit for summary use; reviewer training covers automation bias with worked examples; override rate is monitored as a *health* metric, not a performance defect. | RMF *Govern / Measure* |
| R3 | Pre-deployment evaluation stratified by provider type and member demographics; quarterly re-test on a held-out stratified sample; pre-set disparity thresholds trigger escalation (§5). | AI Act Art. 10 (data governance); RMF *Measure* |
| R4 | BAA; encryption in transit/at rest; role-based access; full audit logging; vendor SOC 2 Type II and pen-test summary reviewed annually via the Vendor Due Diligence process. | RMF *Govern* |
| R5 | Version pinning; 60-day change notice; regression suite of 300 gold-standard cases run against any new version before production release. | AI Act Art. 9 (risk management); RMF *Manage* |
| R6 | Approval conditions prohibit auto-determination use; change requires new impact assessment and Committee approval. | RMF *Govern* |

## 5. Monitoring plan

| Metric | Cadence | Threshold / trigger |
|--------|---------|---------------------|
| Summary accuracy vs. gold-standard case set (n = 300, stratified) | Quarterly | < 95% criterion recall → suspend and remediate |
| Adverse-determination audit: % of denials with documented independent source review (sample n = 120) | Monthly | Any month < 100% → corrective action to UM leadership |
| Disparity check: approval-rate and summary-accuracy deltas across provider types and member demographic groups | Quarterly | Statistically significant adverse delta → Committee escalation within 10 business days |
| Reviewer override / disagreement rate | Monthly | Sustained drop below baseline band → automation-bias investigation |
| Vendor incidents and model-change notices | Continuous | Any unnotified change → contract escalation |

## 6. Residual risk and decision

Residual risk after controls: **Medium**, concentrated in R1/R2 (human-factors risks that controls reduce but cannot eliminate). The Committee accepted this residual risk because the counterfactual — unaided review at current volumes — carries its own documented error and delay rates, and because the monitoring plan measures the specific failure modes rather than assuming the controls work.

**Decision: Approved with conditions** (independent-review rule; no auto-determination use; quarterly monitoring as above). Approval lapses automatically if two consecutive monitoring cycles are missed.

## 7. Sign-off

| Role | Name (fictional) | Decision | Date |
|------|------------------|----------|------|
| AI Governance Lead (assessor) | C. Strong | Recommend approval with conditions | Sep 2026 |
| VP Utilization Management (owner) | J. Alvarez | Accept conditions | Sep 2026 |
| Chief Compliance Officer | R. Okafor | Approve | Sep 2026 |
| AI Governance Committee Chair | M. Lindqvist | Approve | Sep 2026 |
