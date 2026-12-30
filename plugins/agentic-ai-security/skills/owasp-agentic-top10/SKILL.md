---
name: owasp-agentic-top10
description: >-
  Assess an AI agent or multi-agent system against the OWASP Top 10 for Agentic
  Applications 2026 (ASI01–ASI10: goal hijack, tool misuse, identity/privilege
  abuse, agentic supply chain, unexpected code execution, memory & context
  poisoning, inter-agent communication, cascading failures, human-agent trust
  exploitation, rogue agents), producing a per-category finding set with severity
  and mitigations. Use when reviewing any agent that has tools, memory, autonomy,
  or other agents, or when a report must map to the OWASP agentic list.
---

# Goal

A structured assessment across all ten OWASP agentic risk categories, each with
applicability, evidence, severity, and a concrete mitigation, plus the worst-case
action chain that ties them together.

# When to use this vs. siblings

- **`llm-security:owasp-llm-top10`** covers the model-and-app layer (LLM01–LLM10:2026).
  OWASP recommends running **both** lists whenever the system has tools or memory.
  This skill covers what the LLM list doesn't: the agentic amplification.
- **`agent-security-review`** is the dimension-based deep review. This skill is the
  OWASP-aligned **coverage and tagging** pass, and it delegates testing to
  `tool-permission-audit`, `autonomy-boundary-test`, `mcp-security-review`,
  `a2a-security-review`, and `agent-harness-review`.

# Steps

1. **Map the agent system.** Model(s), goal/planner, tools (incl. MCP servers),
   identities and credentials each tool acts under, memory stores (short-term,
   long-term, shared/vector), code-execution surfaces, other agents and protocols
   (A2A, handoffs), and the human approval points. An `llm-security:ai-threat-model`
   pass or a `threat-modeling:maestro` model gives you this.
2. **Walk ASI01–ASI10** using `reference.md`: for each, state applicability,
   evidence, severity, and mitigation. Substantiate rather than assert. Each
   category in `reference.md` names the sibling skill that tests it.
3. **Chain them.** Agentic risks compound: ASI01 goal hijack → ASI02 tool misuse
   under ASI03 borrowed privilege → ASI08 cascade across agents. Draw the
   worst-case chain from an attacker-controllable input to the most damaging
   reachable action (`security-diagramming:attack-tree`).
4. **Rank** (`threat-modeling:risk-rank`) and map mitigations. Ungated,
   irreversible actions reachable from untrusted input are top findings.

# Output

A per-category table (ASI ID · category · applicable? · finding · evidence ·
severity · mitigation), the worst-case chain diagram, and a ranked top-risks
list. Where useful, co-tag each finding with its LLM Top 10 2026 ID and MITRE
ATLAS technique (`security-knowledge:framework-mapping`). For code-backed
findings (tool authorization, memory writes, sandbox config), include a
vulnerable/fixed snippet pair. Formal writeups go to `security-reporting:finding`.

# Notes

Cite IDs exactly as `ASI01`…`ASI10` with the list name (OWASP Top 10 for Agentic
Applications 2026); verify wording at genai.owasp.org. The most frequently missed
categories are **ASI06** (memory persists the attack into later sessions or other
users), **ASI08** (one agent's failure propagating), and **ASI09** (the human
approval step is itself the exploited control). Authorized testing only. Keep
injected goals benign and reversible.
