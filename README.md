# Nodum

A node-based desktop GUI for [Claude Code](https://docs.claude.com/en/docs/claude-code). It watches your local Claude Code state and shows every running session, its subagents, MCP connections, and background bash processes as a live graph. Spawn new sessions, resume old ones, and inspect what each agent is doing — all from one window.

> **Status:** early preview. Source is closed for now; this repo hosts the downloadable builds.

---

## Download

Grab the latest build from the [**Releases**](https://github.com/dustinsinger-code/nodum-releases/releases/latest) page:

- `Nodum-<version>-arm64.dmg` — macOS, Apple Silicon
- `Nodum-<version>.dmg` — macOS, Intel
- `Nodum-<version>-arm64-mac.zip` / `Nodum-<version>-mac.zip` — zipped `.app` if you'd rather skip the DMG

Open the DMG and drag `Nodum.app` into `Applications`. Double-click to launch.

---

## Requirements

- **macOS 12+** (Monterey or newer). Apple Silicon and Intel builds are both shipped.
- **[`claude` CLI](https://docs.claude.com/en/docs/claude-code) on your `PATH`.** Nodum is a viewer — it doesn't replace the CLI, it shows you what's running. If your `claude` is in an unusual location, set `CLAUDE_BIN` to its full path before launching.

To check:

```bash
claude --version
```

---

## What Nodum reads from your machine

Nodum is a **local viewer**. It reads files Claude Code already writes to your home directory:

- `~/.claude/sessions/<pid>.json` — live session lockfiles
- `~/.claude/projects/<encoded-cwd>/<sessionId>.jsonl` — per-session transcripts
- `~/.claude/projects/.../subagents/agent-*.jsonl` — subagent transcripts
- `~/.claude/ide/<port>.lock` — IDE/MCP connections

It also stores a small offsets file under your OS app-data directory so it doesn't re-read transcripts on relaunch.

**Nothing is sent over the network by Nodum itself.** Sessions you spawn from Nodum via the SDK use your existing Claude credentials and talk to Anthropic the same way `claude` does in your terminal.

---

## Troubleshooting

**"`claude` not found" or sessions never appear**
The `claude` CLI isn't on the `PATH` Nodum sees. Run `which claude` in your shell, then either add that directory to `PATH` for GUI apps or set `CLAUDE_BIN=/full/path/to/claude` before launching Nodum.

**Window opens but is blank**
Quit Nodum, delete `~/Library/Application Support/nodum/offsets.json`, and relaunch.

**Where Nodum keeps logs (if it has crashed)**
- macOS: `~/Library/Logs/nodum/`
- Linux: `~/.config/nodum/logs/`
- Windows: `%APPDATA%\nodum\logs\`

Log files only exist if Nodum has crashed or written diagnostic output — there's nothing to look at on a healthy run.

---

## Feedback

This is a closed preview — please open a [GitHub issue](https://github.com/dustinsinger-code/nodum-releases/issues) with bugs, surprises, or feature requests. If you can reproduce a crash, attach the relevant log file from the directory above.

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for per-version notes. Release artifacts and signed download links live under [Releases](https://github.com/dustinsinger-code/nodum-releases/releases).

---

## License

MIT — see [LICENSE](LICENSE).
