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

The plugin runs no code and declares no server: the skill is text
instructions. Following them, the assistant sends data to one service outside
the plugin: **your own Octadash panel**, through the Octadash MCP server you
connected yourself at its address (`https://YOUR_PANEL/api/mcp`).

| What is sent | Where it goes | Why |
| --- | --- | --- |
| Product name, the names of its apps and their stack (for example "web, Next.js") | Your Octadash panel | Create the product and one source per app |
| Public addresses of your sites, health endpoints and scheduled jobs | Your Octadash panel | Create the uptime monitors and check each address once |
| The name of the event that marks a signup, prices you type for usage costs | Your Octadash panel | Settings you ask the assistant to make |
| Read requests (sources, install code, first data received) | Your Octadash panel | Show the install code and confirm data arrived |

- Octadash asks you to sign in and approve the connection and what it may
  read, write or delete. No token is stored in the plugin or in your
  repository; keys stay in your environment variables.
- Your source code is read by the assistant on your machine and is not sent
  to Octadash. No personal data of your users is sent; the installed code
  never puts personal data in events.
- Nothing goes to the Octadash project, to octadash.com or to any third party.
  Your panel keeps the data for as long as you set in its settings.

## Support

Open an issue at
[github.com/octadash/skills/issues](https://github.com/octadash/skills/issues)
or write to hello@octadash.com.

## Privacy

[docs.octadash.com/privacy](https://docs.octadash.com/privacy)

## License

MIT
