# Troubleshooting

## Ask the agent first

Ask “why doesn't it work?” or “run setup_help”. The `setup_help` tool is always there, even without a token, and errors about the setup point the agent to it. It answers with a state and the steps to fix it:

| State | What it means |
|---|---|
| `ready` | WorldAPI answers and the token works. The answer still lists what the token can't do, and whether read-only mode is on. |
| `no_world` | No `WORLDAPI_URL`, and no singleplayer world with the WorldAPI mod is open. Open one, or set the server's address. |
| `unreachable` | Nothing answers at `WORLDAPI_URL`: the server is down, WorldAPI didn't load, the port is closed, or the address is wrong. The answer links WorldAPI's downloads in case it isn't installed. |
| `not_worldapi` | Something answers, but not WorldAPI. The address must end with `/api/v1`, after any proxy prefix. |
| `no_token` | No `WORLDAPI_TOKEN`, so the agent sees only what visitors may. Make a token: see [Tokens and permissions](Tokens-and-permissions). |
| `token_rejected` | WorldAPI refused the token: revoked, expired, mistyped, or from another server. Make a new one. |
| `outdated` | WorldAPI is older than 4.9.0. The answer links the jar for its platform: put it in place of the old one and restart. |

## Read the log

minecraft-mcp writes its log to stderr. Claude Desktop shows it in its MCP logs, Claude Code under `/mcp`, and a terminal right under the command. Start there.

## The server doesn't start

- **“WORLDAPI_URL isn't a URL”** or **“must use http or https”**: check the address. It looks like `http://localhost:8110/api/v1`.
- **“Set MCP_HTTP_TOKEN to listen on …”**: with `--http`, any `--host` beyond `127.0.0.1`, `::1`, or `localhost` needs `MCP_HTTP_TOKEN`.
- **`npx` not found**: install Node.js 22 or newer, then restart the client. Claude Desktop's bundle doesn't need it.

## “No Minecraft world with WorldAPI is open”

Without `WORLDAPI_URL`, minecraft-mcp looks for a singleplayer world with the WorldAPI mod. Open a world in the game, and the next call reaches it. For a server, set `WORLDAPI_URL`. See [Singleplayer](Singleplayer).

## The agent has fewer tools than expected

1. Read the start line in the log: `WorldAPI <version> on <platform> at <url>; permissions: …`. It lists what the token got.
2. **“Couldn't read the token's permissions over the WebSocket”**: minecraft-mcp couldn't reach `<url>/ws`, or WorldAPI refused the token. It then assumes what anonymous clients get. Check that your proxy forwards WebSockets and that the token is right.
3. **“read-only”** at the end of the start line: `WORLDAPI_READ_ONLY` is on, so every tool that changes something is hidden.
4. **“Permissions changed: …”** later in the log: minecraft-mcp noticed a changed token and updated the tools. It asks again every 5 minutes and after an error about the token, so a new token needs no restart. If your client still shows the old list, start a new chat.
5. Otherwise the token lacks the permission. [Tools](Tools) names the permission each tool needs. [Tokens and permissions](Tokens-and-permissions) says how to make a bigger token.

## Many tools fail

**“WorldAPI x.y.z is older than 4.9.0”**: update WorldAPI on the server. minecraft-mcp follows WorldAPI 4.9's endpoints. An older one answers a newer endpoint with `not_found` and a newer field with `invalid_body`, and the agent then hears that WorldAPI may be out of date and calls `setup_help`.

## A tool returns an error

Errors carry WorldAPI's own code, such as `player_offline: …`, or `http_<status>` when WorldAPI sent none. Most player tools need the player online. An error about the connection or the token ends with a hint to call `setup_help`, which says what to fix. File and shell errors end with what to do next: `binary_file` (no lines to read), `invalid_syntax` (fix the line it names, nothing was written), `file_exists`, `too_large`, `in_use` (the running server holds the path), and `shell_disabled`.

## Shell commands and jars

Shell commands, and adding, replacing, or deleting jars and other programs, need the `host:execute` permission, which only the `owner` group has. Shell commands also need `shell.enabled: true` in WorldAPI's `config.yml` on the host (`plugins/WorldAPI/config.yml` on Paper, `config/worldapi/config.yml` on Fabric and NeoForge), then `/worldapi reload`. Only someone on the host can turn it on. `setup_help` says which of the two is missing. Singleplayer worlds have no shell.

- **`timeout`**: WorldAPI didn't answer within 30 seconds. The server may be busy, frozen, or saving a large world. Try again, and check its TPS with `get_server_status`.
- **Part of a call failed**: a tool with several steps answers what ran, what failed and why, and what didn't run. Fix the failed step and repeat only that and what didn't run.

## HTTP clients get 404 or 401

- **404 with “Session not found”**: the server restarted, or the session sat idle for 30 minutes and closed. Most clients start a new session on their own. Otherwise reconnect.
- **404 on another path**: only `/mcp` answers.
- **401**: with `MCP_HTTP_TOKEN` set, clients must send `Authorization: Bearer <token>` with exactly that token.

## A config change didn't stick

The server reads most configs only at start, so restart it or reload the plugin. If your server copies its configs from a repository or a Docker image on every start, change them there instead.

## Java tools are missing

They need the `code` permission and WorldAPI's scripts turned on in its config. `admin` doesn't include `code`: only `owner` does.

Still stuck? [Open an issue](https://github.com/MairwunNx/minecraft-mcp/issues) with the start line from the log. Leave the token out.
