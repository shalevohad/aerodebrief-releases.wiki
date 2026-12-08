# Live SRS & Tacview Recording

> **Applicable Release:** `v1.0.13` (`beta`) — Updated `2026-12-08T18:40:30Z`

AeroDebrief captures live **SimpleRadio Standalone (SRS)** voice communications and real-time **Tacview** 3D flight telemetry directly from your workstation—no server-side SRS recording plugin is required.

---

## 1. Connecting via Connect Hub

Open **Connect Hub** in the Web Dashboard to start a live session:

### Browse Online DCS Servers
- The **Server Browser** lists active online DCS servers with player counts, mission titles, DCS version badges, password status (`All` / `Open` / `Locked` filter), and live SRS port reachability.
- **Sortable & Resizable Columns:** Sort by players, ping, or server name, filter by search text, and jump across pages (`50` / `100` / `200` rows per page).
- **Right-Click Context Menu:** Right-click any server row for quick actions:
  - **`Connect`** — Connects both SRS radio audio and live Tacview telemetry (prompts for server/Tacview password if locked).
  - **`Connect Audio-Only`** — Connects immediately to the SRS radio server without requiring a Tacview telemetry password.
  - **`Discover Instances`** — Probes paired multi-instance ports on the same host (for squadrons running multiple DCS/SRS servers on offset ports).
  - **`Schedule`** — Pre-fills a scheduled recording window for that server.
  - **`Copy IP:Port`** / **`Copy Server Name`** — Copies connection details to your clipboard.
- **ED Account Sign-In, 5-Minute Auto-Refresh & Rate-Limit Protection:** Browsing the official Eagle Dynamics master server list requires signing in with your ED account inside the Server Browser (supports standard 2FA verification codes; credentials remain protected locally on your Windows account). Once signed in, Connect Hub automatically refreshes the server list every **5 minutes** with built-in **rate-limit protection** to prevent throttling. *(Direct IP / LAN connections work without signing in.)*

### Direct IP / LAN Connection
- Switch to **Direct IP / LAN** to enter a custom hostname or IP address, **SRS Port** (default `5002`), and **Tacview Real-Time Telemetry Port** (default `42674`).
- Use **Probe / Discover** to verify port reachability before starting capture; unreachable endpoints are reported honestly as `'Unreachable'`.

### Password-Protected Servers & Mid-Session Tacview Connect
- If a server's Tacview stream requires a password, AeroDebrief prompts you before connecting (passwords are used only in memory for that session and are never written to disk) and always offers **`Connect Audio-Only (No Password)`** if you only need radio capture.
- Already recording audio-only? You can attach or re-authenticate the live Tacview telemetry stream mid-session without interrupting radio recording.

---

## 2. Multi-Server Background Recording

- **Up to 8 Concurrent Servers:** AeroDebrief can record up to **8 distinct `(Host, DcsPort, SrsPort)` servers simultaneously** in the background.
- **Browser-Independent Capture:** Closing the browser tab or switching between live servers in the Web Dashboard does **not** stop active recorders—the Windows System Tray Daemon owns every recording stream.
- **Automatic Mission Rollover:** When a confirmed Tacview mission change occurs (new mission title, map theatre, or reference time), AeroDebrief automatically splits and finalizes the completed sortie archive and begins a fresh recording for the new mission.

---

## 3. Live DVR Time-Shift

While a live session is recording, the Debrief Studio operates as a **real-time tactical DVR**:

- **Live `REC` Frontier vs `PLAYHEAD`:** A pulsing red **`REC`** line marks the live incoming edge of the mission, while the cyan **`PLAYHEAD`** shows your current playback position.
- **Rewind Mid-Flight:** Click anywhere earlier on the waveform, drag the minimap, or click an earlier transmission in the **Activity Log** to review an engagement or radio call that just happened—live recording continues uninterrupted in the background, and new waveform peaks keep growing at the `REC` frontier.
- **Top-Bar `Radio FX` & `Settings` Quick Access:** Toggle realistic **`Radio FX`** (PTT clicks, squelch tails, and VHF/UHF bandpass) or open **Engine `Settings`** directly from the Debrief Studio top bar while monitoring or scrubbing a live sortie.
- **Snap Back to Live:** Click the **`RETURN TO LIVE (-Ns)`** pill (or **`Follow Live`**) to jump your playhead back to real-time monitoring.

---

## 4. `Stop & Save` Daemon-Owned Archiving

When your mission concludes, click **`End Session ▾`** in the top bar (or use the recorder card in Connect Hub) to choose how to close the session:

- **`Stop & Save`:**
  - Hands archive finalization directly to the **System Tray Daemon**—even if you close your browser tab while a multi-hour mission is compressing, the daemon finishes packaging your `.aerodebrief.zip` / `.zip.acmi` archive safely in the background.
  - Encodes discrete radio transmissions into compact, high-clarity **Ogg Opus (`24 kbit/s` VBR)** voice clips alongside full timeline metadata, speaker presence history, waveform peaks, and Tacview telemetry—reducing multi-hour archive sizes by ~85% while keeping instant playback.
- **`Disconnect (No Save)`:**
  - Stops the live connection immediately and discards temporary session buffers without creating an archive entry.

---

## 5. Native Desktop Tacview Bidirectional Sync & Live Radio Overlay

![AeroDebrief Live Tacview Sync, Telemetry Controls and Launch Bar](images/radar-display-controls.png)

*Debrief Studio top bar and radar display controls—highlighting `Sync`, `Radio FX`, `Tacview Socket`, and `Launch Tacview (Recording)` alongside right-rail Display settings for seamless pairing with Native Desktop Tacview.*

If you have **Tacview Desktop** installed on the same Windows workstation, AeroDebrief pairs directly with your native Tacview viewport—bringing live SRS radio awareness straight into Tacview's 3D scene without any separate add-on installer:

- **Automatic Installation Detection & Zero External Installer:**
  - AeroDebrief automatically detects whether Tacview Desktop is installed on your PC and enables the **`Sync Tacview`** controls only when a verified installation is present.
  - `AeroDebrief.exe` remains a **100% single standalone executable**—whenever Tacview Desktop is detected, AeroDebrief automatically provisions and enables its lightweight native radio/sync add-on with zero manual script copying.
- **Launch with a Specific Recording or Live Telemetry:**
  - Click **`Sync Tacview`** from an archived debrief to launch (or connect to) native Tacview Desktop and open that exact `.acmi` / `.zip.acmi` recording automatically.
  - During a live DCS session, **`Sync Tacview`** attaches native Tacview straight to your active telemetry stream while keeping playback time locked to AeroDebrief's DVR playhead.
- **Bidirectional Time, Playback & Aircraft Selection Sync:**
  - Scrubbing the timeline, toggling play/pause, or selecting **Primary** / **Secondary** aircraft in either AeroDebrief or native Tacview Desktop immediately synchronizes the other window.
- **Green `ON-AIR <freq> MHz` Aircraft Beacon:**
  - Whenever a pilot transmits on SRS, native Tacview Desktop renders a crisp green **`ON-AIR <freq> MHz`** callout beacon directly above the transmitting aircraft in 3D space so you can identify speakers instantly during busy merges or GCI check-ins.
- **Interactive `AERODEBRIEF RADIO` Pinned Frequencies HUD (`LIVE` / `MUTE`):**
  - A compact military HUD inside native Tacview Desktop lists your pinned SRS frequencies in real time, highlights active transmitters, and lets you click any frequency right inside Tacview to bidirectionally toggle **`LIVE`** / **`MUTE`** in AeroDebrief's Audio Studio.

---

*Applicable Release: v1.0.13 (beta) — Updated 2026-12-08T18:40:30Z*
