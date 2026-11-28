# Auto-Updates & Troubleshooting

> **Applicable Release:** `v1.0.3` (`beta`) — Updated `2026-11-28T12:36:32Z`

This guide covers how **AeroDebrief** keeps your installation up to date, where your recordings and diagnostic logs live on disk, and answers to common operational questions.

---

## 1. Startup Update Notifications (`Update Now` / `Later`)

When you launch `AeroDebrief.exe` (and periodically while running in the System Tray), AeroDebrief checks your configured distribution channel (`releases` or `beta`) for newer versions:

- **In-App Notification Banner:** When a newer release is available, a non-intrusive banner appears in the Web Dashboard showing the new version number:
  - Click **`Update Now`** to download the new build over HTTPS, verify its **SHA-256 cryptographic file hash**, atomically swap `AeroDebrief.exe`, and automatically restart the daemon.
  - Click **`Later`** to dismiss the prompt for your current flight or debrief session—AeroDebrief will never interrupt an active recording without your confirmation.

---

## 2. System Tray & Daemon Manager Update Controls

You can check for updates or switch channels manually at any time:

- **Windows System Tray Icon:** Right-click the AeroDebrief radar icon near your system clock to view your installed version, click **`Check for Updates`**, trigger **`Update Now`** when an update is ready, or toggle **`Start with Windows`**.
- **Web Dashboard (`Daemon Manager` / Settings):**
  - View current installed version, latest available version, last check timestamp, and current channel (`releases` vs `beta`).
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

### Q: My browser shows a local HTTPS certificate warning on first launch—why?
AeroDebrief runs a secure local web server (`https://localhost:5001`) on your own PC so modern browser features such as low-latency Web Audio, clipboard actions, and WebGL work reliably. If your Windows local development certificate has not been trusted yet, proceeding to `localhost` connects strictly to your own local `AeroDebrief.exe` process.

### Q: I accidentally closed my browser tab during a 2-hour squadron mission! Did I lose the recording?
**No.** All live SRS/Tacview recording and `Stop & Save` archive compression run inside the **Windows System Tray Daemon** (`AeroDebrief.exe`). Simply right-click the AeroDebrief icon in your Windows System Tray and select **Open Dashboard** to reconnect to your live session.

### Q: I can hear SRS radio live, why isn't 3D Tacview telemetry streaming from the server?
1. Verify that the DCS server has **Tacview Real-Time Telemetry** enabled (default TCP port `42674`).
2. Some competitive multiplayer servers enforce a **Tacview real-time password** or a **10-minute anti-cheat export delay**—AeroDebrief automatically synchronizes detected export delays, or you can merge your local `%USERPROFILE%\Documents\Tacview` `.zip.acmi` file with your recorded SRS audio post-flight!

### Q: Why does one pilot's voice sound deep and muffled with a `MASKED` / `NO-REC` badge?
That pilot has disabled **`Allow Record`** in their DCS-SRS client settings. AeroDebrief automatically masks their voice in real time to honor their privacy choice while keeping transmission timing visible for comms-flow awareness. To record unmasked voice in organized squadron events, ask participating pilots to enable **`Allow Record`** in their SRS client.

### Q: How do I share a recorded debrief with another squadron member?
Open `%APPDATA%\AeroDebrief\Archive`, send them the single **`.aerodebrief.zip`** file for that mission, and have them place it in their `%APPDATA%\AeroDebrief\Archive` folder and click **`Sync Recording Folders`** (or open the file directly in Debrief Studio).

### Q: What should I include when reporting an issue during the Beta?
Include your **AeroDebrief version** (shown in the top bar / System Tray), whether you are on the `beta` or `releases` channel, steps to reproduce, and the latest log file from **`%APPDATA%\AeroDebrief\logs\aerodebrief.log`**.

> Looking for more answers? See the full **[Questions & Answers (Q&A)](Questions-and-Answers)** guide.

---

*Applicable Release: v1.0.3 (beta) — Updated 2026-11-28T12:36:32Z*
