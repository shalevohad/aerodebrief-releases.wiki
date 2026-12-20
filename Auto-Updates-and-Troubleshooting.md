# Auto-Updates & Troubleshooting

> **Applicable Release:** `v1.5.3` (`beta`) — Updated `2026-12-20T06:10:10Z`

This guide covers how **AeroDebrief** keeps your installation up to date, where your recordings and diagnostic logs live on disk, and answers to common operational questions.

---

## 1. Autonomous Silent Idle Auto-Updates (`Auto-Update When Idle`)

When you launch `AeroDebrief.exe` (and periodically while running in the System Tray), AeroDebrief checks your configured distribution channel (`releases` or `beta`) for newer versions:

- **Silent Background Staging & Idle-Safe Restart:** With **`Auto-Update When Idle`** enabled (on by default), AeroDebrief automatically downloads verified updates over HTTPS, validates the **SHA-256 cryptographic file hash**, and atomically swaps `AeroDebrief.exe` with a silent background restart once the workstation is idle.
- **Zero-Interruption Deferral (`Waiting for Idle`):** AeroDebrief never interrupts an active live recording, archive save, scheduled recording window, Whisper transcription, or open Debrief Studio browser session. Instead, the staged update cleanly defers to **`Waiting for Idle`** and applies automatically once activity finishes.
- **Manual Update Banner (`Update Now` / `Later`):** If you prefer to apply an available update immediately—or if `Auto-Update When Idle` is turned off—click **`Update Now`** in the Web Dashboard or System Tray to update and restart right away, or **`Later`** to defer.

---

## 2. System Tray & Daemon Manager Update Controls

You can manage update automation, check for updates, or switch channels anytime:

- **Windows System Tray Icon:** Right-click the AeroDebrief radar icon near your system clock to view your installed version, toggle the **`Auto-Update When Idle`** checkmark, click **`Check for Updates`**, trigger **`Update Now`** when an update is ready, or toggle **`Start with Windows`**.
- **Web Dashboard (`Daemon Manager` / Settings):**
  - View current installed version, latest available version, last check timestamp, current channel (`releases` vs `beta`), and toggle **`Auto-Update When Idle`**.
  - Switch between **`releases`** (official stable builds) and **`beta`** (rolling early-access builds for approved Beta participants) and click **`Check for Updates`**.
- *Note on Folder Permissions:* Place `AeroDebrief.exe` in a user-writable folder (such as `C:\AeroDebrief\` or `%LOCALAPPDATA%\Programs\AeroDebrief\`) rather than a read-only ZIP preview window so in-place self-replacement succeeds smoothly.

---

## 3. Local File Locations (Archives, Database & Logs)

AeroDebrief stores all mission archives, catalog indexes, and diagnostic logs locally under your Windows user profile (`%APPDATA%\AeroDebrief`):

| Data Type | Default Windows Path | Purpose |
| :--- | :--- | :--- |
| **Mission Archives** | `%APPDATA%\AeroDebrief\Archive` | Saved `.aerodebrief.zip` and `.zip.acmi` recordings (you can also drop external `.acmi` / `.aerodebrief.zip` files here and click **`Sync Recording Folders`** in Connect Hub). |
| **Diagnostic Logs** | `%APPDATA%\AeroDebrief\logs` | Rolling application log files (`aerodebrief.log`) for troubleshooting network connectivity, updates, or archive imports. |
| **Local Settings & Catalog** | `%APPDATA%\AeroDebrief` | Local mission index database (`aerodebrief.db`) and daemon preferences (`daemon-settings.json`). Server/Tacview session passwords are **never** saved to disk. |

> **Tip:** Press `Win + R`, paste `%APPDATA%\AeroDebrief`, and press **Enter** to open your AeroDebrief data folder directly in Windows File Explorer.

---

## 4. Common FAQ & Troubleshooting

### Q: Why does Windows ask to trust `AeroDebrief Local Root CA` on first launch, and what if my browser shows a warning on `https://localhost:5001`?
AeroDebrief runs a secure local web server (`https://localhost:5001`) strictly on your own PC so modern browser features such as low-latency Web Audio, clipboard actions, and WebGL 2 work reliably. On first launch, **AeroDebrief automatically prompts Windows once to trust `AeroDebrief Local Root CA`** before opening your browser so you never see a `"Your connection is not private"` warning:
1. Click **Yes** on the one-time Windows confirmation prompt—it requires **no administrator rights** (installed strictly in your per-user Windows certificate store) and never prompts again once trusted.
2. **Cryptographic Safety (X.509 Name Constraints):** AeroDebrief's per-user Local Root CA is cryptographically restricted via **X.509 Name Constraints** exclusively to **`localhost`**, **`127.0.0.1`**, and **`::1`**—it is mathematically incapable of signing or trusting any external website.
3. **If You Declined or Want to Revoke Trust:** If you clicked **No**, your browser will show a local certificate warning until you click **`Trust Certificate`** in **`Engine Settings → Health`** (or restart AeroDebrief). You can also revoke trust anytime in 1 click via **`Remove Trust`** in **`Engine Settings → Health`**.

### Q: I accidentally closed my browser tab during a 2-hour squadron mission! Did I lose the recording?
**No.** All live SRS/Tacview recording and `Stop & Save` archive compression run inside the **Windows System Tray Daemon** (`AeroDebrief.exe`). Simply right-click the AeroDebrief icon in your Windows System Tray and select **Open Dashboard** to reconnect to your live session.

### Q: I can hear SRS radio live, why isn't 3D Tacview telemetry streaming from the server?
1. Verify that the DCS server has **Tacview Real-Time Telemetry** enabled (default TCP port `42674`).
2. Some competitive multiplayer servers enforce a **Tacview real-time password** or a **10-minute anti-cheat export delay**—AeroDebrief automatically synchronizes detected export delays, or you can merge your local `%USERPROFILE%\Documents\Tacview` `.zip.acmi` file with your recorded SRS audio post-flight!

### Q: Why does one pilot's voice sound like unintelligible scrambled radio speech with a `MASKED` / `NO-REC` badge?
That pilot has disabled **`Allow Record`** in their DCS-SRS client settings. AeroDebrief automatically replaces their voice in real time with a non-reversible synthetic scrambled radio voice to honor their privacy choice while keeping transmission rhythm and step-on timing audible for comms-flow awareness. To record natural voice in organized squadron events, ask participating pilots to enable **`Allow Record`** in their SRS client.

### Q: How do I share a recorded debrief with another squadron member?
Open `%APPDATA%\AeroDebrief\Archive`, send them the single **`.aerodebrief.zip`** file for that mission, and have them place it in their `%APPDATA%\AeroDebrief\Archive` folder and click **`Sync Recording Folders`** (or open the file directly in Debrief Studio).

### Q: What should I include when reporting an issue during the Beta?
Use the built-in **`Report Bug`** dialog right inside the **Web Dashboard** (top bar / Engine Settings / Diagnostic Logs) or the **Windows System Tray** (`Report Bug...`). It automatically collects and sanitizes your version, channel, logs, runtime state, and optional telemetry slice—click **`Connect GitHub`** (GitHub Device Flow sign-in) to upload the sanitized diagnostic bundle and submit your GitHub Issue automatically in one click, or open the pre-filled GitHub Issue form in your browser.

> Looking for more answers? See the full **[Questions & Answers (Q&A)](Questions-and-Answers)** guide.

---

*Applicable Release: v1.5.3 (beta) — Updated 2026-12-20T06:10:10Z*
