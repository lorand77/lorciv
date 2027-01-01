# DEV environment

## general setup
- laptop/desktop
- OS (Windows)
- browser (Brave)
- VSC
- git
- WSL2
- Docker

## setup project
- folder with code in the OS
- open folder with VSC ("VSC project")
- Ctrl-Sh-P add dev container... (ubuntu)
- create git repo + publish to github

## install stuff
- install node+npm packages
- install claude code


### install node+npm
```
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs

npm config set ignore-scripts true
npm config set save-exact true
npm config set min-release-age=7

npm config set prefix ~/.npm-global
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
# close terminal and open a new terminal

npm install -g @socketsecurity/cli


socket wrapper on
npm install PACKAGE_NAME     ## routed via socket now


# if needed:
npm install PACKAGE_NAME --ignore-scripts=false
```

The wrapper aliases `npm` to `socket npm`. A leading backslash (`\npm`) skips the
alias and runs plain npm, without Socket's check. Four things the wrapper changes:
- It scans only packages that an install adds or changes in `node_modules`. For
  a full scan: `rm -rf node_modules && npm ci`, and look for
  `Socket npm found no risks` (not "no *new* risks").
- It adds `--no-audit` whenever `node_modules` exists, so `npm audit fix` fixes
  nothing. Use `npm audit fix --audit`.
- `npm rebuild` through it runs no install scripts, yet still reports success.
  Rebuild with `\npm rebuild ...`; the packages were already scanned when they
  were installed.
- Scripts (`npm test`, `npm run dev`, `npm start`) run under Node's permission
  model, allowed to write only in the project, npm's prefix and npm's cache.
  The tests put their database in the OS temp dir, so through the wrapper they
  fail with `ERR_ACCESS_DENIED`. Run scripts with `node --run test` (built into
  Node, no npm) or `\npm test`.

### install claude code
```
curl -fsSL https://claude.ai/install.sh | bash
```

or install the VSC extension

## run the app
```
npm ci             # installs exactly package-lock.json; wipes node_modules first

# Native modules (better-sqlite3, argon2) get their binary from their install
# script. Two gates block that script; the rebuild below clears both:
#   1. our global ignore-scripts=true  -> --ignore-scripts=false lifts it
#   2. npm's install-script allowlist -> already granted by "allowScripts"
#      in package.json (committed), so no `npm install-scripts approve` needed
# The backslash bypasses the socket alias, whose rebuild silently does nothing.
# Needed after every `npm ci`, since that deletes the compiled binary.
\npm rebuild better-sqlite3 argon2 --foreground-scripts --ignore-scripts=false

npm start
```

If `npm test` or `npm start` fails with "Could not locate the bindings file",
the rebuild was skipped or ran through the wrapper: run the `\npm rebuild` line.

## test in browser
open http://localhost:3001

## run the tests
```
node --run test    # or: \npm test
```
Plain `npm test` goes through the wrapper, whose permission model blocks the
tests' temporary database (see above).

## updating node and socket
npm is the version bundled with Node and is updated along with it.
```
sudo apt update && sudo apt install --only-upgrade nodejs

# socket, through the alias so socket checks its own update; if it trips over
# replacing itself mid-install, run it once as \npm install -g ...
npm install -g @socketsecurity/cli

# check: a full socket scan, the native rebuild and the tests
npm ci    # look for "Socket npm found no risks"
\npm rebuild better-sqlite3 argon2 --foreground-scripts --ignore-scripts=false
\npm test
```

--------------------------------------------------------

# PROD environment - ubuntu server

LorCiv shares its server with LorChess, LorConquest, LorSpeed and LorCraft. What
they share comes first and is in
[lorgames-server](https://github.com/lorand77/lorgames-server): its
[setup.md](https://github.com/lorand77/lorgames-server/blob/main/docs/setup.md)
has the machine, swap, Node, pm2, Caddy, the user `lorciv`, the nightly job and
log rotation. Here is what LorCiv itself needs (step 7 there).

`lorciv` owns the code, the database and its pm2 daemon, and has no sudo.
Commands starting with `sudo` run as `ubuntu`; everything else runs as
`lorciv`, after `sudo -u lorciv -i`.

## project code
```
sudo -u lorciv -i
git clone https://github.com/lorand77/lorciv.git
```

## configure environment

Create `.env` in the project dir. It is gitignored, and the `npm` scripts load
it at startup via `node --env-file-if-exists=.env` (nothing else reads it).

```
cd ~/lorciv

# generate a fresh secret:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

cat > .env <<EOF
SESSION_SECRET=<generated hex>
NODE_ENV=production
EOF

chmod 600 .env
```

- `SESSION_SECRET` — signs the session cookie. If unset, `src/config.js` falls
  back to a hardcoded dev default that is public in this repo; anyone who then
  obtains a session id (from logs or a DB backup) can turn it into a valid
  cookie. Use a different value per environment and never commit it. Changing it
  invalidates all existing sessions, i.e. logs everyone out.
- `NODE_ENV=production` — puts Express in production mode, and names the
  session cookie `__Host-lorciv.sid`, always `Secure` (`src/config.js`): a
  page on another `*.lorand77.dev` host cannot then plant a cookie of that
  name. The app must then be reached over HTTPS, through Caddy; a request
  straight to port 3001 over HTTP gets no session cookie and cannot sign in.
  Without it the cookie is `lorciv.sid`, as in development. Turning it on, or
  deploying the change that introduced the name (2026-10-11), signs everyone
  out once: their old cookie has a different name. npm never reads
  `.env`, so it does not make `npm ci` skip devDependencies: that is what
  `--omit=dev` is for. (Uncaught errors never send a stack trace to
  the client either way: `src/app.js` answers them itself.)

Everything else has a default and is read in `src/config.js`; put it in `.env`
only to change it:

- `PORT` — the HTTP port (default 3001; LorChess has 3000 on this machine, and
  Caddy proxies to 3001).
- `DB_PATH` — the SQLite file (default `data/lorciv.sqlite` in the project).
- `DEADLINE_SWEEP_MS` — how often expired human turns are ended (default 1000).
- `ABANDON_DAYS` — tables and games untouched this long are aborted (default 30).
- `CHAT_RETENTION_DAYS` — how long in-game chat is kept after a game ends;
  `-1` keeps it for ever (default 30).
- `LOGIN_MAX_FAILURES`, `REGISTER_MAX`, `AUTH_WINDOW_MS` — failed logins and
  new accounts allowed per client IP within the window (default 10, 5 and
  900000, i.e. 15 min); past that, 429 until the window moves on.
- `HASH_MAX_CONCURRENT` — how many password hashes or checks may run at once
  (default 2, one per vCPU); more get 503 "server busy" instead of waiting.
- `DEACTIVATION_SWEEP_MS` — how often sockets of accounts deactivated from the
  command line are disconnected (default 30000, i.e. 30 s).
- `LOG_LEVEL` — `silent`, `error`, `warn`, `info` or `debug` (default `info`);
  `debug` adds detail for an investigation. See "Logging" in `design.md`.

## run the app
```
npm ci --omit=dev
npm start
```

or better use pm2:
```
cd ~/lorciv
# node directly, not `npm start`: npm would stay in memory beside the game.
# The same command as "start" in package.json: when that changes, `pm2 delete` it,
# start it again with the new command, then `pm2 save`.
pm2 start node --name lorciv -- --env-file-if-exists=.env src/server.js

pm2 list                        # see all running processes and their status
pm2 logs lorciv                 # tail live logs
pm2 logs lorciv --lines 100     # show last 100 lines
pm2 restart lorciv              # restart the app (e.g. after deploying new code)
pm2 stop lorciv                 # stop without removing from pm2's list
pm2 delete lorciv               # remove from pm2 entirely
pm2 monit                       # live dashboard: CPU, memory, logs
```

After the first start `pm2 save` and `pm2 startup`, so that it comes back after a
reboot: [step 7](https://github.com/lorand77/lorgames-server/blob/main/docs/setup.md#7-each-game).

Updating Node, pm2 and Ubuntu, and rebooting, for all five games together:
[lorgames-server, operations.md](https://github.com/lorand77/lorgames-server/blob/main/docs/operations.md#updating-ubuntu).

### log rotation

Logs are kept for 14 days, as the privacy policy promises: change both together.
The number is in `server/logrotate.conf` of lorgames-server. Don't install
pm2-logrotate.

## https with custom domain (Caddy)

The site `lorciv.lorand77.dev` is in `server/Caddyfile` of lorgames-server. Its
HSTS line sends browsers that were there once straight to HTTPS for a year, for
this host only.

In production the app listens on 127.0.0.1 only. Port 3001 must stay closed to
the world: the app trusts `X-Forwarded-For` for its login throttling (see
`design.md`), which is only safe while every request comes through Caddy.

## deploying new code

As `ubuntu`; it shows what is new, asks, and puts the old version back if the
install fails ([more](https://github.com/lorand77/lorgames-server/blob/main/docs/operations.md#deploying-the-games)):
```
cd ~/lorgames-server && git pull && bash deploy-games.sh lorciv
```

By hand, as `lorciv`; a failed pull or install stops it before the restart:
```
cd ~/lorciv && git pull && npm ci --omit=dev && pm2 restart lorciv
```

`npm ci` deletes `node_modules` and reinstalls, so restart straight after.
Here ignore-scripts is not set, so the native modules build during `npm ci`. If
it ever is set on the server, add the `\npm rebuild ...` line from the dev
"run the app" section before restarting. Never `npm install` or `npm audit fix`
on the server: change dependencies in dev, test, commit the lockfile, deploy.

A restart is safe at any moment: every accepted action is already in SQLite,
every active game is rebuilt when the server comes back, and a turn that ran
out while it was down is ended on the first sweep.

## changing a user's password

There is no self-service reset flow. Run this in the project dir on the server
(same user the app runs as, so it picks up `.env` / `DB_PATH`). It is safe to run
while the app is up.

```
npm run user:password -- <username>
```

It prompts twice for the new password with echo off. The password is never
passed as an argument, so it does not land in shell history. Non-interactive
use (e.g. from a deploy script) reads the first line of stdin instead:

```
echo "<new password>" | npm run user:password -- <username>
```

Minimum length is 6, matching registration. The user's existing sessions stay
logged in; if they must be kicked out, restart the app with a new
`SESSION_SECRET` (logs everyone out).

## deactivating a user

Same place and same rules as above (project dir, app user, safe while running):

```
npm run user:deactivate -- <username>
npm run user:reactivate -- <username>
```

A deactivated user cannot log in (they are told the account is deactivated,
but only after typing the right password). Their sessions are ended at once;
open tabs are disconnected within 30 s (`DEACTIVATION_SWEEP_MS`). A seat they
hold in a live game is not touched: its turns run out on the table's clock and
after three the AI takes the seat, as for any absent player. Nothing is
deleted: the username stays taken, and reactivating restores the account.

## deleting a user

For a deletion request (the privacy policy promises one by email). Same place
and rules as above. There is no undo:

```
npm run user:delete -- <username>
```

It prints what will be kept and deleted and asks you to type the username back.
The account becomes `deleted-<id>`. It can't log in and appears nowhere; the
games it took part in stay in the other players' records under that name. Its
chat and sessions are deleted, tables it hosted are cancelled, seats it held at
other tables are released, and the old username can be registered again. If
the user holds a seat in a live game it refuses: deactivate them first, let the
turn clock hand the seat to the AI, then delete. A game with no clock never
does that; its other players can leave it. Copies in B2 backups expire with the
backups.

Before deleting, make sure the request really comes from the account's owner.
There is no email on file, so ask them to prove it from inside the account, for
example by sending a chat message you name in one of their games.

## backups

Every night `scripts/backup.sh` writes a copy to `~/backups/` and to B2, and
keeps 7 days here and 30 days there. The privacy policy says backups are kept for
at most 90 days; this keeps well within that. The bucket is `lorciv-backups`;
setting up rclone and the nightly cron line:
[step 8](https://github.com/lorand77/lorgames-server/blob/main/docs/setup.md#8-the-nightly-backups).

By hand, in the project dir:
```
scripts/backup.sh               # the same as the nightly job
sqlite3 data/lorciv.sqlite "VACUUM INTO '$HOME/backups/lorciv-backup-$(date +%F).sqlite'"   # local copy only
```

### restoring from B2

In the project dir:
```
rclone copy b2:lorciv-backups/lorciv-backup-DATE.sqlite ~/backups/   # only if it isn't in ~/backups
pm2 stop lorciv
cp ~/backups/lorciv-backup-DATE.sqlite data/lorciv.sqlite
rm -f data/lorciv.sqlite-wal data/lorciv.sqlite-shm
pm2 start lorciv
```

If the whole server is gone:
[lorgames-server, "If the server is lost"](https://github.com/lorand77/lorgames-server/blob/main/docs/operations.md#if-the-server-is-lost),
then restore as above.

## monitoring (Better Stack)

`/health` answers 200 when the app is up, the database reads, >10 % of the
disk is free and no turn is over a minute late; otherwise 503, with the reason
in `pm2 logs` (`health.failed`: `disk_low`, `turn_overdue` or `error`).
`turn_overdue` names the games that are stuck; `game.sweep_failed` or
`game.persist_failed` lines above it say why.

- Better Stack monitor on `https://lorciv.lorand77.dev/health`, every 3 min.
- Better Stack heartbeat, daily, 2 h grace, pinged by the nightly backup
  (keep its URL out of the repo).
