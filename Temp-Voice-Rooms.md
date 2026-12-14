# Temp Voice Rooms

This page is the life of one room, from the moment someone joins the join channel to the moment Voicey deletes it.

---

## 1. A member joins ➕ Join to Create

Voicey creates a voice channel inside the setup category, gives the member permission to see and join it, and moves them in.

The room's name comes from the **name template**. The default is `🔊 {user}'s Channel`, so it becomes something like `🔊 Ziad's Channel`.

| Token | Replaced with |
| --- | --- |
| `{user}` | The member's display name |
| `{username}` | The same name, kept for older templates |
| `{count}` | The current member count |

Names are cut to 32 characters. Change the template with `!settings template <text>`, or reset it with `!settings template reset`.

Each new room also gets a small control panel message inside it, listing the commands and the current prefix.

---

## 2. The owner runs the room

Whoever created the room owns it. Owners can:

- Rename it with `!name`, change the limit with `!limit`, lock or open it with `!privacy`
- Allow people with `!add`, block them with `!block`, undo with `!unblock` and `!unban`
- Send a one-hour, single-use invite with `!invite`, remove someone with `!kick`, eject and block with `!ban`
- Hand the room over with `!transfer`, or delete it early with `!delete`

Anyone inside can see who is there with `!members`, and can `!claim` a room whose owner has left.

Voicey keeps two lists per room: **trusted** members, who can always join, and **blocked** members, who cannot. `!invite` and `!add` add to the trusted list.

---

## 3. The room empties

When the last member leaves, Voicey starts a timer. The room is deleted when the timer runs out, and the timer length is the **deletion delay**, 60 seconds by default (`!delay` or `!settings delay`). Set it to 0 to delete as soon as the room is empty.

A freshly created room gets a 60 second grace period before the empty check applies, so a room is never deleted in the same instant it was made.

If someone rejoins before the timer ends, the countdown is cancelled and the room carries on.

---

## 4. Special cases

| Situation | What happens |
| --- | --- |
| The **server owner** joins the join channel | The room is created, but Fluxer does not let a bot move the server owner. Voicey posts a notice in the join channel and inside the new room asking them to join it manually. |
| Voicey cannot move someone | The move is checked first. If Voicey lacks View Channel or Connect in the destination, or the member's top role is not below Voicey's, or the member is an administrator, Voicey skips the retry, logs one line naming the cause, and the room notice says the same thing. See [Permissions](Permissions). |
| The owner leaves but others stay | The room stays. Anyone inside can take it with `!claim`. |
| A room's channel was deleted by hand | Voicey notices on its next sweep and drops the record. |
| `!delete-setup` runs | Every tracked room is deleted, including rooms with people in them. Those members are disconnected with no message from Voicey. |

---

## Room naming and limits

| Setting | Range | Where |
| --- | --- | --- |
| Channel name | 32 characters | `!name`, or the template |
| User limit | 0 to 99, where 0 is unlimited | `!limit` |
| Invite lifetime | 1 hour, single use | fixed by `!invite` |
| Empty room delay | 0 to 3600 seconds | `!delay` |
