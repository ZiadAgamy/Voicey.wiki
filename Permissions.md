# Permissions

Voicey needs a small set of permissions, and two failures account for almost every support question: the bot cannot move a member, and the bot cannot create an invite.

---

## The invite link already includes everything

Use the [invite link](https://fluxer.com/oauth2/authorize?client_id=1553833004374175744&scope=bot&permissions=18014398862969937). The permissions value is `18014398862969937`, which includes **Create Invite** along with everything else Voicey uses. You do not need to tick anything by hand.

> Older links used `18014398862969936`, which was missing Create Invite. If you invited Voicey before that was fixed, grant Create Invite to Voicey's role in your server settings by hand. An invite link only sets permissions at the moment the bot is added.

---

## What Voicey needs, and why

| Permission | Needed for |
| --- | --- |
| **View Channel** | Seeing the join channel, the category, and the rooms it creates. |
| **Connect** | Moving members into the room it made. |
| **Send Messages** | Control panel, notices, and command replies. |
| **Embed Links** | Every message Voicey sends is an embed. |
| **Manage Channels** | Creating, renaming, and deleting temporary rooms, and removing setup channels. |
| **Move Members** | Moving a member from the join channel into their new room. |
| **Create Invite** | `!invite`, which makes a one-hour single-use invite. |
| **Add Reactions** | The confirmation prompts used by `!setup`, `!delete-setup`, and `!delete`. |
| **Read Message History** | Reading the messages it needs to react to during those confirmations. |

Administrator is **not** required. Voicey works with exactly the list above.

Setup commands also need **Manage Server** from the person running them, unless you granted that command to them in the [dashboard](Dashboard).

Run `!check` (or `!permissions`, or `!health`) to see each of these checked one by one, in the join channel. It also confirms that the database, the join channel, the category, and the voice state sync are healthy.

---

## "Voicey could not move you automatically"

Guild level Move Members is not enough on its own. Fluxer also refuses the move when any of these is true:

| Cause | How to fix it |
| --- | --- |
| Voicey lacks **View Channel** or **Connect** in the destination room | Remove a deny overwrite on `@everyone` or on Voicey's role for that room. |
| The member's highest role sits **at or above** Voicey's highest role | Move Voicey's role above that member's role. |
| The member is an **administrator** | Fluxer does not let a bot move an administrator. Ask them to join the room themselves. |

Voicey checks these before it tries, so instead of repeating the same error it logs one line naming the cause and puts the same reason in the "join manually" notice inside the new room.

The server owner is a separate case: Fluxer does not allow a bot to move the server owner at all, so Voicey always asks them to join manually.

---

## "Voicey needs Create Invite"

`!invite` creates a real invite and DMs it to the member. Without **Create Invite** the call fails, and Voicey now says so instead of quietly sending a channel mention: the message tells the server owner to grant Create Invite to Voicey's role in the server settings.

To fix it: server settings, roles, Voicey's role, enable **Create Invite**. Or re-invite Voicey with the current invite link.

---

## Checking a specific room

If only one room fails, check that room's permission overwrites. A deny on `@everyone` in that room blocks Voicey too, even when everything at server level is correct.
