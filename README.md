<div align="center">

<img src="Logo.png" alt="Swarminal Logo" width="140" height="140" style="border-radius: 28px; box-shadow: 0 0 40px rgba(0,220,255,0.35);" />

# ⚡ Swarminal (BridgeMind-PTY)

### The Next-Generation Multi-Agent Orchestration Desktop IDE

[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-00dcff?style=for-the-badge&logo=github)](https://sspotter.github.io/Swarminal/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2B%20%7C%20ConPTY-0972d3?style=for-the-badge&logo=windows)](https://sspotter.github.io/Swarminal/#download)
[![Release](https://img.shields.io/badge/Release-v77.77.77-a855f7?style=for-the-badge&logo=electron)](https://sspotter.github.io/Swarminal/#download)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<p align="center">
  <b>Run a fleet of autonomous CLI coding agents side-by-side in real ConPTY terminals.</b><br>
  Built-in browser preview, instant keyboard control, live status monitors, and session persistence.
</p>

[🌐 Live Website](https://sspotter.github.io/Swarminal/) • [⬇ Download v77.77.77](Swarminal77.77.exe) • [✨ Key Features](#-key-features) • [⌨ Keyboard Shortcuts](#-keyboard-shortcuts) • [🏗 Architecture](#-architecture)

---

<img src="hero-app.png" alt="Swarminal Multi-Agent Grid" width="100%" style="border-radius: 12px; border: 1px solid rgba(0,220,255,0.2);" />

</div>

---

## 🌟 Why Swarminal?

Traditional IDEs treat AI as a single sidebar chatbot. **Swarminal** flips the model:

> 💡 **"Orchestrate real CLI processes, not raw API model calls."**

Every agent—whether **Claude Code**, **OpenAI Codex**, **Gemini CLI**, or **Pi**—runs inside its own independent, full-featured pseudo-terminal (`node-pty` / ConPTY). They execute commands, edit files, and build projects in parallel across multiple workspace repositories while you monitor progress in real time.

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%">
      <h3>🚀 Resizable Terminal Fleet</h3>
      <ul>
        <li><b>React-Mosaic Layout:</b> Drag, split, and tile infinite terminal panes seamlessly.</li>
        <li><b>Real PTY Engines:</b> ConPTY-backed Windows PowerShell 7, Command Prompt (<code>cmd</code>), or Bash.</li>
        <li><b>PTY Survival:</b> Background workspace agents stay alive and processing when switching tabs.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🤖 1-Click Agent Launch</h3>
      <ul>
        <li><b>Zero Setup:</b> Dedicated pane presets for <code>claude</code>, <code>codex</code>, <code>gemini</code>, and <code>pi</code>.</li>
        <li><b>Dangerous Mode (Opt-in):</b> Run unattended workflows with <code>--dangerously-skip-permissions</code> per workspace.</li>
        <li><b>Custom Agent Registry:</b> Add any CLI tool via <code>agents.json</code>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🌐 Embedded Browser Panel</h3>
      <ul>
        <li><b>Zero Context Switching:</b> Integrated <code>WebContentsView</code> preview panel with up to 8 tabs.</li>
        <li><b>Smart Port Detection:</b> Auto-detects <code>localhost:[port]</code> links in terminal outputs with 1-click preview chips.</li>
        <li><b>Integrated DevTools:</b> Toggle Chromium DevTools for console, network, and DOM inspection.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🛡️ Bulletproof Safety & Guards</h3>
      <ul>
        <li><b>Close-Guard Family:</b> Guard modals prevent killing busy agents on hotkey slips, pane closes, or app exit.</li>
        <li><b>Pinned Panes (📌):</b> Lock critical long-running builds from accidental closes.</li>
        <li><b>Session Persistence:</b> Workspaces, active panes, and browser tabs auto-save and restore seamlessly.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📸 Screenshots & UI Tour

<div align="center">

### 🖥️ Multi-Terminal Agent Grid & Integrated Browser
<img src="screenshot-terminal.png" alt="Terminal Grid with Browser" width="90%" style="border-radius: 8px; margin-bottom: 24px;" />

### 🗂️ Sessions Browser & Workspace Hub
<img src="screenshot-sessions.png" alt="Sessions Browser" width="90%" style="border-radius: 8px;" />

</div>

---

## ⌨ Keyboard Shortcuts

Swarminal is engineered for extreme keyboard velocity using a dedicated `Ctrl+Shift` modifier layer:

| Shortcut | Action | Description |
| :--- | :--- | :--- |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd> | **New Pane** | Spawns a new terminal pane in the active layout |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>D</kbd> | **Duplicate Pane** | Duplicates the focused pane with the same agent kind |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | **Toggle Browser** | Opens or hides the live web preview panel |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>1..9</kbd> | **Switch Workspace** | Instant jump to workspace repository 1 through 9 |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>W</kbd> | **Close Pane** | Closes focused pane *(guarded by busy confirmation)* |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Enter</kbd> | **Zoom Pane** | Maximizes focused pane to full view; hit again to un-zoom |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> | **Find in Terminal** | Incremental scrollback search with match counter |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> | **Command Palette** | Quick action palette with fuzzy search |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> | **Broadcast Typing** | Sends keyboard inputs to *all* active panes simultaneously |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> | **Pin / Unpin** | Pins pane to prevent closing under any circumstance |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>X</kbd> | **Restart Exited** | Revives all exited or crashed panes in the workspace |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>/</kbd> | **Cheat Sheet** | Opens the live interactive shortcut cheatsheet |

---

## 🤖 Supported Agent Ecosystem

Swarminal provides native integration presets and extensible support for CLI agents:

```
                  ┌─────────────────────────────────────┐
                  │          Swarminal Fleet            │
                  └──────────────────┬──────────────────┘
            ┌──────────────┬─────────┴────────┬──────────────┐
            ▼              ▼                  ▼              ▼
     ┌──────────────┐┌──────────────┐  ┌──────────────┐┌──────────────┐
     │ Claude Code  ││ OpenAI Codex │  │  Gemini CLI  ││  Pi / Custom │
     │ (Anthropic)  ││   (OpenAI)   │  │   (Google)   ││ (Inflection) │
     └──────────────┘└──────────────┘  └──────────────┘└──────────────┘
```

Add any custom CLI agent via `%APPDATA%\BridgeMind-PTY\agents.json`:
```json
[
  { "kind": "gemini", "command": "gemini" },
  { "kind": "aider", "command": "aider --auto-commits" }
]
```

---

## 🏗 Architecture

```
renderer (React + TypeScript + Zustand)           main process (Node.js + Electron)
┌─────────────────────────────────────────┐       ┌──────────────────────────────────────────────┐
│ • WorkspaceSidebar (Git badge + dots)   │       │ • PtyManager (node-pty, 64KB ring replay)    │
│ • LayoutGrid (react-mosaic splits)      │◄─────►│ • AutoLaunchTracker (secure agent allowlist) │
│ • TerminalPane (xterm.js + WebGL)       │  IPC  │ • GitService (background status polling)     │
│ • BrowserPanel (tab strip UI)           │ Bridge│ • SessionStore (debounced atomic JSON save)  │
│ • AppStore (Zustand state management)   │       │ • BrowserPanelController (WebContentsView)   │
└─────────────────────────────────────────┘       └──────────────────────────────────────────────┘
```

---

## 💻 Tech Stack

- **Desktop Framework:** [Electron](https://www.electronjs.org/) + [electron-vite](https://electron-vite.org/)
- **UI Engine:** [React](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), [Zustand](https://github.com/pmndrs/zustand)
- **Terminal & PTY:** [xterm.js](https://xtermjs.org/), [node-pty](https://github.com/microsoft/node-pty) (ConPTY)
- **Window Splitting:** [react-mosaic](https://github.com/nomcopter/react-mosaic)
- **Browser Automation:** Electron `WebContentsView` with DevTools inspection

---

## 🚀 Quick Start & Development

### 1. Standalone Executable
Download the latest Windows binary directly:
👉 **[Download Swarminal77.77.exe](Swarminal77.77.exe)**

### 2. Run from Source
```bash
# Clone the repository
git clone https://github.com/sspotter/Swarminal.git
cd Swarminal

# Install dependencies
npm install

# Start local development server with HMR
npm run dev

# Run test suites
npm test

# Build packaged Windows installer
npm run build:win
```

---

<div align="center">

### Built with ❤️ for the Multi-Agent Era

[Website](https://sspotter.github.io/Swarminal/) • [Report Bug](https://github.com/sspotter/Swarminal/issues) • [Request Feature](https://github.com/sspotter/Swarminal/issues)

</div>
