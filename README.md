# Octadash skills

[Agent Skills](https://agentskills.io) for [Octadash](https://octadash.com),
the self-hosted panel for uptime, traffic, errors, product usage, money, costs
and logs of every product.

| Skill | What it does |
| --- | --- |
| [`octadash-setup`](skills/octadash-setup/SKILL.md) | Reads your codebase, finds each app and its stack, creates the product and its sources through the Octadash MCP server, installs the code per app, migrates from PostHog, Sentry or Plausible, and checks the first data arrived. |

## Install

Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and other assistants
that read Agent Skills:

```sh
npx skills add octadash/skills
```

Claude Code, as a plugin:

```sh
/plugin marketplace add octadash/skills
/plugin install octadash@octadash
```

Then connect the Octadash MCP server with its address alone
(`claude mcp add --transport http octadash https://YOUR_PANEL/api/mcp`), run
`/mcp` > octadash > Authenticate, approve it in Octadash with the **Setup with
AI** preset, and ask the assistant to add Octadash to the project. Full guide:
[docs.octadash.com/use/install-with-ai](https://docs.octadash.com/use/install-with-ai).

## License

MIT
