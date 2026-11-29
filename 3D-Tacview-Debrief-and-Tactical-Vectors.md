# 3D Tacview Debrief & Tactical Vectors

> **Applicable Release:** `v1.0.4` (`beta`) — Updated `2026-11-29T13:01:10Z`

AeroDebrief features a built-in **3D Terrain & Tactical Flight Engine** synchronized frame-by-frame with your multi-channel SRS radio audio, waveform timeline, and dogfight energy telemetry.

---

## 1. Loading Saved Missions & Tactical Overlays

You can open post-flight recordings from **Connect Hub** or directly inside the **Debrief Studio**:

- **Supported Mission Formats:**
  - **`.aerodebrief.zip`** — Unified AeroDebrief archive containing synchronized SRS radio clips, timeline presence metadata, and embedded Tacview flight telemetry.
  - **`.zip.acmi` & `.acmi`** — Standard compressed or text Tacview 2.x flight telemetry recordings (including hybrid archives with companion audio).
- **Portable Folder Import (`Sync Recording Folders`):**
  - Drop shared `.aerodebrief.zip`, `.zip.acmi`, or `.acmi` files into your Archive folder (`%APPDATA%\AeroDebrief\Archive` by default) and click **`Sync Recording Folders`** in Connect Hub. AeroDebrief indexes them into your mission catalog without modifying or moving your original files.
- **Audio ↔ Tacview Offset Alignment:**
  - Merging separate radio and Tacview recordings—or connecting to a server with an anti-cheat Tacview export delay? AeroDebrief detects server export delays automatically and provides live **`±Xs`** offset fine-tuning so missile launches and `"Fox 3"` calls line up to the second.
- **Mission Route & Threat Plan Overlays (`.dtc` / `.cf` / `.miz`):**
  - Load DCS Data Cartridge (`.dtc`), CombatFlite (`.cf`), or DCS Mission (`.miz`) files across all DCS theatres to overlay planned steerpoints, flight routes, bullseyes, and pre-briefed threat rings directly onto the 3D/2D map.

---

## 2. 3D Terrain Presets & Camera Modes

### Terrain & Map Styles
Switch effortlessly between **3D Terrain** (with exaggerated hypsometric mountain relief and sky dome) and **2D Tactical Charts**:
- **`Tacview 3D`** — Deep-navy tactical hypsometric 3D terrain relief optimized for blue/red air combat contrast.
- **`Satellite 3D`** — Photorealistic 3D satellite elevation relief for low-level terrain masking and strike debriefs.
- **`Dark 3D`** — Low-glare night/instrument 3D relief.
- **`Flat Grid` / `2D Tactical Chart`** — Plan-view CombatFlite-style theatre chart for BVR timeline geometry and GCI/AWACS picture review.

### Camera Modes
Select your viewpoint from the viewport toolbar:
- **`Free Orbit`:** Freely pan, tilt, zoom, and orbit anywhere across the theatre (`fit-to-session` automatically frames active units when opening a sortie).
- **`Follow Unit`:** Locks the camera anchor smoothly onto your selected primary aircraft while allowing 360° orbit inspection around the jet.
- **`Cockpit`:** Places the camera inside the selected aircraft's 6-DOF attitude frame (pitch, bank, yaw) so you see the horizon and bandits from the pilot's seat.
- **`Dogfight`:** Automatically keeps **both** your Primary aircraft and your Secondary opponent framed together in 3D space throughout merges, one-circle/two-circle fights, and missile defense—with smart self-lock prevention and nearest-opponent selection.

---

## 3. Tactical Vectors, Altitude Curtains & Threat Domes

Use the **`Vectors`**, **`Alt History`**, and overlay controls in the map toolbar to visualize aircraft energy and sightlines:

- **Aircraft Tactical Vectors (`1` / `2` / `5` min):**
  - **`Heading` Vector:** Projects where the aircraft's nose is pointing over a `1`, `2`, or `5`-minute lookahead scale.
  - **`Velocity` (`Vector Line`):** Projects the aircraft's true 3D flight-path velocity vector (immediately revealing Angle-of-Attack / drift in high-G turns) scaled to `1`, `2`, or `5` minutes.
  - **`Pilot LOS` (Line of Sight):** Renders the pilot's helmet/head look direction when recorded in ACMI telemetry, showing whether the pilot had visual tally inside a merge.
- **90° Body-Frame G-Vector & Wingtip Ribbons:**
  - Displays a perpendicular canopy lift vector (`90°` in the aircraft's body frame) whose length scales with instantaneous G-load, paired with 3D wingtip maneuver ribbons to compare turn-plane alignment during BFM.
- **Altitude History Curtains (`Alt History` `10s–300s`):**
  - Draws translucent coalition-colored (`Blue` / `Red`) 3D vertical curtains from each selected aircraft's flight path down to ground/sea level over a live-adjustable `10s–300s` trailing window—making altitude trades, dives, and crank profiles unmistakable.
- **NATO Ground Meshes, 3D SAM Threat Domes & Live `ON AIR` Rings:**
  - Visualizes ground/naval units with NATO symbology, translucent 3D Surface-to-Air Missile engagement domes, active weapon trajectories, and pulsing 3D **`ON AIR`** rings around any aircraft currently transmitting on SRS.

---

## 4. Primary vs Secondary Target Engagement HUD

Select a **Primary Aircraft** (and click a second unit or opponent to set the **Secondary Target**) to unlock head-to-head tactical telemetry:

- **`Telemetry 1 / Telemetry 2` Engagement HUD:** Side-by-side real-time readout comparing IAS/Mach, Altitude, G-load, AoA, turn rate, slant range, aspect angle, closure rate, and altitude delta between Primary and Secondary units.
- **Specific Mechanical Energy (`Energy Es`) Chart:** Compares altitude + kinetic energy state trends across the engagement so instructors can pinpoint exact energy-bleed or overtake moments.
- **Synchronized Bottom Dock:** Resize or collapse the full-width bottom **`Activity Log & Spectral Analyzer`** dock right below the 3D viewport to step straight to key radio calls or weapon events.

---

## 5. One-Click Bidirectional Desktop Tacview Sync (`Sync Tacview`)

If you also run **Tacview Desktop** on the same Windows PC, click **`Sync Tacview`** in the Debrief Studio toolbar to pair AeroDebrief's audio/radio timeline with your desktop Tacview viewport:

- **Zero Separate Add-On Installer:** `AeroDebrief.exe` remains a **100% single standalone executable**. Whenever Tacview Desktop is detected on your PC, AeroDebrief automatically provisions and enables the lightweight **Tacview Sync Bridge** Lua add-on—no manual script copying or separate add-on installer required.
- **Automatic Launch & Mission Loading:** Clicking **`Sync Tacview`** automatically launches or connects to Tacview Desktop and opens your active `.acmi` / `.zip.acmi` sortie or live telemetry stream.
- **Bidirectional Time, Playback & Target Sync:** Scrubbing the timeline, toggling play/pause, or selecting **Primary** / **Secondary** aircraft in either AeroDebrief or Tacview Desktop immediately synchronizes the other window.

---

*Applicable Release: v1.0.4 (beta) — Updated 2026-11-29T13:01:10Z*
