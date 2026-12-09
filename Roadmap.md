# AeroDebrief Product Roadmap (`v1.1` → `v2.2`)

> **Applicable Release:** `v1.1.1` (`beta`) — Updated `2026-12-09T22:52:25Z`

**Status Legend:** `✅ Shipped` • `🟨 In Progress` • `⬜ Planned`

This roadmap tracks **AeroDebrief** milestones from our current `v1.1.0` Open Beta baseline through self-hosted `AeroDebrief.SquadronNode` operations, Commercial GA, and Falcon BMS expansion. Follow live development progress in **Discord `#roadmap`** ([Join AeroDebrief Discord](https://discord.gg/r4muumhX6)) and inspect shipped builds in **[GitHub Releases](https://github.com/shalevohad/aerodebrief-releases/releases)**.

---

## Shipped Baseline

- ✅ **`v1.1.0` — Phase 1 Open Beta: 60-Second Onboarding, Pilot Hub V1, Native Tactical ACMI Enrichment & BFM Kinematics, Heavy-Sortie Hardening & Ad-Hoc P2P Swarm Collab V2.0** ([View `v1.1.0` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.1.0))
  - **60-Second Onboarding, DCS Special Options & Diagnostics:** Auto-detects `Saved Games\DCS*`, SRS, and Tacview; installs native `Mods/tech/AeroDebrief` (`Settings -> Special -> AeroDebrief`) with bidirectional sync; 1-click Discord SSO (`open_beta_pro`), deep links, and `Preflight Health Check` with 1-click remediation.
  - **Pilot Hub V1 & Ad-Hoc P2P Swarm Collab V2.0:** Unified in-app home screen with 1-click `Host Room` / `Join Room`, Host-Authoritative Mini-NTP + Soft PLL sync ("on the ONE"), signed SHA-256 WebRTC P2P Swarm transfer with Mesh Relay fallback, and granular Host room permissions.
  - **Native Tactical ACMI Enrichment, BFM Kinematics & Heavy-Sortie Hardening:** Missile fate classification (`PROXIMITY_KILL`, `DECOYED`, `KINEMATIC_DEFEAT`, `NEAR_MISS`), Spatial Clusters, Gun Bursts, Ejections, AGL lifecycle, Specific Energy (`Es`) & 3-axis G-loads, plus soak-tested 2–3 hour / 40+ pilot / >100 MB performance.
- ✅ **`v1.0.13` — Core 2D/3D Debrief Studio, Multi-Server SRS, Local Whisper, Tactical AI Overlay & DCS Hook** ([View `v1.0.13` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.0.13))
  - Full-bleed **Map-Centric 2D Radar & True 3D Globe** Debrief Studio with Mapterhorn 3D DEM across 13 DCS theaters, 23 lightweight 3D airframe silhouettes, 6 3D weapon silhouettes, 3D SAM threat domes, and independent DCS Aviation overlays.
  - **Multi-Server Background Recording** (up to 8 live DCS/SRS servers simultaneously), **DCS GameGUI Auto-Record Hook**, **Zero-AI Flight Mode**, **Post-Flight Local Tacview Auto-Merge**, **Multi-Channel SRS Radio Mixer & DVR Waveform**, **100% Offline Whisper + Local Tactical AI**, automatic **Local HTTPS Trust**, and **Silent Idle-Aware Auto-Updates**.

---

## Phase 1 — `v1.1` (Open Beta, Onboarding & P2P Swarm Collab V2.0)

*Objective: Eliminate setup friction so any pilot or squadron can move from download to a synchronized, multi-pilot collaborative debrief in under 60 seconds.*

- ✅ **60-Second Onboarding, DCS Special Options & Diagnostics**
  - Guided **60-Second Onboarding Wizard** auto-detecting `Saved Games\DCS*`, SRS, and Tacview installations.
  - Native **`Mods/tech/AeroDebrief`** DCS module exposing **`Settings -> Special -> AeroDebrief`** inside DCS World with 1-click safe Lua hook install and bidirectional sync.
  - 1-click **Discord SSO** (`aerodebrief://auth/...`) automatically issuing signed `open_beta_pro` tokens (no manual beta-key approvals), plus 1-link Squadron Setup (`aerodebrief://squad/...`) and 1-click Collab Room Deep Links (`aerodebrief://join/AERO-XXXX`).
  - Built-in **`Preflight Health Check`** with 1-click **`Fix Automatically`** remediation and **`Export Diagnostics`**.
- ✅ **Pilot Hub V1**
  - Unified in-app home screen surfacing daemon/recorder health, license status, pilot profile, recent local debriefs, and 1-click **`Host Room`** / **`Join Room`** actions.
- ✅ **Heavy-Sortie Stress & Performance Hardening**
  - Soak testing and frame-budget profiling on **2–3 hour sorties, 40+ concurrent pilots, and >100 MB archives** across ACMI indexing, 3D globe rendering, Opus audio decoding, and waveforms.
- ✅ **Ad-Hoc Collab V2.0 (App-to-App P2P Swarm Debrief Rooms)**
  - **Host-Authoritative Room Clock ("on the ONE"):** Mini-NTP offset estimation, `100–150 ms` future start anchor, hardware-paced `AudioContext` master clock with Soft PLL drift correction, and Host-routed **Presenter Baton**.
  - **WebRTC P2P Swarm Archive Transfer:** Zero cloud storage of mission archives or audio. Signed `256–512 KB` SHA-256 chunk manifests, instant local Seeder status, Map-First progressive chunk ordering, and Peer-Assisted Mesh Relay fallback.
  - **Granular Host Room Permissions:** 1-click room presets (**`Briefing Lock`**, **`Interactive`**, **`Open`**), per-pilot capability toggles (`Playback & Timeline`, `Camera & PRI/SEC`, `Laser Pointer`, `Draw & Annotate`, `Solo Break-Away`), plus instant **`Clear All`** and **`Reclaim Control`**.
- ✅ **Native Tactical ACMI Enrichment & BFM Kinematics Engine** *(100% native self-contained architecture — zero external database/Python runtimes)*
  - **Missile Fate & Kinematic Defeat Analysis:** Two-pass closest-approach trajectory analysis classifying weapons into `PROXIMITY_KILL` (≤ 25 m fuse window), `DECOYED` (linked to exact `Chaff` / `Flare` release), `KINEMATIC_DEFEAT` (opening closure, energy bleed, high-G pull, pointing error), and `NEAR_MISS` (3D miss distance in meters)—feeding Events, Scoreboard, and Tactical AI defensive critique.
  - **Simultaneous Destruction `Spatial Clusters`:** Groups co-located removals (`±0.5 s`, `50 m`) to distinguish **Splash Damage**, **Weapon Intercepts** (SAM/CIWS shooting down missiles/HARM/JSOW), and **Mid-Air Collisions** (`> 50 m/s`).
  - **Two-Stage Launcher Attribution & Hygiene Rules:** Matches moving launchers (`±0.2 s`, `100 m`) with **Last-Known State** fallback (`500 m`) for static SAMs and ships, links jettisoned drop-tanks/pylons (`Misc+Container`) to parent aircraft, and prevents unguided bombs/rockets/shells from being misclassified as missile intercepts.
  - **Gun / Cannon `Burst` Aggregation & 3D Cone Intended-Target Tracking:** Aggregates rapid `Projectile+Shell` rounds (`< 1.0 s` gap) into discrete shooter **Gun Bursts** with hit counts and infers intended BFM gun targets within a 3D nose-cone (`±22.5°`, up to `4 km`) for missed bursts.
  - **Pilot Ejection & Parachutist Attribution:** Links spawned `Parachutist` (`Pilot`) objects to their parent aircraft (`±0.5 s`, `500 m`, aircraft removed within `120 s`) for explicit `EJECTION` events and `Destroyed (Ejected)` vs. `Destroyed (KIA)` tracking.
  - **AGL-Aware Lifecycle State Machine:** Fixed-wing vs. rotorcraft AGL/speed state machine separating `Air Start`, `Takeoff`, `Touch-and-Go`, `Landing`, `Destroyed`, and `Clean Despawn` so ramp despawns are never miscounted as combat losses.
  - **BFM Specific Energy (`Es`) & 3-Axis G-Load Kinematics:** Tacview-aligned ISA `Mach`/`CAS`/`AoA`/`AoS`, Specific Energy (`Es = h + v² / 2g`), PE/KE, 3-axis G-loads (`g_vertical`, `g_lateral`, `g_longitudinal`), and turn rate/radius for BFM Telemetry charts and AI energy coaching.
  - **Incremental Bitmask Enrichment:** Per-object enrichment tracking so live DVR indexing processes newly finished weapons and events incrementally without re-scanning already-enriched objects.

---

## Phase 2 — `v1.2` (`AeroDebrief.SquadronNode`, Native ACMI 2.2 Superset & Multi-Pilot Federation)

*Objective: Replace server-side Tacview with native ACMI 2.2 + cockpit sensor federation, and deliver a 1-click self-hosted Squadron operations platform.*

- ⬜ **`AeroDebrief.SquadronNode` (1-Click Self-Hosted DCS Server Platform)**
  - Native **`AeroDebriefServerHook.lua`** emitting **100% Tacview-compatible ACMI 2.2** `.txt.acmi` alongside structured `aerodebrief.events.jsonl` (exact DCS combat/BDA event chains, loadouts, weather/QNH/bullseye, SAM states, and anti-cheat export delay).
  - Integrated **full-server SRS capture** and **24/7 High-Speed P2P Swarm Seeder** so squadrons can debrief days later even when the original flight lead is offline.
  - **Zero-Trust Discord User-Proof Roster:** No Discord Bot Token and no installed bot required—Squadron Admins enter only public `Server ID` + optional `Role IDs`, pilots verify membership directly via Discord OAuth2 (`@me`), with automatic role/revocation sync and instant local **`Kick / Revoke`**.
  - **Event-Driven Push Webhooks & Local REST API:** Plug-and-play Discord channel embeds or `HMAC-SHA256` signed generic JSON webhooks (`sortie.completed`, `collab.room.opened`, `logbook.updated`, etc.) plus a local API-key-secured `/api/v1/...` REST API.
- ⬜ **`AeroDebriefClientHook.lua` & Modular Airframe Sensor Adapters**
  - **Universal Sensors (All DCS Aircraft):** Internal/external fuel (Joker/Bingo), remaining pylons/stores, Chaff/Flare counts & release timestamps, master warnings, and an in-cockpit **Bookmark Hotkey**.
  - **Wave-1 Single-Seat:** `F-16C`, `F/A-18C`, `A-10C II` (TGP/Laser cone & spot/code, Radar scan cone & locks, RWR threats, Link-16/SPI).
  - **Multicrew (Automatic Pilot + Backseat Fusion):** `AH-64D` (Pilot + CPG), `F-14A/B` (Pilot + RIO), and `F-15E` + New Mod / `F-15I` (Pilot + WSO).
  - **Transport:** `C-130J` + Hercules Mod (Nav/Route, Fuel, Ramp/Airdrop events, RWR/CMS).
- ⬜ **Multi-Pilot & Multicrew Cockpit Federation + Append-Only Offline Archives**
  - Independent content-addressed cockpit layers (`layers/cockpit.<unitId>.<seatRole>.<sha256>.jsonl`) persist locally offline and merge incrementally via deterministic Set-Union—feeding directly into 2D/3D sensor overlays and the local Tactical AI Coach.
- ⬜ **`Squadron Command Center`, `.miz`/`.dtc` Plan-vs-Actual & Report Export**
  - In-app **`My Squadrons`** cards and **`Squadron Command Center`** (multi-squadron switcher, live `SquadronNode` health & floating seat monitor, roster & webhook testing).
  - **`.miz` / `.dtc` Plan-vs-Actual** mission comparison (planned routes, TOTs, push times, and target areas vs. actual flight) plus **HTML / PDF Debrief Report Export**.

---

## Phase 3 — `v2.0 GA` (Commercial Launch, Dual-View Logbooks & Code Signing)

*Objective: Launch sustainable Freemium tiers, deep longitudinal pilot/squadron analytics, and trusted Windows code-signed releases.*

- ⬜ **Freemium GA Billing & Azure Trusted Code Signing**
  - Hosted Merchant-of-Record checkout & subscriptions (`Free` / `Pro` / `Squadron`) with an **Early Supporter** perk for Open Beta testers, plus **Azure Trusted Signing** on official Windows MSI/EXE releases (eliminating Windows SmartScreen warnings).
- ⬜ **Dual-View Local-First Logbook & Campaign Leaderboards**
  - **Career Logbook (All Flights):** Local SQLite analytics tracking hours, airframes, weapon accuracy, BVR/BFM trends, and survivability.
  - **Isolated Per-Squadron Logbooks & Leaderboards:** Strictly isolated per squadron so campaign stats never bleed across communities.

---

## Phase 4 — `v2.1`–`v2.2` (Live Ops & Falcon BMS Expansion)

*Objective: Extend the P2P + `SquadronNode` architecture into real-time tactical training and multi-simulator coverage.*

- ⬜ **`v2.1` — Live GCI / Instructor DVR & Live Bookmarks:** Real-time instructor/GCI overwatch with instant DVR time-shift, live bookmarking, and seamless live-to-archive debrief transitions.
- ⬜ **`v2.2` — Falcon BMS Expansion:** Native Falcon BMS support covering ACMI telemetry ingestion, IVC/SRS voice synchronization, and BMS recorder integration.

---

## Planned Tier Capability Overview (`Free` / `Pro` / `Squadron`)

Solo core recording, playback, and joining collaborative debrief rooms as a synced viewer remain **forever free**. Paid tiers unlock personal interactive controls and squadron-wide multi-pilot network effects:

| Capability | `Free` (Solo Core) | `Pro` (Individual Pilot) | `Squadron` (Self-Hosted Fleet) |
| :--- | :--- | :--- | :--- |
| **Local Multi-Server SRS + Tacview/ACMI Capture & Merge** | Unlimited (Forever Free) | Unlimited | Unlimited |
| **Map-Centric 2D/3D Globe Studio & Radio Mixer** | Full Solo Core | Full + Advanced | Full + Advanced |
| **Local Whisper Transcription & Spoken-Word Search** | Basic / Solo | Full Multilingual + Specialists | Full for Squadron Members |
| **Deterministic Kinematics + Local Tactical AI Overlays** | Deterministic Summary | Full Local AI + Overlays | Full for Squadron Members |
| **Join Collaborative Debrief Rooms (Synced Viewer)** | Unlimited (0 Seats Used) | Unlimited + Solo Break-Away & Personal Controls | Unlimited + Squadron Policies |
| **Host Ad-Hoc P2P Swarm Collab Rooms** | Limited / Trial | Unlimited (`AERO-XXXX` + Granular Permissions) | Unlimited + Floating Host Seats |
| **Client Cockpit Sensor Recording & Multi-Pilot Federation** | Local Single-Seat View | Full Multi-Pilot & Multicrew Federation | Full Squadron-Wide Federation |
| **`AeroDebrief.SquadronNode` (DCS Server Hook + 24/7 Seeder)** | — | — | Included (1-Click Installer) |
| **Zero-Trust Discord User-Proof Roster & Signed Webhooks / REST API** | — | — | Included (No Bot Token Required) |
| **Offline Signed License Bundle (Air-Gapped / LAN Ops)** | — | Offline Grace Window | Strict Offline Squadron Bundle |
| **Career & Isolated Per-Squadron Logbook / Leaderboards** | Local Career Logbook | Full Career Analytics + Export | Career + Isolated Per-Squadron Campaigns |
| **`.miz` / `.dtc` Plan-vs-Actual & HTML/PDF Debrief Export** | — | Included | Included (Squadron Branding) |

---

## Community & Release Links

- **Live Roadmap Updates:** Follow **`#roadmap`** on the [Official AeroDebrief Discord (`https://discord.gg/r4muumhX6`)](https://discord.gg/r4muumhX6)
- **All Shipped Releases & Changelogs:** [Browse GitHub Releases](https://github.com/shalevohad/aerodebrief-releases/releases)
- **Feature Requests & Voting:** Share ideas and upvote upcoming features in Discord **`#feature-requests`**

---

*Applicable Release: v1.1.1 (beta) — Updated 2026-12-09T22:52:25Z*
