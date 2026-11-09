# Characters and Group Chat

Characters are personalities you write yourself: a name, instructions, an optional model, and an optional avatar URL. Each can also have a lorebook and memory notes. No preset characters are installed.

## Create and manage

**Characters → + New character**, then fill in:

- **Name** and **Personality and instructions** (up to 4000 characters)
- **In group chats** — include it in group rounds
- **Turn** — its place in a group round (see below)
- **Available on Discord** — off by default; only characters with this on can answer in [[Discord Bots]]
- **Lorebook** and **Memory** — see below
- **Model** — leave on *Use selected model*, or give this character its own model
- **Avatar URL** — optional, used when the character posts in Discord through a webhook

**Save** checks the list for problems (duplicate or empty names, oversized text) and saves it. **Remove** asks first; the last character cannot be removed. You can have up to 32 characters.

**Export all…** saves every character to one JSON file; **Export…** on a character's card saves only that character. **Import…** adds characters from a JSON file to your list; a name that already exists gets a number added instead of overwriting.

## Lorebook

A lorebook holds background facts that the character only needs some of the time. Open **Lorebook** on the card and click **+ Entry**. Each entry has:

- **Keys** — words or phrases, separated by commas (up to 20 keys of 64 characters).
- **Text** — what the character should know when a key comes up (up to 2000 characters).

When one of an entry's keys appears in your latest message, its text is added to that character's prompt as reference material. Keys match whole words and ignore upper and lower case, so `cat` matches "Cat" but not "concatenate". Matching entries are added in lorebook order, up to 1500 characters in total. A character can have up to 200 entries.

## Memory notes

**Memory** holds short notes the character always keeps in mind, such as a name or a preference. Click **+ Note** and type one line (up to 500 characters). Every note is added to the character's prompt on every message. A character can have up to 100 notes.

Lorebooks and memory notes also apply when the character answers in [[Discord Bots]].

## Using a character

Pick it in the character menu at the top of the chat (shown once you have characters).

## Group chat

In **Chat** mode, turn on **Options → Group chat**. Each message then gets a reply from every character marked *In group chats* (up to six), one after another. Later characters see what the earlier ones said in the same round.

### Turn order

The **Turn** number sets who speaks first: lower numbers go first (from −99 to 99). Characters with the same number keep their order in the list. If more than six characters are in group chats, the six that come first in this order take part. Discord group replies use the same order.
