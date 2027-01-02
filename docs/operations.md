# LorCiv: Operations

What is done again and again on the server. Installing is in [setup.md](setup.md).
What all five games share (Node, pm2, Ubuntu, reboots, logs, alerts) is in
[lorgames-server, operations.md](https://github.com/lorand77/lorgames-server/blob/main/docs/operations.md).

Everything runs as `lorciv`, after `sudo -u lorciv -i`, in `~/lorciv`, unless it
says `ubuntu`.

## Deploying

As `ubuntu` ([what it does](https://github.com/lorand77/lorgames-server/blob/main/docs/operations.md#deploying-the-games)):
```
cd ~/lorgames-server && git pull && bash deploy-games.sh lorciv
```

By hand, as `lorciv`:
```
cd ~/lorciv && git pull && npm ci --omit=dev && pm2 restart lorciv
```

A restart is safe at any moment: every accepted action is already in SQLite,
every active game is rebuilt when the server comes back, and a turn that ran
out while it was down is ended on the first sweep.

## Users

All safe while the app runs.

### Changing a password

There is no self-service reset.
```
npm run user:password -- <username>                           # asks twice, hidden
echo "<new password>" | npm run user:password -- <username>   # non-interactive
```

At least 6 characters, as when registering. Existing sessions stay logged in; to
kick them out, restart with a new `SESSION_SECRET` (logs everyone out).

### Deactivating
```
npm run user:deactivate -- <username>
npm run user:reactivate -- <username>
```

The user cannot log in, their sessions end at once, and open pages are disconnected
within 30 seconds. A seat in a live game is not touched: its turns run out on the
clock, and after three the AI takes it, as for any absent player. Nothing is
deleted, and reactivating restores the account.

### Deleting

For a deletion request (the privacy page promises one by email). No undo. First
make sure the request comes from the account's owner: there is no email on file, so
ask them to prove it from inside the account, e.g. by sending a chat message you
name in one of their games.
```
npm run user:delete -- <username>
```

It prints what will be kept and deleted and asks for the username. The account
becomes `deleted-<id>`, under which its games stay in the other players' records.
Its chat and sessions are deleted, its tables cancelled, its seats at other tables
released, and the username is free again.

It refuses while the user has a seat in a live game: deactivate them first, let the
clock hand the seat to the AI, then delete. A game with no clock never does that;
its other players can leave it. Copies in B2 backups expire with the backups.

## Backups

Every night `scripts/backup.sh` copies the database to `~/backups/` (kept 7 days)
and to the B2 bucket `lorciv-backups` (30 days; the privacy page allows up to 90).
By hand, any time:
```
scripts/backup.sh               # the same as the nightly job
sqlite3 data/lorciv.sqlite "VACUUM INTO '$HOME/backups/lorciv-backup-$(date +%F).sqlite'"   # local copy only
```

### Restoring
```
rclone copy b2:lorciv-backups/lorciv-backup-DATE.sqlite ~/backups/   # only if it isn't in ~/backups
pm2 stop lorciv
cp ~/backups/lorciv-backup-DATE.sqlite data/lorciv.sqlite
rm -f data/lorciv.sqlite-wal data/lorciv.sqlite-shm
pm2 start lorciv
```

## Monitoring

`/health` answers 200 when the app is up, the database reads, >10 % of the disk is
free and no turn is over a minute late; otherwise 503, with the reason in the log
(`health.failed`: `disk_low`, `turn_overdue` or `error`). `turn_overdue` names the
games that are stuck; `game.sweep_failed` or `game.persist_failed` lines above it
say why.

- The monitor's alert: the app, Caddy or the machine is down, or `/health` failed.
  Start with `pm2 list` and `pm2 logs lorciv --lines 100`.
- The heartbeat's alert: the nightly backup failed or didn't run. See
  `~/backups/backup.log`.
