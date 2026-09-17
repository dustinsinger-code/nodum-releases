# Changelog

All notable changes to this project will be documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.0] - 2026-09-17

The fence stops being Claude-Code-only: Cursor and OpenCode sessions join the
graph, and the `claude` sessions you start yourself can now be governed too.

### Added
- **Cursor and OpenCode sessions appear on the graph.** Codex was the proof that
  Nodum can host agents it doesn't run; Cursor CLI and OpenCode now work the
  same way — grouped by working folder, badged by tool, with a readable
  transcript in the drawer. They stay read-only, so they never enter the kill,
  spend, or approval paths. Each tool has its own toggle in Settings.
- **Nodum can govern `claude` sessions it didn't start.** A `claude` you
  launched yourself — your own terminal, an IDE, a script — used to show up on
  the graph but run ungated. Settings → Guardrails → *Govern sessions Nodum
  didn't start* routes every tool call on the machine through the same
  guardrails, rules, Autopilot, inbox, and audit log. Your own hooks are left in
  place, your `~/.claude/settings.json` is backed up before the first edit, and
  turning it off restores it. It allows when Nodum isn't running, so closing the
  app never blocks your work; *Strict fence* opts into the opposite.
- **Rules can be scoped to the folder a call touches, not just the session it
  came from.** A rule protecting a repo used to miss an agent whose session
  lived in a *different* repo and reached into it — an agent that had never
  loaded the target's `CLAUDE.md` either. A path-scoped rule now holds for every
  agent that touches that folder, from any session and inside subagents. You
  still write them from the inbox's "Always…" links.
- **Changes outside a session's own folder are flagged and held for approval** —
  even under Autopilot — with a note naming the paths. An agent reaching outside
  its folder is provably working without that folder's `CLAUDE.md` in context.
  Reads are never gated, an explicit allow rule still wins, and it's switchable
  in Settings → Guardrails.
- **The inbox says which subagent made the call.** Rules can target an agent
  type, the audit log records it, and calls from **Explore** and **Plan** are
  marked "no CLAUDE.md" — those two skip yours by design, which turns a baffling
  rule violation into an explained one.
- **The Dock icon badges what's blocked on you.** Start an agent, switch to
  another app, and the count tells you it stopped at an approval you can't see —
  requests parked in the inbox, plus sessions sitting at Claude Code's own
  permission prompt. Agents merely idle between turns don't count.

### Changed
- **Anonymous usage telemetry is on by default, and the first-run consent banner
  is gone.** The banner asked a question most people dismissed before they knew
  what Nodum was. The switch now lives in **Settings → Privacy** and takes
  effect immediately, no relaunch. What is sent is unchanged and deliberately
  narrow: a random install id, app version, OS platform, and coarse event names
  — never code, prompts, file paths, working directories, or repo contents. If
  you explicitly declined under the old prompt, you stay declined.
- **Checkpoints no longer push the transcript off screen.** The list shows the 3
  most recent with a *Show all* toggle and expands into a bounded scroll area
  instead of growing the panel.

### Fixed
- **Completed background shells never left the graph.** Claude Code announces a
  background shell's exit on line kinds Nodum wasn't reading, so no shell ever
  looked finished and its node sat there until the session ended. Those are
  parsed now, and the node retires as intended.
- **A finished fleet lost its own output.** When a fleet's agents completed,
  what each repo actually did became unreachable at the moment the run
  succeeded, and every finished repo reappeared as *"starting…"*. Finished
  members now survive their sessions, keeping their repo, session, and real
  transcript for the life of the app.
- **Codex transcripts opened on boilerplate** — the environment block, IDE
  context, and AGENTS.md — instead of your actual prompt. Those are filtered,
  and the duplicate turns a resumed session re-records are collapsed.
- **Codex sessions showed a provider where the model belongs** — "openai"
  instead of "gpt-5.2-codex".

## [0.7.2] - 2026-08-06

Approving a risky call stops making you wait.

### Changed
- **Allow is no longer a pause.** When a flagged call needs your approval, Nodum
  snapshots the repo first so one click can undo whatever the command does — but
  that snapshot used to run *after* you clicked, and on a large repo it stalled
  the agent for several seconds every time. Nodum now takes the snapshot while
  the request is sitting in your inbox: the agent is stopped at the fence, so
  nothing can change your files while you decide, and by the time you click the
  snapshot is already done. On a 14,000-file repo the wait went from about five
  seconds to none.
- **Clearing a backlog is one snapshot, not one per call.** Approving ten flagged
  calls in the same repo used to run ten full snapshots back to back.
- The Allow button says **Snapshotting…** in the rare case a snapshot is still
  finishing, so a slow first one on a very large repo tells you what it's doing.

### Fixed
- **Snapshots taken at the same moment could collide.** Turn-start
  auto-checkpoints, the approvals pane, and the Checkpoints drawer can all fire
  at once — and several agents can share one repo. Those snapshots are now taken
  in order, and a snapshot no longer fails if its internal cache was left in a
  bad state by a crash or another copy of Nodum.

## [0.7.1] - 2026-08-01

### Fixed
- **Terminal output wrapped at the wrong width.** Claude's interface rendered
  rows a few columns too wide for the pane, so every row spilled its tail onto
  the next and the view turned to gibberish. Nodum now measures the pane and
  tells the terminal its true size, instead of trusting an estimate made before
  the pane existed.
- **Dragging a pane or the side panel garbled live output.** A resize now settles
  before the terminal is re-measured, so a drag no longer interrupts Claude
  mid-redraw and strands half-finished frames in the scrollback.
- **A terminal could freeze on a dead frame** after macOS reclaimed its graphics
  context. Rendering falls back cleanly and repaints.
- **Crash when a terminal was closed immediately after being opened.**

## [0.7.0] - 2026-07-27

The fence extends past managed agents to every terminal Nodum spawns.

### Added
- **Interactive terminals run behind the fence.** Until now only Nodum's managed
  agents routed their tool calls through the approval fence, and an interactive
  `claude` in a Nodum terminal ran unsupervised. Now every terminal Nodum spawns
  is governed: each tool call is held before it runs and passes through the same
  guardrails, policy rules, Autopilot, approval inbox, and audit log as a managed
  agent. The terminal waits while you decide.
- **Governed vs. observed, at a glance.** Every session on the graph and in the
  inspector is labelled **Governed** (Nodum enforces policy on it) or **Observed**
  (Nodum can see it but not gate it — an agent launched outside Nodum, or a Codex
  session). No more guessing which agents are actually behind the fence.
- **Spend metering and budget caps for terminals.** Interactive and externally
  launched sessions show live token spend and cost on their node, and a governed
  terminal can carry a hard spend cap that stops it at the limit.

## [0.6.0] - 2026-07-21

The fence goes up. Nodum moves from *watching* agents to *controlling* them, and starts governing a mixed fleet — Claude Code and OpenAI Codex — from one window.

### Added
- **Agent control layer.** A hard fence around autonomous agents: a per-agent **kill-switch** to stop a runaway session instantly, configurable **token/cost budgets**, an **Autopilot** mode that auto-approves safe actions while still holding risky ones for review, one-click **rollback** of an agent's changes, and **policy** rules that codify what agents are allowed to do — with every decision recorded to the audit log.
- **Cross-tool: OpenAI Codex on the graph.** Nodum now surfaces OpenAI Codex CLI sessions alongside Claude Code on the same live graph, with their transcripts, so a mixed fleet is visible from one window. A toggle shows or hides Codex sessions, and a configurable recency window controls which rollout logs are surfaced.
- **Review-risk readout.** The session inspector shows a read on how risky a session's pending changes are, so the work that needs human eyes stands out from the routine.
- **Searchable, filterable audit log.** The audit log can now be searched and filtered, and the filtered view exported.

## [0.5.3] - 2026-07-13

### Added
- **Opt-in usage analytics.** The anonymous telemetry behind the first-run consent gate now reports to a real backend. Nothing is sent unless you explicitly agree, and the contract is unchanged: only a random install id, the app version, your OS platform, and coarse event names — never code, prompts, file paths, or repo content.
- **Curated UI event tracking.** Only controls explicitly tagged with a stable name report interactions, and only that curated name is sent — never an element's text, label, or any on-screen content.

## [0.5.2] - 2026-07-09

### Added
- **Agent permission modes.** Custom agents can set a Claude Code permission mode (`default` / `acceptEdits` / `bypassPermissions` / `plan`), written to the exported `~/.claude/agents/<name>.md` frontmatter *and* applied to live sessions.
- **Inline approvals in the inspector.** A selected session's pending permission requests now appear directly in the Inspector with the same Allow/Deny controls as the Approvals tab, so a single-agent workflow doesn't have to switch tabs.

### Fixed
- **SDK tool approvals failed silently.** Approving an SDK tool call was rejected by the runtime's schema; approvals now echo the original input back so they go through.
- **Settings no longer disappear.** Custom agents, tab colors, layout, and rules now persist to a file in the app's data directory instead of renderer `localStorage`, whose origin is unstable under macOS Gatekeeper; existing settings migrate automatically on first launch.

### Changed
- Agent dialog placeholders render in muted text so empty fields no longer look pre-filled.

## [0.5.1] - 2026-07-08

A polish release: the transcript now renders Claude's replies as formatted markdown, and every session shows what its agent is doing right now.

### Added
- **Markdown transcripts.** Assistant and user messages, thinking blocks, and result summaries now render as GitHub-flavored markdown — headings, lists, tables, blockquotes, inline code, and fenced code blocks — instead of raw text. Tool calls, JSON, and shell commands stay monospace so they're still easy to scan, and links open in your default browser.
- **Live activity indicator.** Each running session shows what its agent is doing right now — *Thinking*, *Running &lt;tool&gt;*, or *Waiting for prompt* — with an elapsed timer and a gentle "looks stuck" hint when a working turn goes quiet with no tool in flight.
- **Read-only sessions.** Spawn a session under a read-only policy directly (not just via a saved custom-agent profile). Rather than dropping `Bash` entirely, read-only sessions now allow provably non-mutating commands (`ls`, `git log`, `cat`, …) while blocking anything that could write — redirections, command substitution, `sed -i`, `find -exec/-delete`, `git config/exec` options, and the like.

### Changed
- Approving or denying a permission that's already been resolved (the session ended, it timed out, or a rule decided it) is now a silent no-op instead of an error.
- SDK session failures now surface in the app instead of failing silently.

### Fixed
- **Notarized builds.** 0.4.0 and 0.5.0 shipped signed but *un*-notarized, which macOS rejects on the download path ("Apple could not verify…"). Releases now build through a wrapper that hard-fails unless notarization actually runs, so downloaded builds open cleanly through Gatekeeper.

## [0.5.0] - 2026-07-07

Nodum grows from a passive session viewer into a supervision surface for running many coding agents at once — dispatch, supervise, and guard a whole fleet from one window.

### Added
- **Approval inbox.** Every SDK tool-permission request now pools into one non-blocking queue instead of a per-agent modal. Requests are classified by risk (`execute` / `edit` / `network` / `read`), grouped by repo, and cleared with batch actions (*Allow all*, *Allow N reads*, *Deny all*). A **rules engine** lets one click ("always allow Read", "allow in this repo", "deny this tool") auto-resolve the current backlog and all future matches, with a transparent auto-decision feed. Deny always wins over allow.
- **Fleet dispatch.** Send one task across many repos as parallel SDK agents. A sky-accented fleet hub on the graph shows a live rollup (`2/3 agents · 1 starting`), edged to each member; membership is claimed by working directory as agents come online.
- **Guardrails.** A safety floor that runs before your rules: auto-blocks destructive calls (`rm -rf /` / `~` / `$HOME`, fork bombs, raw disk writes, plus your own deny patterns) and forces risky ones (recursive deletes, `curl | sh`, `git push --force`, `sudo`, `chmod 777`, secrets, edits outside the cwd) into the inbox even when a permissive rule would allow them. Configurable in Settings.
- **Custom agents.** Save reusable agent profiles — instructions, model, and a read-only tool policy — then spawn a session or dispatch a fleet from a profile. Read-only strips `Write`/`Edit`/`Bash`/`KillShell` at the SDK level. **Export to Claude Code** writes a profile to `~/.claude/agents/<name>.md` so the CLI can use it as a native subagent anywhere.
- **Activity timeline.** A live, tone-coded feed of what every agent did — fleets dispatched, subagents started, approvals decided, guardrails triggered, sessions ending.
- **Graph snapshot export.** Copy the current (filtered) graph as Mermaid or JSON.
- **Opt-in anonymous telemetry.** A first-run consent prompt asks whether to share anonymous usage. If (and only if) you agree, Nodum sends a random install id, the app version, your OS platform, and coarse event names — never code, prompts, file paths, or repo content. Toggle anytime in **Settings → Privacy**.

### Changed
- **Unified right dock.** The old two-side-panel layout is replaced by a single resizable dock that tabs between **Inspector**, **Approvals** (with a pending badge), and **Activity**, so the graph reclaims the full canvas.
- **Whole-app visual pass.** Design tokens, node cards with depth and glowing/pulsing status dots, a canvas vignette, and one shared button/dialog vocabulary throughout.
- **Legend and minimap now start collapsed**, and secondary header actions (snapshot export, feedback, demo toggle) moved into an overflow menu.
- SDK spawn now accepts a per-session `model`, appended system prompt, and tool denylist (used by custom-agent profiles).

### Privacy
Nodum still runs locally and reads files Claude Code already writes under `~/.claude/`. It makes **no network calls on its own unless you opt in** to the anonymous usage sharing described above. Sessions you spawn via the SDK use your existing Claude credentials and talk to Anthropic the same way `claude` does in your terminal.

## [0.4.0] - 2026-05-24

First public release. Nodum was a closed preview through 0.3.x; downloadable builds now ship from the [nodum-releases](https://github.com/dustinsinger-code/nodum-releases) repo. The source remains private for now.

### What you get in this build
- **Live graph of every Claude Code session running on your machine** — one node per conversation, grouped by project directory. Subagents hang off the parent Task call; MCP servers connect to the sessions using them with dashed lines.
- **Click any node to open a transcript drawer** with the full conversation, a Files-touched tab (every `Read` / `Edit` / `Write` / `MultiEdit` / `NotebookEdit` from the run, with op badges and an inline git diff), and a History tab listing prior subagents and background-bash runs for that session.
- **Background bash awareness.** Any shell Claude spawns with `run_in_background` shows up as its own node with live status (running → completed → killed), parent-session lineage, and final output bytes.
- **Spawn sessions from inside the app.** The **+ New session** button creates a managed (SDK) or interactive (PTY) Claude session with the cwd you pick; it appears on the graph the moment it starts.
- **Built-in terminals** with split views, drag-to-resize, and configurable font size.
- **Persistent settings** — legend / minimap visibility, idle filter, default new-session kind, editor command, custom `claude` binary path — plus OS notifications for SDK permission requests and session-end events.

### Changed since 0.3.1
- The header **Demo** toggle has been removed. Demo mode is still reachable by adding `?demo=1` to the URL or `#demo` to the fragment — useful if you want to take screenshots without a live Claude session running. The amber **demo** badge stays visible next to the title whenever demo mode is active, so you'll always know you're looking at mocked data.
- The header now shows the **current app version** next to the beta pill, sourced from `package.json` at build time. Worth knowing what you're running when filing an issue.

### Privacy reminder
Nodum is a local viewer. It reads files Claude Code already writes under `~/.claude/` and stores a small offsets file in your OS app-data directory. **Nothing is sent over the network by Nodum itself.** Sessions you spawn via the SDK use your existing Claude credentials and talk to Anthropic the same way `claude` does in your terminal.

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
