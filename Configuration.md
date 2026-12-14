# Configuration

minecraft-mcp reads its settings from environment variables. Your client passes them in its `env` block. Claude Desktop fills them from the extension's settings.

## Environment variables

| Variable | Required | What it does |
|---|---|---|
| `WORLDAPI_URL` | For a server | WorldAPI's address including `/api/v1`, such as `http://localhost:8110/api/v1`. It must use `http` or `https`. Without it, minecraft-mcp looks for the singleplayer world open on this computer ([Singleplayer](Singleplayer)). |
| `WORLDAPI_TOKEN` | No | A WorldAPI token. Its permissions decide which tools the agent gets. Without one, the agent sees what WorldAPI lets visitors read. In singleplayer (no `WORLDAPI_URL`) minecraft-mcp neither uses nor sends it: the world brings its own. |
| `WORLDAPI_LOCAL_DIR` | No | Where singleplayer worlds announce themselves, `~/.worldapi/local` by default. |
| `WORLDAPI_PLAYER` | No | Your player name. “I”, “me”, and “my” mean this player, and tools that take a player use it when the agent leaves one out. |
| `WORLDAPI_READ_ONLY` | No | `1`, `true`, or `yes` hides every tool that changes anything, whatever the token allows. |
| `MCP_HTTP_TOKEN` | With `--http` beyond loopback | The token HTTP clients must send as `Authorization: Bearer <token>`. Another scheme, or none, gets 401. |
| `MCP_FILES_DIR` | For local files over `--http` | The folder on the machine minecraft-mcp runs on that `read_file`'s `saveTo` downloads into and `manage_files`' `localPath` uploads from. A relative path starts there, and a path outside it is refused, links included. Over `--http`, both are off without it. On stdio, they reach anywhere you can, relative to the working folder, unless you set it. |

## Command-line flags

| Flag | Default | What it does |
|---|---|---|
| `--http` | off | Serve Streamable HTTP at `/mcp` instead of stdio. |
| `--host` | `127.0.0.1` | Address to listen on with `--http`. Anything but `127.0.0.1`, `::1`, or `localhost` needs `MCP_HTTP_TOKEN`. |
| `--port` | `3333` | Port to listen on with `--http`. |
| `--version` | | Print the version. |
| `--help` | | Print the usage. |

## What happens at start

1. minecraft-mcp asks WorldAPI's WebSocket which permissions the token has.
2. It registers only the tools those permissions allow, and only read tools in read-only mode.
3. It checks WorldAPI's version and warns when it's older than 4.9.0, and reads where WorldAPI runs: on Fabric and NeoForge the Java script tools stay out, and the agent learns the mods' world names.
4. It tells the agent which jobs the token can't do, so the agent says so instead of hunting for a missing tool, and that WorldAPI is out of date when it is.

Without `WORLDAPI_URL` and with no world open yet, it starts with the tools of a singleplayer world's own token and waits for the game.

## While it runs

- **Permissions follow the token.** minecraft-mcp asks again every 5 minutes, after WorldAPI answers that the token is invalid or lacks a permission, and when another singleplayer world opens. Tools then appear or disappear, and the client hears of it, so a changed token needs no restart. While WorldAPI is out of reach, the tools stay as they were.
- **Calls time out.** A WorldAPI call gives up when 30 seconds pass without a byte from the server, with the code `timeout`, so a frozen server doesn't hang the agent. A download runs as long as its bytes keep coming.
- **HTTP sessions close when idle.** Over `--http`, a session with no request for 30 minutes closes. A request with a session id the server doesn't know gets 404, and the client starts a new session.

Everything it logs goes to stderr, with the token blanked out.

Next: [Tokens and permissions](Tokens-and-permissions).
