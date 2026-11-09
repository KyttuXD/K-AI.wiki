# Troubleshooting

**First stop:** **Settings → PROJECT & DATA → Copy diagnostics** copies the app version, OS, settings path and the last 40 lines of `crash.log`, `llama-server.log`, `llama-server.prev.log` and `llama-embed.log`, with your home folder shortened. Nothing is sent; paste it into an issue.

**Open logs** (next to it) opens the data folder in your file manager, where the logs are:

| File | Contents |
|---|---|
| `llama-server.log` | Output of the current or last `llama-server` run |
| `llama-server.prev.log` | The run before that. Each start moves the old log here, so a crash log survives a restart. |
| `llama-embed.log` | The embedding server (see [[Models#embeddings]]) |
| `crash.log`, `crash.prev.log` | The app's own crash reports, newest and previous |

## Common problems

| Problem | Try |
|---|---|
| Sidebar says **Offline** | **Models → Use**, Settings → **Start model**, or **Set up automatically**. Check the banner or `llama-server.log` for the error. |
| Setup download stopped | Click **Set up automatically** again; it resumes. |
| "Checksum mismatch" or "does not match SHA256SUMS.txt" | The download was damaged and the app has already deleted it; run **Set up automatically**, **Download** (Models page) or **Install** (update) again. |
| "...is N bytes, expected M; the file may have changed upstream" | The file on the server is not the one the app expects. Try again later, or pick another file on the Models page. |
| A Hugging Face model downloads but will not start | It may be too big for your RAM (see the **Fits / Tight / Too big** hint) or need a newer llama.cpp. Check `llama-server.log`, and pick a smaller quantization (Q4_K_M). |
| **Use** is greyed out | Wait for the current reply, setup or model load to finish. |
| Port 8080 is in use | Nothing to do — the next free port is used automatically. |
| GPU errors on Windows | The app retries once on the CPU. To force CPU, turn off **Auto** under GPU offload and set 0 layers. On a CPU without AVX2 the bundled CPU-only build is used automatically. |
| Replies are very slow | Use a smaller model, tick **Low-end machine** on the Models page, or **Apply** the recommended settings. See [[Intel Macs]]. |
| Embedding rerank does nothing | With **llama.cpp** embeddings, download nomic-embed on the Models page; the server starts by itself. With **Ollama**, Ollama must run with the embedding model pulled. Otherwise keyword results are used. |
| External server: "Direct endpoints must use localhost..." or "Add HOST to the trusted endpoints" | Another computer needs **Allow trusted computers on the network** and the host in the trusted list. See [[Models and llama.cpp#external-server]]. |
| External server: "HOST is not a private network address; use https://" | Use an `https://` URL for hosts outside your local network. |
| macOS says the app is damaged or can't be opened | Right-click → Open. See [[Getting Started#open-it]]. |
| A command fails only inside the app | Commands run with a reduced environment; run it in a terminal to compare. |
| Discord bot doesn't answer | Check Message Content Intent, the channel ID, the prefix, and that at least one character is **Available on Discord**. |
| Window opens too large or off-screen | It is shrunk to fit the screen on start. Ctrl 0 resets the interface scale. |

## Keychain errors (Discord)

With **Remember in system keychain** on, a Discord bot's token and webhooks are saved in the OS keychain (Windows Credential Manager, macOS Keychain, or the Secret Service on Linux) when you press Connect.

| Message | Meaning |
|---|---|
| "Could not open the system keychain" / "Could not save to the system keychain" | The keychain is not available. On Linux, a Secret Service provider (such as GNOME Keyring or KWallet) must be installed and unlocked. |
| "Connected, but the keychain failed: ..." | The bot is connected, but the token was not saved; you will have to type it again next time. |
| "Could not remove it from the system keychain" | Turning **Remember** off or deleting the bot could not delete the saved entry. You can remove it yourself: its service name is `kyttu-ai`. |
| Bot fails to connect with a blank token field | The saved token could not be read (keychain locked or unavailable). Type the token again. |

To rename a bot, turn **Remember** off first; the saved entry is tied to the bot's name.

## MCP servers

MCP servers are programs you add under **Settings → MCP SERVERS**. Press **Test** next to one to start it and list its tools; the result or the error appears under the server.

| Problem | Try |
|---|---|
| "Could not start MCP server NAME (command)" | The command was not found or could not run. Use the full path, or check that it (for example `npx`) is installed and on your PATH. |
| "MCP server NAME has no command" | Fill in the command field. |
| Test hangs, then fails | The server must answer within 30 seconds of starting; a tool call times out after 2 minutes. Run the same command in a terminal to see what it prints. |
| "MCP server NAME stopped reading" | The server exited. The error includes the end of what it printed; it is started again on next use. |
| Its tools never appear in chat | Make sure the server's checkbox is ticked (enabled). Tools are offered in Code mode only, named `mcp__server__tool`, and every call asks for your approval. |

The app stops `llama-server` when it closes. If it crashed, a leftover server from the last run is stopped the next time the model starts.
