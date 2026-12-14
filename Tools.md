# Tools

minecraft-mcp has 52 tools. Related actions share one tool, and most take several targets at once (blocks, players, commands, statistics), so the agent picks fast, makes fewer calls, and spends fewer tokens. Each tool needs a WorldAPI permission, and the agent sees only the tools its token has (see [Tokens and permissions](Tokens-and-permissions)). In read-only mode, only the tools that look stay.

One tool is always there, even without a token: `setup_help` checks the connection and says what to fix. See [Troubleshooting](Troubleshooting).

Each tool also tells the client whether it only reads, can be repeated safely, or destroys something, so clients like Claude Code can ask you first.

A tool with several targets or steps answers each one on its own. When a step fails, the answer says what ran, what failed and why, and what didn't run, so the agent never repeats a step that worked.

## Look (18 tools)

Permissions `server:read`, `players:read`, `events:read`, and `chat:read`. Coordinates, inventories, chests, and death places also need `players:private`.

| Tool | What it does |
|---|---|
| `get_server_status` | Version, players, uptime, TPS, memory, data packs. `include` adds `performance` (tick percentiles, CPU, load per world, the JVM) and `host` (CPU, RAM, swap, disk, and container limits, which need `system:read`), `restart`, a pending restart or stop, and `startup`, how the server last loaded: the time, plugins that didn't enable, and warnings and errors by plugin, with the run before to compare. `bootId` changes with each start, and `phase` says whether the server is starting, running, or stopping. |
| `list_plugins` | Plugins with their folders and config files. |
| `get_events` | Recorded events: joins, deaths, advancements, and more. `player.chat` is the chat history (needs `chat:read`), with local lines and who heard them. `player.whisper` holds private messages (needs `logs:read`, and `events.whispers: true` in WorldAPI's config). `words` finds events holding any of some words, or all with `match`, in any language, ignoring accents, and needs `players:private`, as `text` does. `around` reads 5 minutes either side of a moment, the talk around a line. With `player.whisper` in `types`, `player` also finds the private messages sent to that player. Words and private messages need WorldAPI 4.7.0. |
| `wait_for_event` | Waits for a live event, such as a player joining: 50 seconds by default, up to 300 if your client allows it. With `logs:read`, console lines too. Cancelling the call stops the wait. |
| `get_world` | Every world, or one: time, weather, difficulty, its spawn, the border, game rules. `include` adds rule types and defaults, size on disk, and the server's respawn point. |
| `locate` | The nearest blocks, biomes, or structures, around a point or a player. |
| `get_block` | Up to 16 spots at once: type, state, biome, light, a container's slots, a sign's text. Without `y`, the surface of the column. With `area`, every block in a box: the states with counts, and a map per height for small boxes, so the agent sees a build or a farm before changing it. `spawns` adds where monsters could spawn there. |
| `list_chunks` | Loaded chunks, sorted by load, or what one chunk holds. |
| `find_containers` | Chests and barrels nearby, and which of them hold an item. |
| `get_entity_summary` | Entity counts by type and the busiest chunks first. |
| `list_entities` | Mobs and items one by one, or one entity in detail with villager trades, leashes, and spawn reasons. |
| `list_players` | Everyone who ever played, or who's on now with their state. |
| `get_player` | One player or up to 10. `include` adds the inventory, ender chest, effects, deaths, sessions, statistics, advancements, and `target`, what the player looks at, and `statistics`, `advancements`, and `permission` read them in full. |
| `get_leaderboard` | Up to 5 rankings by any statistic at once. Without one, the presets and server totals. |
| `get_recipes` | How to craft anything. |
| `search_registry` | Exact ids by words: items, blocks, entities, effects, enchantments, biomes, structures, sounds, and more, mods' and data packs' included. |
| `list_extensions`, `read_extension` | Data other plugins share through WorldAPI: each resource with its parameters and the shape of its answer, and each action with the permission and body it needs. Their events come through `get_events` and `wait_for_event` too. |

## Logs, commands, and configs (4 tools)

| Tool | Permission | What it does |
|---|---|---|
| `get_server_log` | `logs:read` | The console since WorldAPI started, by level and text. |
| `search_commands` | `commands:read` or `server:console` | The server's commands with their aliases, the plugin that owns each, its description, and its usage. Searches several words at once, or lists one plugin's. |
| `list_files`, `read_file` | `files:read`, or `logs:read` under `logs/` | `list_files` answers in text, a line per file with its size, date, and whether `edit_file` can write it. `depth` opens subfolders up to 5 levels, and a folder of more than 50 entries shows as one line: its files, size, and common extensions. `pattern` keeps files matching a glob, and `cursor` reads the next page. `grep`, or `**` in `pattern`, searches the whole tree and answers like `rg -n`. `configs` lists the server's and plugins' config files, and `guide` answers with the steps for changing a setting and for installing a plugin from Modrinth. `read_file` gives a file as numbered lines: a page at a time, from the end, or with grep and context. Gzipped logs and the game's NBT files read too, and a binary file answers in one line with its size. `saveTo` downloads to the agent's machine instead: one file as it is, a folder or several `paths` as a zip, only the files matching `pattern`, and with `extract` unpacked into a folder. The answer holds only the local path, the size, the number of files, and the sha256, so even a world costs the agent one line. A local file is replaced only with `overwrite`, and over HTTP `saveTo` writes only inside `MCP_FILES_DIR` ([Configuration](Configuration)). |

## World (8 tools, `world:write`)

| Tool | What it does |
|---|---|
| `set_world` | Time, weather, difficulty, PvP, game rules, the world border, the world's own spawn, the server's respawn point, and up to 64 force-loaded `chunks`, so farms run with nobody near, in one call. |
| `set_blocks` | Up to 64 single blocks, or a box of them. A box answers its change id for `undo_change`. |
| `undo_change` | Lists the changes made through WorldAPI (blocks and containers, by the agent, the panel, or another token) and takes one back. Players' own changes aren't kept, and the list empties when the server stops. |
| `edit_items` | Gives, sets, takes, or clears items in a chest (or, with `players:write`, a player's inventory and ender chest). |
| `spawn_entity`, `update_entity`, `remove_entity` | Spawns, changes, and removes entities: one, or many by type and area. |
| `world_effect` | Lightning, explosions, sounds, particles. |

## Players (5 tools, `players:write`)

Most of them need the player online. `edit_items` works on players too.

| Tool | What it does |
|---|---|
| `teleport_player` | Moves one player, or up to 50 with `players`, to coordinates, another player, or a world's spawn. |
| `set_player_property` | Game mode, health, food, experience, flight, speed, display name, and more. |
| `send_message` | A chat message, title, or action bar text to some players (with a sound, if you like) or to everyone. |
| `set_effects` | Adds or removes potion effects. |
| `set_advancement` | Grants or revokes advancements. |

## Moderation (2 tools, `players:moderate`)

| Tool | What it does |
|---|---|
| `get_access` | The whitelist, operators, and bans. |
| `manage_access` | The whitelist, operators, bans and pardons of players and IPs, and kicks, in one call. Operators need `server:console` too. |

## Server (4 tools)

| Tool | Permission | What it does |
|---|---|---|
| `run_command` | `server:console` | Runs up to 16 console commands in order and returns each one's output. The console may run anything, so this changes the world like an operator would. Every command lands in the audit log. |
| `save_worlds` | `server:control` | Saves every world. |
| `restart_server` | `server:control` | Restarts or stops with a countdown and warnings, or cancels one. `get_server_status` with `include: ["restart"]` shows a pending one. `wait` (up to 50 seconds, needs `server:read`) waits for the new server and answers how it loaded: the time, plugins that didn't enable, and errors by plugin. A countdown and the load often take longer, so the answer says where the restart stands (countdown, stopping, down, starting), and `action: "wait"` keeps waiting without scheduling anything. The tool sends progress while it waits. WebSockets and `wait_for_event` break with the restart, so the agent waits here. |
| `list_tokens` | `tokens:manage` | WorldAPI's tokens with its groups, or with `audit`, what each token changed. |

## Plugins' actions (1 tool)

| Tool | Permission | What it does |
|---|---|---|
| `call_extension` | Any of `world:write`, `players:write`, `players:moderate`, `server:control`, or `server:console` | Does what a plugin offers through WorldAPI, like spawning a boss or ending a player's AFK. `list_extensions` names each action with the permission it needs, and WorldAPI checks it. Needs WorldAPI 4.6.0. |

## Webhooks (2 tools, `webhooks:manage`)

| Tool | What it does |
|---|---|
| `list_webhooks` | The server's webhooks, and with `options` the services, languages, events, and message keys to pick from, and a `guide` to getting each service's URL or bot token. |
| `manage_webhook` | Connects Discord, Slack, Telegram, Microsoft Teams, Google Chat, or a JSON URL: pick events, a language, and your own wording, then test, pause, or delete. For Telegram, write /start to your bot, and the agent finds the chat. |

## Setup (1 tool, no permission)

| Tool | What it does |
|---|---|
| `setup_help` | Checks the connection and says what to fix: no singleplayer world open, WorldAPI out of reach or not there, a wrong address, a missing, rejected, or too weak token, `host:execute` and `shell.enabled` for shell commands and jars, an outdated WorldAPI, or read-only mode. Errors that mean a setup problem point the agent to it. |

## Files (2 tools, `files:write`)

| Tool | What it does |
|---|---|
| `edit_file` | Replaces exact text, sets keys by dotted path in YAML, `.properties`, or JSON (comments kept), or writes a whole text file of any name, with `createFolders` for a new folder. `dryRun` shows the change and writes nothing: the agent shows you that diff and writes after your yes. The answer is text: a header like `plugins/LuckPerms/config.yml: +1 −1, sha256 …`, the diff as it is, and an `Apply:` line, the command to run through `run_command` (`lp reload`) or a restart through `restart_server`. No line means the server already uses the change. |
| `manage_files` | Moves, renames, copies, and deletes files and folders, makes folders, and uploads files, up to 50 steps in order. A rename is a move in the same folder, and `mkdir` makes every folder on the way. `upload` puts a file on the server from a link, which the server downloads itself, such as a plugin's jar from Modrinth, or from a file on the agent's machine, streamed straight from the disk. `extract` unpacks a zip into a folder, such as a data pack. A file in the way stays unless `overwrite`. The steps stop at the first failure, and the answer is a line per step, what failed and what didn't run, and the `Apply:` line, such as a restart for a new jar. The agent asks you before it deletes, replaces, or installs a jar. |

Each write can pass the sha256 that `read_file` shows, so it fails if someone changed the file meanwhile. WorldAPI parses YAML, JSON, HOCON, TOML, and `.properties` before writing: a config that wouldn't parse stays off the disk, and the error shows the numbered lines with a caret under the spot. `force` writes it anyway, only when you ask. An `oldText` that misses shows the closest lines, numbered, and what differs, such as the indentation. The diff and these lines come fenced as game data, since they quote the file.

`manage_files` keeps what WorldAPI keeps: a deleted or replaced text file goes to WorldAPI's backups, a folder or a binary goes for good, and the answer says which. Jars and other programs need `host:execute`. The server folder, a loaded world, and `plugins/`, `mods/`, `config/`, or `libraries/` as a whole can't be deleted or moved while the server runs. A link must be http or https on the internet: WorldAPI refuses this machine and private networks unless its owner allows them, and checks `sha256` when the agent gives one. A local file is read only inside `MCP_FILES_DIR` over `--http` ([Configuration](Configuration)), and WorldAPI checks its sha256 on arrival.

## Shell (1 tool, `host:execute`)

Only on a dedicated server, and only once someone on the host sets `shell.enabled: true` in WorldAPI's `config.yml`. A singleplayer world has no shell. Needs WorldAPI 4.9.0.

| Tool | What it does |
|---|---|
| `run_shell` | Runs a command in the server folder with the host's shell, `/bin/sh` or `cmd.exe` on Windows, as the user the server runs as: check the disk, unpack an archive, run the server's scripts. The answer starts with a line like `exit 0, 1.2 s, /bin/sh`, then the output as it came, stdout and stderr together. Output over 64 KiB keeps its first and last 32 KiB, and the first line says so. A command can't ask anything: stdin is closed. |

The agent reaches for `run_shell` last: files go through the file tools, the game through `run_command`. It asks you before a command that changes or deletes something. With the shell off, the tool says how to turn it on before the command goes anywhere.

`timeoutSeconds` is 50 by default, because clients built on the MCP SDK give up on a call after 60 seconds. Up to 600 works when your client asks for progress: the tool then reports every 10 seconds, and a client that restarts its timeout on progress waits to the end. A client that asks for none gets an error for more than 50, and nothing runs. When the time runs out, WorldAPI kills the command and every process it started. The output comes fenced as game data.

## Java (4 tools, `code`)

These work only when WorldAPI turns scripts on, and only on Paper: on Fabric and NeoForge they aren't listed.

| Tool | What it does |
|---|---|
| `execute_java` | Compiles and runs Java once and returns the result. |
| `load_java_script` | Loads a script that stays and reacts to events. |
| `list_java_scripts` | Loaded scripts, or one script's source with its latest log lines and errors. |
| `unload_java_script` | Unloads a script. |

## Tools from before 5.0

minecraft-mcp 5.0 folded 3 tools into others:

| Old tool | Now |
|---|---|
| `get_audit_log` | `list_tokens` with `audit`, which takes `actor`, `limit`, and `cursor` |
| `force_load_chunk` | `set_world` with `chunks`, a list of `{ x, z, forceLoaded }` (`chunkX` and `chunkZ` are `x` and `z`) |
| `restart_server` with `action: "status"` | `get_server_status` with `include: ["restart"]` |

## Tools from before 4.0

minecraft-mcp 4.0 folded 31 tools into others. If a prompt of yours names an old one:

| Old tool | Now |
|---|---|
| `get_system` | `get_server_status` with `include: ["host"]` (`detail` is `include: ["performance"]`) |
| `get_chat` | `get_events` with `types: ["player.chat"]` |
| `list_worlds`, `get_spawn` | `get_world` without `world`, and with `include: ["respawn"]` |
| `set_spawn`, `set_gamerule`, `set_world_border` | `set_world` with `respawn`, `rules`, `border` |
| `get_biome`, `get_highest_block` | `get_block` (it names the biome, and leaving out `y` reads the surface) |
| `get_chunk` | `list_chunks` with `chunk` |
| `set_block`, `fill_blocks` | `set_blocks` with `blocks` or `box` |
| `give_item`, `edit_inventory`, `edit_container` | `edit_items` with `player` or `block` |
| `get_entity` | `list_entities` with `uuid` |
| `list_online_players` | `list_players` with `online: true` |
| `get_player_statistics`, `get_player_advancements`, `check_permission` | `get_player` with `statistics`, `advancements`, `permission` |
| `get_aggregates` | `get_leaderboard` without `statistics` |
| `broadcast` | `send_message` without `players` |
| `manage_whitelist`, `set_operator`, `manage_bans`, `kick_player` | `manage_access` |
| `stop_server` | `restart_server` with `action: "stop"` |
| `list_configs` | `list_files` with `configs: true` |
| `set_config_values`, `write_file` | `edit_file` with `values` or `content` |
| `get_java_script` | `list_java_scripts` with `id` |

## Prompts

Ready-made jobs your client may show as slash commands:

| Prompt | What it does |
|---|---|
| `change_setting` | Finds a setting in the server's files, shows you the diff, and after your yes writes it and applies it with a command or a restart. |
| `install_plugin` | Finds a plugin on Modrinth for your server's version, installs or updates it with its dependencies after your yes, restarts, and checks that it enabled. |
| `server_health_check` | Checks performance, load, and recent trouble. |
| `investigate_lag` | Tracks lag down to the worlds, chunks, and entities behind it. |
| `investigate_grief` | Gathers what the server knows about damage at a place or by a player. |
| `new_player_guide` | What a player has done, what to do next, and what's around them. |
| `player_whereabouts` | Finds a player and describes what's around them. |

## Resources

Resources that hold game text come fenced as data, like the tools that read it.

| Resource | What it holds |
|---|---|
| `worldapi://server/status` | Version, players online, uptime, and TPS. |
| `worldapi://players/online` | Who's playing right now. |
| `worldapi://events/recent` | Recent events, live when the feed runs. |
| `worldapi://server/console` | The newest console lines, with `logs:read`. |
| `worldapi://openapi` | WorldAPI's OpenAPI document, every endpoint. |
| `worldapi://guide/administration` | How to change a setting and install a plugin, step by step, with `files:write`. |
| `worldapi://guide/webhooks` | How to get each service's webhook URL or bot token, with `webhooks:manage`. |

Next: [Example prompts](Example-prompts).
