# Claude Code

Claude Code starts minecraft-mcp with `npx`, so you need Node.js 22 or newer.

1. Add the server. The quickest way: run `/worldapi mcp <name> [group]` in the game, or open WorldAPI's panel at Tokens → New token → AI agent (MCP), and copy the Claude Code command with the token already in it. Or type it yourself, replacing the URL, the token, and the player name with yours:

   ```sh
   claude mcp add minecraft \
     -e WORLDAPI_URL=http://localhost:8110/api/v1 \
     -e WORLDAPI_TOKEN=your-token \
     -e WORLDAPI_PLAYER=Steve \
     -- npx -y @mairwunnx/minecraft-mcp
   ```

   Add `--scope user` to have it in every project, or `--scope local` to keep it to this project and out of the repository. Leave out `WORLDAPI_TOKEN` to read only what visitors may.
2. Start Claude Code and run `/mcp`. You should see `minecraft` connected, with its tools.
3. Ask “who's online?”.

## Singleplayer

With the WorldAPI mod in your game, leave everything out:

```sh
claude mcp add minecraft -- npx -y @mairwunnx/minecraft-mcp
```

See [Singleplayer](Singleplayer).

## Try it on Moonlands

```sh
claude mcp add moonlands -e WORLDAPI_URL=https://minecraft.mairwunnx.com/worldapi/api/v1 -- npx -y @mairwunnx/minecraft-mcp
```

Then ask “who played the most on Moonlands this week?”.

## Connect over HTTP

When minecraft-mcp runs on another machine (see [Other clients](Other-clients#over-http)):

```sh
claude mcp add --transport http minecraft http://your-host:3333/mcp \
  --header "Authorization: Bearer a-long-random-secret"
```

Next: [Tokens and permissions](Tokens-and-permissions).
