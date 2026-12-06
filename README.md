# Unified Terminal Commander — Official Releases & Docs

**Unified Terminal Commander** is a native Windows desktop MCP (Model Context Protocol) Host & AI Coding Bridge that connects your local Windows workstation (PowerShell PTY, surgical file editing, ripgrep search, live browser control, desktop UI inspection, and Plugins/Skills) directly to **Google Gemini**, **Claude**, **ChatGPT**, **DeepSeek**, **Qwen**, **Kimi**, **Grok**, **Cursor**, and any MCP-compatible AI client.

> **Latest Release:** **App `v2.2.0`** · **Browser Extension `v3.0.0`**

---

## Download (Windows 10 / 11 x64)

- **Windows Installer (`.exe`):** [Download `UnifiedTerminalCommander-Setup-2.2.0.exe`](https://github.com/BMajnu/UnifiedTerminalCommander-Releases/releases/latest/download/UnifiedTerminalCommander-Setup-2.2.0.exe)
- **All Releases:** [View Releases Page](https://github.com/BMajnu/UnifiedTerminalCommander-Releases/releases)

No administrator privileges are required. The installer installs cleanly into `%LOCALAPPDATA%\Programs\UnifiedTerminalCommander` and automatically syncs the **Browser Extension (`v3.0.0`)** to `%LOCALAPPDATA%\UnifiedTerminalCommander\light-mcp-extension`.

---

## 3-Step Quick Start (Remote MCP — Works in 30 Seconds)

Connect **Gemini**, **Claude**, **ChatGPT**, or **Cursor** directly to your Windows PC over an encrypted HTTPS tunnel:

1. **Start Tunnel**
   Open **Unified Terminal Commander** → click **MCP Setup** (from the sidebar or Mission Control dashboard).
   - Pick **Quick Tunnel** (instant, zero login required) or **ngrok Free Static Domain** (permanent fixed URL that never changes across restarts).
   - Click **Start Tunnel**.
2. **Copy MCP URL**
   Click **Copy URL** to copy your private `https://<your-tunnel>/mcp/<secret-token>` endpoint.
3. **Connect Your AI Client**
   Click **Open Gemini** (or open Claude / ChatGPT / Cursor) → **Add MCP Server** → paste your endpoint URL and save.

> **Tip (Free Permanent URL with ngrok):** Sign in at `dashboard.ngrok.com` → claim 1 free static domain under **Domains** and copy **Your Authtoken** → select **ngrok Free Static Domain** in **MCP Setup**, paste both, click **Save**, and enable **Auto-Start on App Launch**.

---

## Browser Extension Setup (`v3.0.0`)

The companion browser extension powers the **compact floating Live Activity HUD** (with automatic per-tab codebase isolation), **Smart Model Routing** (English & Bengali Gemini UI in both compact and full window), and **Local MCP Bridge** across 23+ AI chat platforms.

1. Open `chrome://extensions` (Chrome) or `brave://extensions` (Brave) or `edge://extensions` (Edge).
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select:
   ```text
   %LOCALAPPDATA%\UnifiedTerminalCommander\light-mcp-extension
   ```
   *(You can also open this folder directly from the app's **Bridge & Setup** tab.)*
4. Refresh your open AI chat tabs.

---

## Key Features (`v2.2.0` / Extension `v3.0.0`)

- **Frameless Native-Style Desktop UI:** Custom dark titlebar with native Windows 11 Minimize / Maximize / Close controls and zero menu-bar clutter.
- **Dedicated `Live Activity` Workspace:** Real-time per-project step-by-step timeline with fold/unfold details, `plan.md` progress tracker, KPI cards, and AI Notes feed.
- **Multi-Codebase Tab Isolation:** Work on multiple repositories side-by-side in separate browser tabs—each tab's floating HUD automatically tracks its own codebase.
- **Dual-Mode Architecture (Zero Conflict):** Local MCP (`127.0.0.1:3456`) and Remote HTTPS MCP (`/mcp/<secret>`) run simultaneously without interfering with each other; all local `/api/*` and `/health` routes stay strictly blocked (`403`) over remote tunnels.
- **Plugins & Agent Skills Hub:** 1-click install for curated Agent Skills (`SKILL.md`, e.g. Remotion) and external MCP servers (Context7, Playwright, Sequential Thinking, Memory, GitHub) merged into your single endpoint.
- **37 Built-In Workstation Tools:** Stateful PowerShell PTY (`node-pty` + `@xterm/headless`) with non-blocking `bg_*` sessions, surgical `edit_block` / `patch_file_lines`, ripgrep `start_search`, read-only `git_inspect`, `browser_control`, `capture_screenshot`, and HITL security governance (`ASK`, `AUTO SAFE`, `FULL AUTO`).

---

## Security & Privacy

- All remote traffic is restricted strictly to your randomly generated `/mcp/<secret-token>` path (rotatable in 1 click).
- No hardcoded domains, API keys, or credentials are bundled in the app.
- Your personal settings, tunnel tokens, and keys are stored locally on your machine under `%LOCALAPPDATA%\UnifiedTerminalCommander\`.

---

## Support

Built by **TechZone IT** (`BMajnu`). For bug reports or feature requests, open an issue in this repository.
