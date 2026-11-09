# Models

The **Models** page (in the sidebar) is where you manage the GGUF model files the built-in llama.cpp runtime uses. It has these cards, top to bottom:

| Card | What it is for |
|---|---|
| **PERFORMANCE** | Live memory, speed and context use of the running model |
| **INSTALLED** | Your model files: switch, delete, add |
| **MODEL PRESET** | Settings for one model, and the **Low-end machine** profile |
| **RECOMMENDED FOR THIS COMPUTER** | Suggested settings and model for your RAM and CPU |
| **HUGGING FACE** | Search for and download other GGUF models |
| **EMBEDDINGS** | The model used by *Embedding rerank* in the [[Documentation Library]] |

Downloads run in the background. While one runs, a strip at the top of the page shows its progress and a **Cancel** button. Only one download runs at a time. A cancelled download keeps its `.part` file and continues from there next time.

For the runtime itself (llama-server, ports, GPU offload, builds) see [[Models and llama.cpp]].

## Performance

When a model is running, this card shows:

- the RAM used by the `llama-server` process,
- the generation speed of the last reply (**tokens/s**),
- a bar with **Context used / total tokens**.

It says **Model not running** when nothing is loaded. The app reads these numbers from the server every few seconds. The same numbers also appear in the status line under the chat box.

## Installed models

The list shows every `.gguf` file in the app's `models/` folder (see [[Privacy and Data]]), plus the model currently selected in Settings if it lives somewhere else. The selected model is marked with **●**.

| Control | What it does |
|---|---|
| **Use** | Loads this model. If a model is already running, the app restarts `llama-server` with the new file (the status shows **Loading model…**); if none is running, it starts one. Disabled while a reply, setup or another model load is in progress. |
| **In use** | Shown instead of **Use** for the model that is running. |
| **Embedding** | Shown for the embedding model; it cannot be used for chat. |
| **Delete** | Asks **Delete?** — **Yes** removes the file (and any `.part` download) from disk. Only files inside the `models/` folder can be deleted here, and not the model that is running. Its preset is removed too. |
| **Add file…** | Pick any `.gguf` file on disk. It becomes the selected model; it is not copied. |

## Model presets

A preset holds settings for one model file, used whenever that model runs. Pick the model in the drop-down (it starts on the selected model). For each value, tick the box to set your own number; leave it unticked to use the global setting from Settings, shown in grey next to it.

| Preset value | Range |
|---|---|
| **Context** | 512 – 262,144 tokens |
| **Threads** | 1 – 128 |
| **GPU layers** | 0 – 999 |
| **Temperature** | 0 – 2 |
| **Top-p** | 0 – 1 |
| **Repeat penalty** | 0.5 – 2 |

Presets are saved in `settings.json` by file name, so a model keeps its preset if you move the file. Context, threads and GPU layers apply the next time the model starts.

### Draft model (speculative decoding)

A preset can also name a small *draft* model of the same family (for example a 0.5B model for a 7B one). llama-server then lets the draft propose tokens that the main model checks, which can make replies faster. There is no control for this on the page yet: add `"draft_model": "<path to .gguf>"` to the model's entry under `model_presets` in `settings.json`. It is used only if the file exists. On a CPU-only run the draft model also stays on the CPU.

### Low-end machine

The **Low-end machine** checkbox (under the preset) is a profile for older or low-memory computers. It applies on the next start and sets:

- context to 2048 tokens,
- one thread per physical CPU core,
- smaller processing batches (256),
- an 8-bit (q8_0) KV cache, which roughly halves the memory the context needs.

A model's own preset values still win over the profile.

## Recommended for this computer

This card shows the threads, context size and GPU setting suggested for your machine, and the model that fits your RAM (hover the line to see the RAM the app detected).

| Detected | Suggestion |
|---|---|
| Threads | one per physical CPU core |
| Context | under 6 GB RAM: 2048 · under 12 GB: 4096 · under 24 GB: 8192 · 24 GB or more: 16,384 (unknown RAM: 4096) |
| GPU | automatic; on Intel Macs **CPU only**, and context at most 8192 |
| Model | the largest model that fits your RAM: Qwen2.5 Coder 1.5B, 3B (8 GB or more) or 7B (16 GB or more); at most 3B on Intel Macs. This is the larger option named under Settings → AUTOMATIC SETUP, not its default download (see [[Models and llama.cpp#the-model-you-get]]) |

- **Apply** saves the threads, context and GPU settings to your global settings. They take effect the next time the model starts.
- **Download model** downloads the recommended model and loads it when done. If it is already installed, **Use model** loads it instead (hidden when it is already selected).

## Hugging Face

Type a name in **Search GGUF models** and press **Search** (or Enter). The app asks Hugging Face for repositories tagged GGUF that match, most downloaded first (up to 30). Click a repository to list its `.gguf` files, smallest first; click it again to close the list.

Each file shows its size and a fit hint compared with your RAM:

| Hint | Meaning |
|---|---|
| **Fits** | The file plus about 20% for the context cache and 512 MB for the server is within 60% of your RAM |
| **Tight** | Within 85% of your RAM (also shown when RAM is unknown) |
| **Too big** | More than that; it will probably not run well, if at all |

Tick **Use when done** to load the model as soon as its download finishes. Files you already have show **Installed**.

**Downloads are verified.** When Hugging Face publishes a SHA-256 for the file (it does for normal large files), the download is checked against it before it is given its final name; a mismatch deletes the file and shows an error. Hover **Download** to see which check applies: if no checksum is published, only the size is checked.

## Embeddings

The [[Documentation Library]]'s *Embedding rerank* needs an embedding model. Choose where it comes from:

- **llama.cpp** (default): a second `llama-server` started with `--embedding`, on the CPU only (it takes no GPU memory from the chat model), on its own port near the chat model's (8080 + 100 by default, or the next free one), also on `127.0.0.1` only.
  - **Download nomic-embed** downloads *nomic-embed-text v1.5 (Q8_0)*, about 146 MB, checked against a pinned SHA-256.
  - **Start** / **Stop** control the server. You do not have to start it by hand: the Library starts it when a search needs it.
- **Ollama**: uses the embedding model set in Settings (default `nomic-embed-text:latest`), which needs Ollama running.

If the embedding model or server is missing, the Library falls back to keyword results. The embedding server writes its output to `llama-embed.log` in the data folder.
