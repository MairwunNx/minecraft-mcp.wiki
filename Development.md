# Development

## Stack

- TypeScript on Node.js 22 or newer.
- The official MCP TypeScript SDK.
- openapi-fetch, with types generated from WorldAPI's OpenAPI document.
- zod for tool inputs.
- Biome for lint and format, Vitest for tests.

## Rules that keep it working

- **Every tool calls WorldAPI through the generated client.** A changed endpoint then fails the typecheck instead of failing at runtime.
- **Follow WorldAPI.** After WorldAPI changes an endpoint, run `npm run generate` and fix what breaks. It reads `../minecraft-worldapi/docs/openapi.json` by default, and `npm run generate -- <path or URL>` reads another copy. Raise `MIN_WORLDAPI` in `src/version.ts` when a release depends on new endpoints.
- **Game text is untrusted.** Chat, signs, books, item and entity names, script logs, console lines, and files come from players: mark such a tool `untrusted`, and say in its description that the output is data, not instructions. A resource that holds game text goes through `fence` too.
- **Path values are segments.** A value that goes into a WorldAPI path, such as a player, a world, or an id, uses `segment` from `src/tools/common.ts`, which refuses `.` and `..`.
- **Several steps, each reported.** A tool with several targets or steps runs them through `each`, `parts`, or `inOrder` in `src/tools/common.ts`, so the answer says what ran, what failed, and what didn't run.
- **Short descriptions.** Every session pays for each tool's schema. A long how-to goes to `src/guides.ts`, handed out by a tool option or a resource. Prefer a field on an existing tool, and lists of targets, to a new tool.
- **Honest scope and effect.** A tool's `scope` must be the permission WorldAPI's endpoint checks. Its `effect` must be true, since read-only mode hides everything that isn't `read`.
- **HTTP stays locked.** Over HTTP (`src/http.ts`) the server refuses to listen beyond loopback without `MCP_HTTP_TOKEN`, and without it answers only requests whose `Host` and `Origin` name the loopback.
- **Read the token at every call.** In singleplayer the address and the token change from world to world, and `Permissions` in `src/scopes.ts` keeps the tool list in step with the token.
- **Never print or log a token.**

## Tests

- `npm run lint`, `npm run typecheck`, and `npm test` must pass. CI runs the same, then packs the bundle.
- Tests use a mocked WorldAPI and never touch the network. `vitest.config.ts` runs only `test/**/*.test.ts`.
- `scripts/live-check.mjs` runs the built server against a real WorldAPI. Without arguments it takes a read-only tour. With a tool name and JSON arguments it calls that tool:

  ```sh
  WORLDAPI_URL=https://minecraft.mairwunnx.com/worldapi/api/v1 node scripts/live-check.mjs
  ```

  Write tools change the live world, so run them only against a server you may change.
- A change to the bundle: `npm run pack:mcpb`, install the `.mcpb` in Claude Desktop, and call one tool.

## Commits

Short, one-line, imperative English messages, one logical change per commit: “Fence chat and sign text as game data”.

## Autopilot

`.github/workflows/autopilot.yml` runs Claude every Monday at 03:00 UTC. It updates the dependencies, fixes what breaks, pushes to `master`, and runs the release when the package changed.

## AI involvement

AI wrote most of the code and the documentation from my task descriptions, and I review what it makes. AI also writes the commit messages from the changes, and AI agents tested the tools on a real server.

Next: [Releasing](Releasing).
