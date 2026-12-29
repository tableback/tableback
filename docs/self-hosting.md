# Self-hosting Tableback

Each restaurant runs its own copy in its own Cloudflare account, on the free tier. On this path, nothing is shared with the author or with other restaurants. A one-command setup script and a "Deploy to Cloudflare" button are planned ([`setup.md` S-1–S-3](../maintainer/phases/setup.md)); until then the steps below are manual.

> The app is an early scaffold. These steps deploy a working API that answers `501` for unbuilt features.

## What you need

- A Cloudflare account (free) and the repo cloned locally.
- Node 22+ and pnpm 12.
- Optional: a [Resend](https://resend.com) account and a sending domain for real email. Without it, messages are logged and nothing is sent.

## 1. Log in and create the database

```bash
pnpm install
pnpm --filter @tableback/worker exec wrangler login
pnpm --filter @tableback/worker exec wrangler d1 create tableback
```

Copy the `database_id` it prints into `apps/worker/wrangler.jsonc` (replace the all-zeros placeholder). The id is not a secret, but it is yours, so keep it out of upstream pull requests.

## 2. Apply the migrations

```bash
pnpm db:migrate:remote
```

## 3. Set secrets and variables

Secrets (never commit these):

```bash
pnpm --filter @tableback/worker exec wrangler secret put OWNER_API_TOKEN   # openssl rand -hex 32
pnpm --filter @tableback/worker exec wrangler secret put RESEND_API_KEY    # only if MAIL_PROVIDER=resend
```

Variables in `apps/worker/wrangler.jsonc` under `vars`:

| Variable          | Meaning                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------- |
| `ALLOWED_ORIGINS` | Your web origin, for example `https://your-shop.pages.dev`. Comma-separated for several. |
| `PUBLIC_WEB_URL`  | Same web URL. Used to build unsubscribe links.                                           |
| `MAIL_PROVIDER`   | `console` (default, sends nothing) or `resend`.                                          |
| `MAIL_FROM`       | Verified sender when using Resend, for example `Your Cafe <hello@mail.example.com>`.     |

## Messaging channels

Tableback uses a **hybrid** messaging model so the free-tier promise holds while leaving room for richer channels:

- **Transactional messages** (reward codes, expiry reminders, birthday rewards, referral codes) go out by **email** via the mailer adapter (`console` or `resend`). These are the messages every customer needs to receive a code.
- **Marketing campaigns** (broadcasts, review asks, win-back) default to **email**, but can optionally be sent over **WhatsApp** when the operator enables it. WhatsApp is opt-in per deployment and per customer consent; it is never the default.

WhatsApp support is planned as an adapter alongside the mailer (`packages/mailer` pattern), not a replacement for it. Enabling it requires a Meta Cloud API app, business verification, and approved message templates — see the consent notes in `docs/privacy.md`. Operators who never enable it pay nothing and lose no functionality; campaigns simply go out by email.

## 4. Deploy

```bash
pnpm worker:deploy
```

Note the worker URL, then build and deploy the web app against it:

```bash
VITE_API_URL=https://tableback-worker.<your-subdomain>.workers.dev pnpm web:deploy
```

## 5. Check it

- `GET <worker-url>/health` returns `{"ok":true,...}`.
- Open `<web-url>/owner` and sign in with your `OWNER_API_TOKEN`.
- Print the QR code for `<web-url>/r/<your-shop-slug>` and put it on the tables.

## Upgrading

Pull the new version, run `pnpm install`, `pnpm db:migrate:remote`, then deploy the worker and web again. Migrations are additive SQL files in `packages/db/drizzle/`; read the release notes first.

## Free-tier limits

The free Workers, D1 and Pages tiers have daily request and storage caps, and Resend's free plan has its own sending limits. These change, so check the current limits on each provider's pricing page before you rely on them. A single restaurant should sit far below them.
