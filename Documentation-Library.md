# Documentation Library

The **Library** indexes documentation on your computer so answers can quote it with citations. It can hold any number of *sources*: folders or single files, each linked in place or imported as a copy. The Library starts empty.

## Add documentation

There are three ways to add something:

- **Add folder…** — pick a folder.
- **Add files…** — pick one or more files.
- **Drag and drop** files or folders anywhere on the app window. The window shows **Drop to add to Library**. (On the Chat page, dropped images and audio files become message attachments instead; see [[Chat and Coding]].)

A window then asks how to add them:

| Choice | What happens |
|---|---|
| **Link in place** | The originals are indexed where they are. Later edits to them are picked up. |
| **Import a copy** | The supported files are copied into the app's own library folder. The originals can then move or be deleted. |

The default is **Import a copy** when you add only files, and **Link in place** when a folder is among them. You can change it before clicking **Add**. Unsupported files in the selection are left out, and the window says how many were ignored.

Imported copies are stored in the app's data folder, under `library/` (see [[Privacy and Data]]). While a copy is made, the Library page shows **Importing** with a file count.

Linking a folder that is already linked does nothing. Each source gets a name from its folder or file name; if that name is taken, a number is added (for example `Rust 2`).

## Supported files

| Type | Extensions | Size limit |
|---|---|---|
| Markdown | `.md`, `.mdx`, `.markdown` | 2 MB |
| Plain text | `.txt` | 2 MB |
| reStructuredText | `.rst` | 2 MB |
| AsciiDoc | `.adoc`, `.asciidoc` | 2 MB |
| HTML | `.html`, `.htm` | 2 MB |
| PDF | `.pdf` | 50 MB |
| Word | `.docx` | 50 MB |

Text files can be UTF-8, UTF-16 or an older encoding such as Windows-1252. Older Word `.doc` files are not supported. A PDF or Word file with no text in it (for example a scanned, image-only document) is skipped. Files over the limit, binary files and unreadable files are skipped too; the Library page lists the skipped files and why under **Skipped files**.

The folders `.git`, `node_modules`, `target` and `.venv` are never indexed.

Documents are split at headings, and each passage remembers its place (for example `guide.md > Install > Linux`), which is shown in citations. Headings in HTML and in Word files (Heading and Title styles) count as headings.

## The sources list

The Library page shows the total number of files and passages, then one row per source with:

- a checkbox: **Include in search and chat**. Unticked sources are not searched and not watched for changes.
- the source name, **Linked** or **Imported**, and how many supported files it has
- **Rebuild** — re-reads every file of that source
- **Remove** — asks first. For an imported source **The imported copy is deleted.**; for a linked one **The original files are kept.**
- the path on disk

**Rebuild** and **Remove** are unavailable while indexing runs. **Add folder…** and **Add files…** are unavailable while an import runs.

## Automatic re-indexing

Indexing runs in the background and only re-reads files whose size or modification time changed. The app watches every enabled source: when files in it are added, changed or deleted, that source is re-indexed once its files have been quiet for two seconds. You do not need to rebuild by hand after editing your docs.

## Search

The search box on the Library page (**Search documentation**) searches directly. The menu next to it limits the search to one source, or **All**. Each result shows the file and line, its heading path, and a **Copy** button.

In the chat, keep **Options → Use documentation** on. The assistant searches by itself and cites passages as `[n]`; open **Context** to read each source. Each enabled source is a *pack*: choose one in the Options menu (default **All documentation**) to search only that source.

## Embedding rerank (optional)

With **Options → Embedding rerank** on, document matches are reranked by meaning as well as keywords. The app takes the best keyword matches and reorders them with an embedding model.

Choose where the embeddings come from under **Settings → Generation → Embeddings**:

| Choice | What you need |
|---|---|
| **llama.cpp** (default) | An embedding model file. On the **Models** page, the **EMBEDDINGS** card offers **Download nomic-embed** (nomic-embed-text v1.5, about 146 MB). The app runs it in a second `llama-server` on the CPU, started when first needed, or with **Start** on that card. **Models…** in Settings opens that page. See [[Models]]. |
| **Ollama** | [Ollama](https://ollama.com) running with an embedding model installed (for example `nomic-embed-text`). Pick it under **Embedding model**. |

If the embedding model is missing or its server cannot be reached, the app uses keyword results instead and says so in the activity log.

## Web search

**Options → Web search** searches DuckDuckGo with each message you send (a query of up to 120 characters made from your message, with code blocks removed) and lets the assistant cite the snippets; in Code mode the assistant can also propose its own searches, which you approve. Only the search query leaves your computer; it is shown in the activity log or the review window before it is sent. DuckDuckGo sometimes blocks automated searches, in which case the assistant continues without web results.
