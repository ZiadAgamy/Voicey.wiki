# FAQ

---

### Voicey is in my server but nothing happens when someone joins the join channel

Run `!check`. It verifies that the setup exists, that the join channel and category still exist, and that Voicey has every permission it needs. The usual cause is that the join channel was deleted, or that the saved setup points at a channel that no longer exists.

---

### The room is created but the member is not moved in

Read the notice Voicey posts inside the new room. It names the cause:

- Voicey lacks **View Channel** or **Connect** in the destination room
- The member's top role is at or above Voicey's top role
- The member is an administrator
- The member is the server owner, which Fluxer never lets a bot move

Fixes for each are on the [Permissions](Permissions) page.

---

### `!invite` says it needs Create Invite

The bot was added before the invite link included that permission. Grant **Create Invite** to Voicey's role in the server settings, or re-invite Voicey with the current link. Details on [Permissions](Permissions).

---

### My room disappeared while I was in it

It should not. Rooms are deleted only when nobody is inside, after the deletion delay. Two things can remove an occupied room: someone ran `!delete` on it, or an admin ran `!delete-setup`, which removes every tracked room including occupied ones.

---

### Voicey does not answer my commands at all

Three things to check, in order:

1. **Prefix.** The server may not use `!`. Run `!prefix` to see it, or use the prefix you set.
2. **The command is disabled.** Check the Commands tab in the [dashboard](Dashboard).
3. **The command is restricted** to certain roles or members. The server owner and administrators always pass.

---

### `!check` shows a red item

Each line is a separate check. A red permission means Voicey is missing that permission in the join channel. A red setup item means the saved category or join channel is gone, so run `!delete-setup` and set it up again.

---

### Can I have more than one setup per server?

No. One category and one join channel per server. If you run `!setup` again while the join channel exists, Voicey asks you to remove the current setup first.

---

### Can I use my own category and voice channel?

Yes, from the dashboard Setup tab in "existing" mode. Note that the join channel you pick is still deleted if you remove the setup later, but your category is kept.

---

### Where is the data stored?

In `data/voicey.sqlite` next to the code. It holds server settings, the list of temporary rooms, trusted and blocked lists, and dashboard sessions. Back that folder up if you care about the settings.

---

### I updated the code, do the changes show up?

Not until the bot restarts. Voicey reads its settings from the database, but new code only runs after a restart. On hosts with auto update enabled, a restart is still needed for the new code to load.

---

### The dashboard will not load or I cannot sign in

Check three things: `DASHBOARD_ENABLED` is `true`, the port matches what your host exposes, and the OAuth2 redirect URI in the Fluxer developer portal is exactly `<DASHBOARD_URL>/auth/callback`. On the hosted dashboard at [voicey.bot](https://voicey.bot) none of that applies to you.

---

### Can I change Voicey's name and picture?

Yes, per server, from the dashboard Profile tab. Nickname, bio, avatar, and banner. See [Dashboard](Dashboard).

---

### Something is broken. Where do I report it?

Open an issue on [github.com/ZiadAgamy/Voicey/issues](https://github.com/ZiadAgamy/Voicey/issues), or ask in the [support server](https://fluxer.gg/JHqdSzV4). For a security problem, follow [SECURITY.md](https://github.com/ZiadAgamy/Voicey/blob/main/SECURITY.md) instead of opening a public issue.
