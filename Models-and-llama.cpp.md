# Models and llama.cpp

llama.cpp is the app's main model runtime on every platform. The app starts and stops `llama-server` itself, on `127.0.0.1` only, so the model is never reachable from other computers. Ollama is optional (see the end of this page).

To switch, download, delete or tune models, use the **Models** page — see [[Models]]. This page covers the runtime.

## The model you get

Automatic setup downloads **Llama 3.2 1B (Q4_K_M)**, about 0.8 GB, on every computer unless you pick another model. **Settings → AUTOMATIC SETUP** also names the largest model that suits your memory (RAM), which you can pick instead:

| Memory | Larger option | Download |
|---|---|---|
| under 8 GB | Qwen2.5 Coder 1.5B (Q4_K_M) | about 1.0 GB |
| 8–15 GB | Qwen2.5 Coder 3B (Q4_K_M) | about 1.9 GB |
| 16 GB or more | Qwen2.5 Coder 7B (Q4_K_M) | about 4.7 GB |

On Intel Macs the suggested larger model stops at 3B (CPU-only inference is slow with larger ones), but the list still offers 7B. **Settings → AUTOMATIC SETUP** shows the default and the suggestion for your computer, and lets you pick a different model before running **Set up automatically**. Models are saved in the app's data folder under `models/` (see [[Privacy and Data]]).

## Verified downloads

Every file the app downloads is checked before it is used. Downloads resume after an interruption (from a `.part` file) and only get their final name once the checks pass.

| Download | Check |
|---|---|
| llama.cpp (setup) | SHA-256 and size pinned in the app for every official build it can download, including the Windows CPU build and the macOS Intel build. Without a hash tool the download is refused. |
| Setup models and nomic-embed | SHA-256 and size pinned in the app |
| Hugging Face files ([[Models#hugging-face]]) | the SHA-256 Hugging Face publishes for the file, when there is one; otherwise the size |
| App updates | the release's `SHA256SUMS.txt` (see [[Updates]]) |

Hashes are computed with the system's own tool (`certutil` on Windows, `sha256sum` or `shasum` elsewhere). If none is found, a model download with a known size is accepted by size and setup says so. A mismatch deletes the file.

## Using your own GGUF file

**Models → Add file…**, or **Settings → MODEL PROVIDER → llama.cpp → Model → Choose…**, and pick any `.gguf` file, then **Start model** (or **Use** on the Models page). Smaller quantized models (Q4_K_M, 1–4B parameters) are best on older or low-memory computers.

## Settings

Under **Settings → MODEL PROVIDER → BUILT-IN RUNTIME** and **GENERATION**:

| Setting | What it does |
|---|---|
| llama-server | Found automatically. **Choose…** to use a specific build; **Auto** to go back to searching. |
| Port | Default 8080. If it is taken, the next free port is used. |
| CPU threads | 0 = let llama.cpp decide. On slow results, try the number of physical cores. |
| GPU offload | **Auto** uses llama.cpp's default (CPU-only on Intel Macs). Turn Auto off to set the number of layers. If GPU start-up fails, the app retries once on the CPU. |
| Context tokens | How much conversation the model can see. Applies when the model starts. 2048 is a good start on old CPUs. |
| Response tokens | Maximum reply length. |
| Temperature, top-p, repeat penalty | Sampling settings sent with every request. |

A model's preset on the Models page, and the **Low-end machine** profile, override these for that model (see [[Models#model-presets]]).

While running, Settings shows the llama.cpp build and the backend/device in use. If `llama-server` stops unexpectedly, a banner shows the end of its log with a **Restart** button.

## Logs

The server's output is written to `llama-server.log` in the data folder. Each start moves the previous log to `llama-server.prev.log`, so the log of the run before (for example the one that crashed) is kept. When the app retries on the CPU after a GPU failure, the retry is added to the same log below the GPU error. The embedding server writes `llama-embed.log`. **Settings → Open logs** opens the folder.

## Which llama.cpp build

The app bundles and, if needed, downloads llama.cpp build **b12110**:

- Windows x64: the official Vulkan build (works on most GPUs and falls back to the CPU). The Windows download also bundles the official CPU-only build in `llama/cpu`. On a CPU without AVX2 (older Intel and AMD processors) the app uses the CPU build first, and setup downloads the CPU build instead of the Vulkan one.
- Windows ARM64: the official CPU build (setup download).
- Linux: the official CPU builds for x64 and ARM64.
- macOS Apple silicon: the official build (Metal GPU).
- macOS Intel: the bundled copy is built by this project's CI for older macOS, CPU-only — see [[Intel Macs]]. If setup has to download one, it gets the official Intel build, which needs a newer macOS.

## Embeddings

*Embedding rerank* in the [[Documentation Library]] can use llama.cpp too: a second `llama-server` started with `--embedding` on the CPU, using the nomic-embed-text model. It is set up on the Models page — see [[Models#embeddings]].

## External server

Under **Settings → BUILT-IN RUNTIME → External server** you can point the app at any OpenAI-compatible server you run yourself. The URL must be a root URL such as `http://127.0.0.1:8080` (or ending in `/v1`), without a user name, password or query string.

By default only this computer is allowed (`localhost` or a loopback address). To use a server on another computer, for example a stronger PC on your home network running `llama-server`:

1. Stop the model, then tick **Settings → NETWORK & PRIVACY → Allow trusted computers on the network**.
2. Add the host to the list below it, one per line, without `http://` (for example `192.168.1.20` or `studio.local`). An entry may include a port; then only that port is trusted.
3. Put the server's URL in **External server**.

The app refuses a host that is not in the list. A host that is not a private-network address (`10.x`, `172.16–31.x`, `192.168.x`, link-local, `100.64–127.x`, IPv6 local addresses, or names ending in `.local`, `.lan` or `.home.arpa`) must use `https://`. Everything you send to the model — prompts, files and tool results — goes to that computer.

## Ollama (optional)

Choose **Ollama** under **MODEL PROVIDER** to use models from a running Ollama install instead. Ollama can also serve the embeddings for *Embedding rerank* (see [[Models#embeddings]]).
