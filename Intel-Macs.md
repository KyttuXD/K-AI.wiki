# Intel Macs

The Intel Mac download (`macos-x64`) is built for older machines, such as MacBook Airs on macOS 12 Monterey.

## Requirements

| | Minimum |
|---|---|
| The app itself | macOS 10.13 High Sierra |
| Running local models (bundled llama-server) | macOS 10.15 Catalina |
| CPU | Any Intel Mac that runs macOS 10.15. The bundled llama-server contains several CPU variants and picks the best one for your processor at start, so AVX2 is not needed |

The bundled `llama-server` for Intel Macs is compiled by this project's CI from llama.cpp b12110 for macOS 10.15 with Metal turned off, because the official Intel build targets newer macOS versions. CI checks the minimum macOS version of the app and of every bundled llama.cpp binary and library, on every release and every packaged main build.

## What to expect

- Models run on the CPU only. Metal on Intel and AMD GPUs is slow or unstable with llama.cpp, so GPU offload stays off on **Auto**.
- Automatic setup downloads Llama 3.2 1B by default. The larger model it suggests on Intel Macs is at most the **3B** one. The **1.5B** model is noticeably faster on dual-core MacBook Airs.
- With a context above 4096 tokens, the app uses an 8-bit KV cache on Intel Macs to save memory.
- The first reply after starting a model is slower; later ones reuse the cached prompt.

## Recommended settings

The quickest way to good settings is the **Models** page (see [[Models]]):

- **RECOMMENDED FOR THIS COMPUTER → Apply** sets one thread per physical core, **CPU only**, and a context size based on your RAM (at most 8192 on Intel Macs). It applies on the next start.
- On a slow or low-memory Mac, tick **Low-end machine** under **MODEL PRESET**. On the next start it uses 2048 context tokens, one thread per physical core (2 on most MacBook Airs), smaller batches and an 8-bit KV cache.
- Keep **Response tokens** in Settings low (for example 256). Longer contexts and replies use more memory and make each reply slower.
- The **PERFORMANCE** card on the Models page shows tokens per second and RAM use, so you can compare settings.

## If llama-server will not start

- Check the banner for the error, or `llama-server.log` in the data folder (`llama-server.prev.log` holds the run before). **Settings → Open logs** opens the folder.
- Install llama.cpp with Homebrew (`brew install llama.cpp`); the app finds `/usr/local/bin/llama-server` automatically.
- Or build it yourself and choose it in Settings → llama-server:

```bash
git clone --depth 1 --branch b12110 https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -DCMAKE_OSX_DEPLOYMENT_TARGET=10.15 -DGGML_METAL=OFF -DGGML_NATIVE=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --target llama-server -j 2
```

`-DGGML_NATIVE=ON` tunes the build for that exact CPU.

## macOS older than 10.15

The app opens on 10.13 and 10.14, but no bundled llama-server runs there. Use a newer macOS, or run an OpenAI-compatible server yourself and point the [[Models and llama.cpp#external-server|external server]] setting at it: on this Mac, or on another computer of yours on the network once you allow it as a trusted host.
