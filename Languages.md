# Languages

Voicey speaks five languages, chosen **per server**. Every reply, embed, and command reply uses the server's language, including `!help`.

| Language | Code | Flag |
| --- | --- | --- |
| English | `en` | 🇬🇧 |
| العربية | `ar` | 🇸🇦 |
| Germany (German) | `de` | 🇩🇪 |
| Español | `es` | 🇪🇸 |
| Français | `fr` | 🇫🇷 |

English is the default for a new server.

---

## Changing the language

**In the server**, run:

```
!language
```

with no argument to see the list, then:

```
!language ar
```

to switch. `!lang` works too.

**In the dashboard**, open the Settings tab and pick the language from the list.

You need the server owner, **Manage Server**, or access granted to the command in the [dashboard](Dashboard).

---

## How it behaves

- The language is stored per server, so two servers can use different languages.
- If a translation is missing a key, Voicey falls back to English for that one line rather than showing a blank.
- Channel names, prefixes, and the room name template are not translated. The template uses the tokens described in [Temp Voice Rooms](Temp-Voice-Rooms).

---

## Related: the prefix

The prefix is also per server. The default is `!`.

| Command | Result |
| --- | --- |
| `!prefix` | Shows the current prefix. |
| `!prefix ?` | Changes it to `?`. |
| `!prefix reset` | Restores the default prefix, `!` unless the operator changed `BOT_PREFIX`. |

Rules: 1 to 5 characters, no spaces, and none of `<`, `>`, or `@`. Only the server owner or a member with Manage Server can change it, unless you granted the command in the dashboard.
