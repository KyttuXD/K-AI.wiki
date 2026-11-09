# Chat and Coding

## Modes

The toolbar at the top of the chat switches between:

- **Chat** — plain conversation; no file or command tools. Characters and group chat work here.
- **Code** — the assistant can use tools on the open project folder (the "workspace").

Next to the mode are the model picker and, if you have characters, the character picker.

**Options** holds: **Use documentation**, **Embedding rerank**, **Web search**, **Group chat** (Chat mode only), and which documentation pack to search. These choices are remembered.

## Coding tools

In Code mode the model can:

| Tool | What it does | Needs approval |
|---|---|---|
| list files | lists the workspace (up to 400 files, five levels deep) | no |
| read file | reads a file or a line range, with line numbers | no |
| search code | finds text across the workspace (skips `.git`, `target`, `node_modules`, `dist`, `.venv`) | no |
| search docs | searches your [[Documentation Library]] | no |
| web search | DuckDuckGo snippets, when Web search is on | **yes** (the query is shown first) |
| edit file | replaces one exact snippet in a file | **yes** |
| write file | creates or replaces a file | **yes** |
| run command | runs a program in the workspace | **yes** |
| MCP tools | tools from the MCP servers you added in Settings | **yes** |

Every edit, write, command and MCP call opens a review window with the full diff, command line or arguments. Nothing changes until you click **Approve**.

### MCP tools

In Code mode, the tools of every enabled MCP server (**Settings → MCP SERVERS**) are offered to the model as well, up to 64 in total. The review window shows the server, its command, the tool and the arguments. A server that fails to start is noted in the activity log and skipped. See [[MCP Tools]].

### Automatic git checkpoints

If the workspace is a git repository, the app saves a checkpoint of your tracked files before the first approved edit or write of each reply. The activity log shows `Checkpoint <n> saved before the first change`. A checkpoint does not commit to your branch or change your history; untracked files are not included. You can see and restore checkpoints on the [[Workbench]] page.

### Safety details

- File tools cannot leave the workspace (path and symlink checks; writes replace the file instead of writing through hard links; `.git` is excluded).
- A write is refused if the file changed since you reviewed it. The original is backed up in the data folder under `backups/`.
- Files over 128 KB cannot be written or edited through a review.
- Commands run in the workspace with a cleaned environment: only a fixed list of variables is passed through (PATH, home and temp folders, locale, Rust paths, and basic system variables such as SystemRoot, APPDATA, USERNAME, SHELL and TERM). The review shows the full path of the program, and warns when it is a shell or interpreter (cmd, PowerShell, bash, Python…), which can run anything.
- Commands stop after 60 seconds. This is not a sandbox: an approved command runs with your account's permissions. MCP servers also run with your account's permissions.

The assistant may take up to **12 tool steps** per message by default (**Settings → Generation → Tool steps**, 1 to 40).

### Continue

If a reply stops early — it reached the tool step limit, or the run ended with an error — what it already did is kept in the chat, and the reply shows **Continue**. Click it to resume where it left off.

### Apply to file

In Code mode, every code block in a reply has **Apply** next to **Copy**. It opens **Apply to file**, with a path guessed from the code block (for example from its language line or a first-line comment such as `// src/main.rs`). Edit the path (it is relative to the workspace), then click **Review**. The normal review window shows the diff, and the file is written only after you approve.

## Images and audio

The **📎** button below the message box attaches files:

- **Images** (PNG, JPEG, WebP) for a model that can read images: at most 4 per message, 10 MB each. You can also drop image files on the Chat page or paste their file paths.
- **Audio** (WAV, MP3, FLAC, OGG, up to 25 MB) is sent to the built-in llama.cpp server to be transcribed, and the text is added to your message. This needs a model that supports audio. The audio filter in the file picker appears only when the built-in llama.cpp runtime is used.

## Read aloud

Each reply has **Speak**, which reads it with your system's voice (code blocks and tables are left out). Click **Stop** to end it. **Settings → Interface → Read replies aloud** reads every finished reply automatically.

The system voice is Windows speech on Windows, `say` on macOS, and `spd-say` or `espeak` on Linux (install one of them if read-aloud fails).

## Message actions

| On | Action | What it does |
|---|---|---|
| any message | **Copy** | copies the text |
| any message | **…** → **Fork from here** | starts a new chat with the messages up to this one (titled "… (fork)"). Forking at your own message puts that message back in the message box. |
| your message | **Edit** | edit and **Send** again; later messages are replaced |
| last reply | **Regenerate** | asks again |
| last reply | **Continue** | shown when the run stopped early |
| a reply | **Speak** | reads it aloud |
| a reply with sources | **Sources (n)** | shows that reply's sources in the Context panel |

## Saved chats

Every conversation is saved under **CHATS** in the sidebar. A search box appears when you have more than five. The **…** menu on each chat has:

- **Rename**
- **Pin** / **Unpin** — pinned chats (marked 📌) stay at the top of the list
- **Export as Markdown…** — saves the chat as a `.md` file, with each message under its sender's name
- **Delete**

**New chat** (Ctrl+N) and opening another project start a new chat and keep the old one.

## Projects

The **PROJECT** section of the sidebar shows the open folder and its files; click a file to preview it. **Open…** (Ctrl+O) picks another folder. Click the project name to open the list of recent projects (up to 12) and switch to one; **Clear list** empties it.

## Status bar

Below the message box, the app shows what it is doing, and while the built-in model runs a readout such as `24.1 tok/s · 3.2k/8.2k ctx · 5.1 GB`: generation speed, context in use out of the total, and the memory used by `llama-server`.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Enter or Ctrl+Enter | Send |
| Shift+Enter | New line |
| Esc | Stop the current reply |
| Ctrl+N | New chat |
| Ctrl+O | Open a project folder |
| Ctrl+B | Collapse or expand the sidebar |
| Ctrl+P | Quick open a workspace file in the [[Workbench]] editor |
| Ctrl + / Ctrl − / Ctrl 0 | Interface scale |

## Context panel

**Context** (top right) shows the documentation and web sources used for the current answer, numbered to match the `[n]` citations, and a log of what the assistant did (**ACTIVITY**). On narrow windows it opens as a floating panel.

## Appearance

**Settings → Interface**:

- **Theme**: Dark, Light or System
- **Accent**: pick the highlight colour; **Reset** goes back to the default
- **Scale**: interface size (also Ctrl + / Ctrl − / Ctrl 0)
- **Compact density**: tighter spacing and smaller buttons
- **Show context panel in Chat**, **Collapse sidebar**, **Read replies aloud**

The window remembers its size.
