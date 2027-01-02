# LorCiv: Setup

Installing LorCiv, on a development machine and on the server. What is done
again and again on the server (deploying, users, backups, alerts) is in
[operations.md](operations.md).

# Development

LorCiv is developed in an Ubuntu VM. How that is set up (Node, npm, Socket, VS
Code, Git) is in [lorvm](https://github.com/lorand77/lorvm), and so is the rule for
packages, nothing younger than 7 days:
[packages.md](https://github.com/lorand77/lorvm/blob/main/docs/packages.md).

## Run the app

```
npm ci
npm rebuild better-sqlite3 argon2 --foreground-scripts --ignore-scripts=false   # after every npm ci
npm test
npm run dev        # http://localhost:3001, restarts on changes
```

- "Could not locate the bindings file": the rebuild was skipped or ran through
  Socket. Run that line again.
- The database, `data/lorciv.sqlite`, is made on the first start.
- Settings are environment variables (table below); a file `.env` in the project
  folder is read if there is one.
- GitHub runs the tests too, after every push: see the repo's Actions tab.

# Production

First comes what all five games share, in
[lorgames-server, setup.md](https://github.com/lorand77/lorgames-server/blob/main/docs/setup.md).
This is its step 7 for LorCiv. Everything runs as `lorciv`, after
`sudo -u lorciv -i`.

## The code

```
git clone https://github.com/lorand77/lorciv.git
cd ~/lorciv
npm ci --omit=dev
```

## Configure

```
# generate a fresh secret:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

cat > .env <<EOF
SESSION_SECRET=<generated hex>
NODE_ENV=production
EOF
chmod 600 .env
```

- `SESSION_SECRET`: signs the session cookie. Without it a public development
  default is used, and a leaked session id could be turned into a valid cookie.
  Never commit it; changing it logs everyone out.
- `NODE_ENV=production`: the app listens on 127.0.0.1 only, and the session cookie
  works only over HTTPS, so through Caddy and not on port 3001.

Everything else has a default in `src/config.js`; put it in `.env` only to change it:

| Setting | Default | |
|---|---|---|
| `PORT` | 3001 | Caddy counts on it |
| `DB_PATH` | `data/lorciv.sqlite` | the SQLite file |
| `DEADLINE_SWEEP_MS` | 1000 | how often turns whose time has run out are ended |
| `ABANDON_DAYS` | 30 | tables and games untouched this long are aborted |
| `CHAT_RETENTION_DAYS` | 30 | chat is deleted this long after its game ends (`-1` keeps it); the privacy page says 30 |
| `LOGIN_MAX_FAILURES`, `REGISTER_MAX`, `AUTH_WINDOW_MS` | 10, 5, 900000 | failed logins and new accounts allowed per client address in the window (15 minutes); past that, 429 |
| `HASH_MAX_CONCURRENT` | 2 | password hashes at once (one per processor core); more get 503 |
| `DEACTIVATION_SWEEP_MS` | 30000 | how often open pages of deactivated accounts are disconnected |
| `LOG_LEVEL` | info | `silent`, `error`, `warn`, `info`, `debug`; see "Logging" in [design.md](design.md) |

## Start it

```
# The same command as "start" in package.json, without npm, which would stay in memory.
# When that one changes: pm2 delete lorciv, this line, pm2 save.
pm2 start node --name lorciv -- --env-file-if-exists=.env src/server.js
```

Then `pm2 save`, `pm2 startup` and the nightly backup, as in lorgames-server, steps 7
and 8.

## Logs

Logs are kept for 14 days, as the privacy page promises. The number is in
`server/logrotate.conf` of lorgames-server: change both together.
