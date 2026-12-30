---
name: ai-bom
description: >-
  Build or review an AI Bill of Materials (AI-BOM / ML-BOM) for an AI system:
  inventory models, adapters, datasets, embedding models, vector stores, prompts,
  agent tools/MCP servers/skills, and inference providers, with provenance,
  versions/hashes, licenses, and known risks, in CycloneDX (ML-BOM) or SPDX 3.0
  (AI and Dataset profiles). Use when a customer, regulator, or procurement asks
  "what is in your AI system?", when preparing AI supply-chain or vulnerability
  response, or before an AI audit.
---

# Goal

A machine-readable, accurate inventory of every AI component a system depends
on, good enough to answer "are we affected?" within hours when a model, dataset,
library, or MCP server is found compromised or vulnerable.

# What belongs in an AI-BOM (beyond a software SBOM)

| Component | Capture |
| --- | --- |
| **Models** (base, fine-tuned, adapters/LoRA, quantized variants) | name, version, source/registry, hash of weights, format (prefer safetensors; flag pickle), license, base-model lineage, model card link |
| **Hosted model APIs** | provider, model ID + version/snapshot, region, data-retention terms |
| **Datasets** (training, fine-tune, eval, RAG corpora) | source, version/snapshot, hash, license, PII/sensitivity, collection date, provenance |
| **Embedding model + vector store** | model ID (changing it invalidates the index), store product/version, index tenancy |
| **Prompts & system prompts** | version/hash, owner (they are behavior-defining artifacts) |
| **Agent components** | tools, MCP servers (package + version + hash), skills/plugins, sub-agents, their permissions |
| **ML libraries & runtimes** | the usual SBOM: frameworks, tokenizers, serving stacks, CUDA/drivers |
| **Guardrails & evals** | classifier/guard models and versions, eval suite version |

# Steps

1. **Scope** the system boundary (one app/agent/service) and choose the format:
   **CycloneDX** (ML-BOM: `machine-learning-model` and `data` component types,
   model cards) or **SPDX 3.0** (AI and Dataset profiles). Match what consumers
   and tooling expect, and keep it alongside the software SBOM (`sast-sca:sca-review`).
2. **Discover** components from code and config: model-loading calls
   (`from_pretrained`, `torch.load`, `joblib.load`, provider SDK model IDs), dataset
   loaders, `.mcp.json`/plugin manifests, prompt files, IaC for serving and vector
   infrastructure, and the model registry.
3. **Record provenance and integrity** for each: source URL/registry, exact
   version, content hash, signature/attestation if any (`supply-chain-security:artifact-provenance-verification`),
   and license.
4. **Annotate risk**: unsafe serialization formats, unpinned "latest" references,
   unverified sources, restrictive or unclear licenses, sensitive training data,
   and known vulnerabilities/advisories for libraries. Run deep checks with
   `ml-supply-chain-review`.
5. **Generate and validate** the document against the format's schema. Sign it
   and store it with the release artifact.
6. **Operationalize**: regenerate in CI on every model/dataset/prompt/tool change;
   diff against the previous AI-BOM; alert on new unpinned or unverified
   components; use it for incident "are we affected?" lookups
   (`vulnerability-management`).

# Output

The AI-BOM file (CycloneDX JSON or SPDX 3.0), a human-readable summary table
(component · type · version/hash · source · license · risk flags), a gaps list
(components with unknown provenance or unpinned versions), and a CI regeneration
plan.

# Notes

An AI-BOM is only useful if it's **complete and current**. A stale one gives false
assurance. Hosted-API models are still components: record the exact model
snapshot, because silent provider-side updates change behavior. Verify current
CycloneDX/SPDX schema versions before generating. Supports OWASP LLM04:2026 /
ASI04 supply-chain controls and AI-governance documentation (EU AI Act technical
documentation, ISO/IEC 42001), via `responsible-ai-officer`.
