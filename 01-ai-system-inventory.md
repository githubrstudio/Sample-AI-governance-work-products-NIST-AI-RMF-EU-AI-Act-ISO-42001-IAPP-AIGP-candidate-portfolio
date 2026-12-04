# AI System Inventory & Risk Register

**Organization:** Meridian Health Plan (fictional) · **Owner:** AI Governance Committee · **Register maintained by:** AI Governance Lead
**Version:** 1.4 · **Last full review:** November 2026 · **Review cadence:** Monthly delta review; full re-attestation quarterly

## Purpose

This register is the single authoritative record of every AI system Meridian Health Plan builds, buys, or embeds in a vendor product. A system that is not on this register is not approved for use (see AI Acceptable Use Policy §6). Each entry records ownership, purpose, data, risk tier, and review status so that governance effort concentrates where the risk actually is.

## Risk tiering method

Systems are tiered at intake using EU AI Act categories, cross-checked against internal impact criteria (effect on members' access to care, financial decisions, PHI exposure, autonomy of the system).

| Tier | Definition | Governance requirement |
|------|-----------|------------------------|
| **Unacceptable** | Practices prohibited under EU AI Act Art. 5 (e.g., manipulative or exploitative systems, social scoring) | Blocked at intake. No exceptions. |
| **High** | Affects eligibility, access to care, clinical decisions, employment, or processes regulated data at scale with limited human review | Full impact assessment before go-live and at material change; named accountable owner; quarterly monitoring review |
| **Limited** | Interacts directly with people or generates content people may mistake for human/official output | Transparency controls (disclosure, labeling); annual review |
| **Minimal** | Internal productivity or analytics support with a human decision-maker and no member-facing effect | Registration only; annual attestation by owner |

## Register

| ID | System | Owner | Source | Purpose | Data used | EU AI Act tier | Risk | Status / next review |
|----|--------|-------|--------|---------|-----------|----------------|------|----------------------|
| AI-001 | Prior Authorization Clinical Summary Assistant | VP Utilization Management | Vendor (CareLogic AI) | Summarizes clinical notes to support nurse reviewers' prior-auth decisions | PHI (clinical notes, claims) | High | High | **Approved with conditions** — impact assessment AIA-2026-014; quarterly monitoring, next Jan 2027 |
| AI-002 | Claims Fraud Detection Model | Director, Payment Integrity | In-house | Scores claims for fraud-pattern review before payment | Claims, provider data | High | Medium | Approved — annual model validation due Mar 2027 |
| AI-003 | Member Services Chatbot ("Meri") | VP Member Experience | Vendor (Conversa Health) | Answers coverage and benefits questions on the member portal | Member queries; no PHI by design (authenticated context only) | Limited | Medium | Approved — disclosure & escalation controls verified Oct 2026 |
| AI-004 | Marketing Segmentation & Lookalike Model | Director, Growth Marketing | In-house | Segments prospective members for campaign targeting | De-identified demographic and campaign data | Minimal | Low | Approved — annual attestation due Jun 2027 |
| AI-005 | Clinical Documentation Summarizer | Chief Medical Officer | Vendor (ScribeNote) | Drafts visit summaries from clinician dictation for clinician review and sign-off | PHI (dictation audio, transcripts) | High | High | **Pilot** — limited to 2 clinics; full assessment required before expansion |
| AI-006 | HR Résumé Screening Tool | VP Human Resources | Vendor (TalentRank) | Ranks job applications for recruiter review | Applications, résumés | High | Medium | **Suspended** — bias audit findings under remediation; see §Notes |
| AI-007 | Call-Center Sentiment & QA Scoring | Director, Contact Center | Vendor (Conversa Health) | Scores recorded calls for QA sampling and coaching | Call recordings (PHI possible) | Limited | Medium | Approved — recording disclosure verified; annual review Sep 2027 |
| AI-008 | Actuarial Forecasting Assistant (LLM) | Chief Actuary | In-house (enterprise LLM tenant) | Drafts forecasting memos and code for analyst review | Aggregated, de-identified claims data | Minimal | Low | Approved — outputs require analyst sign-off per policy §5.3 |

## Notes and exceptions

- **AI-006 (HR screening):** Q3 2026 bias audit found statistically significant adverse impact in ranking outcomes for applicants over 40. System suspended by the AI Governance Committee on 2026-10-14 pending vendor remediation and re-audit. Recruiters reverted to manual review. This entry is retained, not deleted — the register records failures as well as approvals.
- **AI-001:** Approved with conditions — nurse reviewers must document independent review of the source notes for all denials; the summary may not be the sole basis for an adverse determination. Compliance verified in the October 2026 monitoring sample (n = 120 cases, 0 violations).
- **Shadow AI:** Two unregistered tools were found in the Q3 2026 SaaS audit (a meeting transcription tool and a general-purpose chatbot used with claims data). Both were onboarded through intake or terminated; findings briefed to all people managers. See Policy §7.

## Register maintenance

- **Intake:** Any employee can submit a system via the AI Intake Form; the AI Governance Lead tiers it within 10 business days.
- **Changes:** Owners must report material changes (new data sources, new population, vendor model updates) within 15 business days; material change to a high-risk system triggers a fresh impact assessment.
- **Attestation:** Owners attest quarterly that their entries are accurate and complete. Unattested entries escalate to the AI Governance Committee.
- **Decommissioning:** Retired systems are marked Retired with date and data-disposition note; entries are never deleted.
