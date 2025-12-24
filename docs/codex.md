# Codex (OpenAI) Notes

This repo includes `AGENTS.md` at the project root so Codex CLI automatically gets the important workflow/architecture guidance when operating in this codebase.

## Optional: Install the Repo Skill into Codex

The repository ships a reference skill under `.claude/skills/moon-dev-trading-agents/` (architecture + workflows). You can also use it with Codex by copying it into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R .claude/skills/moon-dev-trading-agents ~/.codex/skills/
```

Restart Codex after installing new skills so it re-discovers them.
