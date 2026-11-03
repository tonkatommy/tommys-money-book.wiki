# Commands

Every script that writes is dry-run by default and needs `--confirm` to
actually change anything.

## Syncing

| Command | What it does |
| --- | --- |
| `npm run akahu:probe` | Read-only: which accounts Akahu sees, and how far back each bank's history reaches. Writes nothing. |
| `npm run sync:baseline` | One-off full-history pull. Safe to re-run; dedupe means a second run imports nothing. |
| `npm run sync:daily` | One incremental sync. Same code path the worker runs. |
| `npm run accounts:map` | List accounts, or assign one to PERSONAL / BUSINESS. |
| `npm run accounts:seed-cash` | Create the per-book Cash accounts that cash entries are saved to. Startup doesn't do this. |

## Categories

| Command | What it does |
| --- | --- |
| `npm run categories:discover` | Read-only. What the money actually does: enrichment coverage, merchants and Akahu categories ranked by count and volume, and the normalised description keys with how many rules it would take to cover them. Where any re-shaping of the list starts. |
| `npm run categories:seed` | Push `src/lib/categories/definitions.ts` into the database. Idempotent. Add `--verify` for rule coverage, book consistency, tax-tag totals and the GST turnover figure. |
| `npm run categories:apply` | Run the rules. Dry by default; `--confirm` writes. Skips anything categorised by hand. |
| `npm run categories:review` | What the rules couldn't decide, grouped by normalised key: one line per decision, not one per transaction. |
| `npm run categories:recat` | Bulk move. `--from`/`--match`/`--book`/`--account`/`--direction` select, `--to` sets, `--confirm` writes. Marks rows MANUAL so the matcher won't undo them. |

## Transfers

| Command | What it does |
| --- | --- |
| `npm run transfers:detect` | Pairs ANZ internal transfers automatically (deterministic: both legs name each other), lists everything else as suggestions. `--confirm` writes the automatic tier. |
| `npm run transfers:confirm` | Confirm a suggestion: `--out <id> --in <id>`, or `--confidence HIGH` for every uncontested one at that level. |

## Backups

| Command | What it does |
| --- | --- |
| `npm run db:backup` | Take one now. The nightly job runs the same script. |
| `npm run db:backup:verify` | Restore the newest dump into a scratch database, count the rows, drop it. Never touches the live database. |
| `npm run db:backup:list` | What's currently retained. |

See [Backups](Backups) for what they protect and how to restore.

## Checks

| Command | What it does |
| --- | --- |
| `npm test` | Unit tests (Vitest, no database) for the pure logic: money, normalisation, sync window, reconciliation, rule matching, transfer pairing and more. |
| `npm run typecheck` | `tsc --noEmit`. |
| `npm run lint` | ESLint. |

## Fixing a category that's wrong

Two routes, and the difference matters.

**A one-off:**

```bash
npm run categories:recat -- --match "gas helensvi" --to "Vehicle — Fuel" --confirm
```

moves those transactions once and marks them `MANUAL`, so nothing will ever
re-categorise them. Good for one-offs and for things no rule could infer.

**Anything recurring:** add the rule to `src/lib/categories/definitions.ts`
instead, then re-seed and re-apply. That way future synced transactions are
categorised too, rather than arriving in the review queue every month.

Categories and rules are code rather than editable in the app, on purpose: a
rule change then shows up in a diff and gets reviewed like any other change.
