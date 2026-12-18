# AeroDebrief User Wiki — Home

> **Applicable Release:** `v1.5.2` (`beta`) — Updated `2026-12-18T14:59:16Z`

Welcome to the official **AeroDebrief** operational documentation for **DCS World** pilots, flight leads, tactical controllers (AWACS / GCI / ATC / JTAC), and squadron instructors.

---

## System Overview from the Pilot & Instructor Perspective

AeroDebrief brings together flight geometry and radio communications into one cohesive desktop-and-browser experience:

![AeroDebrief Connect Hub and Offline Debriefs Archive](images/hub-and-debrief-archive.png)

*Connect Hub running alongside the Local Background Engine (`Ready`) and the local SQLite Debriefs Archive—giving pilots and instructors instant access to live DCS server browsing, Direct IP/LAN connections, Scheduled Tasks, and saved mission debriefs.*

```mermaid
flowchart LR
    DCS["Live DCS Server\n(SRS Radio + Real-Time Tacview)"] --> DAEMON["AeroDebrief System Tray Daemon\n(Background Recorder & Local Archive)"]
    FILES["Saved Mission Files\n(.acmi / .zip.acmi / .aerodebrief.zip)"] --> DAEMON
    DAEMON <--> STUDIO["AeroDebrief Web Dashboard\n(Connect Hub + 3D Tacview + Audio Studio)"]
```

1. **Windows System Tray Daemon (`AeroDebrief.exe`):** Runs quietly beside your Windows clock with **Silent Idle-Aware Auto-Updates** (`Auto-Update When Idle`), **automatic first-launch Local HTTPS Trust** (one-time Windows confirmation for `AeroDebrief Local Root CA`; per-user X.509 Name Constraints restricted to `localhost`/`127.0.0.1`/`::1` with 1-click `Remove Trust` in Settings), **opt-in Local AI** (Whisper Speech AI & Tactical Reasoning LLM, disabled by default with Zero-AI Flight Mode and configurable storage), and a built-in **One-Click GitHub Bug Reporter**. Because all live network capture and file archiving run inside this background daemon, closing or refreshing your browser tab never interrupts an active recording or scheduled squadron mission.
2. **Connect Hub & SQLite Debriefs Archive:** Your mission control center for browsing online DCS servers (ED Server Browser sign-in with 5-minute auto-refresh & rate-limit protection), connecting via Direct IP/LAN, managing up to **8 simultaneous live server recordings**, configuring **Scheduled Recordings**, and opening or syncing saved debrief archives indexed in your local SQLite catalog.
3. **Debrief Studio (2D/3D Military Radar, True 3D Globe, Mapterhorn DEM & Audio Studio):** Your tactical analysis environment combining **True 3D Globe Projection** (seamless zoom from `1 NM` tactical view to orbital Earth with atmospheric sky and far-side horizon culling), a hard **`2D` / `3D` separation** (`2D + Scope` clean default with zero auto-switch on pitch, unified Left-Drag Pan / Right-or-Middle-Drag Orbit & Tilt, `WASD`/`Q/E`/`R/F` camera keys, compact `0°/35°/55°/75°` 3D Tilt presets, altitude-aware 3D target follow/zoom pivot, and click-to-3× North Arrow), **Mapterhorn 3D DEM & 13 `pydcs` theaters**, **4 independent DCS Aviation overlays** (`Airports`, `Heliports`, `Runways`, `Navaids`), **23 lightweight 3D DCS aircraft/helicopter silhouettes** + **6 authentic 3D weapon silhouettes** colored by launcher coalition with `[Launcher]` labels, **3D SAM threat domes** & **borderless DTM-draped 2D SAM footprints** with an in-zone hostile threat veil, **DTM-draped Bullseye** + live **cursor Lat/Lon & Bullseye BRAA HUD** with editable custom Bullseye, a **zero-overlap single-row bottom HUD**, a **4-Edge Perimeter Military Compass Frame**, **2D/3D Tactical BRAA / Slant-Range Ruler**, pure red **`Shift` Laser Pointer** dot & Attention Ping, bidirectional **Native Desktop Tacview Live Radio HUD**, a **Multi-Channel Radio Mixer & DVR Waveform** (with pilots-per-frequency chips, right-click mixer menu, `Solo Comms` speaker allow-list isolation, top-bar `Radio FX` & `Settings`, and Comms Log vertical time rail with page-jump Auto-Scroll), **Local Offline Whisper Speech AI & Live/Archive Subtitles**, **unified opt-out consent redaction** across all views and audio, **Spectral Analyzer**, **Clash Radar**, **Frequency Load / Comms Density Heatmap**, and **Frequency History Graph**.

---

## Complete Guide Index

| Guide | What You Will Learn |
| :--- | :--- |
| **[1. Installation & Beta Program Enrollment](Installation-and-Beta-Program-Enrollment)** | Downloading `AeroDebrief.exe`, verifying SHA-256 checksums, launching the System Tray Daemon, enrolling in the Closed Beta exclusively via Discord (`#beta-onboarding` / `/apply-beta`), understanding workstation approval states, and switching between `Release` and `Beta` channels. |
| **[2. Live SRS & Tacview Recording](Live-SRS-and-Tacview-Recording)** | Discovering online servers in Connect Hub, connecting to password-protected or audio-only sessions, supervising multi-server recordings, rewinding live sorties with DVR time-shift, saving archives cleanly with `Stop & Save`, and pairing **Native Desktop Tacview** with live **`ON-AIR`** beacons and the interactive **`AERODEBRIEF RADIO`** HUD *(visual guide)*. |
| **[3. Scheduled Recordings](Scheduled-Recordings)** | Planning unattended squadron mission captures in the `Scheduled Tasks` tab—creating, viewing, editing, enabling/disabling, and manually stopping scheduled recordings *(visual guide)*. |
| **[4. 3D Tacview Debrief & Tactical Vectors](3D-Tacview-Debrief-and-Tactical-Vectors)** | Mastering **True 3D Globe Projection** & horizon culling, hard **`2D` / `3D`** separation (`2D + Scope` default, `WASD`/`Q/E`/`R/F`, `0°/35°/55°/75°` 3D Tilt presets, altitude-aware 3D follow/zoom pivot, click-to-3× North Arrow), **Mapterhorn 3D DEM & 13 `pydcs` theaters**, **4 independent DCS Aviation overlays**, **23 3D airframe silhouettes** + **6 3D weapon silhouettes** with `[Launcher]` labels, **3D SAM domes** + **borderless DTM-draped 2D SAMs** & in-zone veil, **DTM-draped Bullseye** + cursor Lat/Lon & editable Bullseye HUD, **4-Edge Perimeter Military Compass Frame**, **2D/3D Tactical BRAA / Slant-Range Ruler**, pure red **`Shift` Laser Pointer** dot, `Cockpit (F5)` & `Swap Pri/Sec` (`X`), `Heading`/`Velocity`/`Pilot LOS` vectors, `Altitude History` curtains, and the Primary vs Secondary engagement HUD *(visual guide)*. |
| **[5. Audio Studio & Radio Consent](Audio-Studio-and-Radio-Consent)** | Mastering `PINNED MIX`, automatic primary control channel pinning, pilots-per-frequency chips & right-click mixer menu, `Mute All`, `SOLO` & **`Solo Comms`** speaker allow-list isolation, top-bar `Radio FX` & `Settings`, Comms Log vertical time rail & page-jump Auto-Scroll, `ACTIVE NOW` vs `HISTORY` aircraft rosters, multi-crew intercom (`ICS`), DVR waveform, **Spectral Analyzer**, **Step-On Clash Radar**, **Frequency Load / Comms Density Heatmap**, **Local Offline Whisper Speech AI & Subtitles**, and **unified opt-out consent redaction** (`NO-REC` / `MASKED`) *(visual guide)*. |
| **[6. Auto-Updates & Troubleshooting](Auto-Updates-and-Troubleshooting)** | Understanding **Silent Idle-Aware Auto-Updates** (`Auto-Update When Idle`), manual `Update Now` / `Later` controls, **automatic first-launch Local HTTPS Trust** (X.509 Name Constraints, no admin rights, 1-click `Remove Trust`), the built-in **One-Click GitHub Bug Reporter**, locating logs (`%APPDATA%\AeroDebrief\logs`) and archives (`%APPDATA%\AeroDebrief\Archive`), and resolving common setup questions. |
| **[7. Questions & Answers (Q&A)](Questions-and-Answers)** | Quick answers covering general capabilities, Beta enrollment, multi-user SRS & Tacview connections, 3D replay & voice privacy masking, archive sharing, and support links. |
| **[8. Product Roadmap (`v1.1` → `v2.2`)](Roadmap)** | Shipped `v1.1.0` Open Beta (`v1.1` P2P Swarm Collab) and upcoming milestones through `v1.2` (`SquadronNode`, ACMI 2.2 Superset & Multi-Pilot Cockpit Federation), `v2.0 GA` (Licensing, Logbooks & Code Signing), and `v2.1`–`v2.2` (Live DVR & Falcon BMS). |
| **[9. Terms of Service](Terms-of-Service)** | License grant, Closed Beta & squadron seat rules, acceptable use, third-party asset attributions (`THIRD_PARTY_NOTICES.md`), non-affiliation disclaimer, and simulation-only `"AS IS"` terms. |
| **[10. Privacy Policy](Privacy-Policy)** | Local-first workstation storage (`%APPDATA%\AeroDebrief`), Discord OAuth2 & Bot purpose limitation, DCS-SRS `Allow Record` privacy redaction, and 3-step Discord deauthorization & data deletion rights. |

---

## Quick Links

- **Official Discord Community & Closed Beta Enrollment:** [Join AeroDebrief Discord (`https://discord.gg/r4muumhX6`)](https://discord.gg/r4muumhX6) — Closed Beta access is exclusively via **`#beta-onboarding`** (`/apply-beta`), plus **`#releases`**, **`#beta-releases`**, **`#roadmap`**, **`#bug-reports`**, **`#feature-requests`**, and **`#faq`**
- **Product Roadmap:** [Product Roadmap (`v1.1` → `v2.2`)](Roadmap)
- **Latest Stable Download:** [`AeroDebrief.exe` (Latest Release)](https://github.com/shalevohad/aerodebrief-releases/releases/latest/download/AeroDebrief.exe)
- **Latest Rolling Beta:** [`AeroDebrief.exe` (`beta-latest`)](https://github.com/shalevohad/aerodebrief-releases/releases/download/beta-latest/AeroDebrief.exe)
- **Support Development:** [Buy Me a Coffee](https://buymeacoffee.com/shalevohad)
- **Legal & Privacy:** [Terms of Service](Terms-of-Service) • [Privacy Policy](Privacy-Policy)

---

*Applicable Release: v1.5.2 (beta) — Updated 2026-12-18T14:59:16Z*
