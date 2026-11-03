# Screens

Every screen, what it's for, and what its figures mean. Terms in bold are
defined in the [Glossary](Glossary).

## Budget (`/budget`)

The daily check. Before any budget exists it shows a **first-run** screen
with your average spend per category over the last three pay periods. Choose
to build the budget from those averages and it opens Set budget with every
figure filled in. Nothing is saved until you press Save.

Once a budget exists:

- **Safe to spend today** is money in the bank, minus bills that haven't come
  out yet, minus everyday budgets you haven't touched. Under it is the same
  figure per day until payday.
- **Ahead / behind pace**: everyday spending so far against a mark showing
  where even spending would have you today, plus "if you carry on at this
  rate", a projection to the end of the period.
- **Everyday categories** are listed worst pace first. "Spent · not budgeted"
  means there's spending but no budget yet. Tap a category for its detail
  page: the daily spending pattern, its transactions, and a trend chart.
- **Bills still to hit** lists unpaid fixed bills by due date. "Estimate"
  means the amount is a guess from past bills.
- Two warnings can appear at the top. Read them first, because both mean
  every figure is understated:
  - *N transactions have no category*, with a link to fix them.
  - *N accounts are not assigned to a set of books*: run
    `npm run accounts:map`.

At the bottom: next payday, **How past periods went**, and (personal book
only) **Savings goals**.

## Set budget (`/budget/setup`)

- One amount per category, saved together with a single **Save**.
- Tick **fixed** and give a due day for bills. **Pin all N bills** fills
  these in from bills the app has noticed recurring.
- **Pay cycle**: the day of the month payday lands on, which starts each
  period, and **Show half a period at a time**. Paid monthly but find a
  month's money hard to pace? That option halves what Safe to spend shows, so
  you see one fortnight at a time. It's display only: no stored figure
  changes.

A budget carries forward. A category without a new figure this period uses
its most recent one, so you only change what changes.

## Month end (`/budget/review`)

Last period, category by category, with one decision each:

- **Keep**: the same budget again.
- **Carry**: the same budget plus what you underspent, or minus what you
  overspent ("Repay"), for this period only.
- **Match**: set the budget to what you actually spent.

Decisions apply to the current period. Last period's figures are never
rewritten, so you can reopen the review and still see what was budgeted at
the time.

## How past periods went (`/budget/history`)

The last six *complete* pay periods against budget, with the running one left
out. Halfway through a period everything looks under budget, which tells you
nothing. It shows which categories run over every time and which are padded,
with an adjustment hint where the pattern is consistent. The chart needs
JavaScript, but the table under it holds every number.

## Transactions (`/transactions`)

- **Default view**: the current pay period. Each row shows what it did to the
  budget, for example "$108.60 left in Groceries".
- **Filter**: search payee or description, account, category, a from/to date
  range, and **Needs a category**. Filters live in the address, so a filtered
  view can be bookmarked. With a custom date range the "left in…" figures are
  hidden, because they only mean something within a pay period.
- **Badges**: *cash* (you typed it in), *transfer* (part of a confirmed
  pair), *Needs a category*.
- **Bulk categorise**: tick rows, pick a category in the bar at the bottom,
  then **Apply to N selected**. Choosing "clear the category" removes it.
- **Tap a row** for its detail page:
  - *What the bank says*: the facts, read-only for bank rows. It also shows
    what Akahu called it and who decided the category: you, a rule, or a
    confirmed transfer.
  - *Category*: change it here. Saving marks the row as decided by hand, so
    no rule or sync will ever change it back.
  - *Notes*: anything the bank's description doesn't say, such as which job
    it was for or who to split it with.
  - *Entry*: cash entries only. Edit date, description, payee and amount.
- **Add cash entry**: choose the book, date, description, amount and
  direction (in or out), plus an optional category. It's saved to that book's
  Cash account. The category must belong to the book you chose, and a
  mismatch is refused.

## Transfers to confirm (`/transfers`)

Lists suggested pairs that need a human. Pairs the app can prove, such as ANZ
transfers where each side names the other account, don't appear here. Sync
doesn't save these tier-1 pairs on its own: after importing new transfers,
preview them with `npm run transfers:detect`, then run
`npm run transfers:detect -- --confirm` to save the deterministic pairs.

- **High / Medium / Low confidence** groups are *uncontested*: each outgoing
  payment has exactly one possible match. One button confirms the whole
  group.
- **Contested** pairs have no button on purpose. One outgoing payment has two
  or more possible matches on the same day for the same amount. A standing
  order and a flatmate's payment are the classic case, and picking the wrong
  one would quietly erase real income. Run `npm run transfers:detect` to see
  them. It prints a `transfers:confirm` command for each one. Run it to
  preview; after checking the pair, append `--confirm` and run it again to
  save.
- **Owner, not transfer** marks a pair that crosses books. It's money between
  you and the business, not a transfer.

An unconfirmed transfer is being counted as income on one side and spending
on the other, so clear this queue regularly.

## Reports (`/reports`)

Per book, per financial year. Pick the year with the selector.

- **Reports** (index): money in, money out and net for the FY, plus the **GST
  registration monitor**, which compares business sales over the last 12
  months against the $60,000 threshold.
- **By category**: income and expenses ranked separately, with each one's
  share.
- **Month by month**: twelve calendar months of income, expenses and net. The
  current month is marked as partial.

### IR3 pack (`/reports/ir3`)

Covers both books at once (the book toggle has no effect here). Sections:
*Rental — Cashel St*, *Tommy Tinkers*, *Other taxable income* and *Home
office* (eligible costs × 12.57%).

Two figures the bank feed can't see are entered here once a year: the **Ray
White management fee** and the **ASB mortgage interest** from the loan
statement. Leave either blank and the report says so loudly. Mortgage
repayments stay out of deductible expenses until the interest figure is
entered. **Export** downloads the pack as an `.xlsx`.

Read every warning before passing figures on. The 12.57% rate is only
verified for FY2027, and any other year is flagged. The open questions (AIA
treatment, the 50% entertainment limit) are printed as caveats for your
accountant rather than answered.

## Savings goals (`/goals`)

Personal book only. A goal is one savings account, a target amount and,
optionally, a target date. Progress *is* the account's bank balance, so
nothing about it is stored separately and it can't drift from the bank.

- **New goal**: name, account, target and target date. The date must be in
  the future when you create the goal.
- Each goal shows how much is still to go and, with a date, what you need to
  put in each pay period. It also shows your average over recent periods and
  a projected finish date.
- The goal's own page lists the pay periods behind that average, so you can
  check it by eye.
- **Archive** a finished goal. Only archived goals can be **deleted**, and
  deleting needs a confirmation box ticked first.
- One active goal per account, because two goals on one account would both
  count the whole balance.

Goals are display only. They don't change anything on the Budget screen.

## Sync status (`/sync`)

Is the database still filling itself? A sync that has quietly stopped looks
just like one with nothing new to import, so check here when numbers look
stale.

- **Accounts**: balance, book, and badges. *balanced* means zero drift.
  *drift $x* is a mismatch, which turns red if it persists. *needs mapping*
  means no book is assigned. *needs re-consent* means the Akahu connection
  has lapsed. *$x pending* is normal on card accounts.
- **Recent sync runs**: when each ran, success or failure, new rows, and
  "already held". Some "already held" rows are healthy, because each sync
  re-reads the last seven days to catch late-posted transactions.
- Alerts at the top flag a sync that's overdue or failing.
