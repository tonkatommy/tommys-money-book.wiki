# When something looks wrong

The characteristic failure of this app isn't a crash. It's a number that is
quietly wrong while every total still balances. Most of the rows below are
some version of that.

| You see | Likely cause | Do this |
| --- | --- | --- |
| Figures seem low | Uncategorised transactions, or an unmapped account | Follow the warnings at the top of Budget |
| A number hasn't changed since yesterday | The sync didn't run (host asleep, worker stopped) | Check Sync status. The worker catches up by itself on startup if the last good sync is over 36 hours old. |
| "Database unreachable" on Sync status | Postgres is down | `docker compose up -d db` |
| An account shows persistent drift | A missing or doubled transaction | Compare that account against the bank statement |
| A transfer counted as income | The pair isn't confirmed yet | Transfers screen, or the CLI for contested ones |
| "Your session has expired" on save | The 30-day session ran out mid-form | Reload, sign in, submit again |
| Can't stay signed in from another device | Using plain HTTP | Use the HTTPS address. See [Deployment](Deployment#why-plain-http-wont-log-you-in). |
| "Login is unavailable. Check server logs." | `APP_PASSWORD` or `SESSION_SECRET` not set for the app container | Set both in `.env` and restart the app |
| Cash entry fails to save | Cash accounts don't exist yet | Run `npm run accounts:seed-cash`; startup doesn't create them |
| A category you picked was refused | It belongs to the other book | Choose a category from the transaction's own book |
| nginx won't start | No certificate yet | See [Deployment](Deployment#https) |
