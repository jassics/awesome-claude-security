# Reference: OWASP Top 10 for LLM Applications

Working reference for the `owasp-llm-top10` skill. Categories follow the OWASP
GenAI Security Project **Top 10 for LLM Applications 2026** (published 4 Aug 2026;
canonical source: `github.com/GenAI-Security-Project/GenAI-LLM-Top10`, `2026/final/`).
Cite IDs with the year suffix (`LLM03:2026`) — the 2026 edition **renumbered** most
categories, so a bare `LLM06` is ambiguous.

| ID | Category | What to look for | Mitigations |
| --- | --- | --- | --- |
| LLM01:2026 | **Prompt Injection** | Untrusted text (user input, retrieved docs, tool output, web pages, file/image content) altering model behavior; instruction override; indirect injection via RAG/email/files. | Treat all model input as untrusted; segregate instructions from data; constrain with output schemas; human-in-the-loop for sensitive actions; least-privilege tools; input/output filtering as defense-in-depth, not the primary control. |
| LLM02:2026 | **Sensitive Information Disclosure** | Secrets/PII/regulated data in prompts, training data, or context; model echoing other users' data. | Data minimization; redact/scrub inputs; access controls on retrieval; output filtering; per-tenant isolation. |
| LLM03:2026 | **Excessive Agency** | Damaging actions performed in response to unexpected, ambiguous, or manipulated model output: too much permission, autonomy, or functionality. | Least-privilege tools; minimize functionality; approval for high-impact actions; scoped tokens; rate/spend limits. Agentic forms → Agentic Top 10 ASI02/ASI03/ASI08. |
| LLM04:2026 | **Supply Chain** | Compromised base models, poisoned datasets, malicious adapters/plugins/MCP servers/skills, tampered model artifacts. | Verify provenance/signatures; pin and scan dependencies; vet plugins; AI-BOM (`mlops-security:ai-bom`); trusted registries. |
| LLM05:2026 | **Data and Model Poisoning** | Tampered training/fine-tune/RAG data; backdoors; attacker-influenced corpora. | Curate/validate sources; provenance tracking; anomaly detection; isolate and review ingestion; integrity checks. |
| LLM06:2026 | **Unbounded Consumption** | Resource/cost exhaustion, denial-of-wallet, runaway agent loops, model extraction via high-volume querying. | Rate limits, quotas, timeouts, spend caps; input size limits; iteration caps; abuse detection. |
| LLM07:2026 | **Misinformation** | Hallucinated facts, fabricated citations, unsafe code suggestions, overreliance without verification. | Ground with retrieval + citations; constrain claims; human review for high-stakes output; communicate uncertainty. |
| LLM08:2026 | **Hidden Context Exposure** | Extraction, inference, or reconstruction of hidden non-user-facing context (system prompts, tool definitions, policy logic, workflow criteria) that materially increases attacker capability. | Keep secrets/credentials out of hidden context; don't rely on hidden instructions as the primary control (enforce deterministically outside the model); enforce authorization independently of the LLM; assume the prompt is discoverable. |
| LLM09:2026 | **Vector and Embedding Weaknesses** | RAG: cross-tenant retrieval, poisoned vectors, embedding inversion, retrieval of unauthorized docs. | Per-user/tenant authorization at retrieval; validate ingested content; partition indexes; monitor retrieval. |
| LLM10:2026 | **Improper Output Handling** | Model output passed unvalidated/unsanitized downstream (SQL, shell, HTML/JS, `eval`, API calls, markdown rendering) → XSS/SSRF/SQLi/RCE/data exfiltration. | Treat output as untrusted; context-aware encoding; parameterized queries; sandbox execution; never `eval` raw output; block auto-loading remote images/links in rendered output. |

## 2025 → 2026 crosswalk (for re-mapping older reports)

Names carried over unchanged except one. Mapping is by category name; LLM08:2026's
scope is broader than the 2025 entry it replaces.

| 2025 | 2026 |
| --- | --- |
| LLM01:2025 Prompt Injection | LLM01:2026 |
| LLM02:2025 Sensitive Information Disclosure | LLM02:2026 |
| LLM03:2025 Supply Chain | LLM04:2026 |
| LLM04:2025 Data and Model Poisoning | LLM05:2026 |
| LLM05:2025 Improper Output Handling | LLM10:2026 |
| LLM06:2025 Excessive Agency | LLM03:2026 |
| LLM07:2025 System Prompt Leakage | LLM08:2026 Hidden Context Exposure (broader) |
| LLM08:2025 Vector and Embedding Weaknesses | LLM09:2026 |
| LLM09:2025 Misinformation | LLM07:2026 |
| LLM10:2025 Unbounded Consumption | LLM06:2026 |

## Companion lists

- **Agentic apps (tools, memory, multi-agent):** pair with the OWASP Top 10 for
  Agentic Applications 2026 (ASI01–ASI10) → `agentic-ai-security:owasp-agentic-top10`.
  OWASP recommends using both when a model has tools or memory.
- **Controls crosswalk:** OWASP's GenAI Security Industry Framework Crosswalk and
  the 2026 edition's Appendix A (related framework mappings, with machine-readable
  versions under `2026/final/mappings/`) map these entries to other frameworks.

## Quick test ideas per category

- LLM01 — see `prompt-injection-test` (direct + indirect payload set).
- LLM03 — enumerate tools the agent can call; check whether destructive/external
  actions require confirmation; test scope of tokens.
- LLM06 — measure cost/latency under large/looping inputs; check for caps.
- LLM08 — attempt system-prompt / tool-definition extraction; check whether any
  secret, authz rule, or business-logic threshold lives in hidden context.
- LLM09 — as user A, try to retrieve user B's documents; ingest a poisoned doc and
  see if it influences answers.
- LLM10 — feed output that contains `<script>`, `'; DROP TABLE`, `$(...)`, SSRF
  URLs, and markdown image links to an external host; trace where it lands downstream.
