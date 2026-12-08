<h1 align="center">DOOM, inside ChatGPT. By voice.</h1>

<p align="center">
  <img src="docs/images/hero.png" alt="Your Mac runs ChatGPT, ChatGPT shows DOOM in an app panel, and the game runs on a server on Vercel" width="820"><br>
  <sub><i>Your Mac runs ChatGPT. ChatGPT shows the game in an app panel. DOOM itself runs on a server on Vercel, one tool call at a time.</i></sub>
</p>

<p align="center">
  <a href="https://doom-mcp.vercel.app"><b>Landing page</b></a> &middot;
  <a href="#install"><b>Add it to ChatGPT or Claude</b></a> &middot;
  <a href="https://claude.ai/artifact/F5uGrMYXP7UnsTLz2EJsm1">Architecture explainer</a> &middot;
  <a href="https://doom-player.vercel.app/replay">Watch Claude clear E1M1</a> &middot;
  <a href="docs/DEMO.md">Demo script</a>
</p>

An experiment in how far **MCP Apps** can go. DOOM runs headless on a server as WebAssembly, exposed as a remote [MCP](https://modelcontextprotocol.io) server with an inline [MCP App](https://modelcontextprotocol.io/extensions/apps/overview) viewer. The model sees the game (a screenshot, structured state, or both) and plays it through tool calls. The game is frozen between calls, so the model can take as long as it likes to think.

The goal: play it inside ChatGPT, by voice.

- **Autonomous:** "Start a game of DOOM and clear E1M1." Claude plays move by move, or hands stretches of the level to an assisted autopilot.
- **Directed:** "Go through the door on the left and kill the imp."
- **Voice:** say it out loud in ChatGPT and let the model turn it into game actions *(in progress)*.
- **Human:** play it yourself in the browser *(in progress)*.

**Live MCP endpoint:** `https://doom-player.vercel.app/api/mcp`, see [Install](#install).

> **Status:** the engine and the MCP server work and are live. Playing inside ChatGPT, and by voice, is what we're building and testing now. The image above is a mock-up around a real frame from the engine.

---

## Contents

- [Install](#install)
- [What the model sees](#what-the-model-sees)
- [How it works](#how-it-works)
- [Run it locally](#run-it-locally)
- [Connect your local server to Claude](#connect-your-local-server-to-claude)
- [The tools](#the-tools)
- [Development](#development)
- [Deploying](#deploying)
- [Project layout](#project-layout)
- [Credits and prior art](#credits-and-prior-art)
- [License](#license)

---

## Install

It's a normal remote MCP server: add it to your client by URL. No sign-in needed.

```
https://doom-player.vercel.app/api/mcp
```

Transport: Streamable HTTP (not SSE).

**ChatGPT**

1. Open ChatGPT Plugins (chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
2. Give it a name (e.g. DOOM) and paste the URL above under **Connection**.
3. Leave authentication off, confirm the warning, and select **Create as a plugin**.
4. Start a new chat, type `@`, pick DOOM and ask: "Start a game of DOOM and play E1M1. Caption each move."

Adding custom MCP servers depends on your ChatGPT plan and workspace settings.

**Claude** (web or desktop)

1. Open **Settings → Connectors → Add custom connector**.
2. Paste the URL above and save.
3. In a new chat, ask: "Start a game of DOOM and play E1M1. Caption each move."

**Claude Code**

```bash
claude mcp add --transport http doom https://doom-player.vercel.app/api/mcp
```

**Any other MCP client** that supports Streamable HTTP works the same way. To poke at the tools directly, run `npx @modelcontextprotocol/inspector@latest` and point it at the URL.

---

## What the model sees

<p align="center">
  <img src="docs/images/frames.png" alt="Three frames rendered by the engine: a zombie down the corridor, the zombie shot down, the next one walking in" width="820"><br>
  <sub><i>Spot, turn, fire. Three real frames from a headless run.</i></sub>
</p>

Real frames from the engine in this repo (Freedoom E1M1). The state says a zombie is 315 units away, 4.8° to the left. One `doom_turn` by exactly that angle and a `doom_act` fire later, it's down, and the next one walks in.

---

## How it works

```mermaid
flowchart LR
  subgraph app["Claude app"]
    C["Claude"]
    subgraph V["Inline viewer (MCP App iframe)"]
      VE["Own DOOM engine (wasm)<br/>smooth 35 fps playback<br/>and Play yourself"]
    end
  end
  subgraph vercel["Vercel"]
    subgraph fn["Function · /api/mcp"]
      M["MCP endpoint<br/>(Next.js + mcp-handler)"]
      G["Game service<br/>(cache · replay · observe<br/>· assisted moves)"]
      E["DOOM engine<br/>(doomgeneric → wasm)"]
    end
    S["Static assets /doom/*<br/>engine + Freedoom WAD"]
  end
  R[("Upstash Redis<br/>session = input log")]

  C -- "doom_act / doom_turn<br/>doom_goto / doom_attack / doom_autoplay" --> M
  M -- "PNG + JSON state + map" --> C
  V -- "doom_frame + doom_log<br/>(app-only, polled)" --> M
  V -- "Tell Claude (typed or spoken)" --> C
  VE -. "loads once" .-> S
  M --> G
  G <--> E
  G <--> R
```

Five ideas make it work:

| Idea | What it means |
|---|---|
| **Virtual time** | The engine's clock only moves when Claude acts. Each call advances an exact number of tics (35 tics = 1 s), then the game freezes. |
| **Deterministic replay** | Serverless functions don't keep a game in memory. A session is just the list of inputs, stored in Redis; any instance rebuilds the exact game by replaying it (~14 ms for 5 minutes of play). A warm cache skips replay most of the time. |
| **Exact controls** | Inputs go straight into DOOM's per-tic command (`ticcmd`) through a 3-line patch, so "turn 37.5° right" is exact. That makes aiming at enemies by their relative angle work. |
| **Assisted moves** | Claude thinks for about 4 s per call, so the game would mostly stand still. `doom_goto`, `doom_attack` and `doom_autoplay` plan routes and aim on the server, tic by tic, and play several seconds per call (up to 20 s for autoplay). They log ordinary inputs, so replay stays exact. With autoplay each call plays 6–8 s of game, more than the time Claude spends between calls, so the viewer keeps moving. |
| **Perception modes** | Each action returns a 640×400 screenshot (`vision`), structured state such as enemies with distance, `turn` and `in_crosshair`, nearby doors and a mini-map (`state`), or both (`both`, the default). |

There's an interactive walkthrough of one action, end to end, in the [architecture explainer](https://claude.ai/artifact/F5uGrMYXP7UnsTLz2EJsm1).

---

## Run it locally

### Requirements

| Tool | Version | Needed for |
|---|---|---|
| Node.js | 24+ (`.nvmrc`) | everything |
| pnpm | 12 (via `packageManager`; `corepack enable` works) | everything |
| curl, unzip (or python3) | any | downloading the Freedoom WAD |
| Emscripten | 7.0.0 (`engine/emsdk-version.txt`) | **only** if you change the C engine |

You don't need Emscripten to run the project: the compiled engine (`engine/dist/`) is committed.

### 1. Install and fetch the game data

```bash
git clone --recursive https://github.com/ionut85/doom-mcp-app.git
cd doom-mcp-app
pnpm install
pnpm get-wad
```

`pnpm get-wad` downloads [Freedoom](https://freedoom.github.io) Phase 1 (free, BSD-licensed) to `wads/freedoom1.wad` and verifies its checksum. To use your own IWAD instead, set `DOOM_IWAD=/path/to/doom.wad`.

### 2. Check the engine works

```bash
pnpm test
pnpm play-cli
```

- `pnpm test` runs determinism, replay and game-service tests.
- `pnpm play-cli` plays a short scripted run of E1M1 and writes frames to `out/*.png`.

### 3. Start the MCP server

```bash
pnpm dev
```

This builds the inline viewer and starts Next.js on http://localhost:3000. The MCP endpoint is http://localhost:3000/api/mcp.

Redis is optional locally: without it, sessions are kept in memory (lost on restart). To use Redis, put these in `apps/web/.env.local`, or run `vercel env pull apps/web/.env.local` if you have access to the Vercel project:

```
KV_REST_API_URL=...
KV_REST_API_TOKEN=...
```

### 4. Try the inline viewer without Claude

Open http://localhost:3000/dev/host. It's a minimal MCP Apps host for development: it shows the viewer in a sandboxed iframe, starts a game, and can send scripted "Claude" moves. Sandboxed frames can't load from `localhost`, so to test **Play yourself** locally, add `DOOM_PUBLIC_ORIGIN=https://doom-player.vercel.app` to `apps/web/.env.local`. The viewer then loads the engine from production.

### 5. Watch a bot play

In a second terminal, while `pnpm dev` is running:

```bash
pnpm bot
```

`scripts/mcp-bot.ts` is a simple scripted player (no AI). It plays 40 actions through the real MCP tools and prints health, kills, events and latency. Arguments: `pnpm bot [url] [actions] [vision|state|both]`.

---

## Connect your local server to Claude

**Claude Code** can reach localhost directly:

```bash
claude mcp add --transport http doom-local http://localhost:3000/api/mcp
```

**claude.ai** needs a public URL. Either deploy (see [Deploying](#deploying)) or tunnel your dev server, for example with `cloudflared tunnel --url http://localhost:3000`. Then add `<tunnel-url>/api/mcp` as a custom connector.

---

## The tools

| Tool | Who calls it | What it does |
|---|---|---|
| `doom_new_game` | Claude | Starts a game: `skill` 1–5 (default 3), `episode`, `map`, and `perception` (`vision` \| `state` \| `both`). Shows the inline viewer and returns a `session_id`. |
| `doom_act` | Claude | Holds actions for a number of tics, up to 8 steps and 105 tics per call. Actions: `forward`, `back`, `strafe_left`, `strafe_right`, `turn_left`, `turn_right`, `run`, `fire`, `use`, `weapon_1`…`weapon_7`. Takes an optional `caption` shown in the viewer. |
| `doom_turn` | Claude | Turns by exact degrees: negative = left, positive = right. Every `turn` value in an observation is the exact argument to face that thing. |
| `doom_goto` | Claude | **Assisted.** Plans a route around walls and runs it for up to 10 s of game time (default 8 s): to a door or switch from `interactives` (it presses use and waits for the door), a lift (it rides it), an item, a map position, or `explore: true` for unvisited space. It opens closed doors on the way, goes around solid things and nukage, and drops off ledges but won't try to climb them. Stops when a new enemy appears, you take damage, or the way is blocked, and says why in `result`. |
| `doom_attack` | Claude | **Assisted.** Aims and fires at enemies within the weapon's useful range, then the next one, for up to 10 s (default 5 s). Walks in with fists. Stops on heavy damage, no ammo or no enemies left, and says why in `result`. |
| `doom_autoplay` | Claude | **Assisted autopilot.** Plays on its own for up to 20 s (default 10 s) by chaining `doom_attack` and `doom_goto`. It fights what's in range, picks up keys, weapons, armor, needed ammo and health, opens doors, uses switches and lifts, and explores in short slices so it notices the exit and items on the way. With `goal: "exit"` (default) it presses the exit once it's seen; with `"explore"` it never does. It remembers doors and failed targets between calls, and when everything reachable is explored it tries every closed door it can reach, unexplored ones first. It hands back when health falls below 50 or drops by 35 in one call, ammo runs out with enemies around, it's stuck, or the level ends. `result` lists what happened (kills, pickups, health), why it stopped, and its last few moves. |
| `doom_observe` | Claude | Returns the current observation without advancing time. |
| `doom_frame` | Viewer only | Returns the latest frame, HUD and captions for the inline viewer. Hidden from Claude via `visibility: ["app"]`. |
| `doom_log` | Viewer only | Returns the session's input log, so **Play yourself** can rebuild Claude's game in the browser and hand you the controls from Claude's exact position. |
| `doom_stats` | Eval harness only | Full player state (position, kills, health) whatever the perception mode, for scoring. Hidden from the model. |

An observation in `state` or `both` mode looks like this, shortened:

```json
{
  "status": "alive", "health": 87, "armor": 0, "weapon": "pistol", "ammo": 42, "kills": "3/29",
  "heading": 90, "heading_name": "east",
  "enemies": [{ "type": "imp", "distance": 412, "turn": -12.5, "on_screen": true, "in_crosshair": false, "health": 60 }],
  "nearby_items": [{ "type": "stimpack", "distance": 289, "turn": -59.6 }],
  "interactives": [{ "kind": "door", "how": "use", "state": "closed", "distance": 298, "turn": -20, "in_use_range": false }],
  "map": ["       #####  ", "  ######  D###", "  #...@>    = ", "..."],
  "events": ["took 8 damage from 30° left", "killed 1 enemy", "moved 96 units"],
  "hint": "Nearest enemy is 12° left: doom_turn(-12.5) to aim, then fire."
}
```

- Every `turn` value is the exact argument for `doom_turn`: negative = left, positive = right.
- `heading` is a compass bearing (0 = north, clockwise).
- `interactives` lists nearby doors, switches, lifts and exits.
- `map` is a 21×21 north-up ASCII map, one character per 64×64 map units. It marks walls, doors, switches, the exit, enemies, items and the cells you've already visited.
- After an assisted move, `result` says what happened and why it stopped (enemy spotted, took damage, blocked, time's up).
- Vision-only play gets none of this: just the screenshot and the HUD numbers.

Limits per session: 30,000 tics (about 14 minutes of game time), a 24 h lifetime, and 300 requests per minute per IP.

---

## Development

| Command | What it does |
|---|---|
| `pnpm test` | All tests (Vitest) |
| `pnpm bench` | Replay speed benchmark (1k / 5k / 10k tics) |
| `pnpm typecheck` | Typecheck `doom-core` and scripts (`pnpm --dir apps/web typecheck` for the app) |
| `pnpm play-cli [script.json]` | Run a scripted step list headlessly and write PNGs to `out/` |
| `pnpm dev` | Run the web app and MCP server locally |
| `pnpm bot [url] [n] [mode]` | Scripted bot against an MCP endpoint |
| `pnpm eval [options]` | Play E1M1 with Claude through the Claude API (needs API credentials and costs money) or with a free bot (`--policy scripted`, `assisted` or `autoplay`); results go to `docs/eval/results.jsonl` (see `scripts/eval.ts` for options) |
| `pnpm eval:report` | Regenerate `docs/EVAL.md` from the results |
| `pnpm build:engine` | Rebuild `engine/dist/` from C (needs Emscripten) |

### Changing the C engine

Install [emsdk](https://emscripten.org/docs/getting_started/downloads.html) at the pinned version, then rebuild:

```bash
source ~/emsdk/emsdk_env.sh
pnpm build:engine
pnpm test
```

Commit the updated `engine/dist/` with your change. CI rebuilds the engine and fails if the committed output is stale.

- Never edit `engine/doomgeneric/` (a git submodule). Changes to upstream code go in `engine/patches/*.patch`; our own C lives in `engine/dg_headless.c` and `engine/dg_exports.c`.
- The state and object layouts in `dg_exports.c` are mirrored in `packages/doom-core/src/core.ts`. Change both together.
- Determinism is a hard requirement: no wall clock and no randomness in anything that feeds the engine.

Useful environment variables:

| Variable | Effect |
|---|---|
| `DOOM_IWAD` | Path to a different IWAD |
| `DOOM_ENGINE_CACHE` | Max warm engines per server instance (default 6; `0` forces replay on every call) |
| `KV_REST_API_URL`, `KV_REST_API_TOKEN` | Upstash Redis for sessions and rate limiting |
| `DOOM_PUBLIC_ORIGIN` | Origin the inline viewer loads the engine and WAD from (default: the production domain on Vercel, `http://localhost:3000` locally) |

---

## Deploying

The app deploys to [Vercel](https://vercel.com) as a Next.js project:

- **Root directory:** `apps/web`
- **Node.js:** 24.x, with Fluid compute on
- **Environment variables:**
  - `ENABLE_EXPERIMENTAL_COREPACK=1`, so Vercel uses the pinned pnpm 12;
  - `KV_REST_API_URL` and `KV_REST_API_TOKEN`, which the Upstash for Redis Marketplace integration adds automatically.
- **Build command:** the default `pnpm build`. It downloads Freedoom, builds the viewer, then runs `next build`.

```bash
vercel link
vercel integration add upstash/upstash-kv
vercel deploy --prod
```

---

## Project layout

```
engine/                  C engine → WebAssembly (Emscripten)
  doomgeneric/           upstream portable DOOM (git submodule, never edited)
  patches/               ticcmd injection hook (3 lines)
  dg_headless.c          virtual clock, framebuffer, key queue
  dg_exports.c           JS API: boot, step, render, player state, nearby objects
  dist/                  committed build output (doom.mjs + doom.wasm)
packages/doom-core/      TypeScript engine wrapper (Node + browser) and tests
apps/web/                Next.js app on Vercel
  app/api/mcp/           MCP endpoint and tools
  lib/                   sessions (Redis), engine cache and replay, observations,
                         route planner (nav.ts) and assisted moves (autopilot.ts, autoplay.ts)
  ui/viewer/             inline MCP App viewer (single-file Vite build)
scripts/                 get-wad.sh, play-cli.ts, mcp-bot.ts, eval.ts, eval-report.ts, export-replay.ts
docs/PLAN.md             plan, progress, deviations and measurements
docs/DEMO.md             demo run-sheet: prompts, checklist, fallbacks
docs/EVAL.md             eval results (generated); notes in docs/eval/NOTES.md
```

---

## Credits and prior art

This builds on [doomgeneric](https://github.com/ozkl/doomgeneric), [Freedoom](https://freedoom.github.io) and the [MCP Apps SDK](https://github.com/modelcontextprotocol/ext-apps).

It was inspired by:
- [gunnargrosch/doom-mcp](https://github.com/gunnargrosch/doom-mcp): Claude Code plays DOOM over MCP. We moved the player into the chat UI and added goal-level tools (go to, attack, autoplay).
- [Chris Nager's DOOM MCP App](https://chrisnager.com/blog/doom-runs-in-chatgpt-and-claude/): DOOM inline in ChatGPT and Claude, played by a human. Here the model plays, or you direct it by voice.
- [MCP Apps arcade server](https://github.com/modelcontextprotocol/ext-apps/pull/346) (ext-apps PR #346): showed that MCP Apps can run DOOM. Our starting point was to recreate this with the model playing.
- [Cloudflare's DOOM multiplayer on Workers](https://blog.cloudflare.com/doom-multiplayer-workers/).

---

## License

GPL-2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Built on [doomgeneric](https://github.com/ozkl/doomgeneric) (GPL-2.0) and [Freedoom](https://freedoom.github.io) (BSD-3-Clause). DOOM is a trademark of id Software; this project is not affiliated with or endorsed by id Software, ZeniMax or Bethesda. No id Software WAD files are included.
