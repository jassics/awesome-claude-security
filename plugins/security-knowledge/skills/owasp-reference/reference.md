# Reference: OWASP Top 10 families

Cite by ID + year/edition. Confirm the current edition at **owasp.org** — these lists
are re-issued periodically.

## OWASP Web Application Top 10 (2025)

| ID | Category | 2021 predecessor |
| --- | --- | --- |
| A01:2025 | Broken Access Control (now incl. SSRF) | A01:2021 + A10:2021 |
| A02:2025 | Security Misconfiguration | A05:2021 |
| A03:2025 | Software Supply Chain Failures (new, broadens Vulnerable & Outdated Components) | A06:2021 |
| A04:2025 | Cryptographic Failures | A02:2021 |
| A05:2025 | Injection (incl. XSS) | A03:2021 |
| A06:2025 | Insecure Design | A04:2021 |
| A07:2025 | Authentication Failures | A07:2021 |
| A08:2025 | Software or Data Integrity Failures | A08:2021 |
| A09:2025 | Logging & Alerting Failures | A09:2021 |
| A10:2025 | Mishandling of Exceptional Conditions (new: error handling, fail-open, logic errors) | — |

Older reports cite the 2021 edition (A01:2021 Broken Access Control … A10:2021 SSRF);
use the predecessor column to re-map. → testing: `web-app-security`

## OWASP API Security Top 10 (2023)

| ID | Category |
| --- | --- |
| API1:2023 | Broken Object Level Authorization (BOLA) |
| API2:2023 | Broken Authentication |
| API3:2023 | Broken Object Property Level Authorization |
| API4:2023 | Unrestricted Resource Consumption |
| API5:2023 | Broken Function Level Authorization (BFLA) |
| API6:2023 | Unrestricted Access to Sensitive Business Flows |
| API7:2023 | Server-Side Request Forgery (SSRF) |
| API8:2023 | Security Misconfiguration |
| API9:2023 | Improper Inventory Management |
| API10:2023 | Unsafe Consumption of APIs |

→ testing: `api-security`

## OWASP Top 10 for LLM Applications (2026)

Published 4 Aug 2026; most categories were renumbered from 2025 — always cite the
year suffix. Full 2025→2026 crosswalk: `llm-security:owasp-llm-top10` `reference.md`.

| ID | Category | 2025 ID |
| --- | --- | --- |
| LLM01:2026 | Prompt Injection | LLM01 |
| LLM02:2026 | Sensitive Information Disclosure | LLM02 |
| LLM03:2026 | Excessive Agency | LLM06 |
| LLM04:2026 | Supply Chain | LLM03 |
| LLM05:2026 | Data and Model Poisoning | LLM04 |
| LLM06:2026 | Unbounded Consumption | LLM10 |
| LLM07:2026 | Misinformation | LLM09 |
| LLM08:2026 | Hidden Context Exposure (broadens System Prompt Leakage) | LLM07 |
| LLM09:2026 | Vector and Embedding Weaknesses | LLM08 |
| LLM10:2026 | Improper Output Handling | LLM05 |

→ testing: `llm-security`, `rag-security` (LLM05/LLM09), `agentic-ai-security`
(LLM03), `mlops-security` (LLM04/LLM05)

## OWASP Top 10 for Agentic Applications (2026)

Published Dec 2025 by the OWASP GenAI Security Project. Use alongside the LLM list
whenever the system has tools, memory, or multiple agents.

| ID | Category |
| --- | --- |
| ASI01 | Agent Goal Hijack |
| ASI02 | Tool Misuse and Exploitation |
| ASI03 | Identity and Privilege Abuse |
| ASI04 | Agentic Supply Chain Vulnerabilities |
| ASI05 | Unexpected Code Execution (RCE) |
| ASI06 | Memory & Context Poisoning |
| ASI07 | Insecure Inter-Agent Communication |
| ASI08 | Cascading Failures |
| ASI09 | Human-Agent Trust Exploitation |
| ASI10 | Rogue Agents |

→ testing: `agentic-ai-security` (`owasp-agentic-top10` walks all ten)

## OWASP Mobile Top 10 (2024)

| ID | Category |
| --- | --- |
| M1 | Improper Credential Usage |
| M2 | Inadequate Supply Chain Security |
| M3 | Insecure Authentication/Authorization |
| M4 | Insufficient Input/Output Validation |
| M5 | Insecure Communication |
| M6 | Inadequate Privacy Controls |
| M7 | Insufficient Binary Protections |
| M8 | Security Misconfiguration |
| M9 | Insecure Data Storage |
| M10 | Insufficient Cryptography |

→ testing: `mobile-security` (with MASVS verification + MASTG methodology)

## Notes

- The same class of bug appears across lists (Access Control → A01:2025 / API1+API5 /
  LLM03:2026 / ASI03; SSRF → A01:2025 / API7). Tag in the family that matches the asset.
- OWASP's **GenAI Security Industry Framework Crosswalk** (Sep 2026) maps the GenAI
  lists to controls; use it for control-level mapping of LLM/agentic findings.
- OWASP also maintains ASVS (verification standard), MASVS/MASTG (mobile), and the
  CI/CD Top 10 — referenced by `supply-chain-security`.
