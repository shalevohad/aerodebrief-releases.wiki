# AeroDebrief Product Roadmap (`v1.1` → `v2.2`)

> **Applicable Release:** `v1.2.1` (`beta`) — Updated `2026-12-13 17:03 UTC`

**Status Legend:** `✅ Shipped` • `🟨 In Progress` • `⬜ Planned`

This roadmap tracks **AeroDebrief** milestones from our current `v1.2.1` Open Beta baseline through Phase 2A visual debrief dominance & automated grading, Phase 2B self-hosted `AeroDebrief.SquadronNode`, Cockpit AVTR Stage 1 MFDs & ecosystem bridges, Commercial GA with Cockpit AVTR Stage 2 HUD/HMD + isolated RWR audio & Interactive What-If simulation, Voice-Aware `AeroATC / AeroGCI / CATCC` live control, and Falcon BMS expansion. Follow live development progress in **Discord `#roadmap`** ([Join AeroDebrief Discord](https://discord.gg/r4muumhX6)) and inspect shipped builds in **[GitHub Releases](https://github.com/shalevohad/aerodebrief-releases/releases)**.

---

## Shipped Baseline

- ✅ **`v1.2.1` — Phase 2A & 2B Complete: Safety Envelopes, Viewsheds, LSO/Break/AAR Grading, SquadronNode, Cockpit Sensors & AVTR Stage 1 MFDs, Native Desktop Shell & Built-In MCP** ([View `v1.2.1` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.2.1))
  - **Phase 2A & 2B Full Suite:** 3D/2D Safety Envelopes (`SAFE`), DEM Viewsheds & IADS Shadow, Carrier LSO/Greenie Board & Break/Form/AAR Graders, `AeroDebrief.SquadronNode` + SkyEye RTT/LotATC 2.9.1/DCSServerBot/Fox3 bridges, Single-Seat & Multicrew Cockpit Sensors, Cockpit AVTR Stage 1 MFDs (2D & VR, VTR/HOTAS, 5-min `fMP4` P2P Swarm), Squadron Command Center, 1-click `.miz`/`.stm`/`.dtc`/`.kmz`/JSON importers, Step Briefings & Plan-vs-Actual scoring, plus the native WebView2 desktop shell with multi-monitor pop-outs and built-in local MCP server.

- ✅ **`v1.1.3` — Open Beta + MIDS Link-16, Live DVR AI Coach, ACMI-Only Mode, Auto Post-Flight Logbook (Bomb CEP), Verified Cloud Share & Bonsai 2.5 27B MTP** ([View `v1.1.3` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.1.3))
  - **Post-Phase 1 Upgrades (`v1.1.1`–`v1.1.3`):** Full DCS-SRS MIDS (Link-16 VOC A/B) L-band recording/playback/mixer support, first-class `ACMI-Only` debrief mode (1-click load & drag-and-drop), zero-GPU `Live DVR AI Coach` with compact de-cluttered AI map bubbles, automatic post-flight Pilot Logbook with deep combat accuracy (`Missile Pk %`, `Gun %`, `Bomb CEP`), verified anti-impersonation read-only cloud logbook sharing & Squadron Webhooks, and commit-pinned `Ternary Bonsai 2.5 27B` local reasoning with native MTP speculative decoding.
- ✅ **`v1.1.0` — Phase 1 Open Beta: 60-Second Onboarding, Pilot Hub V1, Native Tactical ACMI Enrichment & BFM Kinematics, Heavy-Sortie Hardening & Ad-Hoc P2P Swarm Collab V2.0** ([View `v1.1.0` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.1.0))
  - **60-Second Onboarding, DCS Special Options & Diagnostics:** Auto-detects `Saved Games\DCS*` (including custom drives), SRS, and Tacview; installs native `Mods/tech/AeroDebrief` (`Settings -> Special -> AeroDebrief`) with bidirectional sync; 1-click Discord SSO (`open_beta_pro`), deep links, and `Preflight Health Check` with transparent auto-remediation.
  - **Pilot Hub V1 & Ad-Hoc P2P Swarm Collab V2.0:** Unified in-app home screen with 1-click `Host Room` / `Join Room`, Host-Authoritative Mini-NTP + Soft PLL sync ("on the ONE"), signed SHA-256 WebRTC P2P Swarm transfer with Mesh Relay fallback, and granular Host room permissions.
  - **Native Tactical ACMI Enrichment, BFM Kinematics & Heavy-Sortie Hardening:** Missile fate classification (`PROXIMITY_KILL`, `DECOYED`, `KINEMATIC_DEFEAT`, `NEAR_MISS`), Spatial Clusters, Gun Bursts, Ejections, AGL lifecycle, Specific Energy (`Es`) & 3-axis G-loads, plus soak-tested 2–3 hour / 40+ pilot / >100 MB performance.
- ✅ **`v1.0.13` — Core 2D/3D Debrief Studio, Multi-Server SRS, Local Whisper, Tactical AI Overlay & DCS Hook** ([View `v1.0.13` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.0.13))
  - Full-bleed **Map-Centric 2D Radar & True 3D Globe** Debrief Studio with Mapterhorn 3D DEM across 13 DCS theaters, 23 lightweight 3D airframe silhouettes, 6 3D weapon silhouettes, 3D SAM threat domes, and independent DCS Aviation overlays.
  - **Multi-Server Background Recording** (up to 8 live DCS/SRS servers simultaneously), **DCS GameGUI Auto-Record Hook**, **Zero-AI Flight Mode**, **Post-Flight Local Tacview Auto-Merge**, **Multi-Channel SRS Radio Mixer & DVR Waveform**, **100% Offline Whisper + Local Tactical AI**, automatic **Local HTTPS Trust**, and **Silent Idle-Aware Auto-Updates**.

---

## Phase 1 — `v1.1` (Open Beta, Onboarding, P2P Swarm Collab V2.0 & Post-Phase 1 Upgrades)

*Objective: Eliminate setup friction so any pilot or squadron can move from download to an `ACMI-Only` or synchronized multi-pilot collaborative debrief in under 60 seconds, with automatic post-flight combat analytics and next-gen local reasoning.*

- ✅ **60-Second Onboarding, DCS Special Options & Diagnostics**
  - **Auto-Discovery:** Guided 60-Second Onboarding Wizard auto-detecting `Saved Games\DCS*` (including custom drives), SRS, and Tacview installations.
  - **DCS Special Options:** Native `Mods/tech/AeroDebrief` module exposing `Settings -> Special -> AeroDebrief` inside DCS World with 1-click safe Lua hook install and bidirectional sync.
  - **1-Click Discord SSO & Deep Links:** Seamless `aerodebrief://auth/...` SSO (`open_beta_pro`), Squadron Setup (`aerodebrief://squad/...`), and Collab Room Deep Links (`aerodebrief://join/AERO-XXXX`).
  - **Preflight Auto-Remediation:** Built-in `Preflight Health Check` with transparent background auto-remediation and `Export Diagnostics`.
- ✅ **Pilot Hub V1**
  - Unified home screen with daemon/license health, multi-profile identity, recent debriefs, and 1-click `Host Room` / `Join Room`.
- ✅ **Heavy-Sortie Performance Hardening**
  - Soak-tested on 2–3 hr sorties, 40+ pilots, and >100 MB archives across ACMI indexing, 3D globe, Opus LRU, and waveforms.
- ✅ **Ad-Hoc Collab V2.0 (P2P Swarm Debrief Rooms)**
  - **Host-Authoritative Clock ("on the ONE"):** Mini-NTP offset estimation, `100–150 ms` future start anchor, `AudioContext` Soft PLL drift correction, and Host-routed **Presenter Baton**.
  - **SHA-256 P2P Swarm Transfer:** Zero cloud archive storage—signed `256–512 KB` SHA-256 chunks, instant local Seeder status, Map-First ordering, and Mesh Relay fallback.
  - **Granular Host Permissions:** Presets (`Briefing Lock`, `Interactive`, `Open`), per-pilot toggles (`Playback`, `Camera`, `Laser`, `Draw`, `Solo Break-Away`), plus `Clear All` and `Reclaim Control`.
- ✅ **Native Tactical ACMI Enrichment & BFM Kinematics** *(100% native self-contained architecture — zero external database/Python runtimes)*
  - **Missile Fate (`DECOYED`/`KINEMATIC_DEFEAT`/`NEAR_MISS`):** Two-pass closest-approach trajectory analysis including `PROXIMITY_KILL` and `Chaff`/`Flare` decoy links.
  - **`Spatial Clusters`:** Groups co-located removals (`±0.5 s`, `50 m`) to separate Splash Damage, Weapon Intercepts, and Mid-Air Collisions.
  - **`Gun Bursts` & `Ejections`:** Dynamic + static Last-Known State SAM/ship attribution, drop-tank linking, 3D-cone `Gun Bursts`, and `EJECTION` vs. `KIA` tracking.
  - **AGL & Specific Energy (`Es`)/3-Axis G:** Fixed-wing/rotorcraft AGL state machine (`Clean Despawn` vs. combat loss), ISA `Mach`/`CAS`/`AoA`/`AoS`/`Es`, 3-axis G-loads, and incremental DVR enrichment.
- ✅ **Post-Phase 1 Upgrades (`v1.1.1`–`v1.1.3`)**
  - **`ACMI-Only` Mode:** 1-click `Load ACMI` & drag-and-drop with clean audio-free Studio UX and zero-comms Tactical AI hardening.
  - **Zero-GPU Live DVR AI Coach:** Human-priority real-time kinematic coaching during `LIVE DVR` plus compact pill/cluster AI map bubbles.
  - **Auto Logbook (Bomb CEP & Combat Accuracy):** Automatic post-flight & delayed Tacview indexing, optional DCS SP `logbook.lua`, `Missile Pk %`, `Gun %`, and median `Bomb CEP`.
  - **MIDS Link-16, Cloud Share & `Bonsai 2.5 27B` MTP:** Full DCS-SRS MIDS (Link-16 VOC A/B) L-band recording/playback/mixer support, anti-impersonation read-only cloud logbook sharing, signed HTTPS Squadron Webhooks, and commit-pinned `Ternary Bonsai 2.5 27B` native MTP speculative decoding.

---

## Phase 2 — `v1.2–v1.3` (Debrief Grading, `SquadronNode`, Cockpit AVTR Stage 1 & Bridges)

*Objective: Deliver Phase 2A visual analysis, automated carrier/airfield/formation grading, and multi-monitor ergonomics (`v1.2`), followed by Phase 2B self-hosted `AeroDebrief.SquadronNode`, native ACMI 2.2 + cockpit sensor & AVTR MFD federation, open ecosystem bridges, and Plan-vs-Actual compliance (`v1.2–v1.3`).*

- ✅ **Phase 2A (`v1.2`): Safety Envelopes, Viewsheds & Grading**
  - **3D/2D Safety Envelopes (`SAFE`):** 35-second `10%`/`1%`/`0.1%`/`Max` fragmentation hazard domes, magenta self-exposure alerts, editable nose/tail Fuze/Airburst/Delay/Dud + `Apply to Ripple`, Arming Check safe-delay recommendation, `PRAC` mode, and AI Weaponeering Critique.
  - **DEM Viewsheds & IADS Shadow:** `4/3 Earth` curvature-corrected ephemeral/pinned viewsheds, `Sync Ingress`, Multi-SAM IADS Composite Shadow, and clickable Route Threat-Exposure Timeline Strip synced with RWR.
  - **Carrier LSO & Greenie Board:** Automated Case I/II/III LSO Grader (`_OK_`..`B`, wire 1–4, bolter/waveoff), Live & Replay LSO PLAT Cam, Top-Down Carrier Deck View (`CVN-71`..`75` / `Forrestal`), Verified Greenie Board, and AI Paddles Coach with synced LSO/pilot SRS audio.
  - **Break/Form/AAR Graders:** Customizable Wing Standards with historical re-grading—Overhead Break Grader (Ideal vs. Actual Ghost Pattern overlay), Formation Geometry & Rejoin Detector cross-checked with Interflight SRS brevity, and AAR contact/fuel-window detection.
  - **Pop-Outs, `Ctrl+K` & Highlight Reels:** Dogfight Cam, FPV Cockpit Ride Cam, Control Zones, detachable multi-monitor windows (PLAT/PAR/Deck/Strips/Call Deck/Telemetry/Mixer), universal `Ctrl+K` + `Ctrl+Z` Undo, Pilot Currency/Readiness Board + Verified Auto-Awards, and 1-click 30–60 s Highlight Reel / Interactive HTML Debrief Card export.
- ✅ **Phase 2B (`v1.2–v1.3`): `SquadronNode` & Bridges**
  - **ACMI 2.2 Hook & 24/7 Seeder:** Native `AeroDebriefServerHook.lua` (100% Tacview-compatible ACMI 2.2 + `aerodebrief.events.jsonl`), full-server SRS capture, 24/7 P2P Swarm Seeder, Zero-Trust Discord User-Proof Roster + instant `Kick / Revoke`, signed Push Webhooks & `/api/v1/...` REST API.
  - **SkyEye RTT & LotATC 2.9.1 Bridge:** Coalition sensor-filtered `Blue Radar` / `Red Radar` / `Full` password feeds with DEM terrain LOS + 40/25 NM ID range for plug-and-play SkyEye AI GCI and fair PvP telemetry, plus a built-in LotATC Client 2.9.1 Bridge sharing drawings and ATIS with `AeroATC`.
  - **DCSServerBot, Fox3 & Opt-In Clipping:** 1-click DCSServerBot extension, Fox3 & custom server integrations, and Public Server Opt-In Recordings allowing visiting pilots and squadrons to clip their own flights + SRS audio.
- ✅ **Phase 2B: Cockpit Sensors & Federation**
  - **Single-Seat (`F-16C`, `F/A-18C`, `A-10C II`):** Universal sensors via `AeroDebriefClientHook.lua` capturing fuel/stores/CM/bookmark hotkey across all DCS aircraft plus TGP/Laser, Radar cones, RWR & Link-16.
  - **Multicrew (`AH-64D`, `F-14`, `F-15E+Mod`, `C-130J`):** Automatic Pilot + Backseat fusion (`AH-64D` CPG, `F-14A/B` RIO, `F-15E` + New Mod / `F-15I` WSO) plus `C-130J` Hercules transport adapters.
  - **Offline Set-Union Federation:** Content-addressed `layers/cockpit.<unitId>.<seatRole>.<sha256>.jsonl` persisting locally offline and merging via Set-Union into 2D/3D sensor overlays and Tactical AI.
- ✅ **Phase 2B: Cockpit AVTR Stage 1 — MFDs (2D & VR, Opt-In Hot-Reload & VTR/HOTAS):** Video-only Pilot & WSO/RIO/CPG MFD/MPD/MPCD/TEDAC capture (10/30 fps VFR + idle FFmpeg AV1/HEVC max-compression, 5-min fMP4 in `.zip.acmi` & full P2P Swarm).
  - **Explicit Opt-In, Mid-Flight Hot Reload & VTR / HOTAS Triggers:** Disabled by default; once enabled in Daemon / Engine Settings, Tray, or DCS Special Options, toggle before or mid-flight via in-cockpit clickable VTR switch, dedicated physical HOTAS bind (for modules with non-clickable 3D VTR switches like `F-16C`/`F-15E`), or optional `Master Arm = ARM`—zero DLL injection and 100% Pure-Scripts IC compliant.
  - **Maximum Multi-Aircraft Compression & 5-Min `fMP4` Swarm:** Captures 2D & VR `MonitorSetup.lua` viewports strictly video-only (0 audio tracks) via WGC/DXGI with adaptive `10 fps ↔ 24–30 fps` True VFR static-frame drop, 0-byte cold/dark skip, idle post-flight `FFmpeg` AV1/HEVC screen-content repack (`~45–200 MB` per 2h seat), crash-resilient 5-minute `fMP4` segments embedded in Tacview-compatible `.zip.acmi`, Multicrew Pilot+WSO/RIO/CPG fusion, and full P2P Swarm distribution with Playhead-Preemptive Priority.
- ✅ **Phase 2B: `Squadron Command Center` & Importers**
  - **`My Squadrons` & Command Center:** Multi-squadron switcher, live `SquadronNode` health & floating seat monitor, roster & webhook testing.
  - **1-Click `.miz`/`.stm`/`.dtc`/`.kmz`/JSON Importers:** Clean 1-click import of `.miz`, `.stm`, `.dtc`, `.kmz`, and third-party mission/kneeboard JSON packages (zero kneeboard form bloat) plus Fog-of-War & Live Theater Overlays.
  - **Step Briefings, Plan-vs-Actual & Campaign `.miz`:** Step-based mission briefings (synced map + whiteboard + PDF), Automated Plan-vs-Actual compliance scoring (TOT delta, altitude/ROE, comm plan, DMPI Bomb CEP), HTML/PDF debrief reports, and Campaign Turn Result `.miz` export with verified BDA losses applied.

---

## Phase 3 — `v2.0 GA` (Commercial GA, Verified Logbooks, What-If Sandbox & AVTR HUD/HMD)

*Objective: Launch sustainable Freemium tiers, deep longitudinal verified analytics, interactive counterfactual simulation, full HUD/HMD Cockpit AVTR video with isolated RWR/warnings audio, and trusted Windows code-signed releases.*

- ⬜ **Freemium GA Billing & Azure Trusted Signing**
  - Merchant-of-Record `Free`/`Pro`/`Squadron` checkout & subscriptions (Early Supporter perk for Open Beta testers) + Azure Trusted Signing on MSI/EXE releases.
- ⬜ **Dual-View Verified Logbooks, Currency & Greenie Boards**
  - **Career Logbook (All Flights):** Local-first SQLite analytics tracking hours, airframes, Missile Pk%, Gun %, Bomb CEP, AAR, BVR/BFM trends, and personal Currency with verified cloud sharing.
  - **Isolated Per-Squadron Logbooks & Greenie Boards:** Strictly isolated per squadron so campaign stats, readiness matrices, and LSO Greenie Boards never bleed across communities.
  - **Verified Readiness & Campaign Leaderboards:** Automated squadron readiness rollups, verified auto-awards, and campaign leaderboards.
- ⬜ **Interactive "What-If" Ghost Maneuver Sandbox**
  - Drag-and-test alternate BVR notch/crank/dive, SAM evasion, or bomb-release ghost profiles computing real-time MAR, DLZ, Pk & fragmentation-clearance deltas with Tactical AI.
- ⬜ **Cockpit AVTR Stage 2 — HUD/HMD (2D & VR OpenXR) + Isolated RWR Audio:** Opt-in HUD & JHMCS/IHADSS capture (2D WGC + OpenXR VR, VTR/HOTAS, RWR/warnings-only Opus auto-active on HUD view or Cockpit Exclusive, 5-min fMP4 Swarm) for Commercial GA + Vision AI.
  - **2D WGC Center-ROI & Native VR OpenXR Layer:** Zero-injection 2D/TrackIR HUD/HMD capture with Center-ROI sharpness + official lightweight OpenXR API layer for head-stabilized VR `JHMCS / Scorpion / IHADSS` (backed by zero-FPS Vector HUD/HMD telemetry overlay), reusing Stage 1 opt-in Hot Reload, VTR/HOTAS/`Master Arm` triggers, `10↔30 fps` VFR + `FFmpeg` AV1/HEVC repack, and 5-minute `fMP4` P2P Swarm.
  - **Isolated Helmet-Bus RWR & Aircraft Warnings Audio + Vision AI:** Exclusively for HUD/HMD (MFDs remain strictly silent), captures only DCS's native `Headphones` bus (RWR tones, launch warbles, Betty/Master Caution, AIM-9 growl—zero engines, SRS, or Discord) in silence-gated `16–24 kbps` Opus (`~1.5–4 MB`/2h, plus synthetic telemetry fallback); muted in overview and auto-active only when viewing that aircraft's HUD/HMD or in `Cockpit Exclusive` (with personal mixer mute/volume), plus Multicrew HMD fusion & local Vision-LLM (`Bonsai 2.5 27B` `mmproj`) frame critique.

---

## Phase 4 — `v2.1–v2.2` (Voice-Aware `AeroATC / AeroGCI / CATCC` Suite & Falcon BMS)

*Objective: Extend the native SRS, Whisper, P2P, and `SquadronNode` architecture into a full voice-aware live tactical control suite and multi-simulator coverage.*

- ⬜ **`v2.1` — Voice-Aware `AeroATC / AeroGCI / CATCC` Control Suite**
  - **Dual-Mode Radar Scope (`GCI ↔ ATC ↔ CATCC`, `Alt+M`) & Pop-Outs:** Native high-framerate scope with independent saved per-mode layouts and detachable multi-monitor panels.
  - **Full GCI Suite (ATP 1-02.1) & Realistic IFF/SRS Transponders:** `3/3.5 NM` Group Clustering + `STACK`, MIL-STD-2525 Declarations, Navy & Multi-Service Labeled `PICTURE` Builder, `COMMIT`/`TARGET`/`JUDY`, Hooked BRAA + `MIN` CPA Diamonds, Call Deck, ROE, Multi-Grid `NAV GRID`, plus Mode 1/2/3A/4 IFF, `IDENT`, `7400–7777`, `CODE`/`DUP`, `Hold Q` Beaconator & Squawk Bank/CSV.
  - **Full ATC, PAR, ASDE-X, Carrier CATCC, Safety Alerts & Multi-Controller:** Wind/Flow Runway-in-Use, FAA JO 7110.65 ATIS + Built-In Native SRS Voice ATIS, Flight Strips (`Auto/DEL/GND/TWR`, pattern legs `INIT..FINL`, ETA sequencing), PAR (`2°–6°`, custom FARP/road strips), ASDE-X (`G`), Night-Mode Aerodrome Charts, SID/STAR/Sectors (`Handoffs Due`), Carrier CATCC Board (BRC Drift, WOD, Fuel-Aware Marshal Stack `P`/`E`/`H` + EAT solver, Deck View, Live LSO PLAT Cam), full Safety Alerts (`CA`/`MCI`/`MSAW`/`MVA`/`RTE`/`RWY`/`CLR`/`GEAR`/`LEAKER`/`WEZ`/`SAM`), and Multi-Controller Teamwork (`Take Control`, `Handoff`, `Point-Out`, Consolidated Positions, Chat).
  - **Voice-Aware Whisper Co-Controller, Unlimited Audio Rewind & Offline Sandbox:** Live `< 1 s` spoken pilot request detection + voice-assisted strip/commit prompts, unlimited live rewind with full multi-channel SRS audio, Offline `.miz` Controller Sandbox (late-activation triggers), Real Voice-Graded Zero-to-Hero Check Rides, Built-In Local AI GCI/ATIS/LSO Partner, and DCS Olympus Read-Only Feed.
- ⬜ **`v2.2` — Falcon BMS Expansion:** Native Falcon BMS support covering ACMI telemetry ingestion, IVC/SRS voice synchronization, and BMS recorder integration.

---

## Planned Tier Capability Overview (`Free` / `Pro` / `Squadron`)

Solo core recording, `ACMI-Only` playback, and joining collaborative debrief rooms as a synced viewer remain **forever free**. Paid tiers unlock personal interactive controls, automated grading, voice-aware live ops, interactive simulation, and squadron-wide multi-pilot network effects:

| Capability | `Free` (Solo Core) | `Pro` (Individual Pilot) | `Squadron` (Self-Hosted Fleet) |
| :--- | :--- | :--- | :--- |
| **Local Multi-Server SRS + Tacview/ACMI Capture, Merge & `ACMI-Only`** | Unlimited (Forever Free) | Unlimited | Unlimited |
| **Map-Centric 2D/3D Globe Studio, Multi-Monitor Pop-Outs & Audio Mixer** | Full Solo Core | Full + Pop-Outs + Dogfight/FPV Cam + `Ctrl+K` | Full + Squadron Policies |
| **Local Whisper Transcription & Spoken-Word Search** | Basic / Solo | Full Multilingual + Specialists | Full for Squadron Members |
| **Deterministic Kinematics, Local Tactical AI (`Bonsai 2.5 27B MTP`) & Live DVR Coach** | Deterministic + Live DVR Coach | Full Local AI + Overlays | Full for Squadron Members + Distributed AI |
| **3D/2D Safety Envelopes (`SAFE`, Fuze/Arming) & Terrain DEM Viewsheds** | 2D Rings + Single-SAM Viewshed | Full 3D Envelopes, IADS Composite Shadow, Exposure Strip & AI Critique | Full + Squadron Safety Metrics |
| **Automated Carrier LSO / Break / Formation / AAR Grading, Greenie Board & Currency** | Personal Pass/Break Summary | LSO PLAT/Deck Cam, AI Paddles Coach, Ghost Pattern & Personal Currency | Verified Squadron Greenie Board, Wing Standards + Re-Grading & Readiness Board |
| **Interactive "What-If" Ghost Maneuver Sandbox (BVR / SAM / Bomb)** | — | Full Interactive Ghost Sandbox (MAR/DLZ/Pk/Frag Deltas) | Full + Shared Collab What-If Walkthroughs |
| **Voice-Aware `AeroATC / AeroGCI / CATCC` Scope & Unlimited Audio Rewind** | Single-Seat Live DVR Viewer | Full Dual-Mode Scope, Whisper Co-Controller, Built-In SRS ATIS, `.miz` Sandbox & Voice Drills | Multi-Controller Shared Picture, Handoffs/Sectors & Built-In Local AI GCI/LSO Partner |
| **Join Collaborative Debrief Rooms (Synced Viewer)** | Unlimited (0 Seats Used) | Unlimited + Solo Break-Away & Personal Controls | Unlimited + Squadron Policies |
| **Host Ad-Hoc P2P Swarm Collab Rooms** | Limited / Trial | Unlimited (`AERO-XXXX` + Granular Permissions) | Unlimited + Floating Host Seats |
| **Client Cockpit Sensor Recording & Multi-Pilot Federation** | Local Single-Seat View | Full Multi-Pilot & Multicrew Federation | Full Squadron-Wide Federation |
| **Cockpit AVTR Video (`MFD/MPD/MPCD/TEDAC` & `HUD/HMD` + Isolated RWR Audio, 2D & VR, VTR/HOTAS, 5-min `fMP4` Swarm)** | Local Solo Capture & Replay | Full Multi-Seat AVTR Federation + P2P Swarm Sync | Full Squadron-Wide AVTR Swarm & 24/7 Seeding |
| **`AeroDebrief.SquadronNode` + Bridges (SkyEye RTT, LotATC 2.9.1, DCSServerBot, Fox3, Opt-In Clipping)** | — | — | Included (1-Click Installer + Full Ecosystem Bridges) |
| **Zero-Trust Discord User-Proof Roster & Signed Webhooks / REST API** | — | — | Included (No Bot Token Required) |
| **Offline Signed License Bundle (Air-Gapped / LAN Ops)** | — | Offline Grace Window | Strict Offline Squadron Bundle |
| **Verified Career & Isolated Per-Squadron Logbooks (Bomb CEP / Cloud Share)** | Local Auto-Logbook + Combat Accuracy | Full Career Analytics, Verified Cloud Share & Webhooks | Career + Isolated Per-Squadron Campaigns, Greenie Board & Currency |
| **1-Click Importers (`.miz`/`.stm`/`.dtc`/`.kmz`/JSON), Step Briefings & Plan-vs-Actual** | Local `.miz`/`.kmz` Overlay View | 1-Click Importers, Step Briefings (PDF), Plan-vs-Actual Scorecard & Reports | Full + Theater Overlays, Campaign Result `.miz` & Squadron Branding |
| **1-Click Tactical Highlight Reels & Interactive HTML Debrief Cards** | Standard Snapshot Export | 1-Click 30–60 s Highlight Reels & Interactive HTML Cards (Subtitles + SRS Audio) | Full + Squadron Branding & Discord Push |

---

## Community & Release Links

- **Live Roadmap Updates:** Follow **`#roadmap`** on the [Official AeroDebrief Discord (`https://discord.gg/r4muumhX6`)](https://discord.gg/r4muumhX6)
- **All Shipped Releases & Changelogs:** [Browse GitHub Releases](https://github.com/shalevohad/aerodebrief-releases/releases)
- **Feature Requests & Voting:** Share ideas and upvote upcoming features in Discord **`#feature-requests`**

---

*Applicable Release: v1.2.1 (beta) — Updated 2026-12-13 17:03 UTC*
