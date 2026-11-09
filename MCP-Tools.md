# MCP Tools

MCP (Model Context Protocol) is a standard way for small helper programs, called MCP servers, to offer extra tools to an AI assistant. The app can start MCP servers on your computer and let the model use their tools in **Code** mode.

## Add a server

Go to **Settings → MCP SERVERS** and click **Add server**. Each server has:

| Field | Meaning |
|---|---|
| Checkbox | Enabled. Only enabled servers are used in chats |
| **name** | Your name for the server; letters, digits, `-` or `_`. It becomes part of the tool names |
| **command** | The program that starts the server, for example `npx`, `uvx` or a full path |
| **Arguments, one per line** | The program's arguments, one on each line |

**Remove** deletes the server. These settings cannot be changed while a reply is running.

The app talks to servers over standard input and output (stdio). Servers that only offer a network address are not supported.

## Test

**Test** starts the server and lists its tools. The result appears under the server:

- *N tools: name1, name2, …* — it works.
- *Connected, no tools* — the server started but offers nothing.
- *Failed: …* — the error. If the server exited, the end of what it printed to its error output is included.

A server must answer within 30 seconds when it starts.

## How tools appear

When you send a message in **Code** mode, the app connects to every enabled server (shown in the activity log as *MCP: connecting to …*). A server that fails is noted in the log and skipped; the others still work.

Each tool is offered to the model as `mcp__<server>__<tool>`, for example `mcp__files__read_file`. Characters other than letters, digits, `-` and `_` are replaced with `_`. At most 64 MCP tools are offered per message, and names longer than 64 characters are left out.

MCP tools are not available in **Chat** mode or in [[Discord Bots]].

## Approval for every call

Every MCP tool call opens the review window, titled *MCP: server · tool*. It shows the server, its command line, the tool and the exact arguments. Nothing runs until you click **Approve**. If you click **Decline**, the model is told not to retry without a new request.

- A call must finish within 120 seconds.
- Up to 16,000 characters of a tool's text output (including the text of embedded resources) are given to the model; longer output is cut with a note. Images and other non-text content are not sent; the model sees a short note such as *[image content omitted]* instead.

## Running servers and safety

- A server is started the first time it is needed and then reused. It is restarted after you change its settings, or after it timed out or exited.
- Servers run with your account's permissions and your normal environment. They are not limited to the workspace and are not checked by the app's file and command safety rules. Only add servers you trust.
- When the app closes, every server process is stopped, together with any processes it started (for example the real server that `npx` or `uvx` launched).
