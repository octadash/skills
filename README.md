# Octadash skills

[Agent Skills](https://agentskills.io) for [Octadash](https://octadash.com),
the self-hosted panel for uptime, traffic, errors, product usage, money, costs
and logs of every product.

| Skill | What it does |
| --- | --- |
| [`octadash-setup`](skills/octadash-setup/SKILL.md) | Reads your codebase, finds each app and its stack, creates the product and its sources through the Octadash MCP server, installs the code per app, migrates from PostHog, Sentry or Plausible, and checks the first data arrived. |

## Install

Claude Code, as the Octadash plugin (the skill and the MCP server together):

```sh
/plugin marketplace add octadash/skills
/plugin install octadash@octadash
```

When the plugin is turned on, Claude Code asks for your panel's MCP address,
for example `https://octadash.example.com/api/mcp` (change it later in
`/config`). Then run `/mcp` > `plugin:octadash:octadash` > Authenticate,
approve it in Octadash with the **Setup with AI** preset, and ask the assistant
to add Octadash to the project. If you added the server by hand before, remove
that copy (`claude mcp remove octadash`) so the tools do not show twice.

In the Claude apps (claude.ai, Desktop, Cowork) the plugin brings the skill;
add the server there as a custom connector with the same address (Customize >
Connectors > Add custom connector).

Codex, Cursor, GitHub Copilot, Gemini CLI and other assistants that read Agent
Skills get the skill alone:

```sh
npx skills add octadash/skills
```

and connect the server with its address
(`claude mcp add --transport http octadash https://YOUR_PANEL/api/mcp` in
Claude Code, or the app's own MCP settings). Full guide:
[docs.octadash.com/use/install-with-ai](https://docs.octadash.com/use/install-with-ai).

## What the plugin runs and sends

- It runs no code: the skill is text instructions and the plugin adds one MCP
  server entry, of type `http`.
- That entry connects only to the address you type when you turn the plugin
  on: your own Octadash panel. Octadash asks you to sign in and approve the
  connection and what it may read, write or delete; no token is stored in the
  plugin.
- Following the skill, the assistant reads your repository, calls the Octadash
  tools you approved (create the product, sources and monitors, read the
  install code) and edits your code to install it. It asks before installing
  and never sends personal data in events.
- Nothing goes to the Octadash project. Privacy:
  [docs.octadash.com/privacy](https://docs.octadash.com/privacy).

## License

MIT
