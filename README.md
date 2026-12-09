> **Notice: Unified Terminal Commander has been rebranded to [FreeCoder MCP](https://bmajnu.github.io/FreeCoder-MCP/)!**
>
> - **Official Website (v2.4.2):** [https://bmajnu.github.io/FreeCoder-MCP/](https://bmajnu.github.io/FreeCoder-MCP/)
> - **Official GitHub Repository & Latest Installer:** [https://github.com/BMajnu/FreeCoder-MCP](https://github.com/BMajnu/FreeCoder-MCP)
> - **Latest Release (v2.4.2 — 43 MCP Tools + Two-Tier Persistent Memory):** [FreeCoderMCP-Setup-2.4.2.exe](https://github.com/BMajnu/FreeCoder-MCP/releases/latest/download/FreeCoderMCP-Setup-2.4.2.exe)

---
<div align="center">

# Unified Terminal Commander — Zero-Credit AI Coding MCP Host for Windows

**Code directly on your Windows PC with `$0` API credits & zero monthly IDE overages.**
Connect **Google Gemini, AI Studio, Claude, ChatGPT, DeepSeek, Qwen, Kimi, Grok & Cursor** directly to your local PowerShell terminal, codebase, Git, and live browser via native **Model Context Protocol (MCP)**.

[![Download Installer v2.2.0](https://img.shields.io/badge/⬇_Download_Windows_Installer-v2.2.0_(132_MB)-0284c7?style=for-the-badge)](https://github.com/BMajnu/UnifiedTerminalCommander-Releases/releases/latest/download/UnifiedTerminalCommander-Setup-2.2.0.exe)
[![Live Landing Page & HTML Preview](https://img.shields.io/badge/🌐_Live_Landing_Page_&_Interactive_Preview-Open_Site-10b981?style=for-the-badge)](https://bmajnu.github.io/UnifiedTerminalCommander-Releases/)
[![Extension v3.0.0](https://img.shields.io/badge/Browser_Extension-v3.0.0-6366f1?style=for-the-badge)](#-browser-extension-setup-v300)

**[English Documentation](#-english-documentation) · [বাংলা ডকুমেন্টেশন (Bengali)](#-বাংলা-ডকুমেন্টেশন-zero-credit-ai-coding) · [Interactive Page-by-Page Screenshots](#-page-by-page-screenshots-v220)**

</div>

---

## Why Zero-Credit / Zero-Cost AI Coding?

Paid AI IDEs burn `$20–$200+/month` in fast-request credits and token overages. **Unified Terminal Commander** bridges the web AI chats you already use (**Gemini, Claude, ChatGPT, DeepSeek, Qwen, Kimi, Grok**) directly to your local Windows workstation—giving you **37+ native MCP tools** (stateful PowerShell PTY, surgical file editing, ripgrep search, Git inspection, live browser control, desktop UI automation, and Plugins/Skills) with **`$0` extra API credit burn**.

| Feature | Paid Credit-Based IDEs | **Unified Terminal Commander `v2.2.0`** |
| :--- | :--- | :--- |
| **Extra API / Credit Cost** | `$20–$200+/mo` with rate limits | **`$0` Extra Cost** — uses your existing AI web chats |
| **Local Workstation Access** | Locked to one editor | **37+ MCP Tools** (PowerShell PTY, `edit_block`, ripgrep, Git, Browser, Desktop UI) |
| **Multi-Codebase Coding** | Heavy RAM per IDE window | **Per-tab floating HUD** + isolated per-project `plan.md` |
| **Plugins & Agent Skills** | Manual JSON setup | **1-Click Hub** (Remotion, Context7, GitHub MCP, Playwright, Memory) |

---

## English Documentation

### 3-Step Quick Start (30 Seconds)

1. **Install & Start Tunnel**
   Download and run [`UnifiedTerminalCommander-Setup-2.2.0.exe`](https://github.com/BMajnu/UnifiedTerminalCommander-Releases/releases/latest/download/UnifiedTerminalCommander-Setup-2.2.0.exe) (no admin privileges required). Open **MCP Setup**, choose **Quick Tunnel** (instant, zero login) or **ngrok Free Static Domain** (permanent fixed URL), and click **Start Tunnel**.
2. **Copy Private MCP URL**
   Click **Copy URL** to copy your encrypted `https://<your-tunnel>/mcp/<secret-token>` endpoint. All local `/api/*` and `/health` routes remain strictly blocked (`403`) over the tunnel.
3. **Connect Your AI Client**
   Open **Gemini**, **Claude**, **ChatGPT**, or **Cursor** → **Add MCP Server** → paste your URL and save.

### Browser Extension Setup (`v3.0.0`)

1. Open `chrome://extensions` (Chrome), `brave://extensions` (Brave), or `edge://extensions` (Edge).
2. Turn on **Developer mode** (top right) → click **Load unpacked**.
3. Select `%LOCALAPPDATA%\UnifiedTerminalCommander\light-mcp-extension` (auto-synced by the installer) and refresh your AI chat tabs.

---

## বাংলা ডকুমেন্টেশন (Zero-Credit AI Coding)

> **অটো-ভাষা ল্যান্ডিং পেজ:** বাংলাদেশ বা বাংলা লোকেশন থেকে ভিজিট করলে [লাইভ ল্যান্ডিং পেজ ও ইন্টারেক্টিভ HTML প্রিভিউ](https://bmajnu.github.io/UnifiedTerminalCommander-Releases/) স্বয়ংক্রিয়ভাবে **বাংলায়** প্রদর্শিত হয় (এবং ১-ক্লিকে `EN | বাংলা` পরিবর্তন করা যায়)।

### জিরো ক্রেডিট ও বিনা খরচে প্রফেশনাল AI কোডিং
প্রতি মাসে `$20–$200` খরচ করে পেইড IDE ক্রেডিট কেনার প্রয়োজন নেই। **Unified Terminal Commander (`v2.2.0`)** আপনার সাধারণ **Google Gemini, AI Studio, Claude, ChatGPT, DeepSeek, Qwen, Kimi ও Grok** চ্যাটকে সরাসরি আপনার Windows পিসির ফাইল সিস্টেম, লাইভ PowerShell টার্মিনাল, Git এবং ব্রাউজারের সাথে যুক্ত করে—কোনো অতিরিক্ত API ক্রেডিট ছাড়াই।

### মাত্র ৩০ সেকেন্ডে ৩ ধাপে সেটআপ
1. **ইনস্টল ও টানেল চালু করুন:** [`UnifiedTerminalCommander-Setup-2.2.0.exe`](https://github.com/BMajnu/UnifiedTerminalCommander-Releases/releases/latest/download/UnifiedTerminalCommander-Setup-2.2.0.exe) রান করুন (অ্যাডমিন পারমিশন লাগবে না)। অ্যাপে **MCP Setup** পেজে গিয়ে **Quick Tunnel** (লগইন ছাড়াই তাৎক্ষণিক) অথবা ফ্রি স্থায়ী লিংকের জন্য **ngrok Free Static Domain** বেছে **Start Tunnel** ক্লিক করুন।
2. **প্রাইভেট MCP লিংক কপি করুন:** **Copy URL** বাটনে ক্লিক করে আপনার এনক্রিপ্টেড `https://.../mcp/<secret>` লিংকটি কপি করুন।
3. **AI চ্যাট ও এক্সটেনশন `v3.0.0` যুক্ত করুন:** Gemini / Claude / ChatGPT / Cursor-এ **Add MCP Server**-এ URL পেস্ট করুন এবং `chrome://extensions` থেকে `%LOCALAPPDATA%\UnifiedTerminalCommander\light-mcp-extension` লোড করুন।

---

## Page-by-Page Screenshots (`v2.2.0`)

> **Want the interactive experience with zoom & Bengali/English auto-switching?** [Open the Live HTML Landing Page →](https://bmajnu.github.io/UnifiedTerminalCommander-Releases/)

| 1. Mission Control (Frameless UI & Live Terminal) | 2. Live Activity (Per-Project Timeline & `plan.md`) |
| :---: | :---: |
| ![Mission Control](docs/screenshots/01-mission-control.png) | ![Live Activity](docs/screenshots/02-live-activity.png) |

| 3. MCP Setup (3-Step Guide & Full-Width Prompt) | 4. Plugins & Agent Skills Hub (1-Click Catalog) |
| :---: | :---: |
| ![MCP Setup](docs/screenshots/03-mcp-setup.png) | ![Plugins & Skills](docs/screenshots/04-plugins-skills.png) |

| 5. Smart AI Router & Multi-Key Pool | 6. Bridge & Extension `v3.0.0` Setup |
| :---: | :---: |
| ![AI Router](docs/screenshots/05-ai-router.png) | ![Bridge & Setup](docs/screenshots/06-bridge-setup.png) |

---

## Developer & Organization

| Developer | Our Organization |
| :---: | :---: |
| <img src="docs/assets/BMajnu.jpg" alt="Badiuzzaman Majnu" width="96" style="border-radius:50%;" /><br/>**Badiuzzaman Majnu**<br/>*Designer · Developer · Freelancer*<br/>*"Crafting digital experiences with passion and precision"* | <img src="docs/assets/techzone-logo.png" alt="TechZone IT Logo" width="96" /><br/>**TechZone IT (টেকজোন আইটি)**<br/>*"সকল প্রযুক্তি সমাধান এক জায়গায়"*<br/>📍 [Station Road, Aditmari, Lalmonirhat (স্টেশন রোড, আদিতমারী, লালমনিরহাট)](https://maps.google.com/?q=Aditmari,Lalmonirhat) |
| [![WhatsApp](https://img.shields.io/badge/WhatsApp-+8801796072129-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/8801796072129) [![Telegram](https://img.shields.io/badge/Telegram-+8801796072129-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/+8801796072129)<br/>[![Email](https://img.shields.io/badge/Email-badiuzzamanmajnu786@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:badiuzzamanmajnu786@gmail.com?subject=Unified%20Terminal%20Commander) [![Facebook](https://img.shields.io/badge/Facebook-bmajnu786-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/bmajnu786)<br/>📞 `+8801796072129` · GitHub: [@BMajnu](https://github.com/BMajnu) | 📞 `01796072129` · `01717444557`<br/>**Services:** `Software & AI Apps` · `Web & Automation` · `Graphics & Design` · `IT Support & Training` |

---

## Security & Privacy
- Zero hardcoded domains, API keys, or personal credentials in the app or installer.
- Remote MCP access is strictly isolated to your randomly generated `/mcp/<secret-token>` path (rotatable in 1 click).
- Crafted with precision by **Badiuzzaman Majnu** · **TechZone IT** · See full [`CHANGELOG.md`](CHANGELOG.md).
