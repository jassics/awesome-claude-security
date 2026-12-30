# llm-security

Security for GenAI systems. Assess an LLM-backed app against the **OWASP Top 10
for LLM Applications 2026**, test for **prompt injection** (direct, indirect,
multi-turn, and obfuscated), run **automated red-team scans** (promptfoo / garak /
PyRIT) with validated triage, and **threat model** LLM / RAG / agentic architectures. Includes a senior
**`llm-security-reviewer`** agent for end-to-end assessments.

A **genai** plugin. Sibling plugins go deeper per surface: `rag-security`,
`agentic-ai-security` (incl. the OWASP Agentic Top 10), `multimodal-security`,
`mlops-security`. Install them all with `genai-suite`.

## Install

```
/plugin install llm-security@awesome-claude-security
```

## Skills

| Skill | When it fires |
| --- | --- |
| `/llm-security:owasp-llm-top10` | Assess an LLM app against the OWASP LLM Top 10 (2026 edition, with a 2025→2026 ID crosswalk). |
| `/llm-security:prompt-injection-test` | Test a feature for direct/indirect/multi-turn/obfuscated prompt injection and persistence. |
| `/llm-security:llm-red-team-automation` | Plan, run, and triage automated adversarial scans (promptfoo redteam, garak, PyRIT) into validated findings and regression tests. |
| `/llm-security:ai-threat-model` | Threat model an LLM/RAG/agent system (trust boundaries, data flows, tool access). |

## Agents

| Agent | Use for |
| --- | --- |
| `llm-security-reviewer` | A full, multi-step security review of a GenAI feature. |

## Security vs. safety

This plugin covers **security** — protecting LLM systems from attackers (injection,
disclosure, abuse). It does **not** cover **AI safety** — whether the system causes
harm to users/society absent any attacker (harmful content, bias, reliability,
misuse). For that, see [`ai-safety`](../ai-safety/). Most GenAI features need both.

## Pairs well with

`threat-modeling`, `security-diagramming`, `security-reporting`,
and [`ai-safety`](../ai-safety/) (the complementary safety discipline).
