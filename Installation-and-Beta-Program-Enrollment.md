# Installation & Beta Program Enrollment

> **Applicable Release:** `v1.0.1` (`beta`) — Updated `2026-11-28T08:07:18Z`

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

Beta access and hardware-authorized live recording use a simple workstation enrollment workflow tied to your PC's **Hardware ID (`HWID`)**:

### Option A — Enroll Directly Inside AeroDebrief
1. Launch `AeroDebrief.exe` and view the **Beta Program Activation** card in the Web Dashboard.
2. Review your workstation's read-only **Hardware ID** (click **`Copy HWID`** if you want a copy for your records).
3. Enter your **Full Name**, **Email**, and **Squadron / Unit**, then click **Submit**.

### Option B — Enroll via the Web Portal
1. Open the **[AeroDebrief Beta Enrollment Portal](https://aerodebrief-licensing.shalev-ohad.workers.dev/)** in your browser.
2. Copy your **Hardware ID** from the AeroDebrief activation screen (`Copy HWID`), paste it into the enrollment form along with your name, email, and squadron, and submit your request.

---

## 4. Hardware ID (`HWID`) Approval States

Your workstation displays one of the following clear activation states:

| State | Meaning & Next Step |
| :--- | :--- |
| **`Unregistered`** | This workstation has not submitted a Beta enrollment request yet. Complete the enrollment form in-app or at [https://aerodebrief-licensing.shalev-ohad.workers.dev/](https://aerodebrief-licensing.shalev-ohad.workers.dev/). |
| **`Pending`** | Your request has been received and is awaiting administrator review. The dashboard checks automatically every 45 seconds while open, or you can click **`Refresh Status`** anytime. |
| **`Approved`** | Your workstation is authorized! Full Connect Hub, live SRS/Tacview recording, scheduled tasks, and Beta channel updates are unlocked. |
| **`Rejected`** | The enrollment request could not be approved (for example, incomplete unit/contact details). Reach out to your squadron representative or the AeroDebrief team with your `HWID`. |
| **`Revoked`** | Authorization for this `HWID` was deactivated by an administrator. Live recording is paused immediately until re-authorized. |

---

## 5. Switching Between `Release` and `Beta` Channels

Once your workstation is approved:

1. Open **Daemon Manager / Update Settings** in the Web Dashboard (or use the **System Tray** menu).
2. Choose your preferred **Update Channel**:
   - **`releases` (Stable):** Receives thoroughly vetted official releases promoted from verified Beta builds. Recommended for primary squadron mission nights.
   - **`beta` (Early Access):** Receives rolling pre-release builds (`beta-latest` / `vX.Y.Z-beta.N`) with the newest 3D Tacview, Audio Studio, and analytics enhancements.
3. Click **`Check for Updates`** to immediately compare your installed version against the selected channel's latest manifest.

---

*Applicable Release: v1.0.1 (beta) — Updated 2026-11-28T08:07:18Z*
