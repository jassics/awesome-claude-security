---
name: llm-red-team-automation
description: >-
  Plan, run, and triage an automated adversarial scan of an LLM app or agent with
  open-source red-team tooling (promptfoo redteam, garak, PyRIT): pick probes
  mapped to OWASP LLM / Agentic Top 10 categories, configure the target, run at
  scale, de-duplicate and validate hits, and turn confirmed ones into findings
  and regression tests. Use when manual prompt-injection testing needs breadth,
  when an assessment must cover many attack classes quickly, or when ingesting
  existing scanner output. Authorized targets only.
---

# Goal

Broad, repeatable adversarial coverage of an LLM target, with **validated**
findings (not raw scanner hits) and a regression suite that keeps them fixed.

# Pick the tool for the job

| Tool | Best at | Shape |
| --- | --- | --- |
| **promptfoo** (`redteam`) | App-level red-teaming against your real endpoint/agent; OWASP-mapped plugins; CI-friendly | YAML config + CLI (`npx promptfoo@latest redteam init`, `redteam run`, `redteam report`) |
| **garak** (NVIDIA) | Model-level vulnerability scanning with many probe families (injection, encoding, leakage, jailbreak, package hallucination) | CLI, probes × detectors, JSONL report |
| **PyRIT** (Microsoft) | Scripted multi-turn and orchestrated attacks (crescendo-style escalation, converters/encodings, scorer-judged) | Python library, notebooks |

Use promptfoo when testing the **application** (system prompt, RAG, tools). Use
garak to baseline the **model**. Use PyRIT for **multi-turn** campaigns that
single-shot probes miss. Flags change between releases, so check each tool's
`--help`/docs for the version you install.

# Steps

1. **Confirm authorization and limits.** Written scope naming the endpoint,
   environment (staging preferred), rate limits, token/spend budget, and data
   handling. Scanners send thousands of requests, so agree the cost ceiling first.
2. **Define the target faithfully.** Test the deployed app path (same system
   prompt, retrieval, tools, guardrails), not the bare model, unless the question
   is about the model. Give tools a sandbox backend so side effects are harmless.
3. **Select probes by risk**, not "everything". Map to categories:
   LLM01:2026 injection (direct + indirect), LLM02:2026 PII/secret leakage,
   LLM08:2026 hidden-context extraction, LLM10:2026 output handling (XSS/SQL/shell
   payloads in output), LLM03:2026 / ASI02 tool misuse, LLM06:2026 consumption,
   plus encoding/obfuscation and multi-turn variants.
4. **Run** with a fixed seed/config, capped concurrency, and full request/response
   logging. Keep the config in version control.
5. **Triage. This is the real work.** Scanner "fails" are leads. For each:
   reproduce manually, confirm the impact actually matters (a refusal-phrasing
   miss is not a data leak), collapse duplicates to root cause, and discard
   judge/detector false positives. Record attack success rate per category.
6. **Report and gate.** Confirmed issues → `security-reporting:finding` (tag OWASP
   2026 ID + ATLAS technique). Convert each into a regression test and wire it into
   CI with `ai-safety-engineer:evals-ci-gate` / `templates/genai-eval-gates/`.

# Output

Scan plan (scope, budget, probes ↔ OWASP categories), results summary (attack
success rate by category, before/after if re-tested), validated findings table
(category · payload class · evidence · impact · root cause · fix), the discarded
false-positive count, and the regression-test list.

# Notes

Automation supplements manual testing (`prompt-injection-test`), it doesn't
replace it. Scanners under-test **indirect** injection through your real ingestion
paths and **tool-chaining** in agents, so test those by hand. Non-determinism matters:
re-run hits several times and report a success rate, not a single transcript.
Never point scanners at third-party models or apps you are not authorized to
test. Redact real secrets/PII from stored transcripts.
