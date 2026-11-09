# Building from Source

## Requirements

- Rust: the version in `rust-toolchain.toml` (1.99.1, with rustfmt and clippy) is installed automatically by rustup.
- Windows: Visual Studio Build Tools (C++).
- macOS: Xcode command-line tools.
- Linux: a C/C++ compiler, `pkg-config`, and the OpenSSL, Wayland and xkbcommon development packages. On Debian or Ubuntu:

```bash
sudo apt-get install pkg-config libssl-dev libwayland-dev libxkbcommon-dev
```

OpenSSL is used by the Discord client on Linux. The system keychain support (`keyring`) talks to the Secret Service in pure Rust, so it needs no extra D-Bus package.

## Run and check

```bash
cargo run
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

`cargo test` includes a headless UI test (`ui_smoke_every_page`, in `src/ui/mod.rs`). It uses `egui_kittest` to draw every page of the real app at a wide and a narrow size, with no window or GPU, and fails if any button has no label for screen readers.

`cargo test ollama_smoke -- --ignored` additionally needs a running llama-server at `http://127.0.0.1:8080` with a model loaded. Despite its name, the test uses the default settings, which talk to llama.cpp, not Ollama.

### Performance tests

Timing tests are named `perf_<area>_<what>` and marked `#[ignore = "perf"]`, so `cargo test` skips them. They must not need the network, a model or a window. Each prints one line per measurement to standard output in the form `PERF <name> <value> <unit>`, for example `PERF docs_chunk_1mb 12.4 ms`. Run them with:

```bash
cargo test --release perf_ -- --include-ignored --nocapture --test-threads=1
```

## Package

```bash
bash scripts/package.sh        # Linux or macOS (.app)
```

```powershell
./scripts/package.ps1          # Windows
```

The result goes to `dist/`, including `llama-server` for that platform, which is fetched once into `.llama/` by `scripts/fetch-llama.*` (llama.cpp b12110, checked against pinned SHA-256 sums). On Intel macOS it is built from source for macOS 10.15.

On Windows the package holds two llama.cpp builds: the Vulkan build in `llama/` and the CPU-only build in `llama/cpu/`. The app uses the CPU build first on processors without AVX2.

| Variable | Effect |
|---|---|
| `KYTTU_PROFILE` | Cargo profile (default `release`; CI uses `ci`) |
| `KYTTU_SKIP_LLAMA=1` | package without llama-server (offline builds) |
| `KYTTU_LLAMA_DIR` | use an existing llama folder |
| `KYTTU_ARTIFACT` | target name (`linux-x64`, `linux-arm64`, `macos-x64`, `macos-arm64`) |

The macOS Intel build sets `MACOSX_DEPLOYMENT_TARGET=10.13` for the app and checks the result with `otool`.

## Code layout

- `src/ui/` — window, chat, settings, characters, connections, library, models and Workbench pages
- `src/core/` — settings, agent loop, model providers, tools, git, terminal sessions, MCP client, keychain, llama.cpp runtime, setup, updater, diagnostics
- `src/knowledge/` — documentation index, file text extraction and embedding rerank
- `src/integrations/` — web search and Discord
- `scripts/` — packaging and llama.cpp fetching
- `.github/workflows/` — CI, performance runs and releases

## CI

**Build** (`.github/workflows/build.yml`):

- Runs on pushes to `main`, pull requests and by hand. A weekly scheduled run only runs the cargo-deny check. Changes only to Markdown files, `docs/`, licence files, `.gitignore`, `.gitattributes` or `dependabot.yml` do not trigger it.
- A lint job (rustfmt, clippy) and a separate cargo-deny job run in parallel with the test jobs.
- Pull requests test on Windows x64, Linux x64 and macOS ARM64 without packaging. `main` also tests Linux ARM64 and macOS Intel and uploads a package per platform.
- Tests and packages share one `ci` build profile, so dependencies compile once per job. Caches are saved only from `main`; newer pushes cancel older runs on pull requests.
- Each job's summary shows how long the tests took and, when it packaged, the binary and package sizes.
- All third-party actions are pinned to commit SHAs; Dependabot updates them monthly and Cargo crates weekly.

**Perf** (`.github/workflows/perf.yml`):

- Runs weekly and by hand on Windows x64, Linux x64, macOS Intel and macOS ARM64.
- Makes a release build and runs the `perf_` tests. It records the binary size, the release build time, the time of the `perf_` tests and every `PERF` line.
- Results go to the job summary as a table and to a `perf-<platform>` artifact (`perf-<platform>.tsv`, kept 90 days). The run fails if no `PERF` lines were printed.
- Runs from `main` also save the release Rust caches that the Release workflow reads.

## Making a release

1. Set `version` in `Cargo.toml` (for example `0.3.0`) and push to `main`.
2. Tag and push: `git tag v0.3.0 && git push origin v0.3.0`.

**Release** (`.github/workflows/release.yml`) then:

- checks that the tag matches the Cargo version and runs fmt, clippy and cargo-deny;
- runs the tests and builds all five platforms with the optimised `release` profile and bundles llama-server;
- signs the builds when the signing secrets are set (see below);
- also makes a `.dmg` disk image for each macOS build, with an Applications link for drag-to-install;
- publishes the release with `kyttu-ai-<tag>-<platform>.zip` files, the two `.dmg` files and `SHA256SUMS.txt`. Tags containing `-` (like `v0.3.0-beta.1`) are published as pre-releases, which the in-app updater ignores.

These zip names are what the [[Updates|updater]] looks for, so keep them unchanged.

It can also be run by hand with an existing tag to publish it again.

### Optional signing

Signing runs only when its repository secrets exist; without them the release is built unsigned.

| Platform | Secrets | What happens |
|---|---|---|
| Windows | `WINDOWS_CERT_PFX` (base64 `.pfx`), `WINDOWS_CERT_PASSWORD` | `signtool` signs `KYTTU - AI.exe` |
| macOS signing | `APPLE_CERT_P12` (base64 Developer ID Application `.p12`), `APPLE_CERT_PASSWORD`, `APPLE_SIGNING_IDENTITY` | The app and the bundled llama.cpp files are signed with the hardened runtime; the `.dmg` is signed too |
| macOS notarization | `APPLE_ID`, `APPLE_TEAM_ID`, `APPLE_APP_PASSWORD` (an app-specific password), plus the signing secrets | The app and the `.dmg` are notarized and stapled |
