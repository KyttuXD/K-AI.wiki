# Getting Started

## Download

Get the zip for your computer from the [latest release](https://github.com/KyttuXD/Kyttu-AI/releases/latest):

| Computer | File |
|---|---|
| Windows 10/11 (64-bit) | `kyttu-ai-v<version>-windows-x64.zip` |
| Mac with Apple silicon (M1 or later) | `kyttu-ai-v<version>-macos-arm64.zip` |
| Intel Mac | `kyttu-ai-v<version>-macos-x64.zip` |
| Linux 64-bit PC | `kyttu-ai-v<version>-linux-x64.zip` |
| Linux ARM64 | `kyttu-ai-v<version>-linux-arm64.zip` |

`SHA256SUMS.txt` in the same release lists the checksum of every zip.

Each zip already contains `llama-server` (the llama.cpp engine), so there is nothing else to install.

## Open it

- **Windows:** unzip anywhere and run `KYTTU - AI.exe`. The app is not code-signed yet, so SmartScreen may show "Windows protected your PC" — choose **More info → Run anyway**. Keep the `llama` folder next to the exe.
- **macOS:** unzip and move `KYTTU - AI.app` to Applications. The app is not signed or notarized yet, so the first time **right-click → Open → Open**. On macOS 13+ you may instead need **System Settings → Privacy & Security → Open Anyway**.
- **Linux:** unzip, then run `./kyttu-ai` (keep the `llama` folder next to it).

## First launch: automatic setup

On the first launch the chat area shows **Get started** and setup runs on its own:

1. It finds `llama-server` (bundled with the app, Homebrew, PATH, or a previous download). If none works, it downloads the pinned llama.cpp build for your system.
2. It downloads the default model, Llama 3.2 1B (Q4_K_M), unless you chose another one in Settings (resumable, checksum-verified). Settings also shows the largest model that fits your memory as an option. See [[Models and llama.cpp]] for the list.
3. It starts the model. The sidebar dot turns from **Offline** to **llama.cpp** when it is ready.

The first download is about 0.8 GB for the default model (up to about 4.7 GB if you choose a larger one in Settings), so it can take a while. You can **Cancel** and resume later with **Set up automatically** (in the chat view or Settings). Partial downloads continue where they stopped.

After that, the app starts your model by itself every time it opens.

The same checklist also lists **Workspace** (with **Open…**) and **Documentation (optional)** (with **Add…**, which opens the Library page). The Library starts empty: nothing is indexed until you add a folder or files yourself.

## Next

- Open a project folder (**Open…** in the sidebar, or Ctrl+O) to let the coding tools work in it — see [[Chat and Coding]].
- Add documentation to the Library with **Add folder…**, **Add files…**, or by dropping files on the window — see [[Documentation Library]].
- Manage or download other models on the **Models** page — see [[Models]].
