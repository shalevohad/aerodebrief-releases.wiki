# Installation & Beta Program Enrollment

> **Applicable Release:** `v1.0.13` (`beta`) — Updated `2026-12-08T18:47:21Z`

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

## 2. Launching the System Tray Daemon & First-Launch HTTPS Trust

1. Double-click **`AeroDebrief.exe`**.
2. On first launch, AeroDebrief automatically installs its per-user localhost-only certificate (**`AeroDebrief Local Root CA`**) so your browser opens `https://localhost:5001` with **zero security warnings**. Click **Yes** once on the standard Windows confirmation dialog (requires **no admin rights**, uses **X.509 Name Constraints** restricted exclusively to `localhost`/`127.0.0.1`/`::1`, and can be revoked anytime in 1 click via **`Remove Trust`** in `Engine Settings → Health`).
3. AeroDebrief starts its local background engine and places a **tactical radar icon** in your **Windows System Tray** (bottom-right taskbar notification area).
4. Your default web browser opens the **AeroDebrief Web Dashboard** automatically.
5. **System Tray Right-Click Menu:**
   - **Open Dashboard:** Opens (or re-focuses) the AeroDebrief Web Dashboard in your browser.
   - **Check for Updates / Update Now:** Checks GitHub Releases for newer builds or applies a pending update.
   - **Start with Windows:** Launches AeroDebrief silently in the background (`--background`) when you sign into Windows so scheduled recordings and persistent servers remain ready.
   - **Exit AeroDebrief:** Gracefully flushes any active archive saves and closes both the background daemon and open dashboard tabs.

---

## 3. Enrolling in the Beta Program

Joining the AeroDebrief Closed Beta is **exclusively through the official [AeroDebrief Discord server](https://discord.gg/r4muumhX6)**. Direct enrollment without joining the Discord server first is not supported.

1. **Join the AeroDebrief Discord Server:**
   - Join **[https://discord.gg/r4muumhX6](https://discord.gg/r4muumhX6)**.
2. **Run `/apply-beta` in `#beta-onboarding`:**
   - Go to **`#beta-onboarding`** and run **`/apply-beta`**. This verifies your Discord membership via Discord SSO and unlocks the Closed Beta download and workstation registration flow.
3. **Launch `AeroDebrief.exe` & Link Your Workstation:**
   - Launch `AeroDebrief.exe` and click **`Open Registration Page`** inside the app to link your workstation and submit your request for admin approval.
   - Once approved, you will receive a private **Discord DM** with your validity duration and bug-reporting guide.

### Official Discord Community Channels ([discord.gg/r4muumhX6](https://discord.gg/r4muumhX6))
- **`#releases`** — Official stable release announcements & changelogs
- **`#beta-releases`** — Closed Beta build announcements & changelogs
- **`#beta-onboarding`** — Run `/apply-beta` to join the Closed Beta
- **`#bug-reports`** — Forum for reporting beta bugs & feedback
- **`#feature-requests`** — Suggest new tactical debrief capabilities
- **`#faq`** — Frequently asked questions & quick troubleshooting

---

## 4. Workstation Beta Approval States

Your workstation displays one of the following clear activation states:

| State | Meaning & Next Step |
| :--- | :--- |
| **`Unregistered`** | This workstation has not submitted a Beta enrollment request yet. Join the **[AeroDebrief Discord](https://discord.gg/r4muumhX6)**, run **`/apply-beta`** in **`#beta-onboarding`**, then launch `AeroDebrief.exe` and click **`Open Registration Page`**. |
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

## 6. Post-Install Setup (Local HTTPS Management, Server Browser & Opt-In Local AI)

- **Local HTTPS Certificate Management (`Engine Settings → Health`):** AeroDebrief automatically installs its per-user `AeroDebrief Local Root CA` on first launch so `https://localhost:5001` opens cleanly with zero browser warnings. If you declined the first-launch prompt, you can re-enable trust anytime via **`Trust Certificate`**, or revoke it in 1 click via **`Remove Trust`** (no admin rights; cryptographically restricted via **X.509 Name Constraints** exclusively to `localhost`, `127.0.0.1`, and `::1`).
- **Eagle Dynamics (ED) Server Browser Sign-In:** To browse the live official DCS multiplayer master list in Connect Hub, sign in with your ED account inside the **Server Browser** (supports standard 2FA; credentials remain protected locally on your Windows account). Once signed in, the server list automatically refreshes every **5 minutes** with built-in **rate-limit protection**. *(Direct IP / LAN connections work without signing in.)*
- **Opt-In Local AI (`Engine Settings → Speech AI` & `Tactical AI`):** Both **Whisper Speech AI** (142 MB–1.55 GB models; Vulkan GPU or CPU fallback) and **Tactical Reasoning LLM** (**16 GB system RAM minimum**; `Qwen3 4B` ~2.6 GB, `Qwen3 8B` ~5.2 GB recommended on 8 GB+ GPUs, or `Qwen4 35B` ~37.5 GB on 64 GB RAM rigs) are **disabled by default**, run 100% offline, pause automatically during DCS flight (**Zero-AI Flight Mode**), and support a configurable storage folder with 1-click delete. Systems under 16 GB RAM run deterministic kinematics only (`0 MB` extra).

---

*Applicable Release: v1.0.13 (beta) — Updated 2026-12-08T18:47:21Z*
