# ChessArena Database

This repository contains the Supabase/PostgreSQL schema, compatibility patches,
and migration runner.

## Files

- `sql/schema.sql` — canonical schema for a new or fully reviewed setup.
- `sql/fix_matchmaking_and_seed_puzzles.sql` — compatibility patch for existing
  projects, including game/profile fixes, clubs, messaging, and starter puzzles.
- `sql/fix_instant_matchmaking.sql` — serialized matchmaking queue operations,
  active-game indexes, and stale-entry cleanup.
- `sql/player_intelligence.sql` — fixed +8/-8 ChessArena ratings, separate
  Bullet/Blitz/Rapid/Classical ratings, rating history, achievements, and
  player insights support.
- `sql/game_invitations.sql` and `sql/fix_game_invitations.sql` — game invitation
  schema and compatibility migration.
- `sql/shareable_game_challenges.sql` — expiring friend challenge links and
  atomic game assignment.
- `sql/fix_private_game_access.sql` — participant-only game reads and filtered
  Supabase Realtime publication setup.
- `scripts/migrate.js` — applies the canonical schema, player-intelligence
  setup, and race-safe matchmaking using a Postgres `DATABASE_URL`
  inside a transaction; it also exposes a separate friend-play migration set.

## Existing Supabase project

Review the SQL before applying it. For an existing installation, run
`npm run db:fix-friend-play` or apply the compatibility SQL in the Supabase SQL
Editor; do not blindly run the complete schema over production data. Test
changes in staging first. The friend-play migration set applies game/profile
compatibility, serialized matchmaking, invitation RPCs, and shareable challenge
RPCs in one transaction.
For the format-specific ratings and rating history, run
`sql/player_intelligence.sql` in the SQL Editor. It is safe to rerun when
applying updates such as rating-history read policies or new-player defaults.

## Migration runner

Requires Node.js 20.9 or newer.

```powershell
npm install
Copy-Item .env.example .env.local
```

For an IPv4-only network, use the project's **Session pooler** connection string
from the Supabase Dashboard's **Connect** dialog. Copy its host and
`postgres.<PROJECT_REF>` username exactly; do not substitute the direct
`db.<PROJECT_REF>.supabase.co` endpoint. Download the database root certificate
from **Database Settings > SSL configuration** and set `sslmode=verify-full` and
`sslrootcert` in `DATABASE_URL` to that certificate's local path, as shown in
`.env.example`. URL-encode reserved characters in the database password and in
the certificate path. Keep the certificate outside version control.

The migration runner loads `.env.local` from its current working directory via
Next.js environment loading. Run npm commands from this repository directory;
an existing Windows process environment variable named `DATABASE_URL` takes
precedence over the file. Then run:

```powershell
npm run db:migrate
```

For friend-game and matchmaking support on an existing database, run
`npm run db:fix-friend-play` after reviewing the compatibility migrations. The
runner does not enable Supabase Realtime; apply the participant-only game-access
migration separately when configuring the frontend.

`DATABASE_URL` is a privileged secret. Never put it in frontend variables,
commit it, or share it in chat.
