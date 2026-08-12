# CLAUDE.md

Operating instructions for Claude Code when working inside this repo.

This is the source repo for **obsidian-second-brain**, a Claude Code skill that turns any Obsidian vault into a living AI-first second brain. The skill ships 45 slash commands across 4 layers (vault management, thinking tools, research toolkit, scheduled agents).

If you are Claude operating on a user's vault, you want `_CLAUDE.md` inside their vault, not this file. This file is for working on the skill's source code.

## Repo layout

- `commands/` - 45 slash command definitions, one `.md` per command. **This is the platform-neutral source.** Adapters compile it for each platform.
- `references/` - shared specs that commands link to. **`ai-first-rules.md` is the canonical vault-write spec** and is non-negotiable.
- `scripts/` - Python helpers (`bootstrap_vault.py`, `vault_health.py`, the `research/` toolkit), plus `build.sh` (the adapter orchestrator) and `lib.sh`.
- `adapters/` - platform translation layer. `lib.sh` holds shared parsing helpers. `claude-code/`, `codex-cli/`, `gemini-cli/`, `opencode/`, `hermes/`, `pi/`, `agent-skills/` each ship an `adapter.sh`.
- `dist/` - build output, one tree per platform. **Gitignored.** Regenerate with `bash scripts/build.sh` (all platforms) or `bash scripts/build.sh --platform <name>`.
- `integrations/obsidian-mcp-server/` - MCP server exposing the vault as tools (search/read/save) for any MCP client. Vault logic lives in `vault_ops.py` (pure stdlib); protocol round-trip verified by `live_test.py`.
- `hooks/` - hooks shipped with the skill: `validate-ai-first.sh` (vault-write validation), `obsidian-recall.py` (opt-in bounded vault recall on every prompt, fail-closed), `obsidian-bg-agent.sh` (scheduled agent runner), plus Hermes session hooks and example configs.
- `examples/sample-vault/` - a small demo vault for testing commands against.
- `SKILL.md` - full operating manual loaded by Claude when the skill activates.
- `architecture.md` - how the layers fit together.
- `README.md` - public-facing docs on github.com.
- `pyproject.toml` - Python deps managed via `uv`.
- `install.sh` - one-shot installer that symlinks the skill into `~/.claude/`. (Legacy; for non-Claude platforms see `dist/<platform>/INSTALL.md` after building.)

### The adapter pattern

Source files in `commands/` use Claude Code's slash-command shape. The Claude Code adapter is an identity copy. The other adapters translate per platform: `codex-cli`, `hermes`, and `agent-skills` emit **native skills** (one `SKILL.md` per command; `agent-skills` is a single spec-compliant `.agents/skills/` tree that Codex, OpenCode, and Google Antigravity all read, with a shared `obsidian-core` engine skill), `pi` emits a Pi package (`.pi/prompts/` + `.pi/skills/`), and `gemini-cli` / `opencode` emit a dispatcher file (`GEMINI.md` / `AGENTS.md`) with an **auto-generated routing table** built from each command's `description:` frontmatter, plus the command bodies under `.gemini/` / `.opencode/`. Tool-name references like `Read tool` are rewritten to neutral wording (`read files`) so the instructions still make sense outside Claude Code.

**When adding a new command, only edit `commands/<name>.md`.** The adapters pick it up automatically on the next build. Optional frontmatter fields: `exclude: [<platform>]` to opt out per platform.

## The AI-first rule (non-negotiable)

Every command that writes to a user's vault MUST follow `references/ai-first-rules.md`. Vault notes are designed for **future-Claude retrieval**, not human reading. This means:

- A `## For future Claude` preamble at the top of every note
- Rich frontmatter: `type`, `date`, `tags`, `ai-first: true`, plus type-specific fields
- `[[wikilinks]]` for every person, project, idea, decision referenced
- External claims carry recency markers like `(as of 2026-04, source.com)`
- Source URLs preserved verbatim inline
- Confidence levels where applicable (`stated | high | medium | speculation`)

If you are editing a command file in `commands/`, do not rewrite the AI-first preamble out of it. Do not "humanize" vault output. Do not drop frontmatter to make notes look cleaner.

## Conventions

- **Markdown:** sentence-case headers (`## What it does`, not `## What It Does`). No emojis in command files. No substitution Unicode in source files, docs, or commits: em-dashes (`—`), en-dashes (`–`), curly/smart quotes, and Unicode math substitutions (`≥ ≤ ≠`) are banned. Allowed: box-drawing chars (`─` U+2500-257F), arrows (`→ ←`), currency symbols (`€ £ ¥`), and Nerd Font / private-use codepoints - all carry semantic meaning rather than substituting for ASCII. Enforced by `hooks/validate-ai-first.sh` check 5 on vault writes.
- **Python:** ruff with `line-length = 100`, target `py310`. Type hints encouraged, not required.
- **Commits:** imperative mood (`Add`, `Fix`, `Update`). Co-author Claude when pair-programmed.
- **Frontmatter:** YAML, double-quoted strings when in doubt, lowercase tag values.

## Adding a new command

1. Create `commands/<name>.md` with `description:` frontmatter and operating instructions.
2. If it runs Python, add `scripts/research/<name>.py` (or appropriate subfolder).
3. **Apply the AI-first rule to every vault write.** Reference `references/ai-first-rules.md` from the command body so future-Claude has the spec inline.
4. If the command produces a new note type, add its frontmatter schema to `references/ai-first-rules.md`.
5. Update `SKILL.md` (Layer section + command list) and `README.md` (commands table).
6. Add a `CHANGELOG.md` entry under "Unreleased".

## Testing locally

Symlink the local checkout into Claude Code so slash commands run from this repo:

```bash
ln -s "$(pwd)" ~/.claude/skills/obsidian-second-brain
ln -s commands/* ~/.claude/commands/
```

Then restart Claude Code and run the command against a test vault. Command behavior itself is still verified manually: run the command, inspect the resulting vault notes, confirm AI-first compliance.

There is a pytest suite under `tests/` - `test_smoke.py` guards the build pipeline (adapter output paths, `vault_health` JSON, OKF export, and similar), and roughly thirty sibling test files cover script behavior (vault health precision, link graph, freshness lint, hooks, plugin manifest drift, Unicode handling, and more). CI runs it on every push. Run it locally before pushing any change to `adapters/`, `scripts/`, `hooks/`, `integrations/`, or `commands/`:

```bash
uv run pytest -q
```

If you change an adapter's output layout, update the matching assertion in `tests/test_smoke.py` in the same commit.

## Release process

1. PRs land on `main` only when CI is green and the AI-first rule is upheld.
2. Move "Unreleased" entries in `CHANGELOG.md` under a new version header with the release date.
3. Bump version in `pyproject.toml`, `CITATION.cff`, `.claude-plugin/plugin.json`, and `.claude-plugin/marketplace.json` (metadata + plugin entry; `tests/test_plugin_manifest.py` fails CI if these drift from pyproject).
4. Tag and push: `git tag v0.X.0 && git push origin v0.X.0`.
5. Cut a GitHub Release with notes copied from the CHANGELOG entry.

## What not to do

- Do not rewrite vault output to be "more human-friendly." The vault is for future-Claude, not human readers.
- Do not strip frontmatter or `## For future Claude` preambles from existing commands.
- Do not add emojis to command files or vault output (unless explicitly part of a UI element like a kanban column emoji).
- Do not invent rates, dates, or relationships when writing project notes - mark unknowns as `TBD`.
- **Contributors:** do not push to `main` directly - open a PR.
- **Maintainer (Eugeniu) and Claude assisting him:** may push to `main` directly when working solo. PRs are optional, not mandatory.

## gstack

gstack is installed at `~/.claude/skills/gstack` and provides the skills listed below.

### Web browsing

Use the **`/browse`** skill from gstack for **all** web browsing: navigating pages,
reading content, taking screenshots, filling forms, inspecting the DOM, and any QA
or dogfooding against a live site.

**Never use `mcp__claude-in-chrome__*` tools.** They are slow and unreliable. Route
every browser interaction through `/browse` (or the binary directly at
`~/.claude/skills/gstack/browse/dist/browse <command>`).

### Available skills

| Skill | Use it for |
|-------|------------|
| `/office-hours` | YC-style product diagnostic and builder brainstorm |
| `/plan-ceo-review` | Founder-mode plan review: strategy and scope |
| `/plan-eng-review` | Eng-manager-mode plan review: architecture |
| `/plan-design-review` | Designer's-eye plan review |
| `/design-consultation` | Build a design system from scratch |
| `/design-shotgun` | Generate and compare visual design variants |
| `/design-html` | Produce production-quality HTML/CSS from a design |
| `/review` | Code review of a diff or PR |
| `/ship` | Ship workflow: test, review, version, CHANGELOG, PR |
| `/land-and-deploy` | Merge, deploy, then verify with a canary |
| `/canary` | Post-deploy monitoring loop |
| `/benchmark` | Performance regression detection |
| `/browse` | Headless browser: the only approved web-browsing path |
| `/connect-chrome` | Launch GStack Browser (Chromium with the sidebar extension) |
| `/qa` | QA a web app and fix the bugs found |
| `/qa-only` | QA a web app, report only, no fixes |
| `/design-review` | Visual polish audit plus fix loop |
| `/setup-browser-cookies` | Import real browser cookies into the browse session |
| `/setup-deploy` | One-time deploy configuration |
| `/setup-gbrain` | Set up gbrain semantic code and memory search |
| `/retro` | Engineering retrospective |
| `/investigate` | Systematic root-cause debugging |
| `/document-release` | Post-ship documentation update |
| `/document-generate` | Generate missing docs (Diataxis: tutorial, how-to, reference, explanation) |
| `/codex` | Second opinion via the OpenAI Codex CLI |
| `/cso` | Security audit: OWASP Top 10 plus STRIDE |
| `/autoplan` | Full auto-review pipeline: CEO, design, eng, DX |
| `/plan-devex-review` | Developer-experience plan review |
| `/devex-review` | Live developer-experience audit |
| `/careful` | Safety guardrails on destructive commands |
| `/freeze` | Restrict edits to a specific directory for the session |
| `/guard` | Full safety mode: destructive-command warnings plus scoped edits |
| `/unfreeze` | Clear the boundary set by `/freeze` |
| `/gstack-upgrade` | Upgrade gstack to the latest version |
| `/learn` | Manage project learnings |

When a request matches one of these, invoke the skill rather than improvising. When
in doubt, invoke the skill.
