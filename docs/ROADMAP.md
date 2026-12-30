# Roadmap

Legend: ✅ shipped · 🚧 in progress · ⬜ planned

The catalog in `.claude-plugin/marketplace.json` only lists plugins that actually exist (so installs never break). This file tracks the full vision.

## Core

| Plugin | Status |
| --- | --- |
| `security-diagramming` | ✅ |
| `security-reporting` | ✅ |
| `security-integrations` (Jira / Confluence / Google Drive) | ✅ |
| `security-knowledge` (ATT&CK, OWASP, CWE, NIST reference packs) | ✅ |

## Domain

| Plugin | Status |
| --- | --- |
| `threat-modeling` | ✅ |
| `web-app-security` | ✅ |
| `api-security` | ✅ |
| `mobile-security` | ✅ |
| `network-security` | ✅ |
| `cloud-security` | ✅ |
| `k8s-security` | ✅ |
| `infrastructure-security` | ✅ |
| `sast-sca` | ✅ |
| `secure-coding` (Python/React enforcement — outdated-function detection, secret blocking, gitignore hygiene, git-hook install) | ✅ |
| `osint` | ✅ |
| `dfir` | ✅ |
| `detection-engineering` | ✅ |
| `threat-intelligence` | ✅ |
| `vulnerability-management` | ✅ |
| `supply-chain-security` | ✅ |
| `agent-config-security` (drives the [`agentscanner`](https://pypi.org/project/agentscanner/) CLI) | ✅ |

## GenAI

| Plugin | Status |
| --- | --- |
| `llm-security` | ✅ |
| `rag-security` | ✅ |
| `agentic-ai-security` | ✅ |
| `multimodal-security` | ✅ |
| `mlops-security` | ✅ |

## AI safety (distinct from GenAI security — see [TAXONOMY](TAXONOMY.md#ai-security-vs-ai-safety))

| Plugin | Status |
| --- | --- |
| `ai-safety` (domain) | ✅ |
| `ai-safety-engineer` (role) | ✅ |
| `responsible-ai-officer` (role — governance/GRC) | ✅ |
| `ai-safety-suite` (suite — pairs safety + GenAI security) | ✅ |

## Role

| Plugin | Status |
| --- | --- |
| `pentester` | ✅ |
| `red-team` | ✅ |
| `security-analyst` | ✅ |
| `security-engineer` | ✅ |
| `security-architect` | ✅ |
| `grc` | ✅ |
| `blue-team` | ✅ |
| `soc-siem` | ✅ |
| `ciso-toolkit` (executive — board decks, strategy, risk narratives) | ✅ |
| `cto-security` (executive — tech strategy, secure-by-design) | ✅ |
| `developer` (secure-by-default coding companion, pre-commit gate) | ✅ |

## Bundles (roles + domain suites)

Bundles auto-install their members via `dependencies`. They're wired incrementally —
a bundle only depends on plugins that already exist. See [BUNDLES.md](BUNDLES.md)
for each bundle's intended members.

| Bundle | Kind | Status |
| --- | --- | --- |
| `pentester` | role | ✅ (deps: osint, web-app-security, network-security, threat-modeling, reporting, diagramming) |
| `ai-safety-engineer` | role | ✅ (deps: ai-safety, reporting, diagramming) |
| `genai-suite` | domain suite | ✅ (deps: llm-security, rag-security, agentic-ai-security, multimodal-security, mlops-security) |
| `responsible-ai-officer` | role | ✅ (deps: ai-safety, reporting, diagramming) |
| `appsec-suite` | domain suite | ✅ (deps: web-app, api, mobile, sast-sca) |
| `ai-safety-suite` | suite | ✅ (deps: ai-safety, genai-suite) |
| `cloud-suite` | domain suite | ✅ (deps: cloud-security, k8s-security, infrastructure-security) |
| `blueops-suite` | domain suite | ✅ (deps: detection-engineering, dfir, threat-intelligence) |
| `blue-team` | role | ✅ (deps: blueops-suite, reporting, diagramming) |
| `soc-siem` | role | ✅ (deps: blueops-suite, reporting) |
| `security-architect` | role | ✅ (deps: threat-modeling, diagramming, reporting) |
| `security-analyst` | role | ✅ (deps: blueops-suite, reporting, diagramming) |
| `security-engineer` | role | ✅ (deps: sast-sca, cloud-suite, reporting) |
| `red-team` | role | ✅ (deps: osint, network-security, threat-intelligence, reporting, diagramming) |
| `grc` | role | ✅ (deps: reporting, diagramming) |
| `ciso-toolkit` | executive | ✅ (deps: reporting, diagramming, threat-modeling) |
| `cto-security` | executive | ✅ (deps: threat-modeling, diagramming, reporting) |
| `developer` | role | ✅ (deps: security-knowledge, sast-sca, security-architect, infrastructure-security, secure-coding) |

## Cross-cutting workstreams

- **Integrations**: Jira, Confluence, Google Drive (and later Slack, GitHub, ServiceNow) wired through MCP so every reporting/diagram skill can publish where teams already work.
- **Knowledge packs**: versioned reference data (frameworks, mappings) shared via `security-knowledge` so skills stay consistent and current.
- **Executive layer**: CISO/CTO decks, strategy planning, risk quantification — built on `security-reporting` + `security-diagramming`.

## Next (planned)

Gaps identified from the late-2026 AI-security landscape and from practitioner
workflows. ⬜ = open for contributors.

| Item | Where | Why | Status |
| --- | --- | --- | --- |
| OWASP Agentic Top 10 (ASI01–ASI10) assessment | `agentic-ai-security:owasp-agentic-top10` | Published Dec 2025; standard reference for agent reviews | ✅ |
| Third-party skill / plugin / MCP package vetting | `agentic-ai-security:skill-supply-chain-review` | 2026 malicious-skill marketplace campaigns | ✅ |
| Automated LLM red-teaming (promptfoo / garak / PyRIT) | `llm-security:llm-red-team-automation` | Breadth + regression for injection testing | ✅ |
| AI Bill of Materials | `mlops-security:ai-bom` | AI supply-chain transparency; audit/regulatory evidence | ✅ |
| OWASP LLM Top 10 **2026** renumbering + crosswalk | `llm-security`, `security-knowledge` | 2026 edition renumbered 8 of 10 categories | ✅ |
| Rename `claude-config-security` → `agent-config-security` | catalog | `claude-` prefix is now reserved; failed `claude plugin validate --strict` | ✅ |
| Migrate `web-app-security` to OWASP Top 10:2025 | `web-app-security` | Still assesses against 2021; `security-knowledge` already lists 2025 | ⬜ |
| AI incident response playbooks (prompt-injection incident, poisoned memory/RAG, compromised MCP server, agent credential revocation) | `dfir` | IR teams lack AI-specific containment steps | ⬜ |
| Detections for AI/agent telemetry (LLM gateway, tool-call and MCP logs) | `detection-engineering` | ASI10 rogue-agent detection; ATLAS-mapped analytics | ⬜ |
| Shadow-AI & AI-asset discovery (unsanctioned AI apps, MCP servers, API keys) | `grc` / `ciso-toolkit` | Inventory is the first control for AI governance | ⬜ |
| AI vendor / third-party model risk assessment | `grc` | Procurement questionnaires for AI providers | ⬜ |
| Computer-use / browser-agent security testing | `agentic-ai-security` | Screen- and web-borne injection into acting agents | ⬜ |
| `ai-red-teamer` role bundle | role | Composes `genai-suite` + `ai-safety:safety-red-team` + reporting | ⬜ |
| Knowledge-pack freshness: "last verified" dates on `reference.md` files + CI staleness warning | `scripts/` | Framework editions now change yearly | ⬜ |
| Plugin icons | all plugins | `claude plugin validate` warns ICON_MISSING; needed for directory listing | ⬜ |

## How to claim work

Open an issue or PR referencing the plugin name. Use [templates/](../templates/) to scaffold, follow [AUTHORING.md](AUTHORING.md), then add the entry to `marketplace.json` in the same PR. Flip the box here from ⬜ to ✅.
