# Self-Hosting

Voicey is open source under the MIT license, so you can run your own copy, including against a self-hosted Fluxer instance.

---

## Requirements

- **Node.js 22.13 or newer.** Voicey uses the built-in `node:sqlite`, so there is no native database build step.
- A bot token from the Fluxer developer portal.

---

## Install

```bash
git clone https://github.com/ZiadAgamy/Voicey.git voicey
cd voicey
npm install
cp env.example .env      # the file in the repo is env.example, not .env.example
```

Put your token in `.env`:

```bash
FLUXER_BOT_TOKEN=your-token-here
```

Then:

```bash
npm start        # production
npm run dev      # restarts on file changes
```

---

## Environment

| Variable | Default | Purpose |
| --- | --- | --- |
| `FLUXER_BOT_TOKEN` | none | **Required.** Your bot token. |
| `BOT_PREFIX` | `!` | Default prefix for new servers. |
| `SUPPORT_SERVER_URL` | none | Invite shown in the welcome message. |
| `VOICEY_LOG_WEBHOOK_URL` | none | Webhook for logs, warnings, and errors. Treat it like a password. |
| `VOICEY_STATUS_EMOJI_ID` | none | Custom emoji shown next to the bot's status. |
| `VOICEY_IMAGE_*` | none | Optional embed thumbnails. Use permanent image URLs, not expiring CDN links. |
| `EMOJI_SUCCESS_ID`, `EMOJI_ERROR_ID` | none | Custom emoji for confirmations. |

Dashboard variables, all optional:

| Variable | Default | Purpose |
| --- | --- | --- |
| `DASHBOARD_ENABLED` | `false` | Start the dashboard inside the bot process. |
| `DASHBOARD_PORT` | `3000` | Port the dashboard listens on. |
| `DASHBOARD_URL` | `http://localhost:3000` | Public URL, no trailing slash. |
| `FLUXER_CLIENT_ID` | none | OAuth2 application client ID. |
| `FLUXER_CLIENT_SECRET` | none | OAuth2 application client secret. |
| `FLUXER_API_BASE` | `https://fluxer.com/api` | API base. Point it at your own instance to self-host Fluxer. |
| `FLUXER_OAUTH_AUTHORIZE_URL` | `https://fluxer.com/api/v1/oauth2/authorize` | Authorize endpoint. |
| `FLUXER_OAUTH_TOKEN_URL` | `https://fluxer.com/api/v1/oauth2/token` | Token endpoint. |

The OAuth2 redirect URI you register must be `<DASHBOARD_URL>/auth/callback`.

---

## Data

Everything lives in `data/voicey.sqlite`, created on first run. That includes server settings, the temporary room list, trusted and blocked lists, and dashboard sessions. Copy the folder to back it up, and never deploy over a live copy of it.

---

## Updating

```bash
git pull
npm install
# then restart the bot
```

New database columns are added automatically on start, so an update does not need a manual migration.

---

## Project layout

```
src/
  index.js       entry point
  commands/      one file per command
  services/      room lifecycle, controls, voice state
  db/            SQLite schema and queries
  i18n/locales/  translations (en, ar, de, es, fr)
  web/           the dashboard
```

`npm run check` runs a syntax check over every source file. It needs no dependencies installed beyond Node itself.
