# Tokens and permissions

The WorldAPI token is the limit: the agent sees only the tools the token's permissions allow. Give it the narrowest group that does the job. A smaller token also means a shorter tool list and faster answers.

minecraft-mcp reads the token's permissions again while it runs: every 5 minutes, after WorldAPI answers that the token is invalid or lacks a permission, and when you open another singleplayer world. When they change, tools appear or disappear on their own, so a token you changed in WorldAPI's panel needs no restart.

## Make a token

WorldAPI 4.3 makes a token for an AI agent together with its setup, ready to paste into Claude Code, Claude Desktop, Codex, Cursor, or OpenCode:

- **In the game**: as an operator, run `/worldapi mcp <name> [group]`, such as `/worldapi mcp agent viewer`. Press the button for your client in the chat to copy its setup.
- **In the panel**: open WorldAPI's admin panel (`/worldapi admin` in the game), then Tokens → New token → AI agent (MCP).

Each setup comes in two kinds: for every project on your machine, or for one project only. A project-only setup goes where that client keeps it: `claude mcp add --scope local` for Claude Code, `.codex/config.toml` in a trusted project for Codex, `.cursor/mcp.json` for Cursor, and `opencode.json` for OpenCode.

A plain token works too: run `/worldapi token create agent`, click the groups you want in the chat, and put the token into `WORLDAPI_TOKEN`.

## Pick a group

| You want | Group | The agent can |
|---|---|---|
| Chat about the server, help new players, explore the API | `viewer` | Look: players, worlds, chests, stats, events, chat. 19 tools, none of them change anything. |
| Moderate | `moderator` | Also read the logs, look up commands, kick, ban, whitelist, teleport, give items, and call plugins' actions. 32 tools. |
| Run the server | `admin` | Everything but files, Java, and the shell: the world, the console, restarts, tokens, webhooks. 45 tools. |
| Edit configs | `owner` | Also change files, run Java, and run shell commands: all 52 tools. Treat it like SSH access, and give it only for that session. |

For a public bot, a token without `players:private` hides coordinates, inventories, and chests.

## Permissions in each group

| Group | Permissions |
|---|---|
| `viewer` | `server:read`, `players:read`, `players:private`, `events:read`, `chat:read` |
| `moderator` | `viewer`, plus `logs:read`, `commands:read`, `players:write`, `players:moderate` |
| `admin` | Everything but `files:write`, `code`, and `host:execute` |
| `owner` | Everything |

All permissions: `server:read`, `players:read`, `players:private`, `events:read`, `chat:read`, `logs:read`, `system:read`, `world:write`, `players:write`, `players:moderate`, `server:console`, `commands:read`, `server:control`, `files:read`, `files:write`, `tokens:manage`, `webhooks:manage`, `code`, `host:execute`.

`commands:read` (WorldAPI 4.1) reads the command catalog for `search_commands`, and a token with `server:console` reads it too. `webhooks:manage` (WorldAPI 4.3) connects the server to Discord, Slack, Telegram, Teams, or Google Chat through `list_webhooks` and `manage_webhook`. WorldAPI 4.3 gives `webhooks:manage` to unchanged `admin` and `owner` groups on its own. A server that changed its groups adds these where it wants them.

`host:execute` (WorldAPI 4.8) runs code on the host: shell commands through `run_shell` (WorldAPI 4.9.0), and writing, moving, or deleting jars and other programs on top of `files:write`. Only `owner` has it, and WorldAPI 4.8 adds it to an unchanged `owner` group on its own. Shell commands also need `shell.enabled: true` in WorldAPI's `config.yml`, which only someone on the host can turn on. Give it as you would SSH access.

Without a token, the agent gets what WorldAPI's config lets anonymous visitors read: at most `server:read`, `players:read`, and `events:read`.

Next: [Tools](Tools).
