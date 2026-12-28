# Skills

My agent skills and agents, shared by Claude Code, Codex, Cursor, and Gemini/Antigravity. Every skill is a plain `SKILL.md` directory; the format is common to all of them.

## Install

Clone the repo anywhere, then run:

```bash
./install
```

The installer symlinks:

- `skills/*` -> `~/.claude/skills/*`, `~/.codex/skills/*`, `~/.agents/skills/*`, `~/.cursor/skills/*`, `~/.gemini/config/skills/*`, `~/.gemini/antigravity/skills/*` (the last two are the Antigravity CLI's and IDE's global skill directories)
- `agents/*` -> `~/.claude/agents/*`, `~/.codex/agents/*`, `~/.cursor/agents/*`
- `antigravity/agents/*` -> `~/.gemini/config/agents/*` (the same agents in Antigravity's `agent.md` format)

It is safe to re-run. Existing symlinks are repointed, real files in the way are backed up with a `.bak.<timestamp>` suffix, and links left dangling by a removed skill are pruned. Skills that did not come from this repo are left alone.

Because the targets are symlinks, editing a skill here takes effect immediately; re-run `./install` only after adding or removing one.

## Sources

`skills/` holds plain copies. Nothing is fetched at install time; add or update a skill by editing the files here and committing. Sources worth knowing about when refreshing:

- `rigorous-mode`, `how`, `why`, `architect`, `arena`, `swarm`, `interrogate`, the `principle-*` set, and the rest of pstack: a harness-agnostic fork of the `pstack` plugin from cursor/plugins (entry point renamed from `poteto-mode`). Its two agents, `rigorous-agent` and `comment-sicko`, live in `agents/` (Claude Code, Codex, Cursor format) and `antigravity/agents/` (Antigravity's `agent.md` format).
- `grilling`, `writing-for-agents`, `wizard`, `research`, `resolving-merge-conflicts`: standalone skills kept from mattpocock/skills.
- `agent-browser`, `antigravity` (the `agy` CLI wrapper, replaces the old gemini-cli skill), `codex` (the same playbooks for the OpenAI Codex CLI, written fresh to replace gstack's), `cli-for-agents` (from cursor/plugins), `unslop-ui` (general visual and interaction de-slop skill adapted from Hewar's "How I unslop design" and synthesized with Emil Kowalski, Jakub Krehel, Leo Stehlik, Jaimin, Luckforest, Vercel Web Interface Guidelines, and Impeccable), `emil-design-eng` / `break-ui` / `mobile-native` (manual-only companion skills from `emilkowalski/skills`, MIT), the Stitch skills (`design-md`, `stitch-loop`), the Vercel skills (`ai-sdk`, `vercel-react-best-practices`, `web-design-guidelines`), and the ui.sh design skills.

## History

Split out of [ibdafna/.dotfiles](https://github.com/ibdafna/.dotfiles), where these lived under `.ai/`. The history of those paths was carried over.
