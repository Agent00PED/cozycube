# CozyCube

A cozy multiplayer hangout built as a **Discord Activity**: an isometric diorama world where friends walk around, sit by a campfire, play at a casino, explore caverns and woods, and chat together. Built with a Colyseus game server and a React Three Fiber client.

> Hobby project, work in progress. The core is playable; content and balance change often.

## Features

- Shared **lounges** (`Velvet Lounge 01` to `03`, up to 15 players each) with a lobby that shows head counts and friends already in your call
- Several **worlds** you can travel between, each with its own soundscape and loading screen (campfire, lounge, casino, ring, woods, caverns, beach)
- Click/tap-to-move, WASD, and a floating touch joystick for phones
- Real-time chat, a small in-world economy, casino games and daily orders
- Procedurally generated terrain and props, built with scripts in `scripts/`

## Tech stack

| Part | Technology |
|---|---|
| Client | React, three.js / React Three Fiber, Discord Embedded App SDK |
| Server | Node.js, Colyseus, Express, PostgreSQL (`pg`) |
| Shared | TypeScript types and game rules used by both sides |
| Tooling | npm workspaces, tsx, Cloudflare tunnel for testing inside Discord |

## Project layout

```
client/    React + R3F front end
server/    Colyseus rooms and HTTP API
shared/    Types and rules shared by client and server
scripts/   World, terrain and model generators
tests/     Unit tests (economy, movement, orders, maps, ...)
docs/      Design notes for each world
```

## Getting started

```bash
npm install
cp client/.env.example client/.env      # set VITE_DISCORD_CLIENT_ID
cp server/.env.example server/.env      # set DISCORD_CLIENT_ID, DISCORD_CLIENT_SECRET, DATABASE_URL
npm run dev        # server + client together
npm test           # unit tests
npm run build      # production build
```

To try it inside Discord, expose the dev server with `npm run tunnel` (needs `cloudflared`) and point your Discord application's URL mapping at the tunnel.

## Status

Active development. Design notes for each world live in [`docs/`](docs/).
