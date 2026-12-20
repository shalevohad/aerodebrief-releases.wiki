# Questions & Answers (Q&A)

> **Applicable Release:** `v1.5.4` (`beta`) — Updated `2026-12-20T12:20:25Z`

This page answers the most common questions pilots, flight leads, GCI/AWACS controllers, and squadron administrators ask when getting started with **AeroDebrief**.

---

## 1. General

### What is AeroDebrief?
**AeroDebrief** is a self-contained Windows application that records and replays **DCS World** flight geometry (**Tacview**) and multi-channel **SimpleRadio Standalone (SRS)** voice communications in one synchronized 3D and audio workspace—with live DVR rewind, multi-server capture, and single-file `.aerodebrief.zip` mission sharing.

### Does a DCS or SRS server need any special server-side mod?
**No.** AeroDebrief connects as a standard passive client to existing **SRS** and **Tacview Real-Time Telemetry** ports. Server administrators do not need to install any custom scripts, plugins, or mods.

### What happens if I close my browser tab during a mission?
**Your recording keeps running safely.** All live capture, DVR buffering, and `Stop & Save` archiving run inside the **Windows System Tray Daemon** (`AeroDebrief.exe`). Right-click the AeroDebrief radar icon near your Windows clock and select **Open Dashboard** to reconnect anytime.

---

## 2. Installation & Beta Approval

### Where should I place `AeroDebrief.exe`?
Place `AeroDebrief.exe` in a dedicated user-writable folder such as `C:\AeroDebrief\` or `%LOCALAPPDATA%\Programs\AeroDebrief\`. Avoid launching it directly from a temporary ZIP preview window or `C:\Program Files\` so in-place self-updates can replace the executable cleanly.

### How do I enroll my PC in the Beta program?
1. Launch `AeroDebrief.exe` so the **Workstation Beta Enrollment** screen opens automatically.
2. Enter your **Full Name**, **Email**, and **Squadron / Unit** and click **`Submit Enrollment`** (or click **`Open Registration Page`** to finish in the **[AeroDebrief Beta Enrollment Portal](https://aerodebrief-licensing.shalev-ohad.workers.dev/)**).
3. Your workstation starts in **`Pending`** status until approved. Once approved, the dashboard unlocks automatically (or click **`Refresh Status`**).

### Why does Windows SmartScreen or my browser show a first-launch prompt?
- **SmartScreen:** New releases may trigger a Windows SmartScreen prompt before reputation builds. Always verify your download against `SHA256SUMS.txt` using `Get-FileHash .\AeroDebrief.exe -Algorithm SHA256`, then click **More info** -> **Run anyway**.
- **Automatic First-Launch Local HTTPS Trust:** AeroDebrief serves its local dashboard over `https://localhost:5001` so Web Audio and WebGL 2 work reliably. On first launch, AeroDebrief automatically prompts Windows once to install **`AeroDebrief Local Root CA`** in your per-user certificate store—click **Yes** once so your browser opens with zero security warnings. It requires **no admin rights**, is cryptographically restricted via **X.509 Name Constraints** exclusively to `localhost`, `127.0.0.1`, and `::1` (cannot sign any external website), and can be managed or revoked anytime in 1 click (`Trust Certificate` / `Remove Trust`) in **`Engine Settings → Health`**.

---

## 3. Live SRS & Tacview Multi-User Connections

### Can multiple squadron members record the same live DCS/SRS server at the same time?
**Yes.** Each AeroDebrief instance uses an independent identity and standard SRS protocol handshake so multiple pilots, instructors, and controllers can connect to the same SRS and Tacview server simultaneously without colliding or polluting each other's rosters.

### Why can I hear SRS radio live, but 3D Tacview telemetry is missing or delayed?
1. Confirm that the DCS server has **Tacview Real-Time Telemetry** enabled (default TCP port `42674`).
2. Many multiplayer servers enforce a **Tacview real-time password** (enter it in Connect Hub) or a **10-minute anti-cheat export delay**—AeroDebrief automatically aligns delayed telemetry, or you can merge your local `.zip.acmi` file from `%USERPROFILE%\Documents\Tacview` with your recorded SRS audio after the sortie.

### How many live servers can AeroDebrief record simultaneously?
You can supervise and record up to **8 simultaneous live DCS/SRS servers** from Connect Hub, or plan unattended captures in the **Scheduled Tasks** tab.

### Why does the online Server Browser ask me to sign in with my Eagle Dynamics (ED) account?
Eagle Dynamics requires an authenticated ED session to query the official DCS multiplayer master server list. Signing in inside Connect Hub unlocks the full online server directory (with standard 2FA support and local Windows credential protection), **automatic 5-minute background refreshes**, and built-in **rate-limit protection** so your account is never throttled. If you prefer not to sign in, **Direct IP / LAN** connections and offline archive debriefing remain 100% available.

---

## 4. 3D Replay & Voice Privacy Masking

### Why does a pilot's voice sound like scrambled radio chatter with a `NO-REC` / `MASKED` badge?
That pilot has disabled **`Allow Record`** in their DCS-SRS client settings. AeroDebrief respects their privacy choice in real time by replacing their voice audio with a non-reversible, unintelligible synthetic scrambled radio voice—preserving speech cadence, pauses, and timeline visibility so step-on timing stays clear while original words cannot be reconstructed. For organized squadron debriefs, ask participating pilots to enable **`Allow Record`** in SRS.

### What tactical overlays are available in the 3D viewport?
Debrief Studio supports **Free Orbit**, **Follow Unit**, **Cockpit**, and **Dogfight** cameras, **Heading** / **Velocity** / **Pilot Line-of-Sight (LOS)** vectors (`1` / `2` / `5` min), **Altitude History** curtains, **90° G-force lift vectors**, NATO SAM threat domes, and a **Primary vs Secondary** target engagement HUD.

### How does Local Offline Whisper Speech AI & Subtitles work?
AeroDebrief runs **Whisper** 100% locally on your workstation (Vulkan GPU with automatic CPU fallback)—no cloud servers or external accounts are used. Toggle it from the **Windows System Tray (`✓`)** or **Engine Settings** to get English-translated inline Activity Log transcripts, spoken-word search, brevity auto-bookmarks, Waveform right-click dual-language transcripts, and live/replay **`Subtitles`** (`Show Subtitles` / `Hide Subtitles`, `Lang: English | Original | Both`, or press **`C`**). Transcripts saved inside `.aerodebrief.zip` / `.zip.acmi` archives display for teammates even when Whisper is disabled, and `NO-REC` / `MASKED` voices are strictly skipped.

### How does Opt-In Local Tactical AI work, and what hardware does it need?
**Tactical AI** is **disabled by default** so AeroDebrief never consumes extra disk space or GPU memory unless you opt in, and automatically pauses while you are flying in DCS (**Zero-AI Flight Mode**). Local LLM reasoning requires **16 GB total system RAM minimum** (PCs under 16 GB run deterministic kinematics only at `0 MB` extra): **`Qwen3 4B`** (`~2.6 GB` disk, `16 GB` RAM, `4+ GB` VRAM or CPU), **`Qwen3 8B`** *(Recommended, `~5.2 GB` disk, `16–32 GB` RAM, `6+ GB` free VRAM / `8 GB+` GPU)*, and **`Qwen4 35B-A3B MoE`** *(High-End, `~37.5 GB` disk, `64 GB` RAM, `12–24 GB` VRAM hybrid)*. Open **`Engine Settings → Tactical AI`** to choose a storage folder, download a recommended model, or delete models in 1 click.

---

## 5. Archives & Exports

### Where are my recordings stored, and how do I share a debrief?
Saved missions are stored in `%APPDATA%\AeroDebrief\Archive` as self-contained **`.aerodebrief.zip`** files (containing both Tacview telemetry and synchronized radio audio). Send that single `.aerodebrief.zip` file to any squadron mate—they can drop it into their `%APPDATA%\AeroDebrief\Archive` folder and click **`Sync Recording Folders`** in Connect Hub.

### Can I load existing `.acmi` or `.zip.acmi` files without live SRS audio?
**Yes.** Drop `.acmi` or `.zip.acmi` files into `%APPDATA%\AeroDebrief\Archive` (or import them from Connect Hub) to analyze them in full 3D Debrief Studio.

---

## 6. Auto-Updates & Support

### How do silent idle auto-updates and `releases` vs `beta` channels work?
AeroDebrief checks your selected channel (`releases` for verified stable builds, or `beta` for early-access builds) at startup and periodically in the background. With **`Auto-Update When Idle`** enabled (default, toggleable in the System Tray and Engine Settings), updates download, pass **SHA-256 checksum verification**, and apply silently once your PC is idle—automatically deferring (`Waiting for Idle`) if a recording, archive save, scheduled sortie, Whisper job, or Debrief Studio session is active. You can also trigger **`Update Now`** manually anytime.

### Will the Beta channel stay free, and how do Buy Me a Coffee Supporter Discord roles work?
- **Beta Channel Remains Free:** Even when the stable **`releases`** channel transitions to paid licensing in the future, the **`beta`** channel remains **free** for community beta testers who help test new builds and report feedback.
- **☕ Supporter (One-Time Donation):** Any one-time contribution on **[Buy Me a Coffee](https://buymeacoffee.com/shalevohad)** automatically grants the **`☕ Supporter`** Discord role for **30 days** (repeat donations stack `+30 days` onto your active period).
- **⭐ Monthly Supporter (Recurring Membership):** Starting a monthly membership on Buy Me a Coffee grants the **`⭐ Monthly Supporter`** Discord role for as long as your membership is active (and automatically upgrades you from `☕ Supporter` if you already held it). If you cancel, you keep the role through the end of your current billing period.
- **Claiming Your Role (`/claim-supporter`):** If you use the same email as your Beta enrollment or include your Discord handle in your Buy Me a Coffee note, your role is assigned automatically with a thank-you DM. If you donated with a different email, simply run **`/claim-supporter email:<your-bmc-email>`** in the AeroDebrief Discord server to link your account and receive your role immediately.

### Where can I report a bug, request a feature, or support development?
- **Bug Reports & Feature Requests:** Click **`Report Bug`** inside the Web Dashboard or Windows System Tray (supports one-click **`Connect GitHub`** Device Flow sign-in with automatic sanitized diagnostic bundle upload), or open an issue directly on **[GitHub Issues](https://github.com/shalevohad/aerodebrief-releases/issues)**.
- **Beta Enrollment Portal:** **[https://aerodebrief-licensing.shalev-ohad.workers.dev/](https://aerodebrief-licensing.shalev-ohad.workers.dev/)**
- **Support Development:** **[Buy Me a Coffee](https://buymeacoffee.com/shalevohad)**

---

*Applicable Release: v1.5.4 (beta) — Updated 2026-12-20T12:20:25Z*
