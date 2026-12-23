# <h1 align="center">Atlis Dev IDE</h1>

<p align="center">
  <a href="https://v2.tauri.app/"><img src="https://img.shields.io/badge/Tauri-v2-FFC131?logo=tauri&logoColor=white" alt="Tauri"></a>
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Rust-Core-000000?logo=rust&logoColor=white" alt="Rust"></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React"></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="LICENSE"><img src="https://gist.githubusercontent.com/Endermanking1/fc773f9d6dd10a7d981e00996773960d/raw/2a35a338b19649cc1b53159a597e5c7a96310146/license-badge.svg" alt="LICENSE"></a>
</p>

<p align="center">
  <em>A desktop AI coding agent that brings intelligent development workflows directly to your workspace.</em>
</p>

<p align="center">
  Built by <a href="https://atlisai.org">Atlis Studios</a>.
</p>

---

## Overview

Atlis Dev IDE is a desktop AI coding agent that lets you work with Claude, GPT and other OpenAI-compatible models directly inside your development environment.

The agent can read, edit, search and execute code within your workspace, with an approval system that keeps you in control of potentially risky operations.

The current public release is 2.3. Version 2.0 was a complete rewrite using Tauri 2 and a Rust core. It is designed for fast startup, smooth performance during extended sessions and local data storage through SQLite.

## Screenshots

| Agent | Code |
|---|---|
| ![Agent view: transcript with tool rows, a diff and the approval card](docs/screenshots/agent.png) | ![Code view: file tree, Monaco editor and terminal](docs/screenshots/code.png) |

| Skills | Settings |
|---|---|
| ![Skills view: skill list and SKILL.md editor](docs/screenshots/skills.png) | ![Settings: providers, agent, safety and memory pages](docs/screenshots/settings.png) |

## Features

- **Rust core.** The agent loop, providers, tools, storage and secrets live in `atlis-core`, a standalone Rust crate with unit tests and no UI dependency. The Tauri shell acts as a thin command layer. There is no Electron and no local HTTP server. The release binary is approximately 20 MB.

- **Prompt caching.** Each session freezes its system prompt and tool list, sorted by name, at the first message and keeps history append-only. This keeps the prefix byte-stable. Anthropic requests use explicit cache breakpoints, including a one-hour breakpoint on the stable prefix, followed by the session context and moving tail. OpenAI-compatible providers use automatic prefix caching. The status bar displays context size and the cache hit rate of the latest request.

- **Skills, memory and session search.** Inspired by workflows found in Hermes Agent, Atlis supports reusable skills, persistent memory and searchable conversations. Skills are folders containing a `SKILL.md` file in `~/.atlis/skills`, alongside project and external skill directories. The agent receives a skills index and can load skills when needed, as well as create or modify them with approval. `MEMORY.md` and `USER.md` provide persistent memory across sessions. SQLite FTS5 indexes every message, allowing both sidebar search and the agent's `session_search` tool to retrieve earlier conversations.

- **Fast chat.** Stream deltas are buffered outside React and flushed once per animation frame. Finished messages are memoised, while the transcript is virtualised and loaded in pages. This keeps conversations with thousands of messages responsive while scrolling and streaming.

- **Agent tools and approvals.** Includes `read_file`, `write_file`, `patch`, `delete_file`, `list_dir`, `search_files`, `find_files`, `run_command` (live output), `web_search`, `web_fetch`, `todo`, `memory`, `skill_view`, `skill_manage`, `session_search` and `delegate_task` (sub-agents). Risky operations display an inline approval card with options to allow once, allow for the session, always allow or deny. A hardline blocklist prevents restricted operations, even in YOLO mode. File tools are sandboxed to the workspace.

- **Checkpoints.** Before a turn first modifies a file, its original contents are saved. Restore Files allows you to return the workspace to the state it was in before that turn.

- **Long conversations.** Context compaction automatically summarises older messages when the prompt gets too large. It can also be triggered manually with `/compress`, keeping the latest conversation turns verbatim.

- **Code view.** Includes a file tree with live refresh, Monaco editor, an integrated terminal using PTY, quick file opening and workspace search.

- **Scheduled tasks.** Schedule prompts to run once at a specified time or repeatedly at fixed intervals. Each execution creates a normal session that can be opened and reviewed.

- **Multiple providers.** Supports Anthropic, OpenAI, OpenRouter, DeepSeek, Groq and local servers such as Ollama. API keys are encrypted using AES-256-GCM, with the master key stored in the operating system's keyring.

## Install on Windows

1. Download `Atlis-Dev-IDE_<version>_x64-setup.exe` from [GitHub Releases](https://github.com/Endermanking1/Atlis-Dev-IDE/releases).


2. Run the installer. It installs for the current user without administrator privileges.

3. The installer fetches the WebView2 runtime if it is missing. Windows 11 already includes it.

4. The installer is not currently code-signed, so Windows SmartScreen may display a warning. Make sure the installer came from the official Atlis IDE repository before proceeding.

## Install on Linux

Download the Linux build for your distribution from [GitHub Releases](https://github.com/Endermanking1/Atlis-Dev-IDE/releases):

- **AppImage:** `Atlis-Dev-IDE-<version>-x86_64.AppImage` — make it executable (`chmod +x`) and run it.
- **Debian / Ubuntu:** `Atlis-Dev-IDE_<version>_amd64.deb`
- **Fedora / RHEL:** `Atlis-Dev-IDE-<version>-1.x86_64.rpm`

### NixOS

The source repository is currently private, so there is no public Nix flake to run or add as an input yet. Use the AppImage or one of the Linux packages above for now.

## Source availability

Atlis Dev IDE is proprietary software and its source repository is currently private, so building from source is not available to the public. Public downloads are published on the [Releases page](https://github.com/Endermanking1/Atlis-Dev-IDE/releases) of this repository.

## Project structure

| Path | Description |
|---|---|
| `crates/atlis-core/` | Core application logic without Tauri. Includes `agent/` (turn loop, approvals, prompt, compaction and usage), `providers/` (Anthropic, OpenAI-compatible APIs, SSE and model catalog), `tools/`, `db/` (SQLite schema, sessions, FTS search and legacy import), `secrets.rs`, `skills.rs`, `memory.rs`, `safety.rs`, `scheduler.rs`, `pty.rs`, `watch.rs` and `workspace.rs`. |
| `src-tauri/` | Desktop application shell (`atlis-dev-ide`). Contains the builder, plugins, managed state, event sinks, `commands/*.rs`, `tauri.conf.json`, capabilities and icons. |
| `src/` | React 19 and TypeScript frontend. Contains `components/` (shell, chat, code, review, skills, tasks, settings and UI), `stores/` (Zustand), `lib/` (types mirror, typed IPC and browser mock) and `styles/`. |
| `flake.nix` | Development shell, default package, application, overlays, formatter and checks. |
| `.github/` | CI workflows, Windows build workflow and supporting scripts. Includes `workflows/ci.yml`, `workflows/windows.yml` and `scripts/headless-smoke.sh`. |
| `docs/` | Project architecture documentation and screenshots. |

## Keyboard shortcuts

On macOS, `Ctrl` is replaced by `Cmd`. Settings > Shortcuts displays the same shortcut table.

| Shortcut | Action |
|---|---|
| `Ctrl+K` | Command palette (commands, sessions, files, settings pages and skills). |
| `Ctrl+N` | New session. |
| `Ctrl+B` | Toggle the side panel. |
| `Ctrl+J` | Toggle the work pane (Files, Terminal and Review). |
| `Ctrl+1` to `Ctrl+4` | Switch between Agent, Code, Skills and Scheduled Tasks. |
| `Ctrl+,` | Open Settings. |
| `Ctrl+P` | Quick open a file. |
| `Ctrl+Shift+F` | Search the workspace. |
| `Ctrl+S` / `Ctrl+W` | Save the file / close the editor tab. |
| `F2` (file tree) | Rename. |
| `Ctrl+\`` | Toggle the terminal. |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` (terminal) | Copy / paste. |
| `Enter` / `Shift+Enter` | Send the prompt (queues it during an active run) / insert a new line. |
| `Esc` | Stop the current run. |
| `Up` (empty composer) | Recall the previous prompt. |
| `1`, `2`, `3`, `4` (approval card) | Allow once / allow for the session / always allow / deny. |
| `/` and `@` (composer) | Slash commands and skills / attach a workspace file. |

## Data locations

| Data | Linux | Windows |
|---|---|---|
| App database (sessions, messages, providers, settings, tasks and checkpoints) | `~/.local/share/org.atlisai.atlisdevide/atlis.db` | `%APPDATA%\org.atlisai.atlisdevide\atlis.db` |
| Master key for API-key encryption | OS keyring (Secret Service), service `org.atlisai.atlisdevide`, user `master-key` | Windows Credential Manager, same names |
| Master key fallback (when no keyring is available or `ATLIS_NO_KEYRING=1`) | `master.key` next to the database, permissions `0600` | `master.key` next to the database |
| Skills, memory and identity (`skills/`, `memories/MEMORY.md`, `memories/USER.md` and optional `SOUL.md`) | `~/.atlis/` | `%USERPROFILE%\.atlis\` |
| Window size and position | `~/.config/org.atlisai.atlisdevide/` | `%APPDATA%\org.atlisai.atlisdevide\` |

`ATLIS_HOME` changes the location of `~/.atlis/`, which is useful for test profiles.

Application logs are written to stderr. Set `RUST_LOG=debug` for more detailed logs.

Settings > Data displays the storage paths and allows you to export everything into a single file.

## Migrating from 1.x

Atlis Dev IDE 2.0 includes a migration system for users moving from the previous version.

- **Separate installation.** Version 2.0 installs alongside 1.x and does not modify the old installation's data.
- **Database detection.** On startup, the application checks for the previous database:
  - Linux: `~/.config/Atlis Dev IDE/db/atlis.sqlite`
  - Windows: `%APPDATA%\Atlis Dev IDE\db\atlis.sqlite`
- **Import process.** When an old database is found, Settings > Data displays **Import from Atlis 1.x**.
- **Imported information.** Conversations and messages (converted to the 2.0 block format), providers, settings and scheduled tasks are imported. The old database is opened read-only.
- **Repeated imports.** Running the import again only adds records that have not already been imported. Previously imported rows are skipped, and imported settings only fill values that have not been changed in 2.0.
- **API keys.** Some API keys may need to be entered again because 1.x encrypted most keys using a format that 2.0 cannot read. Affected providers are marked with a "key needs re-entry" flag. Open Settings > Providers, enter the key again and select Test Connection. Keys that were stored unencrypted in 1.x are imported as they are.
- **Removing 1.x.** Once you are satisfied with the migration, you can uninstall the old version through the Windows app list or remove the previous `Atlis_Dev_IDE.exe` or AppImage. Its data directory remains until you manually delete it.

## Architecture

Atlis Dev IDE uses a Tauri 2 shell with a Rust core (`atlis-core`) and a React 19 / TypeScript frontend. Sessions, messages, providers, settings, tasks and checkpoints are stored locally in SQLite, and API keys are encrypted with a master key held in the operating system keyring.

## License

<a href="LICENSE"><img src="https://gist.githubusercontent.com/Endermanking1/fc773f9d6dd10a7d981e00996773960d/raw/2a35a338b19649cc1b53159a597e5c7a96310146/license-badge.svg" alt="Atlis-License"></a>

Atlis Dev IDE is proprietary software owned by **Atlis Studios**.

Copyright © 2026 Atlis Studios. All rights reserved.

The source code in this repository may not be copied, modified, redistributed, reused or incorporated into other projects without prior written permission from Atlis Studios.

Public access to this repository does not grant permission to use its source code.

See [LICENSE](LICENSE) for the complete license terms.

Third-party dependencies and materials remain subject to their respective licenses.

---

<p align="center">
  <strong>Atlis Studios</strong>
  <br>
  <a href="https://atlisai.org">Website</a> · <a href="https://github.com/Endermanking1/Atlis-Dev-IDE">Repository</a>
</p>
