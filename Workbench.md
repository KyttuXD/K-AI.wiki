# Workbench

**Workbench** in the sidebar is a small toolbox for the open project folder (the workspace). It has three tabs: **Git**, **Editor** and **Terminal**. Nothing here goes through the model; you do everything yourself.

## Git

The **Git** tab shows the workspace's changes. It needs `git` installed and on your PATH; a folder that is not a repository shows *Not a git repository*. The list refreshes every 5 seconds while the tab is open, or when you click **Refresh**.

### Status and diffs

Changes are listed in two groups:

- **STAGED** — what is in the index, compared with the last commit.
- **CHANGES** — what differs in your files, compared with the index. New (untracked) files are marked `U`.

Each row starts with a status letter (`M` modified, `A` added, `D` deleted, `R` renamed, `U` new or conflicted). Click a row to see its diff on the right; a new file is shown as all added lines. Double-click a row (or click **Open**) to open the file in the Editor tab.

### Stage, unstage and discard

| Button | Where | What it does |
|---|---|---|
| **Stage** / **Stage all** | CHANGES | Adds the file(s) to the index (`git add`) |
| **Unstage** / **Unstage all** | STAGED | Takes the file(s) out of the index; your file is not changed |
| **Discard** | CHANGES | Throws away the file's unstaged changes, returning it to its staged (index) version, which is the last commit when nothing is staged. A new file is deleted |

**Discard** asks first. Before it changes anything, the file is copied to the data folder's `backups/` folder; if that copy fails, nothing is discarded.

### Checkpoints

A checkpoint is a snapshot of your tracked files that you can go back to. It does not commit to your branch and does not change your files or the index.

1. Type a name in **Label** (optional) and click **Create**.
2. To go back, click **Restore** next to a checkpoint and confirm.

Restoring puts tracked files back the way they were in the checkpoint; tracked files added since then are removed. Untracked files are never included in a checkpoint and are left alone on restore. Before restoring, the current state is saved as a new checkpoint (*Before restoring checkpoint N*), so a restore can be undone.

In Code mode, the assistant also creates a checkpoint named *Before agent changes* before its first approved file change in each message (see [[Chat and Coding]]).

Up to 50 checkpoints are kept per repository; older ones are dropped. They are stored as git refs under `refs/kyttu/checkpoints/`.

## Editor

The **Editor** tab is a simple text editor for workspace files.

- **Open a file** from the list on the left (type in **Filter files** to narrow it), with **Open…**, or with Ctrl+P (see below). The reload button above the list reads the file list again.
- **Limits:** UTF-8 text files up to 128 KB.
- **Highlighting** for Rust, JavaScript, TypeScript, Python, TOML, JSON and Markdown (headings, quotes and fenced code). Other files are shown as plain text.
- A dot next to the file name means it has unsaved changes.

### Find

**Find** (Ctrl+F) opens a search box. Matching ignores upper and lower case. The counter shows which match you are on (for example `3/12`). **Next** or Enter goes to the next match, **Prev** or Shift+Enter to the previous one, and Esc or **×** closes the box.

### Diff

**Diff** shows your unsaved changes compared with the file as it was when you opened (or last saved) it. Click it again to go back to editing.

### Save and reload

**Save** (Ctrl+S) writes the file.

- **Stale check:** if the file was changed on disk since you opened it (by another program, or by the assistant), the save is refused. Use **Reload** to read the current file, then make your edit again.
- **Backup:** the previous content is copied to the data folder's `backups/` folder before it is replaced.

**Reload** reads the file from disk again. If you have unsaved edits, the app asks before throwing them away; the same happens when you open another file. After a **Discard** or **Restore** in the Git tab, an open file without unsaved edits is reloaded automatically.

## Terminal

The **Terminal** tab runs saved commands (task profiles) and shows their output.

### Task profiles

Click **+ Add** under **TASKS** and fill in:

| Field | Meaning |
|---|---|
| **Name** | Your label for the task |
| **Program** | The program to run, for example `cargo`. Found on your PATH or in the workspace |
| **Arguments** | Separated by spaces; put an argument that contains spaces in double quotes |

Click **Run** (or double-click a task) to start it. **Remove** deletes the profile. Profiles are saved with your settings.

The program is started directly in the workspace folder, without a shell, so shell features such as pipes (`|`) or `&&` do not work. It gets a cleaned environment: only the fixed list of variables described in [[Chat and Coding]]. Tasks you run here do not ask for approval, because you start them yourself.

### Sessions

Each run opens a session tab above the output. A green dot means it is still running. The status line shows **Running**, **Exited with code N** or **Stopped**.

- **Stop** ends the program and every process it started (the whole process tree). On Windows this uses a Job Object; on Linux and macOS, a process group.
- **Clear** empties the output.
- **×** closes the session tab, stopping the program first if it still runs.

The last 1 MB of output is kept per session. Sessions keep running when you switch workspace, and all of them are stopped when the app closes.

## Quick open (Ctrl+P)

Press Ctrl+P (Cmd+P on macOS) anywhere in the app to open the **Go to file** box. Type part of a file name; letters match in order, so `wbrs` finds `src/ui/workbench.rs`. Use the arrow keys and Enter, or click a result, to open it in the Editor tab. Press Ctrl+P again or Esc to close it.

In a git repository the list honours `.gitignore`: it holds tracked files plus untracked files that are not ignored. In other folders it skips `.git`, `target`, `target-pass`, `node_modules`, `dist` and `.venv`. At most 20,000 files are listed and 40 results are shown.
