# Project history

What each phase found, fixed and decided. The phase plans themselves are in
the [implementation plan](https://github.com/tonkatommy/tommys-money-book/blob/main/docs/implementation-plan.md)
and the [design specs](https://github.com/tonkatommy/tommys-money-book/tree/main/docs/superpowers/specs).

## Where it stands

All planned phases (0 to 4c) are complete, running against real bank data
from 16/07/2025: at the Phase 3 go-live, 2,687 transactions across 11
accounts. Phase 3 was the go-live point, so the Excel tracker is now the
frozen pre-baseline archive.

The database fills itself: accounts and transactions sync from Akahu, dedupe
on Akahu's transaction ID, reconcile against the reported balance, categorise
themselves against the rule set, and log every run.

At go-live, **82% was categorised automatically**: 818 transfer legs paired
and 1,382 matched by rule, leaving 487 in the review queue. About half of
those were deliberate: transfer suggestions awaiting confirmation, and one
payee stream that needs a human to split it. All four tax questions the IR3
needs (rental income and expenses, business income and expenses by type, home
office eligible costs, GST turnover) are answerable from the tax tags.

Rolling 12-month business turnover was $822.50 as at 09/09/2026 against the
$60,000 GST threshold. That figure moves every day, which is why the app
shows it live at `/reports` rather than leaving it in a document.

## Phase 1: bank feeds

Reconciliation is clean: all 11 accounts sit at zero drift. Getting there
meant fixing a real bug. The check compared settled transactions against a
bank balance that already included unsettled card authorisations, so any
account with live card activity showed permanent drift. A warning that is
always on is a warning nobody reads, and it would have buried a genuinely
missing transaction in noise.

## Phase 2: categories

Phase 2 overturned one of the plan's assumptions. It expected the category
list to be built from Akahu's suggested categories; in reality only 32% of
transactions carry any Akahu enrichment and **none of the income does**.
Akahu's enrichment only fires on card spending, so descriptions had to carry
the work instead.
[phase-2-discovery.md](https://github.com/tonkatommy/tommys-money-book/blob/main/docs/phase-2-discovery.md)
has the evidence,
[phase-2-design.md](https://github.com/tonkatommy/tommys-money-book/blob/main/docs/phase-2-design.md)
the decisions.

## Phase 3: MVP

Shipped in three parts.

- **3a**: authentication and the transaction list.
- **3b**: the budget, which redefined "dashboard" as the pay-period surface,
  on the grounds that a screen showing what you spent without saying what you
  *meant* to spend is a report rather than a tool.
- **3c**: `/reports`, which is that report: FY income and expenses per book,
  a ranked category breakdown, the month-by-month view, and the rolling GST
  turnover monitor.

That leaves the app carrying two date regimes on purpose. `/budget` runs 20th
to 19th because the question is "how much until payday?"; `/reports` runs
01/04 to 31/03 and a rolling twelve months because IRD says so. They will
never agree, so every reports figure prints its literal date range beside it.

3c also fixed the GST turnover window, which compared a UTC-midnight date
against the current instant and so dropped today's business income for the
first twelve hours of every NZ day.

## Phase 4a: IR3 pack (16/09/2026)

`/reports/ir3` reads both books at once rather than using the usual `?book=`
toggle, because an IR3 return is one document, not a per-book one. Cashel St
rental and other personal income sit in PERSONAL, Tommy Tinkers in BUSINESS,
and the home office deduction spans both by tax tag.

It also adds the one form in the app that isn't a category or a transaction:
the Ray White management fee and the ASB mortgage interest, entered once a
year, because the bank feed structurally cannot see either. Leaving one blank
doesn't quietly borrow the bank-fed total as if it were correct. The mortgage
payments category is excluded from the deductible total entirely until the
interest is confirmed, which is the safe direction to be wrong in on a
document going to IRD.

AIA's taxable treatment, the 50% entertainment limit, and the mortgage
interest figure itself are still open questions for the accountant; the
report states them as caveats rather than picking an answer.

## Phase 4b: budget history

`/budget/history`: six complete pay periods of budget against actual,
per-category consistency, and adjustment hints, with a trend chart layered
over the table.

## Phase 4c: savings goals (02/10/2026)

`/goals`. A goal is measured by its account's Akahu balance, and nothing
about progress is stored, so a goal is reconciled against the bank every day
and can't drift from it. At most one active goal per account, enforced by a
partial unique index (Prisma's `partialIndexes` preview), because two goals
on one bucket would each count the whole balance while every figure still
matched the bank.

It's display only: nothing on `/budget` changes. Archived goals can be
deleted; active ones can't. Review before merging caught two pace errors that
made a goal look better than it was (a period already paid counted as one
still to pay, and a dormant bucket's history measured from its first
deposit). Both are fixed and unit-tested.

That completed Phase 4 as planned.

## Since then

The UI was rebuilt on the Money Book design canvas
(`src/app/design.css`), and an in-app clickable tour was added at `/guide`.
