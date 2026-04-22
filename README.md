# physlibsearch — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that gives any Claude agent full knowledge of the [PhyslibSearch](https://physlibsearch.net) API — semantic search over [Physlib](https://physlib.io), a formal Lean 4 physics library.

Once installed, an agent can find theorems, definitions, and proofs by natural language description, fetch declarations by Lean name, and browse the module hierarchy — without any extra configuration.

## Install

```bash
mkdir -p ~/.claude/skills/physlibsearch && curl -fsSo ~/.claude/skills/physlibsearch/SKILL.md \
  https://raw.githubusercontent.com/Kernel-Science/physlibsearch-skill/main/SKILL.md
```

Then in any Claude Code session, invoke with `/physlibsearch` or just ask Claude to find a Lean theorem — it will load the skill automatically.

## What the skill covers

- All five API endpoints (`/search`, `/expand`, `/fetch`, `/modules`, `/modules/declarations`) with request/response shapes and curl examples
- Query writing tips (natural language beats Lean syntax)
- When to use HyDE query expansion (`/expand`) for technical queries
- How to interpret the `distance` field
- Rate limits and batching advice

## Use in a custom agent

Paste the raw contents of `SKILL.md` directly into your agent's system prompt or context window — no Claude Code required.

## Links

- **Live search**: [physlibsearch.net](https://physlibsearch.net)
- **API docs**: [physlibsearch.net/docs](https://physlibsearch.net/docs)
- **Source**: [github.com/Kernel-Science/physlibsearch](https://github.com/Kernel-Science/physlibsearch)
- **Physlib**: [physlib.io](https://physlib.io)
