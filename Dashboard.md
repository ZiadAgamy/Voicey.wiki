# Dashboard

Voicey has a web dashboard at [voicey.bot](https://voicey.bot). It is the easiest way to set the bot up and the only way to watch live rooms or change Voicey's profile.

---

## Signing in

1. Open [voicey.bot](https://voicey.bot).
2. Sign in with Fluxer. This is an OAuth2 login, so Voicey never sees your password.
3. Pick a server from the list.

You only see servers where you can manage the community, and the servers Voicey is already in are listed first. A server without Voicey shows a button to invite it.

If a server you can manage is missing from the list, press the refresh button next to the list.

---

## Tabs

### Setup

Create a setup without typing a command.

| Option | What it does |
| --- | --- |
| **New channels** | Voicey creates its own category and ➕ Join to Create channel. |
| **Existing channels** | You pick a voice channel to use as Join to Create, and optionally a category. Voicey will not delete a category you own. |
| **Announcement channel** | Optional text channel for the "setup complete" message. |

Removing the setup from here asks whether to delete the channels too. If you say no, only the saved settings are cleared and the channels stay where they are.

### Settings

Change the prefix, the language, the empty room deletion delay, and the room name template. Each field has the same limits as the command version.

### Live voice

A live view of every temporary room in the server: room name, owner, members inside, user limit, lock state, and how long it has been empty. Totals for rooms and members are at the top. It refreshes every few seconds while the page is open, and pauses when the tab is in the background.

### Commands

Switch a command off, or restrict it to specific roles or members. The rules:

- A command with no restrictions can be used by everyone.
- The server owner and administrators always pass.
- A member or role granted access can also run setup level commands without Manage Server.
- Clearing the rules restores the default for that command.

### Profile

Edit how Voicey appears **in your server**:

| Field | Limit |
| --- | --- |
| Nickname | 32 characters |
| Bio | 190 characters |
| Avatar | PNG, JPEG, GIF, or WebP, up to 8 MB |
| Banner | PNG, JPEG, GIF, or WebP, up to 8 MB |

Saves are rate limited to one every few seconds, so a fast double click will be refused with a short message.

---

## Running the dashboard yourself

The dashboard ships inside the bot and is off by default. To turn it on, set these in `.env`:

```bash
DASHBOARD_ENABLED=true
DASHBOARD_PORT=3000
DASHBOARD_URL=https://your-domain.example

# The same application as the bot
FLUXER_CLIENT_ID=
FLUXER_CLIENT_SECRET=
```

In the Fluxer developer portal, the OAuth2 redirect URI must be exactly:

```
<DASHBOARD_URL>/auth/callback
```

Hosts that provide a `PORT` variable, such as Railway or Render, will override the port automatically.

See [Self-Hosting](Self-Hosting) for the rest of the environment.
