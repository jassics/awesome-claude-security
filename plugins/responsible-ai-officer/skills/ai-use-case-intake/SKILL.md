---
name: ai-use-case-intake
description: >-
  Intake a proposed AI use case and risk-classify it (EU AI Act tier / NIST AI RMF
  context), then gate it with the controls and documentation required before it can
  proceed. Use for AI governance intake, an AI use-case review board, or deciding
  what rigor a new AI project needs.
---

# Goal

A governance decision record for a proposed AI use case: its risk classification,
the obligations that follow, the required controls/evidence, and a clear
proceed / proceed-with-conditions / do-not-proceed outcome.

# Steps

1. **Capture the use case** — purpose, users and affected people, data used,
   autonomy/impact on decisions, deployment context, and vendor/build status.
2. **Classify risk:**
   - **EU AI Act tier** — unacceptable (prohibited) / high-risk / limited
     (transparency) / minimal. High-risk and prohibited categories drive most
     obligations; check whether the use case falls in a listed high-risk area.
   - **NIST AI RMF context** — characterize impact, stakeholders, and harm
     potential (reuse `ai-safety:harm-modeling`).
3. **Derive obligations** from the tier: required documentation (model/data cards,
   intended-use + limitations), human oversight, transparency/disclosure, data
   governance, testing/eval evidence, logging, and post-market monitoring.
4. **Map required controls to evidence** — which already exist vs. gaps. Pull from
   `ai-safety:safety-evaluation`, `bias-fairness-assessment`, `guardrail-review`,
   `responsible-ai-assessment`.
5. **Decide & record** — proceed / conditions / stop, with owner, conditions, and
   review date. Add to the AI inventory/register.

# Output

An intake decision record: use case · risk tier · obligations · required controls ·
evidence status · decision · conditions · owner · review date. Use
`security-reporting` for the record and an executive summary; this also feeds the
org's AI inventory.

# Notes

Classify the risk tier first — it sets how much rigor everything else needs, and it
catches prohibited uses before effort is spent. Keep the register current; intake
is the front door of the governance program, not a one-time form.

**EU AI Act timeline (as amended by the 2026 Digital Omnibus).** Record the date each
obligation applies to the use case, not just the tier:

| Obligation | Applies from |
| --- | --- |
| Prohibited practices | 2 Feb 2025 |
| General-purpose AI (GPAI) model obligations | 2 Aug 2025 (GPAI fines from 2 Aug 2026) |
| Art. 50 transparency (disclose AI interaction, label synthetic content) | 2 Aug 2026 |
| High-risk, stand-alone (Annex III areas, e.g. employment, credit, education) | 2 Dec 2027 |
| High-risk, embedded in regulated products (Annex I) | 2 Aug 2028 |

The deferral moves deadlines but not the obligations themselves. High-risk use cases
starting now should build risk management, data governance, logging, human
oversight, and technical documentation into the design rather than retrofit them.
Verify current EU AI Act text (EUR-Lex), harmonised-standard status, NIST AI RMF /
AI 600-1, and any sector or national rules before relying on a date.

For the security side of high-risk or agentic use cases, require an
`llm-security:ai-threat-model` and, where the system has tools or memory, an
`agentic-ai-security:owasp-agentic-top10` pass as intake conditions. Require an
`mlops-security:ai-bom` as part of technical documentation.
