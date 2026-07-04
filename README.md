# run-verify

Run and verify code changes by driving the **real app** — not the test suite. Adapted from the `run`, `verify`, and `run-skill-generator` skills bundled with Claude Code, generalized so the same skills work in [OpenAI Codex CLI](https://developers.openai.com/codex), [Google Antigravity](https://antigravity.google), and any agent that reads the [Agent Skills](https://agentskills.io) `SKILL.md` format.

## Skills

| Skill | What it does |
|---|---|
| `run` | Launch and drive this project's app to see a change working. Falls back to per-project-type patterns (CLI, server, TUI, Electron, browser, library) when no project run skill exists. |
| `verify` | Verify a change does what it claims by exercising it end-to-end at its user-facing surface and reporting PASS / FAIL / BLOCKED / SKIP with captured evidence. |
| `run-skill-generator` | Author (or refine) a per-project `run-<unit>` skill — the committed build/launch/drive recipe plus its driver script — so future agents skip the cold start. |

The three form a loop: `verify` uses a project run skill as its handle; when none exists, `run-skill-generator` creates one from what was learned; `run` consumes it next time.

## Why this plugin, when Claude Code bundles these?

Claude Code ships `run`, `verify`, and `run-skill-generator` built in. This plugin exists for the rest of your toolchain:

- **Codex CLI / Antigravity / other agents** get the same run-and-verify discipline via their own plugin/skill mechanisms.
- **Cross-agent skill discovery**: the skills probe both `.claude/skills/` and `.agents/skills/` conventions, so project run skills authored from any agent are found by every other.

In Claude Code the bundled versions take the `/run`, `/verify`, and `/run-skill-generator` names; this plugin's copies are namespaced as `/run-verify:run`, `/run-verify:verify`, and `/run-verify:run-skill-generator`.

## Install

### Claude Code

Via the [pleaseai marketplace](https://github.com/pleaseai/claude-code-plugins):

```
/plugin marketplace add pleaseai/claude-code-plugins
/plugin install run-verify@pleaseai
```

Or directly from this repository:

```
/plugin marketplace add pleaseai/run-verify-plugin
/plugin install run-verify@run-verify-plugin
```

### Codex CLI

The repository ships a `.codex-plugin/plugin.json` manifest — clone it into your Codex plugins location, or install individual skills with [skills.sh](https://skills.sh):

```bash
bunx skills add pleaseai/run-verify-plugin --skill verify
```

### Google Antigravity

```bash
git clone https://github.com/pleaseai/run-verify-plugin
mkdir -p ~/.gemini/antigravity/plugins
cp -R run-verify-plugin ~/.gemini/antigravity/plugins/run-verify
```

Or install individual skills:

```bash
mkdir -p ~/.gemini/antigravity/skills
cp -R run-verify-plugin/skills/verify ~/.gemini/antigravity/skills/
```

## Attribution

The skill content is adapted from the skills bundled with [Claude Code](https://claude.com/claude-code) by Anthropic, with cross-agent generalizations (skill-directory conventions, harness-neutral tool references).

## License

MIT
