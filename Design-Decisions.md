# Design decisions

The choices worth knowing about before reading the code. Several of them look
like bugs or over-engineering until you see the failure they prevent, and
that failure is almost always the same shape: a figure that is quietly wrong
while every total still balances.

The binding version of these rules, with the full reasoning, is the
[code-review skill](https://github.com/tonkatommy/tommys-money-book/blob/main/.github/skills/code-review/SKILL.md).
This page is the readable tour.

## Architecture

```text
┌─ Homelab (Docker Compose) ─────────────────────────┐
│                                                    │
│  ┌────────────┐   ┌─────────────┐   ┌────────────┐ │
│  │  Next.js   │──▶│ PostgreSQL  │◀──│ Sync worker│─┼──▶ Akahu API
│  │ (UI + API) │   │             │   │  (cron)    │ │
│  └────────────┘   └─────────────┘   └────────────┘ │
│        ▲               │                           │
│      nginx        nightly pg_dump ──▶ backup vol   │
└────────────────────────────────────────────────────┘
        ▲  LAN / Tailscale only, no port forwarding
```

The sync worker is its own container rather than a cron inside Next.js:
Next may run several server instances, and a schedule inside them would fire
once per instance.

## Money and dates

- **Money is integer cents.** Floats can't represent $0.10 exactly, so sums
  drift. `-$200.00` is stored as `-20000` and formatted at the edge, only
  through `src/lib/money.ts`. Expenses are stored negative and displayed
  positive, flipped once at the query boundary.
- **The NZ financial year (01/04 to 31/03) is derived from the transaction
  date**, not stored. The bounds are computed in TypeScript
  (`src/lib/reports/fy.ts`) and filtered on, rather than as the SQL
  expression the plan first called for: the pay period already solves the
  identical problem that way, and the result is unit-testable without a
  database.
- **"Today" is resolved in `Pacific/Auckland` first.** Transaction dates are
  stored at UTC midnight; comparing one against the current UTC instant drops
  today's rows for the first twelve or thirteen hours of every NZ day. Phase
  3c found exactly that bug in the GST turnover window.

## Ingestion and reconciliation

- **Akahu is the sole ingestion path.** On first connection the app pulls all
  available history as its baseline; the old spreadsheet is frozen as an
  archive, not migrated.
- **`externalId` dedupe** means a re-run sync can never double-import a
  transaction. It's enforced by a unique constraint, so the database refuses
  duplicates regardless of what the application believes.
- **The incremental sync window looks backwards.** Each run re-reads the last
  seven days rather than starting where the previous run finished. Banks post
  transactions late, and anchoring on run time would skip them permanently.
  Dedupe makes the overlap free.
- **Reconciliation needs an opening balance.** Akahu only reaches back about
  a year (to 16/07/2025 for these banks, against the two the plan hoped for),
  so "sum of stored transactions equals the bank balance" can never hold on
  its own. The balance that predates the earliest transaction is derived once
  at baseline; drift is measured against that from then on.
- **And it needs pending transactions.** The bank's reported balance includes
  card authorisations that haven't settled; the transaction feed contains
  only settled rows. Comparing one against the other gives permanent drift on
  any account with live card activity, so pending totals are fetched and
  subtracted. The pending rows themselves are never imported: their ids are
  unstable and their amounts change on settlement, which would poison
  `externalId` dedupe.

## Books and categories

- **Two sets of books, one database.** Every account and category belongs to
  either the personal or the business book, enforced on every write path
  rather than by discipline. An account with no book can't be categorised at
  all.
- **Categorisation is rules, not hand-sorting.** Bank descriptions carry a
  per-transaction reference that makes every row unique; normalising them
  away collapsed 1,786 uncategorised transactions to 184 distinct patterns.
  About 140 rules now categorise 82% of the baseline automatically.
- **A human decision is never overwritten.** `categorySource` marks whether a
  category came from a rule or a person. The matcher skips the second kind,
  so a correction survives every rule change and every daily sync. Otherwise
  the sync would quietly restore precisely the answer that was wrong, and the
  books would still balance.
- **Tax tags, not category names.** Categories carry tax tags (rental
  income/expense, business income/expense, home office) so year-end reports
  don't depend on what the categories happen to be called.

## Transfers

- **Transfers must be provable and net to zero.** Tier 1 (ANZ transfers where
  both legs name each other) is deterministic and automatic. Tier 2 is a
  suggestion that needs a human. Contested suggestions, where one payment has
  several plausible matches, are never auto-confirmed, because picking the
  wrong one erases real income. Tier 3 isn't attempted.
- **Cross-book pairs are OWNER, not TRANSFER.** Money from personal into the
  business is owner's funds to the business, which matters for its accounts.

## Budget and goals

- **A period with no budget rows isn't a zero budget.** Each category
  resolves to its most recent row on or before the period start, so a budget
  carries forward until you change it.
- **Divide-by-zero is guarded where real data hits it**: a zero budget, day 1
  of a period, and zero days left.
- **A savings goal stores no progress.** Progress is the account's own Akahu
  balance, the one figure reconciled against the bank every day, so a goal
  can't drift from the bank. A partial unique index allows one active goal
  per account: two goals on one bucket would each count the whole balance,
  and every figure would still match the bank.

## UI

- **Server components throughout, mutations as Server Actions on plain
  forms.** Screens work with JavaScript disabled. Every action re-checks the
  session, because a Server Action is reachable as a direct POST.
- **Book selection lives in the query string** (`?book=BUSINESS`), so the
  toggle is two links and needs no client state.
- **Charts are an enhancement, never the source of a number.** Recharts draws
  only the budget trend; it renders nothing without JavaScript, so there's
  always a server-rendered table carrying every figure underneath.
- **Missing data renders as missing**, never `$0.00`. Every total carries its
  date range, and every category says who decided it.
