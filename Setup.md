# Setup

Voicey needs three things on your server: a voice channel members join, a category to hold the rooms it makes, and its own permission to move people. Setup creates all of that for you.

There are three ways to set it up. Pick one.

> **Who can do this:** the server owner, or a member with **Manage Server**, or someone you gave access to the command in the [dashboard](Dashboard).

---

## 1. `!setup` (fastest)

Run `!setup` in any text channel and react with the success emoji to confirm.

Voicey creates:

| Thing | Name |
| --- | --- |
| Category | `Voice Channels` |
| Voice channel inside it | `➕ Join to Create` |
| Control panel message | In the channel you ran the command in |

The control panel is a read-only panel explaining the prefix commands. It does not need reactions.

## 2. `!setup-wizard` (guided)

Run `!setup-wizard` and answer four questions. Reply `skip` to accept a default, or `cancel` to stop.

| Question | Default |
| --- | --- |
| Category name | `Voice Channels` |
| Join channel name | `➕ Join to Create` |
| Channel name template | `🔊 {user}'s Channel` |
| Empty room deletion delay | `60` seconds |

## 3. Dashboard

Open the [dashboard](Dashboard), sign in with Fluxer, pick the server, and use the Setup tab. You can either let Voicey create fresh channels, or point it at a voice channel and category you already have.

The dashboard also lets you choose a text channel for the "setup complete" announcement.

---

## New channels or existing ones?

| Mode | What Voicey uses | What `!delete-setup` removes later |
| --- | --- | --- |
| **New** (default, and both commands) | Creates its own category and join channel | The join channel, and the category because Voicey created it |
| **Existing** (dashboard only) | A voice channel and category you already have | The join channel, but **not** the category, since it is yours |

If you use existing channels, keep in mind that the voice channel you pick is deleted when the setup is removed. Pick a channel you are willing to lose.

---

## Changing settings after setup

| What | Command | Dashboard |
| --- | --- | --- |
| Prefix | `!prefix <new>` | Settings tab |
| Language | `!language <code>` | Settings tab |
| Empty room delay | `!delay <seconds>` or `!settings delay <seconds>` | Settings tab |
| Room name template | `!settings template <text>` | Settings tab |
| Everything at a glance | `!settings` | Settings tab |

Limits: the delay is a whole number from 0 to 3600 seconds. The name template is at most 32 characters.

---

## Removing setup

Run `!delete-setup` and confirm with the reaction. Voicey removes:

1. Every temporary room it is tracking, **including rooms people are sitting in**. They are disconnected and get no message from Voicey.
2. The ➕ Join to Create channel.
3. The category, **only if Voicey created it**.
4. The setup complete message.
5. Its saved settings for the server. Your language and prefix are kept.

From the dashboard, removing setup asks whether to delete the channels too. If you choose not to, only the saved settings are cleared.

`!delete-setup` is destructive by design. Treat it as a reset, not as a cleanup of one room.

---

## One setup per server

A server holds one setup at a time. If you run `!setup` again while the join channel still exists, Voicey refuses and points you at `!delete-setup`. If the join channel was deleted by hand, Voicey notices and lets you set up again.

## Next

- [Commands](Commands)
- [Permissions](Permissions) if anything fails during setup
