# Installation

minecraft-mcp runs on your computer, next to your AI client. It needs a server to talk to and a way for the client to start it.

## What you need

1. **[WorldAPI](https://github.com/MairwunNx/minecraft-worldapi) 4.6.0 or newer** on a Paper, Fabric, or NeoForge server, or as a mod in your game for [Singleplayer](Singleplayer). With an older WorldAPI, minecraft-mcp warns at start and some tools fail.
2. **WorldAPI's address.** It ends in `/api/v1`: `http://localhost:8110/api/v1` on the same machine, or the public URL your proxy gives it.
3. **A WorldAPI token**, optional. Run `/worldapi mcp <name> [group]` in the game and press your client's button, or open WorldAPI's panel at Tokens → New token → AI agent (MCP). Either gives you the setup ready to paste, for every project or for one project only. Without a token, the agent sees only what WorldAPI lets visitors read. [Tokens and permissions](Tokens-and-permissions) says which group fits which job.
4. **Node.js 22 or newer**, for clients that start the server with `npx`. Claude Desktop runs the bundle with its own Node.js, so it doesn't need one.

## Pick your client

- [Claude Desktop](Claude-Desktop): one-click bundle, no Node.js needed.
- [Claude Code](Claude-Code): one command.
- [Cursor](Cursor): a JSON file.
- [Other clients](Other-clients): VS Code, any client that starts a server over stdio, and HTTP for remote agents.

## No server yet?

Moonlands, my hard survival server with friends, runs WorldAPI and lets anyone read it. Point the agent at `https://minecraft.mairwunnx.com/worldapi/api/v1` without a token to try it on a real world.

Next: [Claude Desktop](Claude-Desktop), [Claude Code](Claude-Code), [Cursor](Cursor), or [Other clients](Other-clients).
