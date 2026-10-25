# minecraft-mcp

minecraft-mcp connects an AI client, such as Claude, to your Minecraft server. It runs next to the client, talks to [WorldAPI](https://github.com/MairwunNx/minecraft-worldapi) on a Paper, Fabric, or NeoForge server, or in the world you play alone ([Singleplayer](Singleplayer)), and gives the agent tools to look at the world and, if your token allows, to change it. This wiki walks you through it one step at a time.

## For players and server owners

1. [Installation](Installation): what you need before you start.
2. Connect your client: [Claude Desktop](Claude-Desktop), [Claude Code](Claude-Code), [Cursor](Cursor), or [Other clients](Other-clients) (VS Code, any stdio client, HTTP).
3. [Configuration](Configuration): environment variables and command-line flags.
4. [Tokens and permissions](Tokens-and-permissions): which WorldAPI token fits which job.
5. [Tools](Tools): every tool, what it does, and the permission it needs.
6. [Example prompts](Example-prompts): what to ask and how the agent answers.
7. [Security](Security): what keeps a live server safe.
8. [Troubleshooting](Troubleshooting): when something doesn't work.

## For developers

- [Building from source](Building-from-source)
- [Architecture](Architecture)
- [Development](Development)
- [Releasing](Releasing)
