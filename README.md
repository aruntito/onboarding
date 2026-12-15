# onboarding

An Agent Skill: Design onboarding that gets users to first value fast. Use when activation is low, signup drop-off is high, or first-run experience feels like a form.

Part of the 99-skill locked one-stop kit at aruntito/skills, built around the mistakes everyone makes with AI.

## Install: per AI, not one global process

The skill content is the same everywhere. Installation is not: each AI has its own skills folder, upload flow or invocation style. Follow the route for your AI in [PORTABILITY.md](PORTABILITY.md): Muse, OpenAI Dots, Grok Bot and Grok Build, Claude Code, Claude apps, ChatGPT, Codex, Cursor, GitHub Copilot / VS Code, Gemini CLI, messaging-platform bots, other Agent Skills agents, and a paste-in fallback for any AI without skills support.

For agents supported by the `npx skills` CLI, install this dedicated repo with your agent's flag, for example:

```bash
npx skills add aruntito/onboarding -a claude-code
npx skills add aruntito/onboarding -a codex
npx skills add aruntito/onboarding -a cursor
```

Plain Markdown with YAML frontmatter, no dependencies.

## Complete kit

This skill is part of [aruntito/skills](https://github.com/aruntito/skills), the complete kit and source of truth: foundation skills that help beginners avoid common AI mistakes and work like advanced operators, plus operator skills for releases, web accounts and inbox batches. This dedicated repo mirrors the same `SKILL.md` and references.

## License

MIT. See [LICENSE](LICENSE).

Design onboarding that gets users to first value fast. Use when activation is low, signup drop-off is high, or first-run experience feels like a form. Covers: time to first value measured and minimised ruthlessly; ask only data needed for that value; defer the rest; show progress, allow skip, never trap in tours nobody reads. For founders, builders, creators and teams using Muse, ChatGPT, Codex, Cursor, Grok Bot or any AI agent who want the result done right first time, without the common mistakes, rework, lost trust or wasted money.
