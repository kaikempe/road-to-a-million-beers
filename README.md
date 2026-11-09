# Road to a Million Beers 🍺

A WhatsApp bot and stats dashboard for a group chat that is counting its way to one million beers.
Members post a photo of each beer with a running number ("#885"); the bot reads the group, logs every
beer into SQLite and publishes a leaderboard, per-person pages, a head-to-head comparison and a live
"who's drinking right now" board to Netlify after every new beer.

**This repository is a showcase.** The source is private because the database, the member list and the
WhatsApp credentials belong to a real group chat. This page explains what the system does and the
engineering decisions behind it.

TypeScript · Node.js 20 · [Baileys](https://github.com/WhiskeySockets/Baileys) (WhatsApp Web protocol) ·
Fastify · Eta templates · SQLite (WAL) · pm2 · launchd · Netlify · about 8,400 lines · built with Claude Code

## How it works

```
WhatsApp group ──▶ Baileys listener ──▶ parse ──▶ sequence check ──▶ SQLite
                                                                       │
                                        Fastify + Eta dashboard ◀──────┘
                                                     │
                                      static export ─┴─▶ Netlify (debounced redeploy)
```

1. **Listen.** The bot links to WhatsApp as a device (QR pairing) and only lets messages from one
   configured group through; everything else is dropped before parsing or storage. It never sends messages.
2. **Parse.** Any photo, or text that looks like a beer (`47`, `#47`, `Bier Nr. 12`, `🍺47`), becomes a
   candidate with a number.
3. **Validate.** The number is checked against the running count (rules below).
4. **Serve.** All statistics are derived from the entries table; each new beer schedules a static export
   and a Netlify deploy, debounced so a burst of posts triggers one deploy.

## Engineering decisions worth reading

**Counting rules came from the data, not from guesses.** Members often post two photos of the same
bottle, and phones that were offline deliver old photos late. A first rule ("a reused number is a repeat
photo") silently lost four real beers, found only by auditing a chat export by hand. The rule now works on
time: the same person reposting a number within 90 minutes is another photo of that beer; later than that,
it is a new beer that reused the number. The 90-minute window comes from observed delivery gaps of 28 to
48 minutes; at 10 minutes the total ran 7 above the number the group itself was posting.

**Bursts don't set records.** WhatsApp stamps queued messages with their send time, so a backlog of
fourteen beers can arrive eight seconds apart. Totals count every beer, but records (best session, best
day) skip beers that arrive less than 5 minutes after the same person's previous one. The threshold comes
from the group's own spacing: same-person gaps cluster under one minute (uploads) and above fifteen (real
drinking, median 53 min).

**Edits and deletions are applied.** Correcting `929` to `928` rewrites the entry in place;
deleted-for-everyone messages stop counting; an edit that no longer looks like a beer goes to an admin
review queue instead of silently erasing a real beer.

**Re-importing history is idempotent.** After an outage, the chat export is imported again as the repair
path. A message is identified by sender plus exact second, never by its number (the one field that
legitimately changes), which removed 79 duplicate rows a number-based check had created. Corrections made by
hand outrank the export; corrections made in WhatsApp while the bot was offline are applied. Both are
reported, never applied quietly.

**Health means "would a beer posted now be counted?"** `GET /health` reports the listener's socket state
and returns 503 when the answer is no. Silence is not a signal (a quiet night is normal), so the watchdog
tracks the connection, not recent beers. A separate check looks for holes in the number sequence, because a
beer posted while the socket was down is gone for good, and raises a macOS notification to go and check.

**Fail loudly instead of retrying forever.** Some WhatsApp errors (401, 403, 405, repeated 500) mean the
session is rejected; retrying hid a two-day outage once while pm2 reported the process healthy. The
listener now stops and prints recovery steps, while the dashboard keeps serving. "Reconnect" re-reads the
credentials from disk, after a restart with the same credentials fixed a session that looked permanently
rejected.

**Backups that are actually valid.** The database runs in WAL mode, so copying the file is not a backup.
An hourly launchd job dumps it to SQL and commits only that file when it changed.

## Tests

Run against a throwaway database: ingest (edits, repeat photos vs. re-numbered beers, review resolution),
reporting rules (bursts vs. records, accumulating member warnings, missed-beer detection, hidden members) and
re-importing an export over a database that already holds the same messages.

## Pages

| Page | What it shows |
|---|---|
| Home | Leaderboard, milestone progress, trends, records, rivalries, monthly champions, heatmap, weekly recap |
| Person | One member's log, streaks, achievements, personal charts |
| Head-to-head | Cumulative race between any two members (client-side) |
| Live | Big-screen board of the current session, with a sound on each new beer |
| Review | Admin queue for posts without a readable number (password-protected, never published) |

Built by [Kai Kempe](https://github.com/kaikempe).
