# AeroDebrief Product Roadmap (`v1.1` → `v2.2`)

> **Applicable Release:** `v1.5.2` (`beta`) — Updated `2026-12-18T08:47:42Z`

**Status Legend:** `✅ Shipped` • `🟨 In Progress` • `⬜ Planned`

This roadmap tracks **AeroDebrief** milestones from our current `v1.5.2` Open Beta baseline through Phase 2A visual debrief dominance & automated grading, Phase 2B self-hosted `AeroDebrief.SquadronNode`, Cockpit AVTR Stage 1 MFDs & ecosystem bridges, Commercial GA with Cockpit AVTR Stage 2 HUD/HMD + isolated RWR audio & Interactive What-If simulation, Voice-Aware `AeroATC / AeroGCI / CATCC` live control, and Falcon BMS expansion. Follow live development progress in **Discord `#roadmap`** ([Join AeroDebrief Discord](https://discord.gg/r4muumhX6)) and inspect shipped builds in **[GitHub Releases](https://github.com/shalevohad/aerodebrief-releases/releases)**.

---

## Upcoming / In Development (Next Release)

- 🟨 **Real Solar & Lunar Eclipses, Altitude Horizon Dip, Atmospheric Refraction & Stratospheric Sky**
  - **Solar Eclipses (Partial, Total with Corona & Annular Ring of Fire):** Exact 3D observer lunar parallax and real perihelion/perigee apparent sizes enable physical lunar occlusion of the Sun with radial-streamer solar corona and star reveal at totality, photospheric Ring of Fire during annular eclipses, progressive daytime sky/terrain/shadow darkening, and a moving feathered umbra/penumbra shadow spot draped on the 3D Globe.
  - **Lunar Eclipses ("Blood Moon") & Horizon Physics:** Earth shadow-cone geometry drives progressive coppery Blood Moon rendering and proportional night-side moonlight dimming, paired with altitude-driven geometric **Horizon Dip** (earlier sunrise and later sunset at flight altitude), pressure-attenuated **atmospheric refraction**, and **stratospheric sky darkening** at high altitude.
- 🟨 **Optional Rotating-Earth Ballistics (Coriolis / Eötvös / WGS-84) & NOAA/NCEI `WMM2025` Magnetic Variation (`TRUE`/`MAG` & Bullseye)**
  - **Toggleable Coriolis, Eötvös & WGS-84 Ballistics (`OFF` by Default):** Preserves exact DCS World flat-Earth ballistic parity by default, with an independent **Settings → System** toggle enabling WGS-84 ellipsoid gravity, Coriolis deflection, and Eötvös range corrections for live airborne ballistic CEP and Ghost What-If air-to-ground simulations.
  - **Live `WMM2025` Magnetic Variation & `TRUE`/`MAG` Quick-Toggle:** Switch independently between fixed simulator theater magnetic variation and live geomagnetic declination computed from the public-domain NOAA/NCEI **World Magnetic Model (`WMM2025`, Epoch 2025.0–2030.0, for simulation debriefing only — unaffiliated with NOAA/NCEI)** with a live declination preview in Settings and a 1-click **`TRUE`/`MAG`** toolbar toggle updating HUD headings, Cockpit HUD, map labels, cursor coordinates, and draped Bullseye radials.

---

## Shipped Baseline

- ✅ **`v1.5.2` — Aerospace Reference Catalog & Kinematics Update (DCS 2.9.33.31054)** ([View `v1.5.2` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.5.2))
  - **Aerospace Reference Catalog & Kinematics Update (DCS 2.9.33.31054):** Refresh factual aerospace reference catalog & missile kinematics parameters.

- ✅ **`v1.5.1` — Carrier LSO Station & 7-Class Hull Calibration, Instant Collab Studio Entry & Total Live Workspace Sync, Fox-2 IR Seeker Heatmap PIP & 3D Sun/Moon/Eclipses/Terrain Shadows** ([View `v1.5.1` Changelog](https://github.com/shalevohad/aerodebrief-releases/releases/tag/v1.5.1))
  - **End-to-End Carrier LSO Station, LSODS Console & 7-Class Hull Calibration:** Full carrier approach pass detection, ADMACS Marshal and recovery pattern queue, automated LSO grading & persistent Greenie Board, zero-overlap LSODS workstation console, 4-camera 3D optical rig (`PLAT Centerline`, `LSO Platform`, `Deck Edge`, `Chase`) with TDZ-anchored 7-class carrier hull alignment, SRS carrier frequency soloing, and 2D BRC-Up recovery map.
  - **Instant Collaborative Debrief Studio Entry & Total Live Workspace Sync:** Immediate guest transition into `Debrief Studio` upon room join with 1-click `aerodebrief://join` deep-link support, sparse Map-First `.zip.acmi` aircraft hydration, hardened multi-adapter WebRTC signaling with batched ICE, compact roster capability icons, and 100% live synchronization of tactical maps (`ONC`/TPC charts, elevation, terrain), `Viewshed`, `SAFE`/fuze/Ghost A-G, `IR Seeker`, trails/vectors, camera & 6-DoF cockpit head-look/FOV, PIPs, and analysis drawers while keeping `Labels` personal per pilot.
  - **Fox-2 IR Seeker Thermal Heatmap PIP & Local Thermal Profiles:** Reconstructed Fox-2 infrared seeker-head thermal heatmap PIP and multi-monitor pop-out (`Ironbow` and `White-Hot` palettes), solar/flare/plume heat modeling, and local runtime airframe thermal profiles.
  - **3D Sun/Moon/Stars Sky, DEM Terrain Cast Shadows, Eclipses & WMM2025 Geophysics:** Infinite-sky 3D Sun, Moon, and stars with solar/lunar eclipses, GPU DEM terrain cast shadows, night-only moonlight & vivid feathered globe terminators, altitude-dependent horizon dip, toggleable Coriolis/WGS-84 ballistics, and `WMM2025` magnetic vs. true north reference bearings.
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

## Phase 2 — `v1.2–v1.3` (Debrief Grading, `SquadronNode`, Cockpit AVTR Stage 1 & Bridges)

*Objective: Deliver Phase 2A visual analysis, automated carrier/airfield/formation grading, and multi-monitor ergonomics (`v1.2`), followed by Phase 2B self-hosted `AeroDebrief.SquadronNode`, native ACMI 2.2 + cockpit sensor & AVTR MFD federation, open ecosystem bridges, and Plan-vs-Actual compliance (`v1.2–v1.3`).*

- ✅ **Phase 2A (`v1.2–v1.3`): Safety Envelopes, LASER/CBU, Viewsheds & Grading**
  - **Zero-Panel `SAFE/CEP`, `LASER` & CBU `HOF`:** On-map `SAFE/CEP` toggle (fuze/HOF/RPM & `PRAC`), universal seeker-basket cones + stretched laser beams, analytical 3D/2D CBU `HOF` clouds, exact 13-theater WGS-84 `tmerc` `.miz` projection, and AI Weaponeering Critique.
  - **Viewsheds & Automated Graders:** `4/3 Earth` DEM viewsheds, IADS Shadow & RWR Route Exposure Strip, Case I/II/III LSO Grader + PLAT/Deck Cam + persistent SQLite Greenie Board, Break/Form/AAR Graders, Highlight Reels, `Ctrl+K`/`Ctrl+Z`, and `flight-grading` pop-outs.
- ✅ **Phase 2B (`v1.2–v1.3`): `SquadronNode`, Bridges & Pluggable `24h` Roster**
  - **Zero-Bloat `SquadronNode` (`win-x64` / `linux-x64`) & Automation:** Adaptive ACMI 2.2 hook (`Health=` + PvP fallback), wideband SRS, 24/7 Seeder, `SortieClipAudioScope` public clipping, automated post-sortie pipeline, SkyEye RTT, LotATC 2.9.1, and DCSServerBot/Fox3 bridges.
  - **Pluggable `24h` Roster, Floating Seats & Webhooks:** `24h` Discord OAuth2 Ed25519 proof, pluggable roster providers (`Admin Approval`, `Discord OAuth 24h`, `Local JSON`, `External HTTP API`), `90s` floating seat leases (`0` viewer seats), signed webhooks, and `/api/v1` REST API.
- ✅ **Phase 2B (`v1.2–v1.3`): Cockpit Sensors & Smooth Collab Layer Federation**
  - **Universal + Wave-1 & Multicrew Sensors:** Pure-IC `Export.lua` chaining, dual laser codes, DCS 2.9 fuzes/HOF/RPM, WWII/non-MFD sensors, foreground-gated HOTAS triggers, and automatic Pilot + WSO/RIO/CPG fusion (`AH-64D`, `F-14`, `F-15E+Mod`, `C-130J`).
  - **Zero-Click Set-Union & `4-Zone Soft PLL`:** Permanent offline persistence, zero-click Set-Union `cockpit` + `avtr` federation, `60–144 Hz` smooth playback + `4-Zone Soft PLL`, Two-Stage Free-Cam vs. Solo Break-Away, and 4-surface Swarm/AVTR sync progress UX.
- ✅ **Phase 2B (`v1.2–v1.3`): Cockpit AVTR Stage 1 (`MFDs` + `GUN_CAM` & MSE)**
  - **Smart Capture, `GUN_CAM` & Ring Buffer:** Atomic `options.lua` backup/restore, `GUN_CAM` boresight (`+5.0s` overrun) for WWII/early jets/non-MFD helos, unified MP+SP spool, single-pass `PrintWindow` + `BitBlt` fallback, `10s`-GOP `[T-30s, T+20s]` ring buffer, and VTR/HOTAS triggers.
  - **Smooth MSE Playback & Profiler:** Continuous single-`MediaSource` sliding `SourceBuffer` + Video Soft-PLL (`±6%`), 4 explicit in-tile states, `AVTR Performance Profiler & Bottleneck Advisor`, 5-min `fMP4` `.zip.acmi` embedding, and P2P Swarm `Prioritize`.
- ✅ **Phase 2B: `Squadron Command Center`, Importers & Plan-vs-Actual**
  - **`My Squadrons` & Command Center:** Multi-squadron switcher, live `SquadronNode` health & floating seat monitor, roster & webhook testing, and unified SQLite Greenie Board analytics.
  - **Importers, Briefings & Campaign Loop:** 1-click `.miz`/`.stm`/`.dtc`/`.kmz`/JSON importers, Fog-of-War & Live Theater Overlays, Step Briefings (PDF), Automated Plan-vs-Actual scoring (`TOT`, ROE, `DMPI CEP`), and Campaign Turn Result `.miz` export.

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

*Applicable Release: v1.5.2 (beta) — Updated 2026-12-18T08:47:42Z*
