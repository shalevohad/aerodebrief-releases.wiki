# AeroDebrief Product Roadmap (`v1.1` → `v2.2`)

> **Applicable Release:** `v1.6.0` (`beta`) — Updated `2026-12-23T23:26:40Z`

**Status Legend:** `✅ Shipped` • `🟨 In Progress` • `⬜ Planned`

This roadmap tracks **AeroDebrief** milestones from our current `v1.6.0` Open Beta baseline across a 3-stage simulator-agnostic rollout: Wave 0 (`v1.5.3`–`v1.6.0` Cockpit ADVR, Native ACMI 2.2 Recorder, Telemetry v2, studio rollup & multi-sim architecture foundation), Wave 1 (`v1.6` **Stage 1:** Automated Round-Trip Plan → AI Debrief → Results Sync via `AOMX v1`, `AeroLiveView`, live Discord auto-cards, 3D debrief precision & opt-in read-only local MCP bridge), Wave 2 / Phase 3 (`v1.7` **Stage 2:** Native Squadron Management + Bidirectional Wing Sync + Sandboxed Embeddable Flight-Planner Host → `v2.0 GA` Sustainable Freemium GA, Interactive What-If Ghost Sandbox & Cockpit ADVR Vision AI / helmet-bus audio), and Wave 3 / Phase 4 (`v2.1` **Stage 3:** Drop-in Falcon BMS & Multi-Sim expansion first, followed by `v2.2` Multi-Sim Voice/AI-differentiated `AeroATC / AeroGCI / CATCC`). Follow live development progress in **Discord `#roadmap`** ([Join AeroDebrief Discord](https://discord.gg/r4muumhX6)) and inspect shipped builds in **[GitHub Releases](https://github.com/shalevohad/aerodebrief-releases/releases)**.

---

## Upcoming / In Development (Next Release)

- 🟨 **`v1.7` — Stage 2: Native Squadron Management, Bidirectional Wing Sync & Sandboxed Embeddable Flight-Planner Host (`Plan & Brief`)**
  - **Native Squadron Ops & Bidirectional Wing Sync:** Native Squadron Ops, Dual-View Career & Isolated Per-Squadron Logbooks and Greenie Boards synced bidirectionally with user-authorized external wing systems via deterministic conflict resolution.
  - **Sandboxed Embeddable Flight-Planner Host & Final Pre-BMS Ports:** First-class sandboxed `Plan & Brief` workspace slot hosting partner/next-generation flight planners over a clean-room `AOMX v1` `postMessage` bridge (zero local secret/DB exposure) alongside final simulator-agnostic port extractions ahead of Falcon BMS.
- ⬜ **`v2.0 GA` — Sustainable Freemium GA, Interactive "What-If" Ghost Sandbox, ADVR Vision AI & Code Signing**
  - **Commercial GA & Interactive "What-If" Ghost Sandbox:** Sustainable moat-anchored `Free`/`Pro`/`Squadron-Enterprise` tiers (forever-free core debriefing and Shareable HTML Cards), Azure Trusted Signing, interactive drag-and-test BVR/SAM/bomb Ghost Maneuver Sandbox (live MAR/DLZ/Pk/frag deltas), and local Vision-LLM cockpit frame critique.

---

## Shipped Baseline

- ✅ **`v1.6.0` — Universal 2D & VR Cockpit ADVR, Authentic Avionics & Map Optics, Clean-Room Native ACMI 2.2 Recorder & Unrestricted 3D Camera** ([View `v1.6.0` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.6.0))
  - **Universal Zero-Window 2D & VR Cockpit ADVR (AeroDebrief Digital Video Recorder):** Hardware-accelerated AV1 and peak-constrained VBR H.264 CMAF capture (`2D WGC` + opt-in `OpenXR` VR implicit API layer + Smart Free-Edge Virtual Display placement & zero-hook Mouse Fence), floating/resizable Focus/Quad & Multi-PiP playback deck (up to 6 independent PiPs with per-PiP aircraft selector and zero-thrash `MediaSource` playback), dedicated Always-3D HUD vs Always-Video HMD, 3-Tier selective Offline Pack & federated `stationId` streaming, human-only map red-dot indicators & chronological roster chips, and unified `ADVR` terminology.
  - **Authentic Per-Airframe Symbolic Avionics & Tactical Map Optics:** Fixed F-16C DED `5×24` asterisk pairing, 5 airframe-authentic RWR displays + procedural Web Audio RWR alerts (silent passive search with one-shot New-Guy chirp, continuous Lock/Launch tones), RPM/AB/Center-FF & Total Fuel dials, standalone capability-gated `Switches` (`MASTER ARM`, `LASER`, conditional `JMR`, `LIGHTS`) & `Config` cockpit icons (`GEAR` 3-Green, `HOOK`, `AIRBRAKE`), plus Map TGP Search Footprint FOV, bright RED active laser beam & code, NVG-green IR Pointer (`IR PTR` / dual `L+P`), and dashed Pilot Head-Look Gaze Ray with full Collaborative Debrief sync.
  - **Clean-Room Client Native ACMI 2.2 Telemetry Recorder & Unrestricted 3D Camera:** Low-overhead standalone ACMI 2.2 recorder (`< 0.35 ms/tick`, `< 4 MiB` RAM) with smart 3-signal external Tacview auto-detection (`Auto` / `Native Always` / `External Tacview Only`, `0.000 ms` dormant when Tacview active, `90s` ownship fallback), atomic unified `AeroDebrief-*.zip.acmi` packaging & `SpeedKts` fix, unrestricted `0°..175°` 3D camera elevation with dynamic underground translucent terrain, pitch-black outer space starfield & smooth solar terminator, and hardened 5-tier human-vs-AI pilot classification.

- ✅ **`v1.5.5` — Aerospace Reference Catalog & Kinematics Update (DCS 2.9.34.31370)** ([View `v1.5.5` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.5.5))
  - **Aerospace Reference Catalog & Kinematics Update (DCS 2.9.34.31370):** Refresh factual aerospace reference catalog & missile kinematics parameters.

- ✅ **`v1.5.4` — Pre-Release Weapon Camera, Viewshed LOS SAM Analysis, Events Redesign & Always-On 3D DEM** ([View `v1.5.4` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.5.4))
  - **Pre-Release Weapon Camera, Events Redesign & Studio Polish:** Pre-release weapon camera smoothly follows the launching aircraft and hands off seamlessly at release; full-width Events cards with right-click False Positive review popover; wired `Open SAFE Frag` action, opaque portaled context menus, and KS-19 AAA 3D model fix.
  - **Viewshed-Grounded SAM Analysis, Always-On 3D DEM & Localization Preferences:** Excluded EWR radars from SAM WEZ and grounded SAM intrusion detection in viewshed Line-of-Sight (LOS); locked 3D DEM/DTM terrain relief permanently ON across UI, presets, and Collaborative Debrief sync; added central Language & Debrief Localization settings; and aligned External Wing Sync controls with canonical theme tokens.

- ✅ **`v1.5.3` — Hub App Shell, 3-Tier Viewshed, Radar & Terrain Polish** ([View `v1.5.3` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.5.3))
  - **Hub App Shell, 3-Tier Viewshed, Radar & Terrain Polish:** Desktop Hub overhaul with collapsible rail and smart archive pairing, 3-tier Viewshed combat threat colors with IADS radar-loss suppression, cleaner weapon radar rendering and map-bearing icon alignment, 3D terrain DEM seam fix, and SAFE weapon-separation alert accuracy.

- ✅ **`v1.5.2` — Aerospace Reference Catalog & Kinematics Update (DCS 2.9.33.31054)** ([View `v1.5.2` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.5.2))
  - **Aerospace Reference Catalog & Kinematics Update (DCS 2.9.33.31054):** Refresh factual aerospace reference catalog & missile kinematics parameters.

- ✅ **`v1.5.1` — Carrier LSO Station & 7-Class Hull Calibration, Instant Collab Studio Entry & Total Live Workspace Sync, Fox-2 IR Seeker Heatmap PIP & 3D Sun/Moon/Eclipses/Terrain Shadows** ([View `v1.5.1` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.5.1))
  - **End-to-End Carrier LSO Station, LSODS Console & 7-Class Hull Calibration:** Full carrier approach pass detection, ADMACS Marshal and recovery pattern queue, automated LSO grading & persistent Greenie Board, zero-overlap LSODS workstation console, 4-camera 3D optical rig (`PLAT Centerline`, `LSO Platform`, `Deck Edge`, `Chase`) with TDZ-anchored 7-class carrier hull alignment, SRS carrier frequency soloing, and 2D BRC-Up recovery map.
  - **Instant Collaborative Debrief Studio Entry & Total Live Workspace Sync:** Immediate guest transition into `Debrief Studio` upon room join with 1-click `aerodebrief://join` deep-link support, sparse Map-First `.zip.acmi` aircraft hydration, hardened multi-adapter WebRTC signaling with batched ICE, compact roster capability icons, and 100% live synchronization of tactical maps (`ONC`/TPC charts, elevation, terrain), `Viewshed`, `SAFE`/fuze/Ghost A-G, `IR Seeker`, trails/vectors, camera & 6-DoF cockpit head-look/FOV, PIPs, and analysis drawers while keeping `Labels` personal per pilot.
  - **Fox-2 IR Seeker Thermal Heatmap PIP & Local Thermal Profiles:** Reconstructed Fox-2 infrared seeker-head thermal heatmap PIP and multi-monitor pop-out (`Ironbow` and `White-Hot` palettes), solar/flare/plume heat modeling, and local runtime airframe thermal profiles.
  - **3D Sun/Moon/Stars Sky, DEM Terrain Cast Shadows, Solar & Lunar Eclipses & WMM2025 Geophysics:** Infinite-sky 3D Sun, Moon, and stars with Partial/Total/Annular **Solar & Lunar Eclipses** (corona & Blood Moon), GPU DEM terrain cast shadows, night-only moonlight & vivid feathered globe terminators, altitude-dependent horizon dip & atmospheric refraction, toggleable **Coriolis / Eötvös / WGS-84** ballistics (`OFF` by default), and public-domain NOAA/NCEI **`WMM2025`** magnetic vs. true north reference bearings (for simulation debriefing only — unaffiliated with NOAA/NCEI).
  - **Smooth Contour Persistent Viewshed, Radios Grid UX, Fast Mission Summary & Self-Contained Single-File EXE:** Zoom-invariant smooth contour terrain viewshed with persistent map overlay and default-on DTM relief, collapsed-by-default radio frequency grid with unified recording consent badges, sub-second mission summary computation, true self-contained single-file `AeroDebrief.exe` bundling, and clamped Direct-IP Olympus port inputs.

- ✅ **`v1.5.0` — 3D Bow PLAT & CASE III IFR Carrier Suite, 2D/3D Hex Viewshed, 3D Naval Fleet & Declutter, Geocentric Sun/Moon Globe, IR Solar Reasoning, Scrambled Comms & Fast Telemetry Load** ([View `v1.5.0` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.5.0))
  - **3D Bow PLAT & CASE III IFR Carrier Suite, 2D/3D Hex Viewshed, 3D Naval Fleet, Geocentric Sun/Moon Globe & IR Solar Reasoning:** Added Three.js 3D Bow PLAT camera with CASE III IFR workstation and floating in-map Carrier PIP, sparse 2D/3D hexgrid viewshed with real-time SEAD updates, 3D naval fleet with 2D tactical symbology, zoom-aware smart scaling and task-group declutter, geocentric Sun/Moon globe lighting with dynamic terminators, SunMoon toggle and DCS theater timezones, IR missile solar-seeker reasoning, digital scrambled masked comms, Strata AI auto-bootstrap, and sub-second telemetry load progress.

- ✅ **`v1.4.3` — First-Person 6-DoF Cockpit POV, Dynamic 3D Airframe Surfaces, Tiered Labels & Dual Altitude Curtains, 14-Mode Trails & MGRS/DEM Coordinates, Continuous GPU AI & Verified Storage Migration** ([View `v1.4.3` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.4.3))
  - **First-Person Cockpit POV, Dynamic 3D Airframes, Tiered Tactical Overlays, Continuous GPU AI & Verified Storage Migration:** True first-person 6-DoF cockpit POV with optical FOV zoom & 1:1 proximity, dynamic 3D landing gear/flaps/tailhooks/airbrakes across 23 airframes, 4-tier tactical labels, green ballistic jettison detection & PRI/SEC dual past/future altitude curtains, 14-mode trail coloring & DMS/DDM/DD/MGRS cursor coordinates with live DEM elevation, 60 FPS SAFE overlay pooling, continuous GPU-first Vulkan local AI co-residency, 6-folder SHA-256-verified live-progress storage migration, Windows Media Foundation H.264/CMAF AVTR encoder, in-app legal notices viewer, and native Discord Rich Presence.

- ✅ **`v1.4.2` — 29-Model 3D GLB Air/Ground Library, 3D Terrain Lock & Centered HUD, Physical Sun/Lunar Sky, Live Carrier LSO Workstation, Live DVR Performance & DCSServerBot Discovery** ([View `v1.4.2` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.4.2))
  - **3D Models, Globe Terrain Lock, Astronomical Sky, Live Carrier LSO & Server Discovery:** 29 calibrated `CC-BY-4.0` / `CC0-1.0` `.glb` airframe and ground/SAM models (coalition-tinted & GPU-instanced), spherical Globe & Mercator 3D terrain lock + centered Fighter/Dogfight HUD + velocity bomb orientation + clustered `N× SAFE` domes + `Strata -> llama.cpp -> Deterministic` AI fallback, physical Sun sky/terrain gradient & Jean Meeus Moon phase/size/moonlight engine, 3-panel Live Carrier Radar/3D PLAT/Deck Takeoff Queue LSO workstation + coalesced Live DVR performance, HTTPS DCSServerBot REST server discovery (`Live` badge), and clearer DCS username login guidance.

- ✅ **`v1.4.1` — Tactical 3D & Optics, Context-Aware Multi-Language Tactical AI, SquadronNode System Tray Daemon & DCS Reference Catalog** ([View `v1.4.1` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.4.1))
  - **Tactical 3D, Multi-Language AI & Operations Upgrades:** Terrain-draped seeker footprints, 3D 2-second SAFE frag window, HUD cockpit & smooth dogfight cameras, GBU-12/TGP optics, astronomical Sun/starfield sky, embedded DCS reference catalog (`328` warheads / `172` SAMs / `171` aircraft), context-aware 360-degree threat-aware AI coach with 17-language local translation, persistent Connect Hub preferences, Windows system tray daemon & Linux portal banner for `AeroDebrief.SquadronNode`, and bidirectional GitHub Issues ↔ Discord Forum sync.

- ✅ **`v1.4.0` — Configurable Maps, ONC/TPC Aeronautical Charts, App Data Directory, DCS Reference Catalog, Smooth Playback/Pan/Zoom, Velocity-Aligned 3D Bomb Pitch & Archive Auto-Refresh** ([View `v1.4.0` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.4.0))
  - **Maps, Charts, Storage & Performance Upgrades:** Configurable tile servers with DCS terrain DEM + Mapterhorn fallback, ONC/TPC aeronautical charts (auto Z6–8.5 → Z8.5–11+ handoff & night tint), configurable application data directory + `2 GiB` persistent LRU tile cache, versioned DCS reference catalog with data-patch overrides, pure white PDF export margins, continuous loading overlays, lifted `MapLayerRail`, zero-lag 60+ FPS `SAFE Frag & CBU`, smooth DEM-cached playback/pan/zoom, velocity-aligned 3D bomb pitch, fullscreen-safe DCS `MonitorSetup` auto-heal, and automatic post-flight mission archive auto-refresh.

- ✅ **`v1.3.0` — Phase 2 Complete & End-to-End Runtime Wiring: Zero-Panel SAFE/LASER/CBU, Smooth Collab V2 & AVTR Stage 1 (`GUN_CAM` + MSE), Zero-Bloat `SquadronNode` (`win-x64`/`linux-x64`) & Pluggable `24h` Roster/Greenie** ([View `v1.3.0` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.3.0))
  - **Pre-Phase-3 End-to-End Wiring & Stabilization:** Zero-panel `SAFE/CEP`, universal `LASER` seeker-basket & stretched beam forensics, analytical CBU `HOF` clouds, 13-theater WGS-84 `tmerc` `.miz` projection, `60–144 Hz` Collab V2 `4-Zone Soft PLL` + Set-Union layer federation + 4-surface Swarm/AVTR sync UX, adaptive DCS hooks + Pure-IC `Export.lua` chaining + foreground-gated HOTAS triggers, smooth MSE AVTR + `GUN_CAM` + `[T-30s, T+20s]` ring buffer + Profiler, zero-bloat `win-x64`/`linux-x64` `AeroDebrief.SquadronNode`, and pluggable `24h` Discord/JSON/API roster + floating seats + persistent SQLite Greenie Board.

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

## Phase 2 — `v1.2–v1.5` (Debrief Grading, `SquadronNode`, Cockpit AVTR Stage 1, 3D Precision & Carrier LSO)

*Objective: Deliver Phase 2A visual analysis, automated carrier/airfield/formation grading, and multi-monitor ergonomics (`v1.2`), followed by Phase 2B/2C/2D self-hosted `AeroDebrief.SquadronNode`, native ACMI 2.2 + cockpit sensor & zero-copyleft AVTR Stage 1 federation, open ecosystem bridges, Plan-vs-Actual compliance, 6-DoF Cockpit POV, Fox-2 IR Seeker PIP, Docked Carrier LSO Station, and 3D Astro/Geophysics (`v1.2–v1.5`).*

- ✅ **Phase 2A (`v1.2–v1.5`): Safety Envelopes, LASER/CBU, Viewsheds, IR PIP & Grading**
  - **Zero-Panel `SAFE/CEP`, `LASER` & CBU `HOF`:** On-map `SAFE/CEP` toggle (fuze/HOF/RPM & `PRAC`), universal seeker-basket cones + stretched laser beams, analytical 3D/2D CBU `HOF` clouds, exact 13-theater WGS-84 `tmerc` `.miz` projection, Fox-2 IR Seeker Thermal Heatmap PIP, and AI Weaponeering Critique.
  - **Viewsheds & Automated Graders:** `4/3 Earth` smooth-contour & 3D volumetric DEM Viewsheds, IADS Shadow & RWR Route Exposure Strip, Docked Carrier LSO Station (7 hulls + 4-cam 3D PLAT) + persistent SQLite Greenie Board, Break/Form/AAR Graders, Highlight Reels, `Ctrl+K`/`Ctrl+Z`, and `flight-grading` pop-outs.
- ✅ **Phase 2B (`v1.2–v1.5`): `SquadronNode`, Bridges & Pluggable `24h` Roster**
  - **Zero-Bloat `SquadronNode` (`win-x64` / `linux-x64`) & Automation:** Adaptive ACMI 2.2 hook (`Health=` + PvP fallback), wideband SRS, 24/7 Seeder, `SortieClipAudioScope` public clipping, automated post-sortie pipeline, SkyEye RTT, LotATC 2.9.1 TCP bridge, client HTTPS DCSServerBot discovery, and downloadable DCSServerBot/Fox3 server scripts.
  - **Pluggable `24h` Roster, Floating Seats & Webhooks:** `24h` Discord OAuth2 Ed25519 proof, pluggable roster providers (`Admin Approval`, `Discord OAuth 24h`, `Local JSON`, `External HTTP API`), `90s` floating seat leases (`0` viewer seats), signed webhooks, and `/api/v1` REST API.
- ✅ **Phase 2B (`v1.2–v1.5`): Cockpit Sensors, 6-DoF POV & Smooth Collab Layer Federation**
  - **Universal + Wave-1 & Multicrew Sensors:** Pure-IC `Export.lua` chaining, dual laser codes, DCS 2.9 fuzes/HOF/RPM, WWII/non-MFD sensors, articulated 3D surfaces, foreground-gated HOTAS triggers, and automatic Pilot + WSO/RIO/CPG fusion (`AH-64D`, `F-14`, `F-15E+Mod`, `C-130J`).
  - **Zero-Click Set-Union & 8-Domain Total Sync:** Permanent offline persistence, zero-click Set-Union `cockpit` + `avtr` federation, `60–144 Hz` smooth playback + `4-Zone Soft PLL`, Two-Stage Free-Cam vs. Solo Break-Away, 8-domain live workspace sync (keeping `Labels` personal), and 4-surface Swarm/AVTR sync UX.
- ✅ **Phase 2B (`v1.2–v1.5`): Cockpit AVTR Stage 1 (`MFDs` + `GUN_CAM` & MSE)**
  - **Smart Capture, `GUN_CAM` & Zero-Copyleft Media Foundation H.264:** Atomic `options.lua` backup/restore, `GUN_CAM` boresight (`+5.0s` overrun), unified MP+SP spool, safe Win32 `PrintWindow` + `BitBlt` capture, `10s`-GOP `[T-30s, T+20s]` ring buffer, VTR/HOTAS triggers, and in-process native Windows Media Foundation H.264 CMAF `fMP4` encoding.
  - **Smooth MSE Playback & Profiler:** Continuous single-`MediaSource` sliding `SourceBuffer` + Video Soft-PLL (`±6%`), 4 explicit in-tile states, `AVTR Performance Profiler & Bottleneck Advisor`, 5-min `fMP4` `.zip.acmi` embedding, and P2P Swarm `Prioritize`.
- ✅ **Phase 2B: `Squadron Command Center`, Importers, Plan-vs-Actual & Local MCP**
  - **`My Squadrons`, Desktop Shell & Local MCP:** Multi-squadron switcher, live `SquadronNode` health & floating seat monitor, roster & webhook testing, unified SQLite Greenie Board analytics, native Edge WebView2 desktop shell (zero-RAM-in-flight), 13-tool internal local MCP engine, and Discord Rich Presence.
  - **Importers, Briefings & Campaign Loop:** 1-click `.miz`/`.stm`/`.dtc`/`.kmz`/`.cf`/JSON importers, Fog-of-War & Live Theater Overlays, Step Briefings (PDF), Automated Plan-vs-Actual scoring (`TOT`, ROE, `DMPI CEP`), and Campaign Turn Result `.miz` export.

---

## Phase 3 — `v1.7–v2.0 GA` (Stage 2: Bidirectional Squadron Sync & Embeddable Planner Host → Commercial GA, What-If Sandbox & AVTR HUD/HMD)

*Objective: Enable zero-cliff squadron migration with Native Squadron Management, Bidirectional Wing Sync, and a sandboxed Embeddable Flight-Planner Host (`v1.7`), then launch Sustainable Freemium GA, Interactive What-If Ghost Sandbox, Cockpit AVTR Stage 2 HUD/HMD + OpenXR VR + isolated RWR audio, and code-signed releases (`v2.0 GA`).*

- ⬜ **`v1.7` — Native Squadron Ops, Bidirectional Wing Sync & Dual-View Logbooks**
  - Native Squadron Ops, Career & Isolated Per-Squadron Logbooks & Greenie Boards synced bidirectionally with authorized external wing systems.
- ⬜ **`v1.7` — Sandboxed Embeddable Next-Gen Flight-Planner Host (`Plan & Brief`)**
  - Sandboxed `Plan & Brief` slot hosting partner/next-gen flight planners via live two-way `AOMX v1` bridge (zero local secret/DB exposure).
- ⬜ **`v2.0 GA` — Sustainable Freemium GA, Code Signing & Interactive "What-If" Sandbox**
  - MoR `Free`/`Pro`/`Squadron-Enterprise` (free Shareable HTML Cards), Azure Trusted Signing & interactive BVR/SAM/bomb What-If Ghost Sandbox.
- ⬜ **`v2.0 GA` — Cockpit AVTR Stage 2 — HUD/HMD (2D WGC & VR OpenXR) + Isolated RWR Audio:** Opt-in HUD/JHMCS/IHADSS (2D WGC + OpenXR VR, RWR Opus on HUD view or Cockpit Exclusive, 5-min fMP4 Swarm) + Vision AI.
  - **2D WGC/DXGI Center-ROI & Native VR OpenXR Layer:** Zero-injection 2D/TrackIR HUD/HMD capture with Center-ROI sharpness + official lightweight OpenXR API layer for head-stabilized VR `JHMCS / Scorpion / IHADSS` (backed by zero-FPS Vector HUD/HMD telemetry overlay), reusing Stage 1 opt-in Hot Reload, VTR/HOTAS/`Master Arm` triggers, zero-copyleft hardware CMAF encoding, and 5-minute `fMP4` P2P Swarm.
  - **Isolated Helmet-Bus RWR & Aircraft Warnings Audio + Vision AI:** Exclusively for HUD/HMD (MFDs remain strictly silent), captures only the simulator's native `Headphones` bus (RWR tones, launch warbles, Betty/Master Caution, AIM-9 growl—zero engines, SRS, or Discord) in silence-gated `16–24 kbps` Opus (`~1.5–4 MB`/2h, plus synthetic telemetry fallback); muted in overview and auto-active only when viewing that aircraft's HUD/HMD or in `Cockpit Exclusive` (with personal mixer mute/volume), plus Multicrew HMD fusion & local Vision-LLM (`Bonsai 2.5 27B` `mmproj`) frame critique.

---

## Phase 4 — `v2.1–v2.2` (Stage 3: Drop-In Falcon BMS & Multi-Sim Expansion FIRST → Multi-Sim Voice/AI `AeroATC / AeroGCI / CATCC` SECOND)

*Objective: Harvest AeroDebrief's simulator-agnostic core with a pure drop-in Falcon BMS expansion first (`v2.1`), then deliver a Multi-Sim Voice/AI-differentiated live tactical control suite across DCS and Falcon BMS (`v2.2`).*

- ⬜ **`v2.1` — Falcon BMS Drop-In Adapter & Multi-Sim Expansion (Prioritized First):** Pure clean-room Falcon BMS adapter plugging into AeroDebrief's simulator-agnostic core (ACMI/RTT telemetry, IVC/SRS voice sync, SharedMemory cockpit sensors, MFD AVTR, Korea/Balkans/Israel theaters, `AOMX v1` WDP/Mission Commander planners) — unlocking turnkey runway for future MSFS, X-Plane, and commercial training simulators.
- ⬜ **`v2.2` — Multi-Sim Voice/AI-Differentiated `AeroATC / AeroGCI / CATCC` Control Suite:** Re-scoped around 4 local/AI differentiators—`< 1 s` local **Whisper Co-Controller**, offline **Local AI GCI/ATIS/LSO Partner**, **Unlimited Local Audio + Radar Rewind**, and **Multi-Sim (DCS + BMS)** support—alongside Dual-Mode Radar Scope (`GCI ↔ ATC ↔ CATCC`, `Alt+M`), ATP 1-02.1 GCI & SRS IFF, ATC Strips/Built-In SRS Voice ATIS/PAR/ASDE-X, Carrier CATCC, 11 Safety Alerts, Multi-Controller handoffs/point-outs, Offline `.miz` Voice-Graded Drills, and DCS Olympus Read-Only Feed.

---

## Planned Tier Capability Overview (`Free` / `Pro` / `Squadron-Enterprise`)

Core 2D/3D debriefing, solo multi-server recording, `ACMI-Only` playback, zero-install Shareable HTML Debrief Cards, and joining collaborative rooms as a synced viewer remain **forever free**. Paid tiers are anchored on AeroDebrief's deep local/AI/AVTR/security moats:

| Capability | `Free` (Solo Core) | `Pro` (Individual Pilot) | `Squadron-Enterprise` (Self-Hosted / Air-Gapped) |
| :--- | :--- | :--- | :--- |
| **Local Multi-Server SRS (8× Daemon) + Tacview/ACMI Capture, Merge & `ACMI-Only`** | Unlimited (Forever Free) | Unlimited | Unlimited |
| **Map-Centric 2D/3D Globe Studio, Night/NVG/FLIR Vision, Pop-Outs & Audio Mixer** | Full Solo Core + Consent Vocoder | Full + Pop-Outs + 6-DoF Cockpit/Dogfight Cam + `Ctrl+K` | Full + Squadron Policies |
| **Local Whisper Transcription, FTS5 Search & 17-Language / Hebrew Specialists** | Basic / Solo | Full Multilingual, Hebrew Specialists & Local Translation | Full for Squadron Members |
| **Deterministic Kinematics, Local Tactical AI (`Bonsai 2.5 27B MTP`), Encrypted Doctrine RAG & Live DVR Coach** | Deterministic + Live DVR Coach | Full Local AI + Encrypted Doctrine RAG + Overlays | Full for Squadron Members + Distributed AI |
| **3D/2D `SAFE` Envelopes, Dynamic IADS Terrain Viewsheds & Fox-2 IR Seeker PIP** | 2D Rings + Viewshed | Full 3D Envelopes, Dynamic IADS Shadow, Fox-2 IR Seeker PIP & Local Thermal Profiles | Full + Squadron Safety Metrics |
| **Automated Carrier LSO (7 Hulls + Pattern Flow), Break, Formation, AAR & Strafe Grading** | Personal Pass/Break Summary | Full Docked LSO Station, 4-Cam 3D PLAT, AI Paddles Coach & Personal Currency | Verified Squadron Greenie Board, Live Discord Auto-Cards & Readiness Board |
| **Interactive "What-If" Ghost Maneuver Sandbox (BVR / SAM / Bomb)** | — | Full Interactive Ghost Sandbox (MAR/DLZ/Pk/Frag Deltas + AI Critique) | Full + Shared Collab What-If Walkthroughs |
| **Join Collaborative Debrief Rooms & Zero-Install Shareable HTML Debrief Cards** | Unlimited Viewer (0 Seats) + Shareable HTML Cards | Unlimited + Solo Break-Away + 1-Click 30–60 s Highlight Reels | Unlimited + Squadron Policies & Branding |
| **Host Ad-Hoc P2P Swarm Collab Rooms (8-Domain Total Sync)** | Basic / Trial | Unlimited (`AERO-XXXX` + Granular Permissions + 8-Domain Sync) | Unlimited + Floating Host Seats |
| **Client Cockpit Sensor Recording (`Export.lua` v2) & Multi-Pilot Federation** | Local Single-Seat View | Full Archive Replay, Switchology & Multicrew Federation | Full Squadron-Wide Federation |
| **Cockpit AVTR Stage 1 (`MFDs` + `GUN_CAM`) & Stage 2 (`HUD/HMD` WGC + OpenXR VR + Isolated RWR Audio)** | Local Solo Stage 1 Capture & Replay | Full Multi-Seat AVTR Stage 1 & Stage 2 Federation + P2P Swarm + Vision AI | Full Squadron-Wide AVTR Swarm & 24/7 Seeding |
| **`AeroDebrief.SquadronNode` + Bridges (SkyEye RTT, LotATC 2.9.1, DCSServerBot/Fox3 Scripts, Opt-In Clipping, Discord Auto-Cards)** | Client DCSServerBot Discovery | Client DCSServerBot Discovery | Included (`win-x64`/`linux-x64` + Air-Gapped Bundle + Full Bridges & Auto-Cards) |
| **Zero-Trust Discord User-Proof Roster & Signed Webhooks / REST API** | — | — | Included (No Bot Token Required) |
| **Offline Signed License Bundle (Air-Gapped / LAN Ops)** | — | Offline Grace Window | Strict Offline Squadron Bundle |
| **Verified Career & Isolated Per-Squadron Logbooks (Bomb CEP / Strafe / Cloud Share)** | Local Auto-Logbook + Combat Accuracy | Full Career Analytics, Verified Cloud Share & Webhooks | Career + Isolated Per-Squadron Logbooks, Greenie Board & Currency |
| **Planner-Agnostic Interop (`AOMX v1`: DKS, CombatFlite, DCS-DTC/JAFDTC, `.miz`/`.stm`/`.kmz`, BMS Planners)** | Local Import & Overlay View | Full Bidirectional `AOMX v1`, Step Briefings (PDF), Plan-vs-Actual & OpenKneeboard PNG | Full + Theater Overlays, Campaign Result `.miz` & Squadron Branding |
| **Multi-Sim (`v2.1` Falcon BMS + IVC) & Voice/AI `AeroATC / AeroGCI / CATCC` (`v2.2`)** | Single-Seat `AeroLiveView` Rewind | Full Multi-Sim + Whisper Co-Controller, Local AI GCI/ATIS/LSO Partner & Unlimited Rewind | Multi-Controller Shared Picture, Handoffs/Sectors & Squadron Multi-Sim Training |

---

## Community & Release Links

- **Live Roadmap Updates:** Follow **`#roadmap`** on the [Official AeroDebrief Discord (`https://discord.gg/r4muumhX6`)](https://discord.gg/r4muumhX6)
- **All Shipped Releases & Changelogs:** [Browse GitHub Releases](https://github.com/shalevohad/aerodebrief-releases/releases)
- **Feature Requests & Voting:** Share ideas and upvote upcoming features in Discord **`#feature-requests`**

> *Trademark & Non-Affiliation Notice: AeroDebrief is an independent third-party flight-simulation debriefing tool and is not affiliated with, endorsed by, sponsored by, or approved by Eagle Dynamics SA (DCS World), Benchmark Sims (Falcon BMS), Raia Software Inc. (Tacview), Ciribob (DCS-SRS), Discord Inc., NOAA/NCEI, Microsoft Corporation, Laminar Research, or the authors/owners of Digital Kneeboard Simulator (DKS), CombatFlite, DCS-DTC, JAFDTC, OpenKneeboard, LotATC, SkyEye, MOOSE, DCSServerBot, Fox3, or other referenced third-party tools. All third-party product names, file formats, and trademarks remain the property of their respective owners and are cited strictly for descriptive interoperability and simulation-only reference.*

---

*Applicable Release: v1.6.0 (beta) — Updated 2026-12-23T23:26:40Z*
