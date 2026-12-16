<div align="center">

<img src="admin-panel/public/logo-mark.svg" width="72" alt="" />

# Supbort.io

**Live chat for websites.** Visitors write from a chat bubble, the team answers from one shared inbox,<br/>and an assistant takes the questions the FAQ already covers.

![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=flat-square&logo=socketdotio&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-FF4438?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

[Features](#features) ·
[Add it to a site](#add-it-to-a-site) ·
[Architecture](#architecture) ·
[How it works](#how-it-works) ·
[Getting started](#getting-started) ·
[Testing](#testing)

</div>

<table>
<tr>
<td width="62%"><img src=".github/images/visitor-widget.png" alt="An online shop with the chat bubble open. The visitor asked about changing a delivery address and got an answer" /></td>
<td width="38%"><img src=".github/images/agent-inbox.png" alt="The same conversation in the agent's inbox, with priority, status, department and tags" /></td>
</tr>
<tr>
<td align="center"><sub>The visitor, on the shop's own website</sub></td>
<td align="center"><sub>The agent, in the inbox</sub></td>
</tr>
</table>

Supbort.io is a multi-tenant customer support product. A business signs up, adds its websites, invites its team and pastes one script tag. From there it has a real-time inbox, routing and response targets, automation, reports, a help center, billing and a public API.

## Features

**For visitors**

- A 26 KB (gzip) chat bubble that opens a connection only when the visitor opens it
- Eight languages: English, Turkish, German, French, Spanish, Dutch, Russian and Arabic, with right-to-left layout
- File sharing, typing and seen indicators, ratings, and the transcript by e-mail
- Pre-chat form, offline form, and replies that arrive by e-mail when they have left the page
- Lives in a Shadow DOM, so the site's CSS cannot break it and its CSS cannot leak out

**For the team**

- Shared inbox with assignment, internal notes, tags, snooze, merge, bulk actions, search and keyboard shortcuts
- Saved replies with `/`, team chat, departments with their own business hours
- Automatic assignment by department, skills and current workload
- First-reply and resolution targets with warnings and escalation
- Browser push on desktop and phone, even when the panel is closed

**For the business**

- An assistant that answers from the FAQ, the site's pages and uploaded PDFs, then hands over to a person
- Automation rules, and proactive messages based on page, time, scroll depth or exit intent
- Reports with a weekly heatmap, agent comparison, CSV and Excel export and a weekly e-mail
- Public help center, CRM pipeline, live visitor list, audit log
- Slack, Telegram and signed webhooks, plus a REST API with scoped keys
- Five roles, two-factor sign-in, Google sign-in, plans with enforced limits

## Add it to a site

Paste this before `</body>`. The key comes from the **Sites** page in the panel.

```html
<script src="https://your-domain.com/widget.js" data-site-key="YOUR_SITE_KEY" async></script>
```

That is the whole installation. If the page needs more control, the bubble has a small JavaScript API:

```js
SupportChat.open();
SupportChat.setLocale('de');
SupportChat.setAttributes({ plan: 'pro', cartTotal: 129 });

// Tell the team who is writing. userHash is signed by your own server,
// so nobody can pose as another customer from the browser console.
SupportChat.identify({ userId: '42', name: 'Hannah', email: 'hannah@example.com', userHash });
```

Conversations, visitors and FAQ entries are also available over REST:

```bash
curl "https://your-domain.com/api/v1/conversations?limit=20" \
  -H "Authorization: Bearer sk_live_..."
```

The full description is served at `/api/v1/openapi.json`. Ready-made packages for WordPress, Shopify and Google Tag Manager are in [`integrations/`](integrations).

## Architecture

<p align="center"><img src=".github/images/architecture.svg" width="100%" alt="The chat bubble, the agent panel and API clients reach the backend through Caddy. The backend uses PostgreSQL, Redis and disk or S3, and optional outside services" /></p>

The bubble, the panel and the backend are three separate builds. Visitors and agents use separate Socket.IO namespaces with separate authentication, and the two never share a credential.

PostgreSQL holds everything that matters. Redis connects the backend processes to each other, counts rate limits and keeps a short read cache. If Redis goes down, open chats keep working inside each process; in production, new sign-ins wait until it is back so that rate limits are never skipped. The outside services are optional: a missing key turns off that one feature.

| Layer | Technology |
|---|---|
| Chat bubble | TypeScript, no framework, Shadow DOM |
| Agent panel and website | React 18, Vite 8, Tailwind CSS, Radix UI, Recharts, i18next |
| Backend | Node.js 22, Express, Socket.IO with the Redis adapter, Pino |
| Data | PostgreSQL 16 with versioned SQL migrations, Redis 7 |
| Files | Local disk or any S3-compatible storage, images cleaned with Sharp |
| Assistant | Google Gemini over plain HTTPS |
| Billing | Paddle |
| Tests | Node test runner, Playwright, axe |

## How it works

### A message is stored once, even on a bad connection

<p align="center"><img src=".github/images/delivery.svg" width="100%" alt="A message whose confirmation is lost is sent again with the same id. The backend finds the stored row and confirms it, so the agent sees it once" /></p>

Every message carries an id made by the sender. The backend confirms a message only after the row is committed, so "sent" in the bubble means it is in the database. When a connection drops, the bubble sends the message again with the same id, and a unique index makes sure it stays one row, one message on screen and one notification. One visitor's messages are always handled in the order they were written.

### The assistant answers, or gets out of the way

It receives the visitor's latest question and the best-matching passages from the FAQ, the site's pages and PDFs. It must name the passage its answer came from. If it cannot, the answer is thrown away and a person takes over.

It also hands over when the visitor asks for a human, when the plan's limit is reached, or when the model is slow or unavailable. Once an agent joins, the assistant stays silent in that conversation.

Names, earlier messages and visitor details are never sent to the model. E-mail addresses, phone numbers and long numbers are masked first, and a message containing a card number, IBAN or Turkish ID number is not sent at all.

### Conversations find the right agent

New conversations go to online members of the right department, then to anyone online. Matching skills come first, and among those the agent with the least open work. The assignment locks the conversation and the agent's row in one transaction, so two conversations arriving together cannot push someone over their limit.

Each priority has a target, and a department can set its own:

| Priority | First reply | Resolution |
|---|---:|---:|
| Urgent | 5 min | 1 h |
| High | 10 min | 2 h |
| Normal | 15 min | 4 h |
| Low | 30 min | 8 h |

Agents get a warning when 80% of the time has passed. If nobody has replied when it runs out, the conversation moves to the next available agent.

<details>
<summary><b>Security</b></summary>
<br/>

- **Tenant isolation.** Queries are scoped to the workspace, and agents only see the sites they were given. A dedicated test suite tries to cross that line.
- **The site key is public, and that is fine.** A visitor session is issued only to pages on the site's allowed origins, and the same check runs again when the socket connects.
- **Sessions** live in an `httpOnly` cookie with CSRF protection. Sensitive changes ask for the password or second factor again.
- **Separate keys per purpose.** Sessions, upload proofs and stored secrets each use their own key derived from one root secret, which can be rotated without signing everyone out.
- **Stored secrets** such as authenticator keys and webhook addresses are encrypted with AES-256-GCM. API keys are kept only as hashes.
- **Uploads** are checked by content, not by file name. Images are decoded and written again, which removes location data, and attachments open only through signed links.
- **Webhooks** go only to public HTTPS addresses. The address is resolved once and pinned, so DNS tricks cannot point the server at its own network.
- **Logs** never contain message text, tokens or full e-mail addresses.

</details>

<details>
<summary><b>Webhooks</b></summary>
<br/>

Four events are available: `conversation.created`, `message.created`, `conversation.closed` and `rating.created`.

Each request is signed, and the signature covers the timestamp and the body:

```text
X-SupportIO-Signature: t=<unix seconds>,v1=<HMAC-SHA256 of "t.body">
```

A failed delivery is tried again after 1, 5, 15 and 30 minutes, then less often, for up to 24 hours.

</details>

<details>
<summary><b>Plans and limits</b></summary>
<br/>

| | Free | Pro | Enterprise |
|---|---:|---:|---:|
| Websites | 1 | 3 | 25 |
| Team members | 1 | 5 | 20 |
| Conversations per month | 100 | 2,000 | 20,000 |
| Assistant answers per month | 50 | 1,000 | 5,000 |
| Automation, CRM, integrations | – | ✓ | ✓ |
| Public API, audit log | – | – | ✓ |

The numbers live in one file, [`plans.ts`](backend/src/domain/plans.ts). The pricing page and the server read the same values, so what is sold is what is enforced.

</details>

## Getting started

You need Git, Docker and Node.js 22.12 or newer. No cloud account or API key is required.

```bash
git clone https://github.com/uhutsancar/support.io.git
cd support.io

node scripts/setup-env.mjs            # writes .env files with fresh local secrets
docker compose up -d --build --wait   # builds and starts everything
npm run demo:seed                     # optional: a workspace full of sample data
```

The first start takes a few minutes. Then open `http://localhost/en/login` and sign in with the sample account:

```text
owner@demo.support.io
Demo1234!
```

You can also register a new account. Mail is not really sent in development, so the verification link is in the backend log:

```bash
docker compose logs backend
```

### Optional services

Without these the feature is off or uses a local stand-in. Switches go in `.env`, which Docker Compose reads. Keys go in `backend/.env`. Both files are ignored by Git.

| Feature | `.env` | `backend/.env` |
|---|---|---|
| Assistant | | `GEMINI_API_KEY` |
| E-mail | `MAIL_PROVIDER=smtp` | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` |
| S3 storage | `UPLOAD_STORAGE=s3` | `S3_BUCKET`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` |
| Billing | `BILLING_ENABLED=true`, `PADDLE_WEBHOOK_SECRET`, `PADDLE_PRICE_PRO`, `PADDLE_PRICE_ENTERPRISE` | `PADDLE_API_KEY`, `PADDLE_CLIENT_TOKEN` |
| Google sign-in | `GOOGLE_SIGN_IN_TRANSPORT=google` | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| Browser push | `PUSH_TRANSPORT=web`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | |

<details>
<summary><b>If something does not start</b></summary>
<br/>

| Problem | Fix |
|---|---|
| `port is already allocated` | Change that port in `.env` and run `docker compose up -d --wait` again |
| The bubble does not show on a test page | The snippet's `src` must point to your local stack, and the page's address must be listed under **Sites** |
| `PostgreSQL schema is not ready` | A migration failed. The reason is in the first lines of `docker compose logs backend` |
| The sample workspace already exists | `npm run demo:reset` recreates it and leaves other accounts alone |
| A new dependency is not found | `docker compose down`, remove the two `node_modules` volumes, start again |

`docker compose stop` keeps your data. `docker compose down -v` deletes it.

</details>

## Testing

```bash
npm run install:all                        # once
npm run verify                             # types, lint, formatting, schema, translations, secrets
npm run verify -- --build                  # the same, plus builds and bundle size limits

npm run test:compose --prefix backend      # backend tests against the running stack
npm run test:stack --prefix e2e            # browser tests
```

The backend has more than 300 tests. They cover the things that break quietly: tenants reaching each other's data, two agents taking the same conversation, messages sent twice, Redis going away, replayed billing events. The browser tests walk through a visitor's and an agent's day in Chrome, with accessibility checks. The chat bubble is also tested in Firefox and WebKit, and at iPhone, Pixel and iPad sizes.

Both suites create accounts, so run them on a stack whose data you do not need.

## Project structure

```text
admin-panel/     React app: marketing site and agent panel
backend/
  src/routes/    REST API
  src/socket/    real-time handlers for visitors and agents
  src/services/  assignment, response targets, assistant, billing, integrations
  src/widget/    the chat bubble
  src/db/        queries, migrations, sample data
  tests/         backend tests
e2e/             browser tests
integrations/    WordPress, Shopify and Google Tag Manager packages
scripts/         setup, checks, deployment and backup
```

## Status

The product runs end to end on the local stack. There is no public deployment yet, and the WordPress, Shopify and Tag Manager packages are not published in their stores. Gemini, Paddle, Google sign-in and SMTP have been tested against stand-ins, not with live accounts.

<div align="center">
<br/>
<sub>Built by <a href="https://github.com/uhutsancar">Uhut Sancar</a></sub>
</div>
