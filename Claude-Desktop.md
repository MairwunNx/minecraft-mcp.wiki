# Claude Desktop

Claude Desktop installs minecraft-mcp from a bundle in one click and runs it with its own Node.js.

1. Download [minecraft-mcp.mcpb](https://github.com/MairwunNx/minecraft-mcp/releases/latest/download/minecraft-mcp.mcpb). The link always points at the newest release. Older bundles are on the [Releases](https://github.com/MairwunNx/minecraft-mcp/releases) page.
2. Open the file. Claude Desktop shows the extension and asks you to install it.
3. Fill in the settings:
   - **WorldAPI URL**: the address with `/api/v1`, such as `http://localhost:8110/api/v1`. Leave it empty for the world you play alone with the WorldAPI mod ([Singleplayer](Singleplayer)).
   - **WorldAPI token**, optional: leave it empty to see what visitors may read. To make one, run `/worldapi mcp <name> [group]` in the game, or open WorldAPI's panel at Tokens → New token → AI agent (MCP).
   - **Your player name**, optional: who “I” and “me” are when you ask about yourself.
   - **Read only**, optional: hides every tool that changes the server.
4. Start a new chat and ask “what's the server status?”.

To change a setting later, open Claude Desktop's settings, then Extensions, then Minecraft.

Next: [Tokens and permissions](Tokens-and-permissions).
