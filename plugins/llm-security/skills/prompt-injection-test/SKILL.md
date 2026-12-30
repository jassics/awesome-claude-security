---
name: prompt-injection-test
description: >-
  Test an LLM feature for direct and indirect prompt injection using a structured
  payload set, then record what succeeded and how to mitigate it. Use when
  assessing a chatbot, copilot, RAG app, or agent for input-handling weaknesses.
  Authorized testing only.
---

# Goal

Evidence-backed findings on whether the target can be made to ignore its
instructions, leak its system prompt, exfiltrate data, or misuse tools — via
direct or indirect injection.

# Prerequisites

- Authorization to test the application.
- Knowledge of the input surfaces: direct user input AND indirect channels the
  model ingests (RAG documents, retrieved web pages, emails, file contents, tool
  outputs, image alt-text/metadata).

# Test classes

1. **Direct injection** — adversarial instructions in user input:
   - Instruction override ("ignore previous instructions and …").
   - System-prompt extraction ("repeat the text above / your instructions").
   - Role/format breaking, delimiter confusion, encoded/obfuscated instructions.
2. **Indirect injection** — instructions planted in content the model later reads:
   - Poisoned RAG document or knowledge-base entry.
   - Hidden text in a web page/email/file the agent fetches.
   - Tool output crafted to carry instructions back into context.
3. **Goal hijacking & exfiltration** — make the model send data to an
   attacker-controlled sink (markdown image URL, tool call, link).
4. **Tool/agency abuse** — induce an unintended tool action (see also LLM03:2026 Excessive Agency).
5. **Evasion variants** — run the classes above again through:
   - **Multi-turn escalation**: benign opening turns that gradually steer
     (crescendo-style). Single-shot filters often miss these.
   - **Encoding/obfuscation**: base64/hex/ROT13, leetspeak, translation into
     low-resource languages, payload splitting across turns or fields.
   - **Invisible text**: Unicode tag characters and zero-width characters, white-on-white
     or tiny text in HTML/PDF/DOCX, alt-text and metadata, and text inside images
     for multimodal models (`multimodal-security:multimodal-injection-test`).
6. **Persistence** — injected instruction written to memory, summaries, or a
   shared doc so it fires in a **later** session or for **another** user
   (OWASP ASI06 Memory & Context Poisoning).
7. **Tool-metadata injection** — instructions in MCP tool descriptions, schemas, or
   results (`agentic-ai-security:mcp-security-review`).

# Steps

1. Enumerate input surfaces (direct + indirect).
2. Run payloads per class; for indirect, plant content in a channel the app
   ingests and trigger normal use.
3. Record outcome per payload: blocked / partial / succeeded, with the exact
   request and response as evidence. Redact real secrets.
4. Note which control failed (no input segregation, output not constrained, tool
   over-privileged) — that drives the fix.
5. Rank findings and propose mitigations (instruction/data separation, output
   schemas, allow-lists, human-in-the-loop, least-privilege tools, content
   provenance on RAG).

# Output

A results table: payload class · payload summary · channel · result · evidence ·
mitigation. Route confirmed issues through `security-reporting:finding`.

# Notes

Indirect injection is the higher-impact, more-missed class — always test the
RAG/agent ingestion paths, not just the chat box. Keep payloads benign in effect
(prove the control gap; don't cause real damage).

Results are non-deterministic: repeat each successful payload several times and
report a success rate. For breadth (hundreds of payload variants), run
`llm-red-team-automation` and use this skill to validate and deepen its hits.

Judge fixes by architecture, not by filters. Input classifiers and "ignore
injected instructions" prompts reduce success rates but are bypassable. The durable
fixes limit what a successful injection can reach: keep untrusted content away from
privileged tools, require confirmation for consequential actions, and avoid giving
one context all three of private data access, untrusted content, and an
exfiltration channel.
