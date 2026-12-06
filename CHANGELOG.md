# Changelog

## v2.2.0 (Extension v3.0.0) — 2026-12-06

### Desktop App (`v2.2.0`)
- **Custom Frameless Titlebar:** Removed native Windows titlebar and menu bar; implemented a sleek frameless dark titlebar with custom logo and native Windows 11 Minimize / Maximize-Restore / Close controls.
- **MCP Setup Redesign:** Rebranded `DevMode MCP` to **MCP Setup** with a clean full-width layout, prominent 3-Step Quick Start guide, large tactile action buttons, inline URL copy bar, and a full-page-wide updated `v2.2.0` Native MCP System Instructions card.
- **Dedicated `Live Activity` Page:** Added a full 2-column Live Activity workspace (2nd sidebar page) with project switcher tabs, KPI cards, `All`/`Notes`/`Errors` filters, fold/unfold step details, `plan.md` progress, and AI Notes feed, plus a compact shortcut card on **Mission Control**.
- **Plugins & Agent Skills Hub:** Added 1-click curated catalog (Remotion skill, Context7, Playwright, Sequential Thinking, Knowledge Graph Memory, GitHub MCP), custom `mcpServers` JSON / `SKILL.md` installer, **AI & Manual `.ZIP`/Codebase Plugin Installer (`install_plugin` + Browse `.ZIP`)** with silent extraction.
- **Ultra-Fast `browser_control`:** Added 8s idle-cached CDP debugger sessions, single-IPC in-page `MutationObserver` wait, event-driven tab completion, and Trusted-Types/CSP auto-fallback.
- **Remote Tunnel Modes:** Added **Quick Tunnel** (default, zero-config), **ngrok Free Static Domain**, and **Cloudflare Named Tunnel** with zero hardcoded personal links.
- **Stability & Security:** Hardened expired `bg_*` PTY session handling, added `Cross-Origin-Resource-Policy: cross-origin` + HTTPS `/icon.png` connector icon support, and zero-popup `FULL_AUTO` MCP tool annotations.

### Browser Extension (`v3.0.0`)
- **Modern Compact Floating HUD:** Redesigned as a slim 30px frosted status capsule with human-friendly verb chips (`Read`, `Edit`, `Patch`, `Shell`, `Git`, `Plan`), collapsible plan strip, and fold/unfold accordion rows.
- **Per-Tab Multi-Codebase Isolation:** Added automatic tab-to-project detection (`autoDetectTabProject`) and per-chat-URL pinning so side-by-side windows tracking different repositories never conflict.
- **Full-Window Gemini Smart Model & Thinking Switcher:** Fixed full-window Gemini prompt-bar model switcher (`Neon` / `Argon` / `Hydrogen`) and added automatic English & Bengali Thinking Level switching (`Low`/`Medium`/`High` & `লো`/`মিডিয়াম`/`হাই`).
- **23+ AI Surfaces Supported:** Expanded HUD and bridge support across Gemini, AI Studio, ChatGPT, Claude, DeepSeek, Qwen, Kimi, Z.AI, Grok, Perplexity, Poe, and Arena.
