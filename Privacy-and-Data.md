# Privacy and Data

## What leaves your computer

| When | What is sent | To |
|---|---|---|
| First-run setup / downloading a model | file downloads only | GitHub (llama.cpp), Hugging Face (models) |
| Searching on the Models page | your search text, and the name of a repository when you open its file list | huggingface.co |
| Update checks and installs | a request for the latest release; when you install one, the update zip and its checksum file | api.github.com, GitHub (release downloads) |
| Web search is on | the search query | DuckDuckGo |
| A Discord bot is connected | the bot's replies and the messages it reads | Discord |
| You allowed a trusted computer as the external server | prompts, files and tool results | that computer (see [[Models and llama.cpp#external-server]]) |

Your prompts, code, documents and model replies otherwise stay on your computer. The model runs locally on `127.0.0.1` and is not reachable from the network; so does the embedding server. There is no telemetry. **Copy diagnostics** only copies text to your clipboard.

### MCP servers

MCP servers are local programs that you add yourself under **Settings → MCP SERVERS**. The app starts each enabled one on your computer when its tools are first needed (or when you press **Test**), runs it as your account, and stops it when the app closes. After you change a server's settings, the old process is stopped and a new one started the next time that server is used. The app asks before every tool call. What a server does with the data in a call — including whether it contacts the internet — depends on that server.

## Where data is stored

Windows: `%LOCALAPPDATA%\KyttuAI`. macOS: `~/Library/Application Support/KyttuAI`. Linux: `~/.local/share/KyttuAI`.

| Path | Contents |
|---|---|
| `settings.json` (+ `.bak`) | settings, characters, model presets, MCP server commands, saved terminal tasks, trusted hosts, Discord bot settings (no tokens) |
| `conversations/` | saved chats, which may contain code and document passages |
| `library/` | copies of files you **Imported** into the [[Documentation Library]] (linked folders are not copied) |
| `documentation.sqlite`, `embeddings.sqlite` | the Library index and cached embeddings |
| `backups/` | originals of files the assistant replaced |
| `discord/<bot>/` | Discord bot memories |
| `models/` | downloaded models: chat models, Hugging Face downloads and the embedding model |
| `slots/` | llama.cpp's saved cache of the system prompt, so the next start is faster |
| `llama/` | downloaded llama.cpp, if the bundled one was not usable |
| `updates/` | update downloads |
| `llama-server.log`, `llama-server.prev.log`, `llama-embed.log`, `crash.log`, `crash.prev.log` | logs for [[Troubleshooting]] |

Settings and chats are written safely (to a temporary file, then renamed, with a `.bak` copy). If a file is damaged, the app loads the backup and shows a notice instead of resetting.

Deleting a model on the Models page removes the file from `models/`. GGUF files you added from elsewhere with **Add file…** stay where they are and cannot be deleted from the app.

## Discord tokens

Discord tokens and webhook URLs are kept in memory only, and must be entered again after restarting, unless you tick **Remember in system keychain** for that bot. Then, when you press Connect, they are saved in the operating system's keychain (Windows Credential Manager, macOS Keychain, or the Secret Service on Linux) under the service name `kyttu-ai`, never in `settings.json`. Turning **Remember** off, or deleting the bot, removes them from the keychain.

## In your project folder

Two features work in the project (workspace) folder you open, not the data folder:

- **Terminal sessions** (Workbench → **Terminal**) run commands in the project folder as your account. Their output is kept in memory only (the last 1 MB per session) and is not saved. Closing a session stops the program and everything it started. Saved tasks (name, program and arguments) are kept in `settings.json`.
- **Git checkpoints**: in a git repository, the app saves a checkpoint of your tracked files before the assistant's first approved file edit in a turn (approved commands and MCP tool calls do not make one), and you can save one yourself in the Workbench. A checkpoint is a commit stored under `refs/kyttu/checkpoints/` in that repository. It is not on any branch and is never pushed; the app keeps the latest 50 per repository. Untracked files are not included. Restoring one only rewrites your working files (after saving the current state as another checkpoint). To remove them all, delete those refs with git, for example `git for-each-ref --format="%(refname)" refs/kyttu/ | xargs -n1 git update-ref -d`.
