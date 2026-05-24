# Changelog

All notable changes to this project will be documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.1] - 2026-05-24

### Changed
- **Per-terminal IPC dispatch.** The preload now keeps a single `CG_TERMINAL_DATA_CHANNEL` listener and routes each chunk to the matching terminal id, replacing the old broadcast-and-filter model. With N mounted xterms, a single PTY chunk used to fan out into N callback invocations and N closure allocations on every byte; now it's one dispatch.
- **Xterm scrollback dropped from 5000 to 1000** (upstream default). Under heavy streaming (long Claude responses, `gh pr diff` output, etc.) the larger buffer was retaining megabytes of styled cells per terminal long after the user had moved on.

### Fixed
- **WebGL context is now released when the PTY exits.** Exited terminal tabs stay mounted so the user can scroll the final output, but the addon is now disposed on exit instead of holding an active GL context for the lifetime of the window. xterm falls back to its DOM renderer automatically.
- **Transcript map evicts entries for removed sessions and subagents.** A long-running app session previously accumulated per-node transcript history (up to 500 lines each, with potentially multi-MB raw tool-result payloads) until relaunch.

## [0.3.0] - 2026-05-08

### Added
- **Files-touched panel** in the session and subagent drawer — derived from `Read`/`Edit`/`MultiEdit`/`Write`/`NotebookEdit` tool calls, with op badges, an error flag from matching `tool_result.is_error`, and an expandable mini git diff. Untracked files show a content preview. Click a row to open the file in your editor.
- **Settings dialog** (gear icon in header) with sections for On startup (legend, minimap, default idle filter, default new-session kind), Terminal (font size, confirm before kill), Editor & paths (editor command, claude binary path), Notifications (permission requested, SDK session ended), and Reset preferences.
- **Resizable session drawer** — drag the left edge to resize, width persists across launches.
- **Minimap show/hide toggle** with a "Show minimap" pill in the corner when collapsed.
- **Legend show/hide** wired to the same `showLegend` setting as the inline Hide/Show button — toggling settings collapses the legend to its title bar instead of removing it entirely.
- **Active terminal tab indicator** — sky underline on the focused tab plus a harder dim on inactive colored tabs.
- **Multi-view terminal frame** — left/right/bottom borders on each xterm cell with the active column accented in sky-700.
- **Error boundary** around the SessionDrawer and root App so an uncaught render error no longer black-screens the window.
- **OS notifications** for SDK permission requests and SDK session end (focus-gated; only fires when the window isn't the foreground app).
- **Demo mode** Files-tab fixture — `/Users/demo/code/nodum/src/renderer/state/selectors.ts` returns a curated memoization diff so the diff render path is showcased in screenshots.
- New IPC: `getFileDiff` runs `git diff HEAD -- <file>` from the session's cwd with a 64 KB cap, returning `diff` / `untracked` / `no-changes` / `not-in-repo` / `missing` / `error` variants.

### Changed
- **`revealCwd` IPC renamed to `revealPath`** and now accepts both files and directories. Files use `shell.showItemInFolder` so the OS file explorer selects the file in its parent.
- **Editor command is now configurable** in Settings → Editor & paths — falls back to `code`. Any PATH-resolvable name works (`cursor`, `subl`, `idea`, `nvim`, …).
- **Claude binary path is now configurable** in Settings — overrides PATH/`CLAUDE_BIN` for both PTY and SDK spawn paths. SDK uses the `pathToClaudeCodeExecutable` option.
- New session dialog pre-selects PTY or SDK based on the `defaultSessionKind` setting.

### Fixed
- **Split-view xterm refit** — toggling a split column now re-fits every visible cell after layout commits, so new output no longer wraps at the wrong column count or stays stuck at the previous size.
- **Demo mode repaints** painted output through a full RIS reset (`\x1bc`) when the visible-column count changes, so demo terminals re-wrap cleanly at the new width.
- The internal terminal-cell border in multi-view dropped its top edge so it no longer doubles up against the header's `border-b`.

## [0.2.0] - 2026-05-02

### Added
- History tab now lists background bashes alongside subagents, with filter pills (All / Subagents / Bash) and a sort dropdown (Most recent / Oldest / Duration). Bash rows expand into a details view with command, status, start/end times, output bytes, and output file path.
- New `listBashHistory` IPC backed by a streaming JSONL parser (`src/main/derive/bashHistory.ts`).

### Fixed
- Background bash nodes no longer stay green forever after the shell finishes. `bashTracker` now parses the `<task-notification>` string payload Claude actually emits (the `<exit_code>` heuristic never matched real output, only synthetic test fixtures).
- Terminal background bashes now age out of the graph 30s after going `completed`/`killed`, mirroring the subagent silence sweep, instead of lingering until the parent session ends.

## [0.1.0] - 2026-05-02

### Added
- Initial project scaffold: Electron + Vite + React + TypeScript.
- Cross-platform path resolution for `~/.claude` data.
- macOS packaging: `dist:mac`, `dist:mac:arm`, `dist:mac:intel` produce signed-by-nobody DMGs and zips in `release/`.
- Bundled `build/icon.png` for electron-builder.
