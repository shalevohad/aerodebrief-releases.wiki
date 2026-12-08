# Installation & Beta Program Enrollment

> **Applicable Release:** `v1.0.12` (`beta`) — Updated `2026-12-08T13:20:39Z`

This guide walks through downloading **AeroDebrief**, launching the **Windows System Tray Daemon**, enrolling your workstation in the **Beta Program**, and switching between the **Stable (`releases`)** and **Beta (`beta`)** update channels.

---

## 1. Downloading & Verifying `AeroDebrief.exe`

AeroDebrief is distributed as a single, self-contained Windows 64-bit executable—no separate runtime, codec pack, or database installation is needed.

1. Download the build matching your preferred channel:
   - **Official Stable Channel (`releases`):**
     - Executable: [`AeroDebrief.exe`](https://github.com/shalevohad/aerodebrief-releases/releases/latest/download/AeroDebrief.exe)
     - Checksums: [`SHA256SUMS.txt`](https://github.com/shalevohad/aerodebrief-releases/releases/latest/download/SHA256SUMS.txt)
   - **Rolling Beta Channel (`beta`):**
     - Executable: [`AeroDebrief.exe` (`beta-latest`)](https://github.com/shalevohad/aerodebrief-releases/releases/download/beta-latest/AeroDebrief.exe)
     - Checksums: [`SHA256SUMS.txt` (`beta-latest`)](https://github.com/shalevohad/aerodebrief-releases/releases/download/beta-latest/SHA256SUMS.txt)
2. Create a permanent application folder (such as `C:\AeroDebrief\`) and place `AeroDebrief.exe` inside it. *(Avoid running directly from temporary ZIP preview folders so in-place auto-updates can replace the executable cleanly.)*
3. *(Recommended)* Verify the download checksum in PowerShell:
   ```powershell
   Get-FileHash .\AeroDebrief.exe -Algorithm SHA256
   Get-Content .\SHA256SUMS.txt
   ```

---

## 2. Launching the System Tray Daemon

1. Double-click **`AeroDebrief.exe`**.
2. AeroDebrief starts its local background engine and places a **tactical radar icon** in your **Windows System Tray** (bottom-right taskbar notification area).
3. Your default web browser opens the **AeroDebrief Web Dashboard** automatically.
4. **System Tray Right-Click Menu:**
   - **Open Dashboard:** Opens (or re-focuses) the AeroDebrief Web Dashboard in your browser.
   - **Check for Updates / Update Now:** Checks GitHub Releases for newer builds or applies a pending update.
   - **Start with Windows:** Launches AeroDebrief silently in the background (`--background`) when you sign into Windows so scheduled recordings and persistent servers remain ready.
   - **Exit AeroDebrief:** Gracefully flushes any active archive saves and closes both the background daemon and open dashboard tabs.

---

## 3. Enrolling in the Beta Program

Beta access and authorized live recording use a streamlined workstation enrollment workflow initiated directly from `AeroDebrief.exe`—no manual identifier copying is required:

### Option A — Enroll Directly Inside AeroDebrief (Recommended)
1. Download and launch `AeroDebrief.exe` so the **Workstation Beta Enrollment** card opens in the Web Dashboard.
2. Enter your **Full Name**, **Email**, and **Squadron / Unit**, then click **`Submit Enrollment`**.

### Option B — Open the Registration Page from AeroDebrief
1. Launch `AeroDebrief.exe` and view the **Workstation Beta Enrollment** card in the Web Dashboard.
2. Click **`Open Registration Page`** inside AeroDebrief. Your browser opens the **[AeroDebrief Beta Enrollment Portal](https://aerodebrief-licensing.shalev-ohad.workers.dev/)** with your workstation token attached automatically.
3. Enter your **Callsign / Full Name**, **Email Address**, and **Squadron / Unit**, then click **`Submit Enrollment`**.
4. *(Note: Visiting [https://aerodebrief-licensing.shalev-ohad.workers.dev/](https://aerodebrief-licensing.shalev-ohad.workers.dev/) directly before launching `AeroDebrief.exe` provides the download link and quick-start steps to launch the application first.)*

---

## 4. Workstation Beta Approval States

Your workstation displays one of the following clear activation states:

| State | Meaning & Next Step |
| :--- | :--- |
| **`Unregistered`** | This workstation has not submitted a Beta enrollment request yet. Launch `AeroDebrief.exe` and click **`Submit Enrollment`** (or **`Open Registration Page`**). |
| **`Pending`** | Your request has been received and is awaiting administrator review. The dashboard checks automatically every 45 seconds while open (and whenever you return focus to the window), or you can click **`Refresh Status`** anytime. |
| **`Approved`** | Your workstation is authorized! Full Connect Hub, live SRS/Tacview recording, scheduled tasks, and Beta channel updates are unlocked. |
| **`Rejected`** | The enrollment request could not be approved (for example, incomplete unit/contact details). Reach out to your squadron representative or the AeroDebrief team with the email address used during enrollment. |
| **`Revoked`** | Authorization for this workstation was deactivated by an administrator. Live recording is paused immediately until re-authorized. |

---

## 5. Switching Between `Release` and `Beta` Channels

Once your workstation is approved:

1. Open **Daemon Manager / Update Settings** in the Web Dashboard (or use the **System Tray** menu).
2. Choose your preferred **Update Channel**:
   - **`releases` (Stable):** Receives thoroughly vetted official releases promoted from verified Beta builds. Recommended for primary squadron mission nights.
   - **`beta` (Early Access):** Receives rolling pre-release builds (`beta-latest` / `vX.Y.Z-beta.N`) with the newest 3D Tacview, Audio Studio, and analytics enhancements.
3. Click **`Check for Updates`** to immediately compare your installed version against the selected channel's latest manifest.

---

## 6. Optional Post-Install Setup (Local HTTPS, Server Browser & Tactical AI)

All three capabilities below are **opt-in** and never nag you on startup:

- **Optional Local HTTPS Trust (`Engine Settings → Health`):** AeroDebrief serves its local dashboard over `https://localhost:5001` without forcing a startup certificate popup. To remove Chrome/Edge's `"Your connection is not private"` warning permanently, click **`Trust Certificate`**—requires **no admin rights**, uses **X.509 Name Constraints** restricted exclusively to `localhost`, `127.0.0.1`, and `::1` (cannot sign any external site), shows a single standard Windows confirmation dialog, and can be revoked anytime in 1 click via **`Remove Trust`**.
- **Eagle Dynamics (ED) Server Browser Sign-In:** To browse the live official DCS multiplayer master list in Connect Hub, sign in with your ED account inside the **Server Browser** (supports standard 2FA; credentials remain protected locally on your Windows account). Once signed in, the server list automatically refreshes every **5 minutes** with built-in **rate-limit protection**. *(Direct IP / LAN connections work without signing in.)*
- **Opt-In Local Tactical AI (`Engine Settings → Tactical AI`):** Tactical AI is **disabled by default** to save disk space. When you choose to enable it, AeroDebrief inspects your GPU/RAM and presents **hardware-tailored Recommended Starter Models** that download and run 100% locally on your workstation.

---

*Applicable Release: v1.0.12 (beta) — Updated 2026-12-08T13:20:39Z*
