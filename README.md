# Kryd plugin

Deploy and run apps on [Kryd](https://kryd.eu), the European cloud platform, from your AI agent.

This plugin gives your agent two things:

- **The Kryd MCP server** at `https://mcp.kryd.eu/mcp`: projects, deploys, logs, databases, storage, the AI gateway and workflows.
- **The Kryd skill** (`skills/kryd/SKILL.md`): how Kryd works and the rules a first deploy depends on, such as listening on `$PORT`.

Connecting signs you in through your browser. You choose one Kryd account and whether the agent may only read or may also write (create projects, deploy, change settings). You can revoke the access at any time in the Kryd dashboard, under Instellingen → Toegang → Verbonden agents (Settings → Access → Connected agents).

## Install

**Claude Code**

```shell
/plugin marketplace add krydhq/kryd-agent-plugin
/plugin install kryd@kryd
```

Then run `/mcp`, choose `kryd`, and sign in.

**Codex**

```shell
codex mcp add kryd --url https://mcp.kryd.eu/mcp
codex mcp login kryd
```

**Any other MCP client** (claude.ai, ChatGPT, …): add a remote MCP server or custom connector with the URL `https://mcp.kryd.eu/mcp`.

## Documentation

- [Kryd docs](https://docs.kryd.eu)
- [Support](https://docs.kryd.eu/ondersteuning)
- [Privacy](https://kryd.eu/privacy) · [Terms](https://kryd.eu/terms)

The skill is generated from the Kryd CLI's agent rules, so it says the same as the `AGENTS.md` block that `kryd init` writes. Changes made to it here are overwritten on the next release.
