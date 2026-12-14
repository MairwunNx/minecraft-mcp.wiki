# Architecture

minecraft-mcp sits between an MCP client and WorldAPI. The client talks MCP over stdio or Streamable HTTP, and minecraft-mcp turns each tool call into a WorldAPI REST call and listens to WorldAPI's WebSocket for live events.

## Code map

| Path | What it does |
|---|---|
| `src/index.ts` | Flags and start-up, then stdio, or HTTP through `src/http.ts`. |
| `src/http.ts` | `serveHttp`: Streamable HTTP at `/mcp`, one MCP server per session. It checks the bearer token in constant time, or without one `Host` and `Origin` against DNS rebinding, and closes sessions idle for 30 minutes. |
| `src/config.ts` | Reads the environment and blanks the token out of any text. |
| `src/local.ts` | Finds the singleplayer world open now from its discovery file, which must name an address on this machine. |
| `src/server.ts` | Builds the MCP server: tools, resources, prompts, and the instructions the agent reads first. |
| `src/tool.ts` | Registers a tool with the permission it needs and its MCP annotations. `untrusted` tools fence game text as data. |
| `src/tools/` | One file per group: server, worlds, blocks, entities, players, items, stats, files, scripts, extensions, webhooks. `common.ts` holds the shared inputs, such as `segment`, which refuses `.` and `..`, and the helpers that run several steps and report each. |
| `src/download.ts` | `read_file`'s `saveTo`: where on this machine a download may go, the stream from `/files/download` to disk with its sha256, and unpacking a zip without letting an entry out of its folder. |
| `src/upload.ts` | `manage_files`' uploads: a local file found under the same rules as `saveTo`, hashed, and streamed to `/files/upload`, or a link handed to `/files/fetch`. |
| `src/guides.ts` | Longer how-tos that a tool option or a resource hands out on request, so they don't weigh on every session's schema. |
| `src/scopes.ts` | WorldAPI's permissions. It asks the WebSocket hello which ones the token has, and `Permissions` keeps asking while the server runs. |
| `src/setup.ts` | `setup_help`'s diagnosis. |
| `src/events.ts` | The live event feed behind the events and console resources. |
| `src/resources.ts`, `src/prompts.ts` | MCP resources, fenced as game data where they hold game text, and prompts. |
| `src/client.ts` | The typed WorldAPI client, its errors, and its timeout: 30 seconds of silence either way, 6 minutes for an upload or a download by link. |
| `src/version.ts` | This package's version and `MIN_WORLDAPI`, the oldest WorldAPI it supports. |
| `src/generated/worldapi.ts` | Types generated from `openapi/worldapi.json`. Never edit by hand. |
| `manifest.json` | The Claude Desktop bundle's manifest. |
| `server.json` | The MCP Registry entry. |

## Start-up

1. `configFromEnv` reads and checks the environment.
2. `discoverScopes` opens WorldAPI's WebSocket, sends the token in the first message, and reads the permissions from the answer. If that fails, it assumes what anonymous clients get.
3. `checkWorldApi` warns when WorldAPI is older than `MIN_WORLDAPI`.
4. `buildServer` registers each tool whose permission the token has. In read-only mode it skips every tool whose effect isn't `read`.
5. `Permissions` reads the permissions again every 5 minutes, after an `invalid_token`, `token_required`, or `missing_scope` answer, and when another singleplayer world opens. Each session then turns its tools on or off, and the client gets `tools/list_changed`.

## A tool

Each tool declares:

- `scope`: the permission WorldAPI's endpoint checks, as `openapi.json` states it. It can be one permission, `{ all: [...] }`, or `{ any: [...] }`.
- `effect`: `read`, `write` (changes something, but neither destroys nor can be repeated safely), `idempotent`, or `destructive`. It sets the MCP hints `readOnlyHint`, `destructiveHint`, and `idempotentHint`.
- `untrusted`: set when the result can hold text players wrote. The result, and an error, then sits in a `<game-data>` fence.

Every result passes through the token redaction, and errors carry WorldAPI's error code.

Next: [Development](Development).
