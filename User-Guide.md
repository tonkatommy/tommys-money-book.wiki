# User guide

How to use the running app day to day. [Getting Started](Getting-Started) and
[Deployment](Deployment) get it running; this covers everything after that.

New to the app? **How to use this app** (`/guide`) is a 14-step clickable tour
inside the app itself, with an example of each screen built from made-up
figures. It's at the foot of the sidebar on a desktop, and under More and at
the bottom of Budget on a phone. Each step is its own address
(`/guide?step=transfers`), so it works without JavaScript and any step can be
bookmarked.

## What it can do

- Pull every transaction from the connected ANZ and BNZ accounts through
  Akahu, once a day at 7am NZ time, with no CSV downloads.
- Check each account against the bank's own balance every day and flag any
  difference.
- Keep two sets of books, **Personal** and **Business** (Tommy Tinkers), that
  never mix.
- Categorise most transactions automatically with rules, and let you correct
  the rest by hand. A hand correction is never overwritten.
- Run a budget on the pay period (20th to 19th by default). It shows what is
  safe to spend today, whether you are ahead of or behind pace, and which
  bills haven't come out yet.
- Close each period with a one-click decision per category: keep, carry or
  match.
- Show how the last six complete pay periods went against budget.
- Pair up money moved between your own accounts, so it never counts as
  income or spending.
- Record cash spending the bank never saw.
- Report the NZ financial year (01/04 to 31/03) per book: by category, month
  by month, plus a live GST registration monitor.
- Build the IR3 pack (rental, business, other income and home office figures)
  and export it as an `.xlsx` for your accountant.
- Track savings goals against a savings account's real bank balance.
- Work on a phone or a desktop. Most screens work with JavaScript turned off;
  bulk categorisation needs JavaScript (categorise individual transactions
  from their detail pages instead).

## What it can't do, by design or not yet

| You might expect to… | What actually happens |
| --- | --- |
| Start a sync from the browser | The sync dot in the header opens the status page. It doesn't fetch anything. Syncs run on the worker's schedule, or from the command line (see [Run a sync right now](How-To#run-a-sync-right-now)). |
| Edit a bank transaction's date, amount or description | You can't. Those are the bank's record. You can change the category and add notes. Only cash entries you typed yourself are fully editable. |
| Delete a transaction | There is no delete, for bank rows or cash entries. |
| Split one transaction across two categories | Not supported. One transaction, one category. |
| Add, rename or delete categories and rules in the app | Categories and rules are code, in `src/lib/categories/definitions.ts`, loaded with `npm run categories:seed`. |
| Assign an account to a book in the app | It's a command: `npm run accounts:map`. Until that runs, an unmapped account's transactions can't be categorised. |
| Confirm every transfer suggestion from the Transfers screen | Only the uncontested ones. Contested pairs are deliberately CLI-only (see [Transfers](Screens#transfers-to-confirm-transfers)). |
| Bulk-apply an income or transfer category | The bulk bar on Transactions only offers expense categories. Set income categories one row at a time from the transaction's own page. |
| See pending card transactions | Only settled transactions are imported. Pending ones show as a total on Sync status and nowhere else. |
| See anything before 16/07/2025 | Akahu's history for these banks only goes back that far. Earlier years are in the old Excel tracker. |
| Set a savings goal on the business book, or one goal across several accounts | Goals are personal only, one account each, and one active goal per account. |
| File the IR3, run a GST return, or get tax advice | It prepares the figures and lists the open questions. Filing, and the judgement calls, stay with you and your accountant. |
| Reach it from the internet, or give someone their own login | It's single user and LAN/Tailscale only, with one shared password. |
| Switch between light and dark in the app | The theme follows your phone or computer's own light/dark setting. |

## Getting in

1. **Open it.** Browse to the homelab over HTTPS, for example
   `https://<host>.<tailnet>.ts.net` with a Tailscale certificate (connect to
   Tailscale first when away from home). On a dev machine it's
   <http://localhost:3000>. Phones use the same address. Plain
   `http://<host>:3000` from another machine won't work: the app is bound to
   localhost behind nginx, and the session cookie needs HTTPS. See
   [Deployment](Deployment#https).
2. **Sign in.** The password is whatever `APP_PASSWORD` is set to in `.env`
   (or the `APP_PASSWORD_FILE` secret). There's no username. A wrong password
   says "Incorrect password." and there's no lockout. If you were sent to the
   login page from a bookmark, you land back on that page after signing in.
3. **Staying signed in.** A session lasts 30 days on each device. **Sign out**
   is at the top right at every screen width. Use it on a phone you might
   lose.

If the login page says "Login is unavailable. Check server logs.",
`APP_PASSWORD` or `SESSION_SECRET` isn't set for the app container.

## Finding your way around

On a desktop the menu is a sidebar on the left. Below 768px wide it becomes a
tab bar along the bottom with four tabs and a **More** menu for the rest:

| Sidebar | Tab bar | Goes to | For |
| --- | --- | --- | --- |
| Budget | Budget | `/budget` | The home screen: am I alright this pay period? |
| ↳ How past periods went | More | `/budget/history` | The last six complete pay periods against budget |
| ↳ Savings goals | More | `/goals` | Savings accounts against their targets |
| Transactions | Spending | `/transactions` | Every transaction, filters, categorising, cash entries |
| Transfers | Transfers | `/transfers` | Moves between your own accounts, waiting to be confirmed |
| Reports | Reports | `/reports` | Financial-year figures, GST monitor |
| ↳ IR3 tax pack | More | `/reports/ir3` | The tax return figures, both books |
| Set budget | More | `/budget/setup` | Budget amounts, fixed bills, payday |
| Month end | More | `/budget/review` | Close last period and set this one |
| Sync status | More | `/sync` | Is the bank feed still arriving? |

Transactions and Spending carry a count of this period's transactions that
need a category.

The header on every screen shows:

- **Pay period**: the current period, say "20 Sep – 19 Oct", and the days
  until payday.
- **Personal / Business**: the book toggle. Switching keeps you on the same
  screen. The choice lives in the address (`?book=BUSINESS`), so you can
  bookmark a business view and the back button works as expected. A few
  screens have a fixed book and show a plain label instead: a category's
  detail page, savings goals (personal only), and Transfers and the IR3 pack
  (both books at once).
- **The sync dot**: green with the time of the last successful sync, an amber
  ring when a sync is overdue, a red diamond when the latest run failed. It
  links to Sync status.
- **Sign out**, at every width.

## Two calendars, on purpose

The budget screens run on **pay periods** (20th to 19th) because they answer
"how much until payday?". The reports run on the **financial year** and
**calendar months** because IRD says so. The two never line up, so August on
the Budget screen isn't the same August as in Reports. Every report figure
prints its exact date range next to it. Check that range before quoting a
number.

Next: [Screens](Screens) for each screen in detail, or [How To](How-To) for
common tasks.
