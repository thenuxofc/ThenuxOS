# ThenuxOS — Complete Walkthrough, Feature Guide, Privacy & FAQ

> **ThenuxOS** is a native Windows AI desktop operating layer featuring a macOS-inspired **Liquid Glass WebGL2** interface, an always-on-top **Dynamic Island Notch**, natural voice interaction, screen vision & marking, permission-gated local file editing, real SMTP email sending, and full PC automation — all running locally from your machine.

---

## Table of Contents

1. [What Is ThenuxOS?](#1-what-is-thenuxos)
2. [Architecture Overview](#2-architecture-overview)
3. [Quick Start, Launchers & Global Hotkeys](#3-quick-start-launchers--global-hotkeys)
4. [Complete Capabilities & Command Guide](#4-complete-capabilities--command-guide)
   - [AI Models & Automatic Failover](#ai-models--automatic-failover)
   - [Natural Voice, Speech & Dictation](#natural-voice-speech--dictation)
   - [Screen Vision, Marking & Live Scan Overlay](#screen-vision-marking--live-scan-overlay)
   - [Animated Gmail Compose & Real SMTP Email Sending](#animated-gmail-compose--real-smtp-email-sending)
   - [Permission-Gated File, Folder & Dev Agent](#permission-gated-file-folder--dev-agent)
   - [Instant Offline Spotlight & Color Picker](#instant-offline-spotlight--color-picker)
   - [PC, App, Window, Media & Hardware Controls](#pc-app-window-media--hardware-controls)
   - [Modes, Focus, Media & Automation](#modes-focus-media--automation)
   - [Web Utilities & Connected Apps](#web-utilities--connected-apps)
5. [User Privacy, Security & Data Governance](#5-user-privacy-security--data-governance)
6. [Frequently Asked Questions (FAQ)](#6-frequently-asked-questions-faq)

---

## 1. What Is ThenuxOS?

ThenuxOS transforms a standard Windows PC into a voice- and text-driven AI workspace without modifying your underlying Windows OS. It combines:

- **Native Desktop Shell (`PySide6` + `QtWebEngineWidgets`)**: Hardware-accelerated transparent Chromium WebGL2 windows running React, Vite, Tailwind CSS v4, GSAP, and Framer Motion.
- **Embedded Local Backend (`FastAPI` + `Uvicorn`)**: Starts automatically in the background on `127.0.0.1:8788` (or the next free local port) whenever ThenuxOS launches.
- **Three Desktop Surfaces**:
  1. **`WebGLIntroWindow` (`/?mode=intro`)**: Borderless, transparent first-time setup floating over your live desktop.
  2. **`WebGLNotchWindow` (`/?mode=notch`)**: Always-on-top Dynamic Island Notch at the top center of your screen. Uses a tight dynamic **`QRegion` mask** so everything outside the visible pill, card, toast, or open dropdown is **100% click-through**.
  3. **`ThenuxWebGLWindow` (`/`)**: Full frameless Liquid Glass Dashboard (stays ready in the background and opens on demand via **Open answer** or the system tray).

---

## 2. Architecture Overview

```mermaid
flowchart TD
    User["User (Voice / Keyboard / Drag & Drop)"] --> Hotkeys["Global Hotkeys (Alt+Ctrl, Left Ctrl+Shift, Alt+Shift)"]
    User --> Notch["WebGLNotchWindow (Dynamic QRegion Click-Through)"]
    User --> Dash["ThenuxWebGLWindow (Liquid Glass Dashboard)"]
    Hotkeys --> Notch
    Hotkeys --> Lasso["ScreenLassoOverlay (Marking UI)"]
    Notch <--> API["Embedded FastAPI Backend (127.0.0.1:8788)"]
    Dash <--> API
    Lasso --> Scan["ScreenScanOverlay (Click-Through Beam)"]
    API --> Local["Local Engines (WinRT OCR, Piper TTS, pycaw, WMI, Spotlight)"]
    API --> Safety["PermissionGrant Gate & File Backups"]
    API --> Cloud["Optional AI & Web APIs (Thenux Edge, Vortex, Edge TTS, SMTP)"]
```

---

## 3. Quick Start, Launchers & Global Hotkeys

### Launchers & Scripts

| File | Purpose |
| :--- | :--- |
| `Start-ThenuxOS.bat` | Stops any stale duplicate instance and launches ThenuxOS silently with `pythonw` (no hanging CMD window). |
| `Close-ThenuxOS.bat` | Cleanly closes all running ThenuxOS processes. |
| `ThenuxOS-Setup.bat` | Runs first-time setup flow / environment preparation. |
| `scripts/kill_thenuxos.ps1` | PowerShell helper to terminate ThenuxOS (`desktop_app` / `webui.server`) processes. |
| `python -m desktop_app --setup` | Re-opens the borderless first-time setup intro anytime. |

### System Tray Menu

Right-click the blue ThenuxOS icon in the Windows system tray to:
- **Open ThenuxOS Dashboard**
- **Toggle WebGL Top Notch (Alt+Ctrl)**
- **Quit ThenuxOS**

### Global Hotkeys

| Shortcut | Action |
| :--- | :--- |
| **`Alt + Ctrl`** | Toggle the Dynamic Island Agent Notch (expand/collapse). |
| **`Left Ctrl + Shift`** | **Global Type-Anywhere AI Dictation** — speak, polish with AI, and type straight into your active cursor. |
| **`Alt + Shift`** | **Interactive Screen Marking (Lasso)** — drag to circle/box any region on screen and analyze it. |
| **`"Hey Thenux"` / `"Jarvis"`** | Optional toggleable hands-free wake word (also auto-armed in Coding Mode). |

---

## 4. Complete Capabilities & Command Guide

### AI Models & Automatic Failover

Select models directly from the Liquid Glass dropdown inside the Notch. If the active model hits a transient outage or error, ThenuxOS automatically fails over along **`T-Nex 1.0` → `T-Nex Flash-lite` → `ChatGPT (Vortex)`** and notes the failover inside the Sources/Action Steps drawer.

| Model | API ID | Plan / Quota | Notes |
| :--- | :--- | :--- | :--- |
| **T-Nex 1.0** | `T-Nex 1.0` | Free | Default fast everyday chat & assistant. |
| **T-Nex Flash-lite** | `t-nex-flash-lite` | Free | Ultra-fast multilingual — **Sinhala, Singlish & English** (`1M` context). |
| **ChatGPT (Vortex)** | `chatgpt-vortex` | Free · 100/day | Local quota tracked in `workspace/chatgpt_quota.json`. |
| **T-Nex 2.0** | `T-Nex 2.0` | Free | General smart assistant & writing. |
| **T-Nex Prime** | `T-Nex Prime` | Free | Multi-step reasoning & architecture. |
| **Gemini 2.5 Thinking** | `Gemini 2.5 Thinking` | Free | Step-by-step reasoning. |
| **Blackbox AI** | `Blackbox AI` | Free | Fast code generation & debugging. |
| **DeepSeek V4 Flash** | `DeepSeek V4 Flash` | Free | Instant logic & code snippets. |
| **Gemini 3.1 Flash Lite** | `Gemini 3.1 Flash Lite` | Free | Lightweight reasoning engine. |
| **Claude Haiku 4.5** | `Claude Haiku 4.5` | Free | Fast conversational model. |
| **Claude Sonnet 4.6** | `Claude Sonnet 4.6` | Free | Balanced high-intelligence model. |

---

### Natural Voice, Speech & Dictation

- **Natural Neural Voices (`GET /api/voice/stream`)**:
  - Primary: Microsoft Edge Neural soft female voices — **`en-US-AriaNeural`** (Sky), **`en-US-EmmaMultilingualNeural`** (Nova), **`en-GB-SoniaNeural`** (Echo), and **`si-LK-ThiliniNeural`** (native Sinhala).
  - Offline Fallback: Pre-warmed local **Piper Neural** (`models/piper/en_US-amy-medium.onnx`).
  - Markdown/Emoji Cleanup: Strips code blocks, URLs, emojis, markdown bullets, and slash artifacts so spoken output sounds natural.
- **Fast Background Playback**: Sentence-chunk pre-buffering starts speaking quickly during streamed replies and **keeps speaking even after you close the Notch**. A compact **`Stop`** pill appears on the top Notch bar anytime speech is active.
- **Smart Auto-Silence VAD Mic**: Click the microphone button inside the Notch or hold/toggle hotkeys; speech stops automatically after natural silence.
- **Global Type-Anywhere Dictation (`Left Ctrl + Shift`)**: Captures speech, cleans grammar/style with AI, types text at your active cursor, and restores your previous clipboard.
- **Wake Word Toggle**: Click the wave button in the Notch header to arm or disarm `"Hey Thenux"` / `"Jarvis"`.

---

### Screen Vision, Marking & Live Scan Overlay

- **Interactive Marking (`Alt + Shift`, cursor button, or `"mark screen"` / `"circle screen"`)**:
  - Hides the Notch so nothing obstructs your screen.
  - Shows a dark outer veil with a crystal-clear cutout inside your selection, glowing sapphire border, corner brackets, live **`W x H px`** dimension badge, and a persistent stroke path across the full drag.
  - Press **`Enter`** for full screen or **`Esc`** (or right-click) to cancel.
- **HiDPI-Safe Cropping**: Captures using normalized coordinates (`norm_bbox` in `0..1`) so cropped regions match exactly across Windows display scaling levels.
- **Click-Through Live Scan Overlay (`ScreenScanOverlay`)**: Pulses a glowing sapphire frame and moving cyan scan beam over your marked region while analyzing — completely click-through (`WindowTransparentForInput`).
- **Free Offline Vision OCR**: Uses native Windows WinRT OCR (`scripts/win_ocr.ps1`), so even non-vision models like `ChatGPT (Vortex)` can accurately read and analyze your screen.
- **Auto Preview & Steps**: Immediately displays the captured thumbnail inside the Notch and lists all 3 steps (`Captured active screen`, `Free Windows Vision OCR`, `Analyzed screen`) inside the **Sources** drawer.

**Try saying:**
- *"Analyze my screen"*
- *"Circle screen"* / *"Mark screen"*
- *"Explain what is on this window"*

---

### Animated Gmail Compose & Real SMTP Email Sending

- **Trigger**: Say or type **`"send an email to david@company.com about project update and Thursday sync"`**, **`"compose an email"`**, or type **`/email`** in Spotlight.
- **Gmail-Style Compose Card**:
  - Dark macOS card with ambient blue outer glow (intensifies while sending, turns emerald on success), 4-color vector Gmail **M** icon, editable **`To`** slate-blue pill chip, borderless **Subject**, animated **typewriter** body (click or type anytime to edit directly), and **Polish** button.
  - Animated **`Send`** pill morphs into **`Sending...`** (paper-plane pulse) → **`Sent`** (checkmark + flying paper-plane trail).
- **Two Ways to Send**:
  1. **Direct Real SMTP** (`smtp.gmail.com:465` SSL / `587` STARTTLS or custom SMTP): Click **`Connect`** once in the card header, enter your Gmail address and a **16-character Google App Password** (`myaccount.google.com/apppasswords`), and click **`Verify & Connect`**. ThenuxOS verifies the live login before saving strictly into local `.env`.
  2. **Zero-Config Gmail Web Fallback**: Click **`Gmail Web`** / **`Send via Gmail Web`** anytime to open the exact pre-filled Gmail compose URL immediately without setting up SMTP.
- **API Endpoints**: `GET /api/email/status`, `POST /api/email/config`, `POST /api/email/draft`, `POST /api/email/send`.

---

### Permission-Gated File, Folder & Dev Agent

- **Every local action pops up an owner `PermissionGrant` card inside the Notch** before touching your files:
  - Read project files
  - Edit/patch project files (with diff preview)
  - Create folders & starter projects (includes interactive **Save Location Picker** with quick locations + native Windows `Browse...` dialog)
  - Run project commands (e.g., `npm run build`, `pytest`)
  - Search code inside a project
  - Organize Downloads / Desktop
  - Empty Recycle Bin
  - Multi-step dev loop (`Read → Fix → Build`)
- **Active File Explorer Detection**: Automatically detects the open folder in Windows File Explorer (`scripts/win_explorer_path.ps1`) and displays a quick **`Analyze`** / **`Open in IDE`** chip right inside the Notch.
- **Automatic Backups & 1-Click Undo**: Every file edit saves a timestamped backup under `workspace/file_backups/` and surfaces an **`Undo Edit`** button in the Notch.
- **Background Coding Agents**: Dispatch background coding tasks via `claude` CLI, `codex`, or `thenux-coder`.

**Try saying:**
- *"Analyze this folder"*
- *"Create a new folder and simple HTML website"*
- *"Fix the error and run build"*
- *"Undo last edit"*
- *"Open this folder in Antigravity"*

---

### Instant Offline Spotlight & Color Picker

Type directly into the Notch input bar:

| Prefix | Function | Examples |
| :--- | :--- | :--- |
| **`=`** | Safe AST math, unit conversion, or cached live currency conversion | `= (45 + 15) * 2`, `= sqrt(144)`, `= 10 km to mi`, `= 100 USD to LKR` |
| **`/`** | Ultra-fast fuzzy launcher for modes, actions, apps & shortcuts | `/email`, `/coding`, `/pomodoro`, `/organize`, `/chrome`, `/lock` |
| **`pick color`** | Reads pixel **`#HEX`** and `rgb(...)` right under your cursor | *"Pick color"* / `/color` |

---

### PC, App, Window, Media & Hardware Controls

- **Apps & Windows**: Open, focus, or safely quit desktop apps; close active window (`WM_CLOSE`); snap windows (`left`, `right`, `maximize`, `minimize`, `desktop`); lock PC.
- **Media & Now Playing**: Live WinRT media session display inside the compact Dynamic Island pill with Play/Pause and Next Track controls; YouTube playback.
- **Per-App Volume Mixer (`pycaw`)**: List active audio apps, mute/unmute specific apps, or set per-app volume percentages.
- **Display & Power**: Set or adjust screen brightness (WMI), open Windows **Night Light** settings, schedule or cancel a PC sleep timer, and permission-gated Recycle Bin cleanup.

**Try saying:**
- *"Open Antigravity IDE"* / *"Quit Chrome"* / *"Close this window"*
- *"Snap window left"* / *"Lock my PC"*
- *"List audio apps"* / *"Mute Chrome"* / *"Set Spotify volume to 40%"*
- *"Set brightness to 60%"* / *"Dim screen"* / *"Night light"*
- *"Sleep my PC in 30 minutes"* / *"Cancel sleep timer"*
- *"Empty recycle bin"*

---

### Modes, Focus, Media & Automation

- **One-Command Modes**:
  - **Coding Mode**: Plays Tony Stark soundtrack, launches Antigravity IDE, opens GitHub, adjusts volume, and arms the wake word (`"stop coding mode"` to exit).
  - **Gaming Mode**: Boosts audio (80%) & brightness (95%) and opens Steam/Discord.
  - **Study Mode**: Starts a 25-minute Pomodoro with distraction guard, lo-fi music, and 65% brightness.
  - **Movie Mode**: Dims screen (45%) and boosts audio (75%).
- **Focus / Pomodoro Engine**: Countdown timer inside the compact Notch pill + distraction guard (`"start 25 min pomodoro"`, `"stop focus mode"`).
- **Auto-Organizer (with Undo)**: Groups files in **Downloads** or **Desktop** into `Images/`, `Documents/`, `Videos/`, `Audio/`, `Installers/`, `Archives/`, and `Code/` behind a permission prompt, with 1-click **`Undo Organize`**.
- **YouTube Summarizer & Meeting Notes Recorder**: Fetch and summarize YouTube video transcripts (`"summarize this video"`); record mic meeting notes and generate action-item summaries (`"start meeting notes"` / `"stop meeting notes"`).
- **Reminders, Scheduled Actions & Monitors**: One-off, daily, weekday, and weekly reminders; scheduled PC commands (`"in 2 minutes open Chrome"`); IMAP email reply monitors.
- **Drag-and-Drop File Analyzer**: Drop any image, code/text file, PDF, or audio file directly onto the Notch to OCR, transcribe, or review it.
- **Smart Clipboard Watcher**: Appears as a non-focus-stealing toast pill below the compact Notch when you copy errors, code, or links, offering instant actions (dismissible anytime).
- **In-Place Text & Reply Actions**: Rewrite/translate highlighted text in place, or draft replies to visible conversations.
- **Launch with Windows Auto-Start**: Toggle via `"enable auto start"` / `"disable auto start"`.

---

### Web Utilities & Connected Apps

- **Live Weather**: Open-Meteo forecasts (`"weather in Colombo"`).
- **Live Stocks & Crypto**: Yahoo Finance quotes (`"AAPL stock price"`, `"price of Bitcoin"`).
- **Web Search with Real Sources**: Expandable **Sources** drawer with real brand icons, clickable URLs, and step-by-step action logs.
- **Connected App Shortcuts**: Gmail, Slack, Google Calendar, Notion, and GitHub.
- **Thenux Developer API Tools**: Image synthesis (`/api/tools/image`), news feed (`/api/tools/news`), song lyrics (`/api/tools/lyrics`), Shazam recognition (`/api/tools/shazam`), and OSINT profile lookup (`/api/tools/stalk`).

---

## 5. User Privacy, Security & Data Governance

ThenuxOS is designed around a **local-first, permission-gated** security model.

### What Stays 100% Local vs. What Uses the Network

| Feature | Processing Location | Data Sent Externally |
| :--- | :--- | :--- |
| **Dynamic Notch, Dashboard & Click-Through UI** | 100% Local (`127.0.0.1`) | None |
| **Screen OCR (`scripts/win_ocr.ps1`)** | 100% Local (Windows WinRT) | None (only extracted text + question go to AI if you run screen analysis) |
| **Offline Voice Fallback (Piper Neural)** | 100% Local (`models/piper/`) | None |
| **File Read/Edit/Create/Search/Organize & Backups** | 100% Local | None (file snippets are only sent to your chosen AI model when you ask it to analyze or edit them) |
| **Spotlight Math & Unit Conversions, Color Picker, Hardware Controls** | 100% Local | None |
| **AI Chat & Code Drafting** | Cloud API | Your prompt, recent conversation history, and optional system memory sent to your selected provider (`edge.thenuxofc.store` or `vortex-api-theta.vercel.app`) |
| **Primary Neural TTS (`edge_tts`)** | Cloud API | Spoken reply text sent to Microsoft Edge TTS service (falls back to local Piper if offline) |
| **Live Voice STT (Google Speech Recognition)** | Cloud API | Short mic recording sent when you actively trigger mic / dictation / wake word |
| **Real SMTP Email Sending** | Direct TLS to your mail server | Email `From`, `To`, `Subject`, and `Body` sent directly to `smtp.gmail.com` (or your configured SMTP host) |
| **Weather / Stocks / FX Rates / YouTube Summaries** | Public APIs | City name, ticker symbol, currency pair, or YouTube URL only |

### Local Storage Map

All persistent local state lives inside your workspace (`d:\VoiceOS`):

| Path | What It Stores |
| :--- | :--- |
| `d:\VoiceOS\.env` | Local configuration, `THENUX_API_KEY`, and optional `GMAIL_USER` / `GMAIL_APP_PASSWORD` (keep private; never commit to public repos). |
| `workspace/thenux_memory.json` | Saved memory facts and recent conversation turns shared across models. |
| `workspace/file_backups/` | Automatic timestamped backups created before every file edit (enables 1-click **Undo Edit**). |
| `workspace/sent_emails.json` | Last 30 sent email metadata records (`to`, `subject`, `from_email`, `sent_via`, `timestamp` — no passwords). |
| `workspace/thenux_setup.json` | First-time setup profile preferences (name, preferred model). |
| `workspace/chatgpt_quota.json` | Daily local counter enforcing the 100 req/day quota for `ChatGPT (Vortex)`. |
| `workspace/thenuxos_app.log` | Local diagnostic log for background `pythonw.exe` runs. |

### Owner Permission & Safety Guardrails

> [!IMPORTANT]
> **Read permission NEVER implies write permission.** Even after approving a folder for analysis, ThenuxOS still asks for separate explicit approval before editing, creating, or running commands inside it.

- **Explicit `PermissionGrant` Cards**: Every local file read, edit, folder creation, command execution, code search, folder organization, Recycle Bin cleanup, and dev loop requires clicking **`Grant access`** inside the Notch.
- **Protected System Paths & Processes**: Refuses access to drive roots and protected Windows directories (`C:\Windows`, `C:\Program Files`, etc.), refuses to terminate critical Windows processes (`explorer.exe`, `csrss.exe`, `winlogon.exe`, `lsass.exe`, `dwm.exe`, `svchost.exe`, etc.) or ThenuxOS itself, and blocks destructive shell patterns (`format`, `diskpart`, `shutdown`, `rm -rf`, `rd /s`, `reg delete`, etc.).
- **Reversible Edits**: Every edit creates a backup under `workspace/file_backups/` so you can revert instantly with **`Undo Edit`**. Folder organization also supports 1-click **`Undo Organize`**.
- **Credential Hygiene**:
  - Gmail SMTP uses a revocable **16-character Google App Password**, never your main Google account password.
  - Passwords and API keys are stored only in local `.env` and are **never hardcoded in source code or returned by `GET /api/email/status`**.
  - On the Thenux AI Edge Gateway (`edge.thenuxofc.store`), Thenux documents a **Zero Data Retention (ZDR)** policy (prompts processed in ephemeral memory, non-content quota accounting only).

### Your Data Controls

- **Inspect or delete AI memory**: Use `GET /api/memory`, `DELETE /api/memory/{idx}`, or delete `workspace/thenux_memory.json`.
- **Clear sent email history**: Delete `workspace/sent_emails.json`.
- **Disconnect Gmail SMTP**: Remove `GMAIL_USER` and `GMAIL_APP_PASSWORD` lines from `d:\VoiceOS\.env` and optionally revoke the App Password at `https://myaccount.google.com/apppasswords`.
- **Revoke folder permissions**: Call `POST /api/permissions/revoke` or restart ThenuxOS (session grants are stored in memory).
- **Clear file backups**: Delete files inside `workspace/file_backups/`.

---

## 6. Frequently Asked Questions (FAQ)

<details>
<summary><b>1. Can I click apps behind the Notch when it is open?</b></summary>

Yes. `WebGLNotchWindow` uses a dynamic `QRegion` mask synchronized via `ResizeObserver` and `MutationObserver` to the exact visible bounds of the top pill, expanded card, and any open dropdown or toast. Everything outside the visible card passes mouse clicks straight through to Windows.
</details>

<details>
<summary><b>2. How does ThenuxOS keep running without a command prompt window?</b></summary>

`Start-ThenuxOS.bat` launches `pythonw -m desktop_app` (windowless Python) and attaches a system tray icon. Its embedded FastAPI server starts automatically inside the same process and redirects logs to `workspace/thenuxos_app.log`.
</details>

<details>
<summary><b>3. What happens when I close the Notch while it is speaking?</b></summary>

Speech continues smoothly in the background! A compact **`Stop`** pill appears right on the top Notch bar so you can silence it anytime without reopening the full panel.
</details>

<details>
<summary><b>4. Does ThenuxOS support Sinhala voice and text?</b></summary>

Yes. Select **`T-Nex Flash-lite`** (`t-nex-flash-lite`) for native Sinhala, Singlish, and English chat (`1M` context, free). When Sinhala script is detected or Flash-lite is active, TTS automatically uses Microsoft Edge Neural **`si-LK-ThiliniNeural`**.
</details>

<details>
<summary><b>5. Do I have to set up Gmail SMTP to use the animated email card?</b></summary>

No. The card works immediately with the zero-config **`Gmail Web`** fallback (opens a pre-filled Gmail compose tab). For 1-click background sending directly from the Notch, click **`Connect`** once and enter your Gmail + **16-character Google App Password**.
</details>

<details>
<summary><b>6. Why does Gmail SMTP require an App Password instead of my normal password?</b></summary>

Google blocks standard passwords on third-party SMTP logins. With 2-Step Verification enabled, you can generate a dedicated, revocable 16-character App Password at `https://myaccount.google.com/apppasswords`. ThenuxOS verifies the login live and saves it only in your local `.env`.
</details>

<details>
<summary><b>7. What is the 100/day limit on ChatGPT (Vortex)?</b></summary>

`ChatGPT (Vortex)` tracks usage locally in `workspace/chatgpt_quota.json` with a 100 requests/day cap. If you reach the limit or an API fails, ThenuxOS can seamlessly use `T-Nex 1.0`, `T-Nex Flash-lite`, or any other free model in the selector.
</details>

<details>
<summary><b>8. Can `ChatGPT (Vortex)` analyze my screen even without native vision?</b></summary>

Yes. ThenuxOS runs **free offline Windows WinRT OCR** (`scripts/win_ocr.ps1`) on the captured (or lasso-marked) screen region and passes the extracted text + active window title to the selected model.
</details>

<details>
<summary><b>9. Why didn't my screen marking box show up or crop accurately before?</b></summary>

Earlier versions pruned stroke points after `0.65s` and relied on raw pixel offsets. The updated `ScreenLassoOverlay` preserves every point in `_all_points`, dims only outside the selected region, hides the Notch during selection, crops with HiDPI-safe normalized coordinates (`norm_bbox`), and shows a click-through `ScreenScanOverlay` beam while analyzing.
</details>

<details>
<summary><b>10. Can ThenuxOS modify or delete my project files without asking?</b></summary>

No. All local reads, edits, creations, commands, searches, folder organization, and Recycle Bin cleanups require explicit approval on a Notch `PermissionGrant` card, and every edit automatically creates a backup in `workspace/file_backups/` for 1-click Undo.
</details>

<details>
<summary><b>11. How much of ThenuxOS works offline?</b></summary>

The Notch, Dashboard, Spotlight math/unit conversions, color picker, app/window controls, per-app volume mixer, brightness, Reminders, Auto-Organizer, WinRT Screen OCR, file read/edit tools, and Piper Neural TTS fallback all work locally offline. AI chat, primary Edge Neural TTS, live weather/stocks/FX, Google STT, YouTube transcripts, and email sending require internet access.
</details>

<details>
<summary><b>12. How do I completely stop or reset ThenuxOS?</b></summary>

Double-click **`Close-ThenuxOS.bat`**, right-click the tray icon → **Quit ThenuxOS**, or run `scripts/kill_thenuxos.ps1`. To re-run first-time setup, delete `workspace/thenux_setup.json` or launch with `python -m desktop_app --setup`. To disable Windows auto-start, say **`"disable auto start"`**.
</details>
