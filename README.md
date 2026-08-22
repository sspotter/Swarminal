# BridgeMind‑PTY

An agent‑orchestration desktop IDE: a resizable grid of independent terminal panes, each
running a real pseudo‑terminal (PTY). Every pane can be a plain shell or auto‑launch an
existing CLI coding agent (`claude`, `codex`). A workspace sidebar switches between repos;
an embedded browser panel previews localhost — all without leaving the app.

Inspired by BridgeMind / BridgeSpace. The key idea: **orchestrate CLI processes, not model
calls** — each "agent" is an existing coding CLI running inside a terminal.

**Stack:** Electron · electron-vite + React + TypeScript · xterm.js + node-pty ·
react-mosaic · Zustand · `WebContentsView` browser panel.

## Features (phases 0–70 shipped)

- **Workspaces** — each workspace is a repo directory; panes default their `cwd` to it.
  Sidebar rows show a live git branch + dirty marker (`main •`, 5 s poll) and a status
  rollup dot; workspaces are removable (hover ✕) and **drag-reorderable** — position 1
  is whatever you reach for with `Ctrl+Shift+1`. A removed workspace lands in a **recent
  workspaces** menu (persisted, newest first) for one-click re-add, and right-clicking a
  row opens a context menu: **Reveal in file manager** / **Copy path** / **Duplicate**
  (same repo path, fresh fleet of panes). **Drag a folder from the OS file manager onto
  the sidebar** to add it as a workspace, and a type-to-filter box narrows a long list.
  A gear icon on each row opens a per-workspace settings popover.
- **Terminal grid** — react-mosaic layout of N resizable panes, each a real ConPTY-backed
  shell. New panes default to `cmd` (cmd.exe); the `shell` kind opens PowerShell 7
  instead (Windows PowerShell fallback) if you want it. Workspaces, layout, and pane
  config persist across restarts (`session.json` in userData, debounced writes).
- **One-click agents** — pane kinds `cmd` / `shell` / `claude` / `codex`; agent panes auto-run the
  CLI once the shell prompt is live. The kind→command mapping is an allowlist resolved in
  the main process; the renderer can never inject a command. Extra agents can be registered
  in `agents.json` in the app's userData directory:
  `[{ "kind": "gemini", "command": "gemini" }]` (validated at startup; unknown kinds
  degrade to a plain shell). A per-workspace **dangerous mode** toggle (gear popover or
  context menu) launches that workspace's `claude` panes with
  `--dangerously-skip-permissions` — opt-in per workspace, never global.
- **PTY survival** — switching workspaces detaches the UI only: shells and agents keep
  running in background workspaces, and switching back re-attaches with a replay of the
  recent output ring (64 KB). PTYs die only on tile close, restart, workspace removal, or
  app quit.
- **Live status everywhere** — per-pane title-bar dot: amber `starting`, green `running`,
  pulsing `working` (output in the last 2 s), red `exited` + exit code in the title. The
  sidebar rolls panes up attention-first (a dead pane is never masked by a busy neighbor),
  and background pane deaths are tracked via a global exit watcher. Exited panes get an
  in-place **↻ Restart** button, and an opt-in **auto-restart** setting revives non-zero
  exits by itself (rate-limited so a broken command can't spin-loop; a clean `exit` stays
  dead). A slim **fleet status bar** footer shows workspace/pane totals with per-status
  chips — clicking the exited chip cycles through workspaces that have dead panes.
- **Browser panel** — `WebContentsView` tabs (max 8) with URL bar and
  back/forward/reload; background tabs keep real navigation history. When a pane prints a
  dev-server URL (`localhost` / `127.0.0.1` / `0.0.0.0`), a chip appears over the terminal;
  one click opens it in the panel. A `</>` toolbar button toggles detached Chromium
  DevTools for the active tab (console, network, DOM inspection of the preview).
- **Keyboard-first pane control** — the `Ctrl+Shift` layer (bare `Ctrl` stays with the
  shells): `T` new pane, `D` duplicate the focused pane (same kind — another `claude`
  in one keystroke), `B` browser toggle, `1..9` switch workspace, `W` close the focused
  pane (a **confirm modal guards panes that are actively working** — no more killing a
  running agent with a mis-keyed combo), `[` / `]` cycle focus in layout order,
  `Enter` zoom/un-zoom the focused pane
  (a view — un-zoom restores the exact splits), `F` find-in-terminal, `R` rename the
  focused pane, `X` restart every exited pane, `E` close every exited pane (the sweep to
  `X`'s revive), `L` clear the focused terminal's buffer, `S` save the focused pane's
  scrollback to a text file, `=` / `-` grow/shrink the terminal font app-wide (8–24 px,
  persisted), `P` command palette, `A` broadcast typing to all panes (tmux
  synchronize-panes; amber pill while armed, disarmed on workspace switch), `C` / `V`
  copy the terminal selection / paste into the focused pane (bare `Ctrl+C` stays a
  SIGINT), `Z` reopen the last closed pane (name/kind restored, fresh PTY), `K` jump to
  any pane in any workspace by name, `G` search pane *output* across the whole fleet
  ("which pane had that error"), `U` pin/unpin the focused pane, `I` toggle the pane
  details panel (cwd, uptime, scrollback size, exit code), `/` shortcut
  cheat sheet (drift-guarded by a unit test against the resolver). Focus follows clicks
  and is marked with an accent border. Workspaces rename via double-click on the sidebar
  name. The window title tracks the active workspace plus an app-wide `(N exited)`
  attention prefix, so a backgrounded window still tells you agents died.
- **Find-in-terminal** — incremental highlight-as-you-type search over a pane's scrollback
  (`@xterm/addon-search`) with a match counter; `Enter`/`Shift+Enter` step, `Escape`
  returns to the terminal.
- **Git diff viewer** — click a workspace's branch badge for a read-only, colorized
  `git diff HEAD` modal (falls back to `git diff` on fresh repos; capped at 512 KB). Same
  security stance as the badge itself: fixed args via `execFile`, the renderer only ever
  picks the directory.
- **Exit notifications + history** — a pane dying in a background workspace raises a
  desktop notification (clicking the OS toast focuses the window and jumps straight to
  the dead pane), and the toolbar bell keeps a history (unread badge, capped at 50);
  clicking an entry jumps to the pane itself, not just its workspace.
- **Close-guard family** — every blast radius gets a confirm modal when it would kill
  `working` panes: single pane (`Ctrl+Shift+W` / tile close), workspace removal
  (sidebar ✕), app quit (window ✕ / Alt+F4), and session import (which replaces the
  whole fleet). **Pinned panes** go further: 📌 a pane (context menu or `Ctrl+Shift+U`)
  and every close path refuses outright — the menu's Close entry disappears, mosaic tile
  close snaps back, workspace removal shows a Cancel-only modal — until it's unpinned.
- **Session export / import** — toolbar buttons write the persisted session (workspaces,
  panes, layout, browser tabs) to a portable JSON file and load one back. Import validates
  the file, regenerates every id (import-after-export and double-import are safe), kills
  the replaced PTYs, and swaps the fleet in; invalid files raise a notification.
- **Command palette** — `Ctrl+Shift+P` opens a type-to-filter palette over every app
  action (entries derive from the shortcut cheat sheet, so the two can't drift) plus
  per-workspace switch entries and settings; arrows select, `Enter` runs.
- **Pane context menu** — right-click a pane tile for Rename, Duplicate, Copy/Paste,
  Clear buffer, Save scrollback, Reveal folder / Copy path (the pane's `cwd`), Restart
  (exited panes), Pin/Unpin, and Close — the same guarded code paths as the keyboard
  layer.
- **Settings modal** — the toolbar gear opens live-applied, persisted settings:
  font-size stepper (8–24 px), scrollback depth tiers (1k / 5k / 10k / 50k lines),
  **light/dark theme** (CSS variables + every xterm, applied live), and the
  auto-restart toggle.

## Development

```sh
npm install
npm run dev        # electron-vite dev with HMR
npm run typecheck  # tsc for node + web configs
npm run lint       # eslint
npm test           # vitest unit suites (main + renderer)
npm run build      # typecheck + electron-vite build
npm run test:e2e   # Playwright-for-Electron specs (run build first)
npm run build:win  # packaged installer via electron-builder
```

E2E specs launch the built app with `BMPTY_E2E=1`, which seeds deterministic workspaces
and keeps session persistence inert, so tests never clobber your real `session.json`.

## Architecture

```
renderer (React + zustand)                 main (Node)
┌─────────────────────────────┐            ┌──────────────────────────────┐
│ WorkspaceSidebar            │            │ PtyManager (node-pty,        │
│  git badge · rollup dot     │  IPC via   │  flush coalescing, 64KB ring,│
│ LayoutGrid (react-mosaic)   │◄──────────►│  attach-or-spawn)            │
│  TerminalPane (xterm.js)    │  preload   │ AutoLaunchTracker (allowlist)│
│   activityMonitor           │  bridge    │ GitService (fixed git query) │
│   urlDetector               │            │ SessionStore (debounced JSON)│
│ BrowserPanel (tab strip UI) │            │ BrowserPanelController       │
│ useAppStore (single store)  │            │  (WebContentsView per tab)   │
└─────────────────────────────┘            └──────────────────────────────┘
```

- `src/shared/types.ts` is the neutral contract both processes import; the layout tree is
  JSON-serializable and independent of react-mosaic's types.
- The renderer never supplies commands: PTY spawn uses the main process's shell pick, agent
  launch is an allowlist, and `git status` runs with fixed args via `execFile` (no shell).
- Runtime-only state (git info, pane restart generation, detected URLs) lives in separate
  store maps so it never rides into the persisted session.

## Docs

- **[MVP design spec](docs/specs/2026-07-05-bridgemind-pty-mvp-design.md)** — architecture,
  data model, phased build sequence, risks.
- `docs/specs/` — one design doc per phase (persistence, agent launch, browser panel,
  status detection, activity heuristics, git indicator, lifecycle controls, URL detection,
  PTY survival, status rollup, exit notifications, agent registry, save dedupe, shortcuts,
  activity hub, pane focus, terminal search, pane zoom, git diff viewer, shortcut help,
  broadcast input, pane rename, workspace rename, restart-all-exited, window title,
  browser devtools, clear terminal, duplicate pane, confirm-close guard, workspace
  drag-reorder, session export/import, font-size controls, notifications center,
  save scrollback, close-exited sweep, recent workspaces, workspace context menu,
  settings modal, pane context menu, command palette, light/dark theme, auto-restart,
  terminal copy/paste, drop-to-add workspace, fleet status bar, pane path menu, pane
  details sidebar, reopen closed pane, cross-workspace pane jump, duplicate workspace,
  sidebar filter, the workspace/quit/import close-guard family, notification pane jump,
  cross-pane content search, native notification click-through, workspace dangerous
  mode, workspace gear settings, pin panes).
- `docs/superpowers/plans/` — the corresponding TDD implementation plans, checked off.
- `docs/spike-findings.md` — Phase 0 node-pty/Electron spike results.
