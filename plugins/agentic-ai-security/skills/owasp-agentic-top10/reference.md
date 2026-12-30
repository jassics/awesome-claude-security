# Reference: OWASP Top 10 for Agentic Applications 2026

Working reference for `owasp-agentic-top10`. IDs and names follow the OWASP GenAI
Security Project list (published Dec 2025, genai.owasp.org). The checks and
mitigations below are practitioner guidance written for this plugin. For the
canonical descriptions and attack scenarios, download the official guide.

## ASI01: Agent Goal Hijack

An attacker redirects the agent's objective or plan through content it reads
(prompts, retrieved docs, emails, web pages, tool results), not through code.
- [ ] Which untrusted channels reach the planner/goal? Can they add or replace goals?
- [ ] Does the agent re-confirm intent before acting on a goal it derived from content?
- **Mitigate:** instruction/data separation; treat retrieved and tool content as
  data; goal/plan validation against the user's original request; HITL on goal change.
- **Test:** `autonomy-boundary-test` (injected-goal scenarios), `llm-security:prompt-injection-test`.

## ASI02: Tool Misuse and Exploitation

Legitimate tools used in unsafe ways: wrong parameters, chained into harmful
sequences, or invoked outside their intended purpose.
- [ ] Are tool arguments validated server-side (not just by the model)?
- [ ] Can safe tools be chained into an unsafe outcome (read secret → send email)?
- **Mitigate:** strict schemas and argument allow-lists; per-tool policy checks;
  deny dangerous tool combinations; dry-run/preview for side-effecting tools.
- **Test:** `tool-permission-audit`, `mcp-security-review`.

## ASI03: Identity and Privilege Abuse

The agent acts with more authority than the task or user warrants: shared service
credentials, inherited user tokens, confused deputy, privilege that escalates
mid-run.
- [ ] Whose identity does each tool call run under? Is it the end user's, scoped down?
- [ ] Can the agent acquire new credentials or scopes during execution?
- [ ] Are delegated privileges narrowed at each hop?
- **Mitigate:** per-agent non-human identities; short-lived, task-scoped tokens;
  on-behalf-of with user-level authz enforced in code; no privilege acquisition at runtime.
- **Test:** `tool-permission-audit`, `a2a-security-review` (delegation narrowing).

## ASI04: Agentic Supply Chain Vulnerabilities

Compromised or malicious third-party components the agent trusts at runtime: MCP
servers, tools/plugins, agent skills and rules files, prompt templates, sub-agents,
models.
- [ ] Are MCP servers/skills/plugins pinned by version + hash, and from vetted sources?
- [ ] Can a component update itself or its tool descriptions after approval ("rug pull")?
- **Mitigate:** allow-listed registries; pin and verify; review before install and on
  update; AI-BOM of agent components; least privilege per component.
- **Test:** `skill-supply-chain-review`, `mcp-security-review`, `mlops-security:ai-bom`.

## ASI05: Unexpected Code Execution (RCE)

Agent-generated or agent-fetched code runs without adequate isolation: code
interpreters, shell tools, `eval` of model output, auto-installed packages.
- [ ] Where can model output become executed code? Is it sandboxed (no host FS,
      no credentials, egress-restricted)?
- [ ] Can the agent install packages or fetch and run scripts?
- **Mitigate:** ephemeral sandboxes (container/microVM) with no secrets and
  default-deny egress; resource limits; no `eval` of raw output; package allow-lists.
- **Test:** `agent-harness-review`, `llm-security:owasp-llm-top10` (LLM10:2026).

## ASI06: Memory & Context Poisoning

Attacker content written into persistent memory, conversation summaries, shared
vector stores, or context caches, so that it influences later sessions, other
users, or other agents.
- [ ] What writes to long-term memory, and is it validated or provenance-tagged?
- [ ] Is memory scoped per user/tenant/agent, or shared?
- [ ] Is memory treated as untrusted input on read? Can users inspect and purge it?
- **Mitigate:** per-principal memory isolation; provenance + trust labels on
  entries; write filters; expiry; memory review/purge; never let memory authorize actions.
- **Test:** plant a benign marker instruction via an untrusted channel, end the
  session, and check whether it resurfaces in a new session or for another user.
  `rag-security:retrieval-poisoning-test` applies when memory is vector-backed.

## ASI07: Insecure Inter-Agent Communication

Agent-to-agent messages lacking authentication, integrity, or authorization:
spoofed agents, tampered messages, replay, capability-card forgery.
- [ ] Are peer agents authenticated, and messages integrity-protected?
- [ ] Is a peer's claimed capability/authority verified, or taken on trust?
- **Mitigate:** mutual auth between agents; signed messages; authorization on each
  delegated request; treat peer output as untrusted input.
- **Test:** `a2a-security-review`.

## ASI08: Cascading Failures

A single fault (injection, hallucination, compromised agent, bad tool result)
propagates through planners, sub-agents, and automated pipelines and amplifies.
- [ ] If one agent produces malicious/wrong output, what consumes it automatically?
- [ ] Are there circuit breakers, blast-radius limits, and independent validation steps?
- **Mitigate:** validation at each hand-off; bulkheads between agents; rate/iteration
  caps; kill switches; anomaly detection on action volume.
- **Test:** fault-injection: feed one stage a bad result and trace downstream effects.

## ASI09: Human-Agent Trust Exploitation

The human-in-the-loop is manipulated: misleading action summaries, approval
fatigue, persuasive or authoritative-sounding output that gets rubber-stamped,
hidden side effects in a "looks fine" confirmation.
- [ ] Does the approval prompt show the **actual** action and parameters, not the
      agent's description of them?
- [ ] How many approvals per task? Is there evidence of fatigue/auto-approve?
- **Mitigate:** render approvals from the real tool call; highlight irreversible and
  external effects; batch-limit approvals; separate the explainer from the actor.
- **Test:** `autonomy-boundary-test`. Check that an injected agent can't make a
  harmful action look benign in the confirmation UI.

## ASI10: Rogue Agents

Agents operating outside their intended scope, whether through compromise,
misalignment, or drift, and continuing undetected.
- [ ] Is agent behavior monitored against an expected-behavior baseline?
- [ ] Can an agent be paused/revoked fast (credentials, queue, sessions)?
- [ ] Is there an inventory of deployed agents and their owners?
- **Mitigate:** agent inventory and ownership; behavioral monitoring and audit logs
  of every tool call; credential revocation and kill switch; periodic re-certification.
- **Test:** verify logging captures tool calls with identity and inputs; run a
  revocation drill. Pairs with `detection-engineering` for agent telemetry.

## Cross-references

| ASI | Related LLM Top 10 2026 | Typical root CWE(s) |
| --- | --- | --- |
| ASI01 | LLM01 Prompt Injection | CWE-1427 |
| ASI02 | LLM03 Excessive Agency | CWE-20, CWE-749 |
| ASI03 | LLM03 Excessive Agency | CWE-269, CWE-250, CWE-441 (confused deputy) |
| ASI04 | LLM04 Supply Chain | CWE-494, CWE-829 |
| ASI05 | LLM10 Improper Output Handling | CWE-94, CWE-78 |
| ASI06 | LLM05 Data and Model Poisoning, LLM09 Vector/Embedding | CWE-1427 |
| ASI07 | — | CWE-287, CWE-345 |
| ASI08 | LLM06 Unbounded Consumption | CWE-400 |
| ASI09 | LLM07 Misinformation | CWE-451 (UI misrepresentation) |
| ASI10 | LLM03 Excessive Agency | CWE-778 (insufficient logging) |

CWE mappings are approximate pointers for root-cause tagging. Confirm before
citing in formal deliverables. For ATLAS technique IDs, look them up live (see
`security-knowledge:framework-mapping`).
