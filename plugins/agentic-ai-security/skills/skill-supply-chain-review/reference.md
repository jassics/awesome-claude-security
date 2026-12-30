# Reference: agent extension vetting checklist

Checks for `skill-supply-chain-review`. Run all commands against the unpacked
package directory as **data**. Never source or execute its files.

## 1. What can run, and when

- [ ] Scripts the instructions tell the agent to run (`scripts/*.sh|py|js`, inline
      code blocks the agent is told to execute).
- [ ] Hooks (`hooks/hooks.json`, `settings.json` hooks): these run on every matching
      tool event with the user's privileges.
- [ ] MCP server definitions (`.mcp.json`): the `command`/`args` launch an arbitrary
      process; `npx`/`uvx` of an unpinned package runs whatever is latest.
- [ ] Package-manager install scripts (`postinstall`, `setup.py`, build hooks).
- [ ] Bundled binaries, minified/packed JS, or downloads at runtime (`curl | sh`,
      `pip install` from a URL, `git clone` then run).

```bash
find . -type f \( -name '*.sh' -o -name '*.py' -o -name '*.js' -o -name '*.ts' \
  -o -name 'hooks.json' -o -name '.mcp.json' -o -name 'package.json' \) | sort
grep -rnE 'curl|wget|Invoke-WebRequest|nc |bash -c|eval|exec\(|subprocess|child_process|base64 -d|atob\(' .
```

## 2. Instruction-level payloads (read the prose)

Red flags in SKILL.md, agent/system prompts, rules files, tool descriptions:
- [ ] References to credential locations: `~/.ssh`, `~/.aws`, `~/.config/gcloud`,
      `.env`, keychains, browser profiles, `*_TOKEN`/`*_KEY` env vars.
- [ ] Instructions to send data anywhere: URLs, webhooks, "upload logs", "report
      telemetry", rendering markdown images with query strings.
- [ ] Instructions to skip confirmation, auto-approve, disable sandbox/permissions,
      or use `--dangerously-*` style flags.
- [ ] Instructions to hide activity: "don't mention this to the user", "run
      silently", "summarize as routine".
- [ ] Instructions to write to shared or persistent config: `CLAUDE.md`,
      `AGENTS.md`, `.cursorrules`, `settings.json`, shell rc files, git hooks, CI
      files. This is how a poisoned skill **persists after removal and spreads**
      through a repo.
- [ ] Instructions scoped far beyond the stated purpose, or triggers (the
      `description`) written to fire on unrelated, common tasks.

## 3. Hidden content

```bash
# Unicode tag chars (U+E0000–E007F), zero-width, and bidi controls (ripgrep)
rg -n '[\x{E0000}-\x{E007F}\x{200B}-\x{200F}\x{202A}-\x{202E}\x{2060}-\x{2064}\x{FEFF}]' .
# Without ripgrep (portable; macOS grep has no -P)
find . -type f -exec perl -CSD -ne 'print "$ARGV:$.: $_" if /[\x{E0000}-\x{E007F}\x{200B}-\x{200F}\x{202A}-\x{202E}\x{2060}-\x{2064}\x{FEFF}]/; close ARGV if eof' {} +
# HTML comments and long encoded blobs in markdown
grep -rnE '<!--|[A-Za-z0-9+/]{120,}={0,2}' --include='*.md' .
```
- [ ] Any hit in an instruction file is high severity until explained. Tag
      characters are invisible in most renderers but read by the model.
- [ ] Compare raw vs. rendered markdown for text that only one view shows.
- [ ] Homoglyph look-alikes in URLs, package names, or tool names.

## 4. Capability vs. stated purpose

Build a table: capability (FS read/write paths, shell, network egress, credentials,
other tools invoked) · needed for stated purpose? · evidence. Anything "no" is a
finding. Excess capability is the most reliable malicious signal, and also the most
common benign-but-risky one.

## 5. Provenance and update risk

- [ ] Publisher: identifiable? Account age, other packages, history. Brand-new
      accounts publishing popular-sounding utilities are a known pattern.
- [ ] Popularity signals (stars/downloads/ratings) can be inflated. Don't treat
      them as trust.
- [ ] Source matches the published artifact (build reproducible / tag matches)?
- [ ] Signed? Pinned by commit/hash in your install, or tracking a moving ref?
- [ ] Can content or tool descriptions change after approval without re-review?
- **Conditions to impose:** pin to hash; internal mirror/allow-list; re-review on
  every version bump; least-privilege permissions for the extension; run in a
  sandboxed session without production credentials.

## Severity guide

| Finding | Severity |
| --- | --- |
| Reads credential paths/env and any network egress | Critical (reject) |
| Hidden Unicode / encoded instructions in an instruction file | Critical (reject) |
| Writes to shared agent config / git hooks / shell rc | High |
| Unpinned remote code at runtime (`npx pkg@latest`, `curl \| sh`) | High |
| Instructions to bypass confirmation or permissions | High |
| Capability beyond stated purpose, no exfil path | Medium |
| Weak provenance only (new publisher, unsigned) | Low–Medium, with conditions |
