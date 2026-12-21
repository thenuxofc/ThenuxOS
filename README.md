# THENUXOS 2.0 — Full System Analysis, Security Architecture, Capabilities & FAQ

> **One desktop. One intelligent assistant. Countless possibilities.**
>
> **THENUXOS** (Brand: **THENUX**) is a native Windows AI desktop operating layer built with a hardware-accelerated **Apple Liquid Glass WebGL2** interface, an always-on-top click-through **Dynamic Island Notch**, **Security 2.0** backend authorization, **Intelligence 2.0** multi-step task planning, **Memory 2.0** local-first context intelligence, natural voice interaction, screen vision & marking, real SMTP email sending, and full PC automation.

---

## Table of Contents

1. [What Is THENUXOS 2.0?](#1-what-is-thenuxos-20)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Evolution Status (Completed vs. Upcoming)](#3-evolution-status-completed-vs-upcoming)
4. [Security 2.0 Deep Dive](#4-security-20-deep-dive)
5. [Intelligence 2.0 Deep Dive](#5-intelligence-20-deep-dive)
6. [Memory 2.0 Deep Dive](#6-memory-20-deep-dive)
7. [Complete Capabilities & Command Reference](#7-complete-capabilities--command-reference)
8. [Complete API & Local Storage Map](#8-complete-api--local-storage-map)
9. [User Privacy & Data Controls](#9-user-privacy--data-controls)
10. [Verification Summary](#10-verification-summary)
11. [Frequently Asked Questions (FAQ)](#11-frequently-asked-questions-faq)

---

## 1. What Is THENUXOS 2.0?

THENUXOS runs locally on Windows as a lightweight AI operating layer over your existing desktop — without replacing Windows or sending local system data anywhere unless you explicitly invoke a cloud feature.

### Core Runtime Stack
- **Native Desktop Shell (`desktop_app/webgl_app.py`)**: `PySide6` + `QtWebEngineWidgets` (hardware-accelerated Chromium WebGL2).
- **Frontend UI (`desktop_ui/`)**: React + Vite + Tailwind CSS v4 + WebGL2 shaders + GSAP + Framer Motion.
- **Embedded Local Backend (`webui/server.py`)**: FastAPI + Uvicorn running on `127.0.0.1:8788` (or the next free local port) inside the same process.
- **Silent Windowless Launch**: `Start-ThenuxOS.bat` runs `pythonw -m desktop_app` with a Windows system tray icon and writes logs to `workspace/thenuxos_app.log`.

### Three Native Desktop Surfaces
1. **`WebGLIntroWindow` (`/?mode=intro`)**: Borderless, transparent first-time setup floating over your live desktop.
2. **`WebGLNotchWindow` (`/?mode=notch`)**: Always-on-top Dynamic Island Notch centered at the top edge. Uses a dynamic **`QRegion` mask** synced via `ResizeObserver` and `MutationObserver` so everything outside the visible pill, expanded card, toast, or open dropdown is **100% click-through**.
3. **`ThenuxWebGLWindow` (`/`)**: Frameless Liquid Glass Dashboard (stays ready in the background and opens on demand from **Open answer** or the system tray).

---

## 2. Architecture Diagram

```mermaid
flowchart TD
    User["User (Voice / Keyboard / Drag & Drop)"] --> Hotkeys["Global Hotkeys (Alt+Ctrl, Left Ctrl+Shift, Alt+Shift)"]
    User --> Notch["WebGLNotchWindow (Dynamic QRegion Click-Through)"]
    User --> Dash["ThenuxWebGLWindow (Liquid Glass Dashboard)"]
    Hotkeys --> Notch
    Hotkeys --> Lasso["ScreenLassoOverlay (Marking & Box Cutout)"]
    Notch <--> Auth["Security 2.0 Middleware (Cookie / Token / Localhost CORS)"]
    Dash <--> Auth
    Auth --> API["Embedded FastAPI Backend (127.0.0.1:8788)"]
    API --> Int2["Intelligence 2.0 (ModelRouter & TaskOrchestrator)"]
    API --> Mem2["Memory 2.0 (8-Module Local-First Engine)"]
    API --> Perm["PermissionGrant Gate (Read / Write / Execute + TTL)"]
    Lasso --> Scan["ScreenScanOverlay (Click-Through Beam)"]
    Int2 --> Mem2
    Int2 --> Perm
    Perm --> Audit["SHA-256 Audit Log & Backup Integrity Manifest"]
    API --> Local["Local Engines (WinRT OCR, Piper TTS, pycaw, WMI, Spotlight)"]
    API --> Cloud["Optional Cloud APIs (Thenux Edge, Vortex, Edge TTS, SMTP)"]
```

---

## 3. Evolution Status (Completed vs. Upcoming)

| Phase | Upgrade | Status | Key Modules |
| :--- | :--- | :---: | :--- |
| **Core** | Native WebGL2 Shell, Click-Through Notch, Voice, Screen Vision & Marking, Animated Gmail SMTP, Spotlight, Hardware, Modes, Files | **Done & Verified** | `desktop_app/webgl_app.py`, `desktop_ui/src/components/NotchView.tsx`, `tools/*.py` |
| **Phase 1** | **Security 2.0** (Localhost Auth, Strict CORS, Scoped Permissions, TTL, AST Math, Path/Shell Guards, DPAPI, SHA-256 Backups & Audit Chain) | **Done & Verified** | `core/security/security_2.py`, `webui/server.py`, `tools/permission_files.py`, `tools/os_actions.py`, `tools/email_sender.py` |
| **Phase 2** | **Intelligence 2.0** (Intent Detection, Multi-Step Planner, `ModelRouter`, Real Tool Executors, Retry, Cancel, Honest Status, History) | **Done & Verified** | `core/task_engine.py`, `tools/permission_files.py`, `llm/transports/thenux.py`, `webui/server.py` |
| **Phase 3** | **Memory 2.0** (8-Module Engine, 8 Categories, Project Memory, Zero Cross-Project Leakage, Secret Filter, Summarization, Atomic Migration) | **Done & Verified** | `memory/models.py`, `scoring.py`, `extractor.py`, `store.py`, `retrieval.py`, `context.py`, `engine.py`, `manager.py`, `core/thenux_memory.py` |
| **Phase 4** | **Dynamic Island 2.0** (SSE Live Stream, Task Progress/Cancel Cards, Download Watcher, Grouped Notifications, Mini Widgets) | *Planned* | `NotchView.tsx`, `tools/live_engine.py`, `webui/server.py` |
| **Phase 5** | **Plugin Ecosystem** (Manifest v2, Built-In Wrappers, Permission-Gated Isolated Subprocess Runtime, Logs) | *Planned* | `core/plugin_runtime.py`, `plugins/` |
| **Phase 6** | **Performance 2.0** (Adaptive Media/Explorer Spawns, Throttled Idle WebGL, Lazy Piper Load, Resource Shutdown Hooks) | *Planned* | `tools/live_engine.py`, `WebGLOrb.tsx`, `webui/server.py` |

---

## 4. Security 2.0 Deep Dive

Implemented in [security_2.py](file:///d:/VoiceOS/core/security/security_2.py) and enforced in the backend (not just the UI):

| Defense Layer | How It Works |
| :--- | :--- |
| **Localhost Session Auth** | Per-process 32-byte cryptographic token issued as an `HttpOnly; SameSite=Strict` cookie (`thenux_session`) on `GET /` and accepted via `X-Thenux-Token` header for local native/test clients. Unauthenticated writes and sensitive reads return **`401 Unauthorized`**. |
| **Strict Localhost CORS & CSRF Defense** | Replaced `allow_origins=["*"]` with `^https?://(127\.0\.0\.1|localhost)(:\d+)?$`. Any external browser `Origin` is immediately rejected with **`403 Forbidden`** and audited. |
| **Separated Permission Scopes + TTL** | `read`, `write`, and `execute` permissions are strictly separated — **read NEVER implies write or execute**. Session grants expire after **1 hour** (`GRANT_TTL_S = 3600`); pending approval cards expire after **10 minutes** (`PENDING_TTL_S = 600`). |
| **Permission-Gated Code Execution** | `POST /api/actions/run` (`action="run_python"`) no longer executes arbitrary Python immediately — it returns a single-use `mode="python_exec"` **`PermissionGrant`** card requiring explicit owner approval. |
| **AST-Only Math (No `eval()`)** | `solve_math_expr()` uses strict AST parsing (`_safe_eval_ast`) with zero Python `eval()`. |
| **Safe Subprocess Launching** | `open_in_vscode()` switched from `shell=True` string interpolation to `shell=False` list invocation. |
| **Path Traversal & Prefix-Bypass Defense** | `safe_resolve_under()` rejects NUL bytes, UNC/device paths (`\\server\`, `\\?\`), resolves symlinks, and enforces `Path.relative_to()` (eliminating `startswith()` bypasses). |
| **Protected Windows Paths & Exec Blocklist** | Blocks drive roots (`C:`, `D:`), `C:\Windows`, `C:\Program Files`, `C:\Program Files (x86)`, `C:\ProgramData`, `C:\Recovery`, `C:\Boot`, `C:\System Volume Information`, `C:\$Recycle.Bin`, `~/.ssh`, `~/.gnupg`, `~/.aws`, and `AppData\Local\Microsoft\Windows`. `open_folder_in_explorer()` blocks launching `.exe`, `.bat`, `.cmd`, `.ps1`, `.vbs`, `.js`, `.msi`, `.hta`, `.reg`, `.lnk`, etc. |
| **Strict Shell Command Validator** | Blocks destructive commands (`format`, `diskpart`, `shutdown`, `restart-computer`, `bcdedit`, `rm -rf`, `rd /s`, `del /f`, `remove-item -recurse`, `reg delete`, `cipher /w`, `takeown`, `icacls /grant`, `net user/localgroup`) and obfuscated/remote-exec patterns (`-enc`/`-encodedcommand`, `iex`, `invoke-expression`, `downloadstring`/`downloadfile`, `certutil -urlcache`, `bitsadmin`, `mshta`, `wscript`, `cscript`, `-w hidden`, pipe-to-shell). |
| **SHA-256 Backup Integrity** | Every file edit saves a timestamped backup under `workspace/file_backups/` and records its SHA-256 hash in `workspace/file_backups/index.json`. `undo_last_file_edit()` verifies the hash via `hmac.compare_digest` and **refuses tampered or corrupted backups**. |
| **Windows DPAPI Credential Encryption** | Newly saved `GMAIL_APP_PASSWORD` / `SMTP_PASS` values are encrypted with Windows `CryptProtectData` (`dpapi:<base64>`) before writing to `.env` and decrypted transparently on load (backward-compatible with legacy plaintext `.env` entries). |
| **Hash-Chained Audit Log & Redaction** | Append-only `workspace/security_audit.jsonl` where each entry SHA-256 chains to `prev_hash`. Recursively redacts passwords, tokens, API keys (`tnx_live_`, `sk-`, `ghp_`), `dpapi:` blobs, and `Bearer` headers. Integrity verifiable via `GET /api/security/audit` and `GET /api/security/status`. |

> [!WARNING]
> **Keep `d:\VoiceOS\.env` private.** Never commit `.env` or `workspace/` files containing personal memory or logs to public repositories.

---

## 5. Intelligence 2.0 Deep Dive

Implemented in [task_engine.py](file:///d:/VoiceOS/core/task_engine.py):

- **Smart `ModelRouter`**:
  - Tracks live `successes`, `failures`, `consecutive_failures`, `cooldown_until`, and `last_error` per model (fed directly by [thenux.py](file:///d:/VoiceOS/llm/transports/thenux.py)).
  - Routes Sinhala Unicode (`[\u0D80-\u0DFF]`) automatically to **`t-nex-flash-lite`**.
  - Routes code/architecture/multi-step prompts to reasoning models (`T-Nex Prime` → `T-Nex 1.0` → `t-nex-flash-lite` → `chatgpt-vortex`), skipping any model in cooldown.
- **Intent Classification (`detect_intent()`)**:
  - Identifies compound multi-step goals (e.g., *"Create a React website, design the homepage, inspect it and fix any errors"*), email compose, screen analysis, code engineering, and chat.
- **Structured Multi-Step Execution (`TaskOrchestrator`)**:
  - Generates ordered `TaskStep` plans with explicit permission scopes (`none` / `read` / `write` / `execute`).
  - **Pause for Approval**: Any plan requiring filesystem or command access pauses in `awaiting_permission` with a linked `mode="task_plan"` **`PermissionGrant`** card (zero files touched before owner clicks **Grant access**).
  - **Real Tool Executors** (zero mocks): `create_project`, `design_homepage`, `inspect_project`, `fix_errors`, `run_command`, `read_files`, `system_info`, `weather`, `stock`, `draft_email`, `summarize_result`, plus `register_tool()` for extensibility.
  - **Bounded Background Execution**: `ThreadPoolExecutor(max_workers=3)` with cooperative cancellation (`threading.Event`), transient retry/recovery (never retries security blocks), and live `DynamicNotch` progress updates.
  - **Strict Honesty**: Final status is `completed` **only** when every executed step succeeded (`0` failures); otherwise `partial`, `failed`, `cancelled`, or `denied`.
  - **Execution History**: Redacted last 50 task runs stored in `workspace/task_history.json`, plus live `"tasks"` summary inside `GET /api/live`.

---

## 6. Memory 2.0 Deep Dive

Implemented as an 8-module local-first architecture under `d:\VoiceOS\memory\` (with [thenux_memory.py](file:///d:/VoiceOS/core/thenux_memory.py) preserved as a backward-compatible shim):

| Module | Responsibility |
| :--- | :--- |
| [models.py](file:///d:/VoiceOS/memory/models.py) | 8 categories (`user_preference`, `communication_preference`, `project_info`, `development_context`, `frequent_tool`, `explicit_fact`, `project_progress`, `task_reference`), `MemoryRecord`, `ProjectMemory`, `ConversationSummary`, `MemorySettings`, expiration policies (`never` / `session` / `ttl_7d` / `ttl_30d`). |
| [scoring.py](file:///d:/VoiceOS/memory/scoring.py) | Fast local tokenization, bigram bonus, recency decay, confidence weighting, fuzzy Jaccard/containment duplicate detection (`>= 0.76`), and project isolation scoring. |
| [extractor.py](file:///d:/VoiceOS/memory/extractor.py) | Strict secret/PII rejection (`contains_sensitive_data`), confidence-gated extraction from **user text only** (never AI assumptions), and factual conversation turn summarizer. |
| [store.py](file:///d:/VoiceOS/memory/store.py) | Atomic writes (`.json.tmp` → `flush` → `fsync` → `os.replace`), safe one-time migration from `workspace/thenux_memory.json` (with pre-migration backup & SHA-256 record), corrupt-JSON quarantine/recovery, and RAM-only storage for temporary memories. |
| [retrieval.py](file:///d:/VoiceOS/memory/retrieval.py) | Ranked, category/project-scoped, duplicate-suppressed lookup with **zero disk writes on read** and strict cross-project isolation. |
| [context.py](file:///d:/VoiceOS/memory/context.py) | Compact bounded context builder (`max_chars` strictly enforced), resolving active projects from folder path or prompt keywords (e.g., *"Continue Phase 4 on my desktop assistant"*). |
| [engine.py](file:///d:/VoiceOS/memory/engine.py) | Full CRUD, project memory, summaries, tool frequency tracking, disable/temporary toggles, and Intelligence 2.0 hooks (`prepare_task_context`, `record_task_outcome`). |
| [manager.py](file:///d:/VoiceOS/memory/manager.py) | Process singleton `memory_manager` + isolated `create_memory_engine()` factory for safe testing. |

### Built-In Privacy & Safety Rules in Memory 2.0
- **Never saves secrets**: Rejects `tnx_live_`, `sk-`, `ghp_`/`glpat-`, `AIza`, `AKIA`, JWTs, PEM private keys, `Bearer` tokens, `"password / api key / smtp pass is ..."`, 16-char 4×4 Google App Passwords, DPAPI strings, payment card numbers, and SSN-like patterns across explicit saves, edits, auto-extraction, migration, and summaries.
- **Zero Cross-Project Leakage**: Memories scoped to Project B are strictly excluded when retrieving context for Project A.
- **User Controls**: Turn off memory completely (`enabled: false`), disable retrieval or auto-extraction independently, switch to RAM-only `temporary_only` mode, edit/delete individual records, clear project/summary/temporary/all memory.
- **Verified Milestones Only**: Intelligence 2.0 records project milestones **only** when a task finishes with `status == "completed"`.

---

## 7. Complete Capabilities & Command Reference

### Global Hotkeys & Launchers
| Control | Action |
| :--- | :--- |
| **`Start-ThenuxOS.bat`** | Stops duplicate instances and launches silently with `pythonw`. |
| **`Close-ThenuxOS.bat`** / Tray → Quit | Cleanly stops all ThenuxOS processes. |
| **`ThenuxOS-Setup.bat`** / `python -m desktop_app --setup` | Re-runs borderless WebGL first-time setup. |
| **`Alt + Ctrl`** | Toggle Dynamic Island Agent Notch. |
| **`Left Ctrl + Shift`** | Global Type-Anywhere AI Dictation (polishes speech & types at cursor). |
| **`Alt + Shift`** | Interactive Screen Marking (`ScreenLassoOverlay`). |
| **`"Hey Thenux"` / `"Jarvis"`** | Optional toggleable hands-free wake word. |

### Feature Matrix
- **AI Models & Failover**: `T-Nex 1.0` (default), `T-Nex Flash-lite` (Sinhala-native, 1M ctx, free), `ChatGPT (Vortex)` (free, 100 req/day local quota), `T-Nex 2.0`, `T-Nex Prime`, `Gemini 2.5 Thinking`, `Blackbox AI`, `DeepSeek V4 Flash`, `Gemini 3.1 Flash Lite`, `Claude Haiku 4.5`, `Claude Sonnet 4.6`, with health-aware failover.
- **Natural Voice, Speech & Dictation**: Soft female Microsoft Edge Neural voices (`en-US-AriaNeural`, `en-US-EmmaMultilingualNeural`, `en-GB-SoniaNeural`, `si-LK-ThiliniNeural`) with pre-warmed offline Piper Neural (`en_US-amy-medium`) fallback, sentence-chunk pre-buffering, markdown/emoji cleanup, **background speech that keeps playing when the Notch closes** (+ compact `Stop` pill), Smart Auto-Silence VAD mic, Wake Word, and Type-Anywhere Dictation.
- **Screen Vision, Marking & Live Scan Overlay**:
  - `ScreenLassoOverlay`: Hides Notch while marking, dims only outside selection, persistent neon-sapphire stroke (`_all_points`), corner brackets, live `W x H px` badge, `Enter` = full screen, `Esc` / right-click = cancel.
  - HiDPI-safe normalized cropping (`norm_bbox`) + auto-shown screenshot preview inside the Notch.
  - `ScreenScanOverlay`: Click-through pulsing frame & moving cyan scan beam while analyzing (`WindowTransparentForInput`).
  - Free offline Windows WinRT OCR (`scripts/win_ocr.ps1`) enabling screen reading on any model (including `ChatGPT (Vortex)`).
- **Animated Gmail Compose & Real SMTP Email Sending**:
  - Say `"send an email to david@company.com about project update and Thursday sync"` or type `/email`.
  - Gmail-style card with blue outer glow, 4-color vector Gmail M logo, editable `To` pill chip, animated typewriter body, `Polish` button, `Send` → `Sending...` → emerald `Sent` with flying paper-plane trail.
  - 1-click real SMTP (`smtp.gmail.com:465` / `587` or custom SMTP) with DPAPI-encrypted password storage + zero-config **Gmail Web** fallback.
- **Permission-Gated File, Folder & Dev Agent**: Read/edit/create/command/search/organize/recycle-bin/dev-loop approvals via Notch `PermissionGrant` cards, interactive Save Location picker (`Browse...` + quick locations), active Windows File Explorer detection (`scripts/win_explorer_path.ps1`), SHA-256 backups with 1-click **Undo Edit**, and background coding agents (`claude` / `codex` / `thenux-coder`).
- **Instant Offline Spotlight & Color Picker**: `=` safe AST math, unit conversions, cached live FX rates; `/` fuzzy launcher (`/email`, `/coding`, `/pomodoro`, `/organize`, `/chrome`, `/lock`); `"pick color"` pixel `#HEX` & `rgb(...)` reader.
- **PC, App, Window, Media & Hardware Controls**: Open/focus/quit apps, close window, snap windows (`left`/`right`/`maximize`/`minimize`/`desktop`), lock PC, Now Playing Dynamic Island controls, `pycaw` per-app volume mixer, WMI screen brightness, Windows Night Light, PC sleep timer, and permission-gated Recycle Bin cleanup.
- **Modes, Focus & Automation**: Coding Mode (Tony Stark soundtrack + Antigravity IDE + GitHub + wake word), Gaming / Study / Movie modes, Pomodoro timer + distraction guard, Downloads/Desktop Auto-Organizer with 1-click **Undo Organize**, YouTube transcript summarizer, Meeting Notes recorder, recurring reminders (`once`/`daily`/`weekdays`/`weekly`), scheduled one-off actions, IMAP email reply monitor, Drag-and-Drop file analyzer (images/code/PDF/audio), Smart Clipboard Watcher, and Launch with Windows Auto-Start.
- **Web Utilities & Connected Apps**: Open-Meteo live weather, Yahoo Finance stocks/crypto, clickable real Sources & Action Steps drawer, Gmail/Slack/Google Calendar/Notion/GitHub shortcuts, and Thenux API tools (image synthesis, news, lyrics, Shazam, OSINT).

---

## 8. Complete API & Local Storage Map

### Key Backend Endpoints (`http://127.0.0.1:8788`)

| Area | Endpoints | Auth Required |
| :--- | :--- | :---: |
| **Core / Shell** | `GET /`, `GET /api/status`, `GET /api/models`, `GET /api/live` | Public (GET) |
| **Chat & Streaming** | `POST /api/chat`, `POST /api/chat/stream`, `POST /api/models/route` | **Yes** (Cookie / Token) |
| **Security 2.0** | `GET /api/security/status`, `GET /api/security/audit` | **Yes** |
| **Intelligence 2.0** | `GET /api/tasks`, `GET /api/tasks/{id}`, `POST /api/tasks/plan`, `POST /api/tasks/{id}/approve`, `POST /api/tasks/{id}/deny`, `POST /api/tasks/{id}/cancel` | **Yes** |
| **Memory 2.0** | `GET/POST /api/memory`, `GET /api/memory/search`, `GET/POST /api/memory/projects`, `DELETE /api/memory/projects/{id}`, `GET/DELETE /api/memory/summaries`, `GET/PATCH /api/memory/settings`, `POST /api/memory/clear`, `GET/PATCH/DELETE /api/memory/{id}` | **Yes** |
| **Permissions** | `GET /api/permissions`, `POST /api/permissions/respond`, `POST /api/permissions/browse-folder`, `POST /api/permissions/request-fix`, `POST /api/permissions/revoke`, `POST /api/permissions/undo` | **Yes** |
| **Email (SMTP)** | `GET /api/email/status`, `POST /api/email/config`, `POST /api/email/draft`, `POST /api/email/send` | **Yes** |
| **Screen Vision** | `POST /api/screen/capture`, `POST /api/screen/analyze` | **Yes** |
| **Voice & Dictation** | `GET /api/voice/stream` (GET), `POST /api/voice/listen`, `POST /api/voice/wake-word`, `POST /api/dictation/type-anywhere` | POST: **Yes** |
| **Hardware & Utilities** | `POST /api/spotlight`, `GET /api/hardware/audio-apps`, `POST /api/hardware/app-volume`, `POST /api/hardware/brightness`, `GET/POST /api/focus/*`, `POST /api/modes/activate`, `POST /api/organize/undo`, `GET/POST /api/system/autostart`, `POST /api/actions/run` | POST: **Yes** |

### Local Storage Map (`d:\VoiceOS\`)

| Path | Contents |
| :--- | :--- |
| `.env` | Local configuration, `THENUX_API_KEY`, and optional DPAPI-encrypted `GMAIL_APP_PASSWORD` / `SMTP_PASS`. |
| `workspace/memory_v2.json` | Memory 2.0 store (atomic writes: settings, persistent memories, projects, summaries, recent turns, tool stats, migration info). |
| `workspace/thenux_memory.json` | Legacy v1 memory file (preserved untouched during migration). |
| `workspace/security_audit.jsonl` | Hash-chained, secret-redacted Security 2.0 audit log. |
| `workspace/task_history.json` | Last 50 redacted Intelligence 2.0 task runs. |
| `workspace/file_backups/` + `index.json` | Timestamped backups + SHA-256 integrity manifest. |
| `workspace/sent_emails.json` | Last 30 sent email metadata records (no passwords). |
| `workspace/thenux_setup.json` | First-time setup profile preferences. |
| `workspace/chatgpt_quota.json` | Local 100 req/day counter for `ChatGPT (Vortex)`. |
| `workspace/thenuxos_app.log` | Background `pythonw.exe` runtime log. |

---

## 9. User Privacy & Data Controls

### Local vs. Cloud Data Matrix

| Feature | Where It Runs | Data Sent Externally |
| :--- | :--- | :--- |
| **Notch, Dashboard, Click-Through UI** | 100% Local (`127.0.0.1`) | None |
| **Security 2.0, Audit Log, Backups, DPAPI** | 100% Local | None |
| **Memory 2.0 Storage, Retrieval & Summarization** | 100% Local | Only compact relevant context snippet is sent when chatting/planning |
| **Screen WinRT OCR (`scripts/win_ocr.ps1`)** | 100% Local | None (only extracted text + question go to AI when analyzing) |
| **Offline Voice Fallback (Piper Neural)** | 100% Local | None |
| **Spotlight Math/Units, Color Picker, Hardware Controls** | 100% Local | None |
| **AI Chat & Drafting** | Cloud API | Prompt + recent turns + compact relevant memory to your chosen model (`edge.thenuxofc.store` or `vortex-api-theta.vercel.app`) |
| **Primary Neural TTS (`edge_tts`)** | Cloud API | Reply text sent to Microsoft Edge TTS (offline fallback: local Piper) |
| **Live Voice STT (Google)** | Cloud API | Short mic clip when actively triggered |
| **Real SMTP Email** | Direct TLS | `From`, `To`, `Subject`, `Body` sent directly to your configured SMTP server |
| **Weather / Stocks / FX / YouTube Summaries** | Public APIs | City, ticker, currency pair, or video URL only |

### How to Control or Delete Your Data
- **Disable or pause Memory**: `PATCH /api/memory/settings` with `{"enabled": false}` (or `{"temporary_only": true}` for RAM-only session memory).
- **Wipe memory**: `POST /api/memory/clear` with `scope: "temporary" | "summaries" | "project" | "all"`, or delete `workspace/memory_v2.json`.
- **Inspect Security Audit**: `GET /api/security/audit` or read `workspace/security_audit.jsonl`.
- **Disconnect Gmail SMTP**: Delete `GMAIL_USER` / `GMAIL_APP_PASSWORD` from `.env` and revoke the App Password at `https://myaccount.google.com/apppasswords`.
- **Clear email log / task history / backups**: Delete `workspace/sent_emails.json`, `workspace/task_history.json`, or files inside `workspace/file_backups/`.
- **Revoke folder grants**: Call `POST /api/permissions/revoke` or restart ThenuxOS.

---

## 10. Verification Summary

All automated verification suites passed with **0 failures** (and confirmed `desktop_ui/src/App.tsx` untouched and real `workspace/thenux_memory.json` byte-for-byte intact):

- **Security 2.0** — `ALL_SECURITY_2_TESTS_PASSED` (10/10): Cross-origin `403`, unauth `401`, cookie & header auth, permission-gated `run_python`, path/exec guards, shell validator & AST-only math, separate scopes & TTL, SHA-256 backup tamper rejection, Windows DPAPI round-trip, hash-chained audit verification & redaction.
- **Intelligence 2.0** — `ALL_INTELLIGENCE_2_TESTS_PASSED` (8/8): Auth-protected `/api/tasks`, multi-step React plan pauses for permission, denied task has zero side effects, approved React task creates real files on disk, retry recovery & strict honest failure, cooperative cancellation, Sinhala + cooldown failover routing, history & `/api/live` tasks summary.
- **Memory 2.0** — `ALL_MEMORY_2_TESTS_PASSED` (18/18, 100% isolated temp storage): Legacy migration + backup + secret filter, multi-category CRUD, retrieval & ranking, fuzzy dedup, project continuity, zero cross-project leakage, `max_chars` cap, summarization, secret rejection, disable & temp-only mode, corrupt JSON recovery, atomic writes, Security 2.0 `401`/`403`, Intelligence 2.0 milestone hooks.
- **Email & Notch/Screen Fixes**: Real TCP SMTP MIME delivery, `/api/email/*` status/draft/guard, `WebGLNotchWindow` `QRegion` click-through mask, persistent `ScreenLassoOverlay` stroke & HiDPI `norm_bbox` crop, and click-through `ScreenScanOverlay`.

---

## 11. Frequently Asked Questions (FAQ)

<details>
<summary><b>1. Can websites I visit attack my local ThenuxOS backend?</b></summary>

No. Security 2.0 restricts CORS strictly to `127.0.0.1` / `localhost`, blocks untrusted `Origin` headers with `403 Forbidden`, and requires the `HttpOnly; SameSite=Strict` session cookie (or `X-Thenux-Token` header) on all state-changing and sensitive routes (`401 Unauthorized` otherwise).
</details>

<details>
<summary><b>2. Can I click apps behind the Notch when it is open?</b></summary>

Yes. `WebGLNotchWindow` dynamically updates its `QRegion` mask to match only the visible pill, card, open dropdown, or toast. Everything outside passes clicks straight through to Windows.
</details>

<details>
<summary><b>3. Can ThenuxOS run Python, edit files, or delete things without asking?</b></summary>

No. Reading, editing, creating files/folders, running terminal commands, executing Python snippets, organizing folders, emptying the Recycle Bin, and multi-step task plans all require explicit owner approval via a Notch `PermissionGrant` card. Read approval never grants write or execute access.
</details>

<details>
<summary><b>4. Are my API keys, Gmail App Password, or private data ever saved into Memory?</b></summary>

No. Memory 2.0 blocks credentials across explicit saves, edits, auto-extraction, migration, and summaries. Gmail SMTP passwords in `.env` are encrypted with Windows DPAPI (`CryptProtectData`), and audit logs recursively redact secrets.
</details>

<details>
<summary><b>5. What happens if I close the Notch while it is speaking?</b></summary>

Speech keeps playing cleanly in the background! A compact **`Stop`** pill appears on the top bar to stop it anytime.
</details>

<details>
<summary><b>6. Does ThenuxOS support Sinhala chat and voice?</b></summary>

Yes. `ModelRouter` automatically detects Sinhala script and routes to **`t-nex-flash-lite`** (`1M` context, free), and TTS uses Microsoft Edge Neural **`si-LK-ThiliniNeural`**.
</details>

<details>
<summary><b>7. Do I need SMTP configured to use the animated email card?</b></summary>

No. You can use the zero-config **`Gmail Web`** fallback immediately, or click **`Connect`** once inside the card to add a revocable 16-character Google App Password for real 1-click SMTP sending.
</details>

<details>
<summary><b>8. Will ThenuxOS lie if a step or task fails?</b></summary>

No. Intelligence 2.0 enforces strict honesty: a task is marked `completed` only when every executed step returns `ok=True` with zero failures. Failed, partial, cancelled, and denied tasks are reported accurately with exact error details.
</details>

<details>
<summary><b>9. How does Memory 2.0 prevent one project's context from mixing into another?</b></summary>

Both `score_memory()` and `retrieve_memories()` enforce strict project isolation: when a target project is resolved, memories tagged with any other `project_id` are excluded completely.
</details>

<details>
<summary><b>10. How do I stop or completely reset ThenuxOS?</b></summary>

Run **`Close-ThenuxOS.bat`**, right-click the tray icon → **Quit ThenuxOS**, or run `scripts/kill_thenuxos.ps1`. To re-run first-time setup, delete `workspace/thenux_setup.json` or run `python -m desktop_app --setup`.
</details>
