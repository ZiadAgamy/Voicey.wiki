# Commands

Voicey uses prefix commands. The default prefix is `!` and every server can change it with `!prefix`. Run `!help` in your server to see the list in your server's language, with disabled commands hidden.

Arguments in `<>` are required. Mentions and raw user IDs both work for user arguments.

---

## Setup commands

These need the server owner, **Manage Server**, or access granted in the [dashboard](Dashboard).

| Command | What it does |
| --- | --- |
| `!setup` | Creates the category, the ➕ Join to Create channel, and the control panel. |
| `!setup-wizard` | The same setup, asking for names, template, and delay as it goes. Alias: `!wizard`. |
| `!delete-setup` | Removes the whole setup after a confirmation. Aliases: `!deletesetup`, `!resetsetup`. |
| `!settings` | Shows the current setup, voice settings, and general settings. |
| `!settings template <text>` | Sets the room name template. `!settings template reset` restores the default. |
| `!delay <seconds>` | Sets how long an empty room waits before deletion. 0 to 3600. Alias: `!grace`. |
| `!language <code>` | Changes the server language. See [Languages](Languages). Alias: `!lang`. |
| `!prefix <new>` | Changes the prefix. 1 to 5 characters, no spaces, and no `<`, `>`, or `@`. `!prefix reset` restores the default. |

---

## Room commands

These run inside a temporary room and only its **owner** can use them, except where noted.

| Command | What it does |
| --- | --- |
| `!name <name>` | Renames the room. Up to 32 characters. Alias: `!rename`. |
| `!limit <0-99>` | Sets the user limit. `0` means unlimited. |
| `!privacy <lock\|unlock>` | Locks the room to allowed members, or opens it again. |
| `!add <@user>` | Lets a member always join this room. |
| `!block <@user>` | Blocks a member from the room and disconnects them if they are inside. |
| `!unblock <@user>` | Removes a block. |
| `!invite <@user>` | Creates a single-use invite that lasts one hour and sends it in a DM. The member is trusted at the same time. |
| `!kick <@user>` | Removes a member from the room. |
| `!ban <@user>` | Blocks the member and disconnects them. |
| `!unban <@user>` | Removes a ban. |
| `!transfer <@user>` | Hands ownership of the room to another member who is inside. |
| `!delete` | Deletes the room now, after a confirmation. |
| `!members` | Lists everyone in the room, marking the owner. Anyone in the room can run this. Alias: `!users`. |
| `!claim` | Takes ownership when the current owner has left the room. Anyone inside can try. |

If you run a room command outside a temporary room, Voicey tells you that you need to be in one.

---

## Info commands

| Command | What it does |
| --- | --- |
| `!help` | The command list, filtered to what is enabled and in your language. |
| `!check` | Health and permission check for this server. Needs Manage Server. Aliases: `!permissions`, `!health`. |
| `!ping` | Round-trip latency. |
| `!uptime` | How long Voicey has been running. |
| `!botinfo` | Servers, active rooms, uptime, prefix, and languages. |

---

## Access control

Every command can be switched off, or limited to certain roles or members, from the dashboard's Commands tab. The rules:

- A disabled command is refused with a message and hidden from `!help`.
- If a command has no role or member restrictions, everyone can use it.
- If it has restrictions, the server owner and administrators always pass.
- Granting a member or role access also lets them run setup level commands without Manage Server.

This is the way to let a trusted moderator run `!setup` without giving them Manage Server across the whole server.
