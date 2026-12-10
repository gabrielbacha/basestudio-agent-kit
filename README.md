# BaseStudio for AI agents

[BaseStudio](https://basestudio.dev/?utm_source=github&utm_medium=referral&utm_campaign=github_basestudio&utm_content=agent_kit_readme) is a database editor for Obsidian Bases. This repository gives AI agents a
supported way to use it:

- **An MCP server.** The BaseStudio app serves it with `basestudio mcp`. Agents can list views and properties, query
  a view, and change, create, trash and restore records. Every change checks the note's revision and joins the undo
  history the app shares, so the app's Undo reverses it.
- **An Agent Skill** (`skills/basestudio/SKILL.md`). It teaches an agent to use BaseStudio through MCP or the
  `basestudio` command line.

Both need the BaseStudio desktop app for macOS or Linux, with its command line installed (**BaseStudio → Install Command Line
Tool…**).

## Install

The skill, for Claude Code, Codex, Cursor and other agents:

```bash
npx skills add gabrielbacha/basestudio-agent-kit
```

The MCP server, in Claude Code:

```bash
claude mcp add --scope user basestudio -- basestudio mcp
```

In Codex:

```bash
codex mcp add basestudio -- basestudio mcp
```

In Claude Desktop, open `basestudio.mcpb` from the latest release.

Documentation: [basestudio.dev/docs/reference/mcp](https://basestudio.dev/docs/reference/mcp/?utm_source=github&utm_medium=referral&utm_campaign=github_basestudio&utm_content=agent_kit_readme).
