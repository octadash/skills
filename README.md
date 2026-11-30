# Octadash skills

[Agent Skills](https://agentskills.io) for [Octadash](https://octadash.com),
the self-hosted panel for uptime, traffic, errors, product usage, money, costs
and logs of every product.

| Skill | What it does |
| --- | --- |
| [`octadash-setup`](skills/octadash-setup/SKILL.md) | Reads your codebase, finds each app and its stack, creates the product and its sources through the Octadash MCP server, installs the code per app, migrates from PostHog, Sentry or Plausible, and checks the first data arrived. |

## Install

Claude Code, as the Octadash plugin:

```sh
/plugin marketplace add octadash/skills
/plugin install octadash@octadash
```

Codex, Cursor, GitHub Copilot, Gemini CLI and other assistants that read Agent
Skills:

```sh
npx skills add octadash/skills
```

In the Claude apps (claude.ai, Desktop, Cowork), install the Octadash plugin
from the directory.

Then connect your panel's MCP server with its address alone. In Claude Code:

```sh
claude mcp add --transport http octadash https://YOUR_PANEL/api/mcp
```

then `/mcp` > octadash > Authenticate. In the Claude apps: Customize >
Connectors > Add custom connector, with the same address. Approve it in
Octadash with the **Setup with AI** preset, and ask the assistant to add
Octadash to the project. Full guide:
[docs.octadash.com/use/install-with-ai](https://docs.octadash.com/use/install-with-ai).

## What the plugin runs and sends

- It runs no code and declares no server: the skill is text instructions.
- Following the skill, the assistant uses the Octadash MCP server you
  connected yourself, which is your own panel. Octadash asks you to sign in and
  approve the connection and what it may read, write or delete; no token is
  stored in the plugin.
- The assistant reads your repository, calls the Octadash tools you approved
  (create the product, sources and monitors, read the install code) and edits
  your code to install it. It asks before installing and never sends personal
  data in events.
- Nothing goes to the Octadash project.

## Privacy

[docs.octadash.com/privacy](https://docs.octadash.com/privacy)

## License

MIT
