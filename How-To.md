# How do I…

## Fix a transaction in the wrong category?

Just this once: open it from Transactions and change the category, or tick
several rows and bulk-apply one. If it keeps happening, add a rule instead
(see [Fixing a category that's wrong](Commands#fixing-a-category-thats-wrong))
so future syncs get it right.

## Clear everything uncategorised?

Use the link in the warning on Budget, or Transactions → **Needs a
category** → Apply. Work down the list with bulk categorise. Run
`npm run categories:review` to see the same queue grouped by pattern, which
shows where a new rule would cover many rows at once.

## Record cash I spent?

Use Transactions → **Add cash entry**, but only for cash spending that has no
recorded bank withdrawal. A withdrawal categorised as *Cash Withdrawals*
already counts as spending: adding the purchases it funded would count the
same money twice in Budget and Reports.

Before your first cash entry, run `npm run accounts:seed-cash` to create the
Cash accounts.

## See what the business spent between two dates?

Switch to **Business**, open Transactions, set From and To, then Apply.
Bookmark the resulting address if you'll want it again.

## Hand my accountant the IR3 figures?

Reports → **IR3 pack** → pick the FY → enter the management fee and mortgage
interest → read the warnings → **Export**.

## Check whether today's transactions are in?

Open **Sync status**. Look at the latest run and each account's "Last
synced". Banks post late, so a transaction from today may only arrive in a
day or two.

## Run a sync right now?

On the homelab:

```bash
docker compose exec worker npx tsx src/scripts/sync-daily.ts
```

On a dev machine, `npm run sync:daily`. Both run the same code as the
scheduled 7am sync.

## Deal with a new bank account?

It appears on Sync status as *needs mapping* after the next sync. Assign it a
book:

```bash
npm run accounts:map -- "Account name" PERSONAL
```

Its transactions can be categorised after that.

## Deal with "needs re-consent"?

Akahu's access to that bank has lapsed. Reconnect the bank at
[my.akahu.nz](https://my.akahu.nz). The next sync then catches up.
