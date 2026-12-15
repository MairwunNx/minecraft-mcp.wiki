# Example prompts

Ask in plain words, and the agent picks the tools. Here is what a few questions look like from the inside, with the group each one needs. The answers are shortened.

## “Why is the server lagging?” (`viewer`)

The agent calls `get_server_status` with `include: ["performance"]` for TPS and tick times, then `get_entity_summary` for the entity counts and the busiest chunks, and `list_chunks` to see what loads them.

> TPS dropped to 14. Most of the tick goes to the overworld: chunk −12, 40 holds 840 item entities and 96 chickens, next to Alex's farm. Clearing the items or slowing the farm should help. Want me to remove the dropped items there?

## “What did the log say before the crash?” (`moderator`)

The agent calls `list_files` on `logs/` to find the last session's log. Then it calls `read_file` on it with grep `ERROR|Exception` and a few lines of context, or with `tail` 200 for the very end.

> The log from 18 October ends at 21:47 with `java.lang.OutOfMemoryError: Java heap space`, thrown while saving chunks. Ten minutes earlier the server warned “Can't keep up!” four times. The server likely needs more memory, or a lower view distance.

## “Raise the view distance to 12.” (`owner`)

The agent calls `list_files` with `grep` `view-distance` to find the setting, which lives in `server.properties`, and `read_file` on that line for the current value and the file's sha256. Then it calls `edit_file` with `values` `{ "view-distance": 12 }`, that sha256, and `dryRun`, and shows you the diff. After your yes, it writes the same change, which fails if someone changed the file meanwhile.

> Here's the change: `view-distance` goes from 10 to 12 in `server.properties`. The server reads it only at start, so it takes a restart. Write it?

Once it's written, the `Apply:` line asks for a restart. With your yes, the agent calls `restart_server` with `wait` and reads how the server loaded.

> Done: the server is back after 31 seconds with view distance 12, and every plugin enabled.

The `change_setting` prompt starts this job for you.

## “Install Chunky.” (`owner`)

The agent calls `get_server_status` for the platform and the game version, and `list_plugins` to see whether Chunky is there already. With its own web tools, it finds the newest release of Chunky on Modrinth for that version, and the plugins it requires.

> Chunky 1.4.40 for Paper 26.3, from modrinth.com/plugin/chunky. It needs nothing else, and it takes a restart. Install it?

After your yes, it calls `manage_files` once: an `upload` of the jar from Modrinth's link into `plugins/`, which the server downloads itself, and a `delete` of an older Chunky jar if there is one. Then `restart_server` with `wait`, and `list_plugins` to check that Chunky enabled. Jars need `host:execute`, so this takes an `owner` token.

> Chunky 1.4.40 runs: the server loaded in 29 seconds, and nothing failed. Its config is in `plugins/Chunky/config.yml`.

The `install_plugin` prompt starts this job for you.

## “Download the world to my Downloads folder.” (`admin`)

The agent calls `save_worlds` so the files on disk are current, then `read_file` with `path` `world` and `saveTo` your Downloads folder. WorldAPI sends the folder as a zip, which goes straight to your disk: the agent sees only one line.

> Saved `~/Downloads/world.zip`: 1.8 GB, 4,120 files. Windows, macOS, and Linux open it without extra programs.

## “Restart the server in ten minutes and warn everyone.” (`admin`)

The agent calls `restart_server` with `countdownSeconds` 600 and a message. Players see warnings in chat as the time runs down, and then the server saves every world and stops. Docker's restart policy or your start script brings it back. With `wait`, the agent stays until the new server answers and tells you how long it took to load and which plugins failed.

> The restart is set for 21:30, and everyone online got the first warning. Say “cancel the restart” to call it off.

## “Give everyone a home command kit.” (`admin`)

The agent calls `search_commands` with `queries` `["home", "kit"]` to learn which plugin has them and how they're typed, then `run_command` with the commands in order. Your client asks you to confirm first, since console commands change the world.

> Essentials has `/sethome [name]` and `/kit <kit> [player]`. I ran `kit starter` for each of the five players online, and each got the kit.

## “I'm new here. Where am I, and what should I do first?” (`viewer`, with `WORLDAPI_PLAYER`)

The agent calls `get_player` for your position and inventory, `get_world` for the time, `get_block` where you stand for the biome, and `locate` for the nearest village.

> You're in a birch forest at 210, 71, −340, and night falls in four minutes. You have a wooden axe and six apples. The nearest village is 300 blocks east. Get wood and build a shelter before dark.

## “Post deaths to our Discord, in Russian.” (`admin`)

The agent calls `list_webhooks` with `options` to learn the services and events, then `manage_webhook` with `action` `create`, the `discord` format, your webhook URL, `topics` `["player.death"]`, and `language` `ru`. WorldAPI sends a test message right away.

> Done: deaths go to #server in Russian, and the test message is there. Say “pause the Discord webhook” to stop it for a while.

## “Undo what you just built.” (`admin`)

The agent calls `undo_change` without `id` to list recent changes, finds the box it filled, and calls `undo_change` with its id. Your client asks you to confirm first.

> I put back the 1,200 blocks of change 14, the wall at spawn. Twelve of them a player had broken since, so I left those alone.

## “Look at my wheat farm and tell me what's ready.” (`viewer`)

The agent calls `get_block` with `area` around the farm and reads the map per height, where each crop shows its `age`.

> The farm is 9 by 9 with water in the middle. 52 of 80 wheat plants are fully grown (age 7), but the east rows are still young.

## “Why doesn't it work?” (no token needed)

The agent calls `setup_help`, which checks the address, WorldAPI, and the token.

> WorldAPI answers, but it refused your token: it was revoked, expired, or belongs to another server. Run `/worldapi mcp agent viewer` in the game, press the Claude Code button, and paste the command.

## More to try

- “Who's online and where are they?”
- “Who played the most this week, and who died the most?”
- “Someone blew up my house near spawn. What happened?”
- “Which of my chests holds diamonds?”
- “What's the best sword in my chest?”
- “Set it to morning, clear the weather, and tell everyone the event starts in five minutes.”
- “Tell me when Steve joins.”
- “Who wrote about diamonds in chat yesterday?”
- “What's the exact id of the copper golem statue?”

Next: [Security](Security).
