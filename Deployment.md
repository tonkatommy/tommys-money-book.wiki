# Deployment

## Full stack

```bash
docker compose up -d --build
```

Five containers: nginx on :80 and :443, the Next.js app behind it, Postgres,
the sync worker (no exposed port; it only talks to Postgres and Akahu) and
the backup job. Only nginx listens on the LAN. The app and the db are bound
to `127.0.0.1`, so there is no plaintext side door past nginx.

On the homelab, migrations are applied by each deploy, straight after a
backup (see [Release-driven deploys](#release-driven-deploys)). Anywhere else
they are never run automatically; apply them with `npm run db:migrate`.

nginx needs a certificate before it will start.

## HTTPS

nginx terminates TLS and proxies to the app. It reads exactly two files,
`ops/nginx/certs/fullchain.pem` and `ops/nginx/certs/privkey.pem`, and doesn't
care what made them. That directory is gitignored apart from its `.gitkeep`.

### Tailscale certificate (recommended)

Every browser already trusts it. With MagicDNS and HTTPS enabled for the
tailnet:

```bash
sudo tailscale cert --min-validity 720h --cert-file ops/nginx/certs/fullchain.pem --key-file ops/nginx/certs/privkey.pem <host>.<tailnet>.ts.net
```

Then browse to `https://<host>.<tailnet>.ts.net`. These last 90 days, so
re-run it and `docker compose restart nginx` before they lapse.
`--min-validity 720h` is what makes a re-run actually renew: without it,
Tailscale hands back the cached cert as long as it hasn't expired yet, and
the restart changes nothing.

### Self-signed (LAN only)

The browser warns once and you accept it:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 825 -subj "/CN=moneybook" -keyout ops/nginx/certs/privkey.pem -out ops/nginx/certs/fullchain.pem
```

If 80 or 443 are already taken on the host (Pi-hole, another proxy), set
`NGINX_HTTP_PORT` and `NGINX_HTTPS_PORT` in `.env`.

### Why plain HTTP won't log you in

The session cookie is marked `Secure` in production, so the built app only
logs in over HTTPS (or on `localhost`, which browsers treat as secure). Plain
`http://<host>:3000` from another machine won't keep you signed in, and it
isn't reachable anyway, because port 3000 is bound to localhost. That's the
point.

## Release-driven deploys

Every pull request into main, and every merge to main, runs the tests,
typecheck and lint
([ci.yml](https://github.com/tonkatommy/tommys-money-book/blob/main/.github/workflows/ci.yml)).
Merging does not deploy. A deploy happens when you publish a release:

```bash
gh release create v1.4.0 --target main --generate-notes
```

or Releases, "Draft a new release" on GitHub, with a new `v*` tag on main.
Mark it as a pre-release and it won't deploy. The release list then doubles
as the record of what went live and when.

### What the workflow does

[deploy.yml](https://github.com/tonkatommy/tommys-money-book/blob/main/.github/workflows/deploy.yml)
re-runs the checks on the tagged commit, joins the tailnet as a throwaway node
tagged `tag:ci`, and SSHes to the homelab with a key that can do exactly one
thing: run
[ops/deploy/deploy.sh](https://github.com/tonkatommy/tommys-money-book/blob/main/ops/deploy/deploy.sh)
with that commit's SHA. The script:

1. checks the SHA is on `origin/main`
2. fast-forwards the checkout
3. builds the images
4. takes a backup
5. runs `prisma migrate deploy`
6. restarts the stack and checks it came up

If any step fails the job goes red and whatever was already running keeps
running.

There is no automatic rollback, and the script refuses to go backwards: a
release older than what the homelab is running fails rather than deploying.
If a deploy breaks something after its migration ran, decide by hand between
fixing forward with a new release and restoring the backup it just took
(`npm run db:backup:list`, then see [Backups](Backups)).

### One-time setup

On the homelab (Linux, with the repo already cloned and running as in
[Full stack](#full-stack)):

1. Generate a key used for nothing else. The private half goes to GitHub, so
   create it anywhere and delete it afterwards:

   ```bash
   ssh-keygen -t ed25519 -N "" -C moneybook-deploy -f moneybook-deploy
   ```

2. Add the public half to `~/.ssh/authorized_keys` of the user that owns the
   checkout (and is in the `docker` group), locked to the script. `restrict`
   turns off port forwarding, agent forwarding and the terminal:

   ```text
   command="/path/to/tommys-money-book/ops/deploy/deploy.sh",restrict ssh-ed25519 AAAA... moneybook-deploy
   ```

3. In the Tailscale admin console, add `tag:ci` to `tagOwners` and an ACL
   rule letting `tag:ci` reach the homelab on port 22 only. Then create an
   OAuth client with the `auth_keys` write scope and the `tag:ci` tag.

4. Create a GitHub environment called `production` (Settings, Environments),
   limit its deployment branches and tags to the branch `main` and the tag
   pattern `v*`, and give it:

   | Kind     | Name                 | Value                                                     |
   | -------- | -------------------- | --------------------------------------------------------- |
   | Secret   | `TS_OAUTH_CLIENT_ID` | from step 3                                               |
   | Secret   | `TS_OAUTH_SECRET`    | from step 3                                               |
   | Secret   | `DEPLOY_SSH_KEY`     | the private key from step 1                               |
   | Secret   | `DEPLOY_KNOWN_HOSTS` | output of `ssh-keyscan <host>.<tailnet>.ts.net`, run once |
   | Variable | `DEPLOY_HOST`        | `<host>.<tailnet>.ts.net`                                 |
   | Variable | `DEPLOY_USER`        | the user from step 2                                      |

5. Protect main (Settings, Branches) so nothing lands on it without a PR,
   and require the CI `verify` check to pass. A release can only deploy a
   commit already on main, so this is what stands between a PR and the
   homelab.

### Re-running or deploying by hand

To re-run a deploy without cutting a release (after fixing a full disk, say),
use "Run workflow" on the Deploy action, from main. That deploys the tip of
main, not the latest release. To deploy by hand from the homelab itself:

```bash
git fetch origin main && ops/deploy/deploy.sh "$(git rev-parse origin/main)"
```

## Security posture

- Read-only Akahu tokens stored as Docker secrets, never in the repo or database.
- LAN-only binding, remote access via Tailscale, HTTPS even on the local
  network. nginx terminates TLS; the app itself is bound to localhost.
- Nightly database backups on a separate volume, restore-tested weekly.
- Deploys reach the homelab over Tailscale with an SSH key that can only run
  the deploy script, and only for commits already on main. There's no
  self-hosted runner, so a fork's pull request has no route onto the box.
