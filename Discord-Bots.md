# Discord Bots

The app can run one or more Discord bots that answer with your local model and your [[Characters and Group Chat|characters]]. It never creates a bot, token or webhook for you, and never connects on its own.

## Create a bot in Discord

1. In the [Discord developer portal](https://discord.com/developers/applications), create an application and add a bot.
2. Under **Bot**, turn on **Message Content Intent** and copy the token.
3. Invite the bot to your server with the `bot` and `applications.commands` scopes and the **View Channel** and **Send Messages** permissions. Without `applications.commands` the slash commands cannot be added.
4. In Discord, turn on Developer Mode (User Settings → Advanced), then right-click a channel → **Copy Channel ID** (and the server → **Copy Server ID** if you want to restrict servers).

## Add it to the app

**Connections → + Add bot**. Each bot card has:

| Field | Meaning |
|---|---|
| Bot name | Your label for the bot; also names its memory folder |
| Bot token | The bot token. Kept in memory only, unless **Remember on this computer** is on |
| **Remember on this computer** | Saves the token and webhooks in a private file in the app data folder (see below) |
| **Channel IDs** | Channels it answers in (required; separate with commas or new lines) |
| **Server IDs (optional)** | Empty = any server those channels are in |
| **Prefix** | Messages must start with this, e.g. `!ai` |
| **Memory** | **Per channel**, **Per server** or **Per user** — see below |
| **Cooldown** | Seconds each person must wait between requests |
| **Reply time limit** | A reply is stopped after this many seconds |
| **Group replies by default (up to 6 characters)** | Answer with every character that is both **Available on Discord** and marked *In group chats* |
| **Allow local documentation in replies** | Lets replies use your Library — **everyone in the channel can then read the quoted passages** |
| **Webhooks (optional)** | `channel_id=https://discord.com/api/webhooks/...` lines, so characters post with their own name and avatar |

Click **Connect**. Several bots can run at the same time, each with its own token, channels and memory. Settings are read when a bot connects; reconnect after changing characters or models. While a bot runs, **Disconnect** stops it and **Stop replies** stops the replies in progress.

## Remember on this computer

By default the token and webhooks live only in memory and must be typed again after a restart. With **Remember on this computer** on:

- **Connect** saves them in `.env` in the app data folder (`%LOCALAPPDATA%\KyttuAI\.env` on Windows). The file is readable only by your user account, is written safely so a crash cannot damage it, and is never part of settings, exports or diagnostics.
- After a restart or an update, leave the fields blank and click **Connect**: the saved values are used. The token field says *Saved on this computer*.
- **Forget** (or turning Remember off) deletes the saved values. Removing a bot deletes them after the Undo window.
- A token saved in the system keychain by an older version is copied into the file the first time it is needed, then removed from the keychain.

Anyone who can read your user folder (or a backup of it) can read this file, so keep the app data folder private.

## Memory

Each bot keeps its own conversation memory, saved in the data folder under `discord/<bot name>/`, where the name is lower-cased and every character other than letters, digits and `-` becomes `_` (for example `My Bot` → `discord/my_bot/`):

- **Per channel** — everyone in a channel shares one conversation.
- **Per server** — all of the bot's channels in a server share one conversation.
- **Per user** — each person has their own conversation with the bot.

Messages are stored with the author's display name, so the model knows who said what. Each memory keeps at most the latest 40 turns, and drops older turns to stay under 64 KB.

## Commands

Prefixed messages:

```
!ai hello
!ai @Name review this idea        ask one character (names with spaces work)
!ai group brainstorm a feature    every Discord character marked In group chats answers (up to 6)
!ai stop                          stop the reply running in this channel
!ai reset                         clear this memory
```

Slash commands do the same:

| Command | Does |
|---|---|
| `/ask question: … character: …` | Ask the default character(s), or the named one (`character` is optional) |
| `/group question: …` | Every group character answers |
| `/stop` | Stop the reply running in this channel |
| `/reset` | Clear this conversation's memory |

When a bot connects it adds these commands to each listed server, or to every server it is in when **Server IDs** is empty, so they appear right away. If that fails somewhere, the bot's status says *slash commands failed in N server(s)*. Short answers to slash commands (for example *Memory cleared.* or *Please wait a few seconds.*) are visible only to you; the reply itself is posted in the channel.

## How replies appear

- Replies are streamed: the bot posts a message and edits it about every 1.5 seconds as the model writes.
- Long replies are split over several messages; a reply is cut at 12,000 characters.
- In group replies the characters answer one after another, in their turn order (see [[Characters and Group Chat]]).
- When a channel has a webhook, each character's reply is posted once when it is finished, because the bot cannot edit webhook messages.
- One reply runs per channel at a time, and at most 3 per bot. Others get *Busy with another reply. Try again shortly.*

## Safety

- Only prefixed messages and slash commands from people in the listed channels (and servers) are handled; bots and webhooks are ignored, so bots cannot loop.
- Mentions in replies are disabled.
- File tools, commands, web search and [[MCP Tools]] are never available from Discord.
- Only characters marked **Available on Discord** answer.
