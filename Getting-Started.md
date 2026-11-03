# Getting started

No Akahu tokens are needed to run this. The app ships with fixture data, two
years of fake transactions across a fake ANZ and BNZ account, and defaults to
it (`AKAHU_MODE=fixture`), so the whole sync pipeline works out of the box.

## Local dev on fixture data

```bash
git clone https://github.com/tonkatommy/tommys-money-book.git
cd tommys-money-book
cp .env.example .env
```

In `.env`, set at least:

| Variable | Why |
| --- | --- |
| `POSTGRES_PASSWORD` | Anything but `change-me`. Match it in `DATABASE_URL`. |
| `APP_PASSWORD` | The single shared login password. Without it the login page says "Login is unavailable". |
| `SESSION_SECRET` | Signs the session cookie. Generate with `openssl rand -base64 32`. |

Then:

```bash
npm install
docker compose up -d db
npm run db:migrate
```

Pull the baseline and assign each account to a set of books:

```bash
npm run sync:baseline
npm run accounts:map -- "BNZ Tommy Tinkers" BUSINESS
```

Build the category list, pair up the transfers, and run the rules:

```bash
npm run categories:seed -- --verify
npm run transfers:detect -- --confirm
npm run categories:apply -- --confirm
```

If you'll record cash spending, create the Cash accounts once:

```bash
npm run accounts:seed-cash
```

`npm run dev` serves the app at <http://localhost:3000>.

Every command is explained on [Commands](Commands).

## Going live with real Akahu data

1. Create a profile at [my.akahu.nz](https://my.akahu.nz), connect the bank
   logins, complete ID verification and 2FA, then create a personal app.
2. Put the two tokens in `.env` (gitignored) and set `AKAHU_MODE=live`. Or
   point `AKAHU_APP_TOKEN_FILE` and `AKAHU_USER_TOKEN_FILE` at Docker
   secrets, so the values never appear in the environment or in
   `docker inspect`.
3. Run `npm run akahu:probe` first. It's read-only, so it confirms the tokens
   work and shows what a baseline would import before anything is written.
4. `npm run sync:baseline`, then bring up the full stack to start the daily
   worker. See [Deployment](Deployment).

The tokens grant read access to every connected bank account. Never commit
them, never paste them into an issue, and rotate them from the Akahu
dashboard if you ever doubt one.

## Before opening a PR

```bash
npm test
npm run typecheck
npm run lint
```

The working agreement (branch naming, a design spec before each phase, the
testing policy) is in
[AGENTS.md](https://github.com/tonkatommy/tommys-money-book/blob/main/AGENTS.md).
