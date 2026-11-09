# Updates

The app updates itself from this repository's [GitHub releases](https://github.com/KyttuXD/Kyttu-AI/releases).

## How it works

1. When the app starts (at most every 6 hours), it asks GitHub for the latest stable release. Pre-releases are ignored.
2. If it is newer than the running version, a slim banner offers **Install**, **Later** and the release notes.
3. **Install** downloads the zip for your platform into the data folder's `updates/` folder (resumable) and checks it against the release's `SHA256SUMS.txt`. A mismatch stops the update.
4. The app waits until any reply in progress finishes, stops the model and Discord bots, swaps in the new version and restarts:
   - **Windows:** the running exe is renamed to `.old` and the new `KYTTU - AI.exe` and `llama` folder are moved in.
   - **macOS:** the old `KYTTU - AI.app` is moved aside and the new bundle is moved in, then opened. The download's quarantine flag is cleared only after the checksum matched.
   - **Linux:** the binary and `llama` folder next to it are replaced. Unpacking uses `unzip`, which must be installed (for example `sudo apt install unzip`).
5. Leftover `.old` files are removed on the next start.

**Settings → UPDATES** shows the current version, has **Check for updates**, and lets you turn off automatic checks with **Check for updates at launch**.

Updates cannot install when the app runs from a development build (`cargo run`); download a release instead.

The updater always uses the zip files. The macOS `.dmg` disk images on the releases page are for installing by hand.

## Releases

Releases are made by CI when a version tag is pushed — see [[Building from Source#making-a-release]].
