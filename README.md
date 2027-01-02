# LorCiv

A multiplayer web version of Civ Lite, a small turn-based 4X game on a hex map:
up to four seats per game, each a signed-in person or an AI. Games may take
minutes or days.

**Play:** https://lorciv.lorand77.dev

![A game's replay at turn 93: Rome, Greece and Babylon on the hex map, with the scores and the replay controls](screenshot.png)

## Features

- Tables in the lobby: open a table, let people take seats, start when ready
- Turn-based play against people and AI, with the whole game on the server
- Turn timers from one minute to three days; missed turns hand the seat to the AI
- Games survive reloads and server restarts
- Game replays, spectating, in-game chat and "your turn" notifications
- Friends, player profiles, achievements and a leaderboard

## Stack

Node.js 24, Express 5, Socket.IO and SQLite (better-sqlite3) on the server;
vanilla JavaScript in the browser, with no framework and no build step. Browser
and server load the same game engine (`src/shared/`), so the server checks every
action.

## Run it locally

```sh
npm ci
npm rebuild better-sqlite3 argon2 --foreground-scripts --ignore-scripts=false
npm run dev    # http://localhost:3001
npm test
```

## Docs

- [docs/design.md](docs/design.md): architecture and the reasons behind it
- [docs/setup.md](docs/setup.md): installing and running, dev and production
- [docs/operations.md](docs/operations.md): deploying, users, backups and restore
- [docs/CLAUDE.md](docs/CLAUDE.md): conventions for working in the repo

## License

MIT, see [LICENSE](LICENSE). The `better-sqlite3-session-store` dependency is
GPL-3.0-only and is used as a dependency, never copied.
