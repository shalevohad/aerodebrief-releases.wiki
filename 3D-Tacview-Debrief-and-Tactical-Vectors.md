# 3D Tacview Debrief & Tactical Vectors

> **Applicable Release:** `v1.0.12` (`beta`) — Updated `2026-12-08T13:20:39Z`

AeroDebrief features a built-in **Military Tactical Radar Scope & 3D DTM Tacview Engine** synchronized frame-by-frame with your multi-channel SRS radio audio, DVR waveform timeline, and dogfight energy telemetry.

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
  - Load DCS Data Cartridge (`.dtc`), CombatFlite (`.cf`), or DCS Mission (`.miz`) files across all DCS theatres to overlay planned steerpoints, flight routes, bullseyes, and pre-briefed threat rings directly onto the 2D/3D battlefield.

---

## 2. Hard `2D` / `3D` Separation, `2D + Scope` Clean Default & Perimeter Military Compass

![AeroDebrief 2D Military Radar Scope and Perimeter Compass](images/radar-scope-2d-overview.png)

By default, Debrief Studio opens in **`2D + Scope`**—a crisp, zero-clutter **2D Flat North-Up Military Radar Scope** engineered for instant AWACS / GCI situational awareness and BVR timeline geometry:

- **Hard `2D` / `3D` Mode Separation (Zero Auto-Switch on Pitch):** Switching between flat `2D` and full `3D` is strictly explicit—panning, zooming, or adjusting camera angles in `2D` never unexpectedly flips you into `3D`, keeping your radar scope rock-solid until you choose `3D`.
- **Click-to-3× North Arrow:** Click the viewport **North Arrow** to snap cleanly back to North-Up (`000°`) and cycle `3×` bearing/orientation reset without fighting the camera.
- **4-Edge Rectangular Viewport-Perimeter Military Compass Frame:**
  - Wraps all four edges of the tactical viewport in a translucent military radar bezel with corner L-brackets, inward `5°` / `10°` / `30°` bearing ticks, edge-aligned cardinals (`N` / `E` / `S` / `W`) and `030`–`330` numeric labels, keeping the center of the tactical scope completely unobstructed.
  - Features a prominent outward **North (`000°`)** orientation chevron, a fixed top-center lubber notch (**`UP XXX°`**) that updates continuously as you rotate the camera, and coalition-colored Primary/Secondary **3-digit heading bugs & pills** projected cleanly onto the perimeter bezel.
  - Toggleable anytime from the **`Display`** popover or the right-click map context menu (**`Compass Rose`**), with your preference persisted automatically across sessions.
- **4 Independent DCS Aviation Overlays (`Airports`, `Heliports`, `Runways`, `Navaids`):**
  - Toggle **`Airports`**, **`Heliports`**, **`Runways`**, and **`Navaids`** independently across **13 `pydcs` DCS theaters** so you can display exact runway headings, FARP/helipad sites, TACAN/VOR/RSBN navaids, or a completely clean radar scope on demand.
- **C2 Tactical Track Symbology:** Coalition-coded (`Blue`, `Red`, `Neutral`) military track icons with live heading/velocity orientation, active missile tracks, and pulsing **`ON AIR`** radio rings whenever a pilot transmits on SRS.
- **Adjustable `Ghost Tail` (`0–12`) Slider:** Dial discrete trailing track history dots (`0` through `12` steps) in 2D Radar Scope to read turn radius, crank geometry, and cold/hot transitions at a glance. *(Aircraft flight-path lines and 3D wingtip ribbons were removed for a clean tactical display; 2D Scope `Ghost Tail` dots and weapon smoke trails are preserved.)*
- **Time-Based `Lead Vector` (`0–120s`) Slider:** Project each aircraft's predicted future position over a live-adjustable `0–120s` lookahead window to visualize intercept geometry and lead-pursuit tracks.
- **3 Military Label Styles (`Radar Block` / `Tactical Full` / `Minimal`):**
  - **`Radar Block`** *(auto-linked by default in 2D Radar Scope)* — Compact C2/ATC data block displaying callsign, flight level/altitude, and airspeed.
  - **`Tactical Full`** — Expanded combat readout including airframe type, altitude, Mach/IAS, heading, and tactical state.
  - **`Minimal`** — Ultra-clean callsign tags for dense multi-flight engagements.
- **`Label Declutter` Toggle:** Automatic 2D spatial de-confliction prevents overlapping data blocks inside crowded merges while keeping primary and transmitting aircraft prioritized.
- **Persistent Preferences:** Your preferred 2D/3D view mode, compass frame, label style, declutter state, `Ghost Tail` length, `Lead Vector` duration, and map overlays are saved automatically on your workstation across sessions.

---

## 3. Mapterhorn 3D DEM, 23 3D Airframe Silhouettes, Unified Camera Controls & Display Rail

![AeroDebrief 3D DTM Terrain and Elevation Contours](images/terrain-3d-dtm-contours.png)

Switch explicitly from `2D` into full **3D DTM Terrain** to evaluate low-level terrain masking, mountain valley approaches, and vertical BFM geometry:

### Mapterhorn 3D DEM, 13 `pydcs` Theaters, 23 3D Silhouettes & Display Controls

![AeroDebrief Radar Display, DCS Terrain Profile and Scope Controls](images/radar-display-controls.png)

- **Mapterhorn 3D DEM, True 3D Globe Projection & 13 `pydcs` Theaters:** High-resolution **Mapterhorn 3D Digital Elevation Model (DEM)** terrain paired with **13 `pydcs` DCS theater datasets**, local tile caching, and **True 3D Globe Projection** (`projection: 'globe'`) with Light/Dark atmospheric sky keeps aircraft, weapons, SAM domes, and labels aligned from `1 NM` tactical zoom all the way out to orbital Earth view—with far-side horizon occlusion culling so units and labels behind the Earth's horizon never bleed through.
- **23 Lightweight 3D DCS Aircraft Silhouettes & 6 Authentic 3D Weapon Silhouettes:** Renders **23 crisp, lightweight 3D airframe silhouettes** (fighters, strikers, trainers, heavy support, helicopters) plus **6 authentic 3D weapon silhouettes** (`aam-long`, `aam-short`, `agm-cruise`, `bomb-guided`, `sam-missile`, `rocket`) on a shared geometry cache. Weapons are colored by their **launcher's coalition**, display `[Launcher]` callsigns on their map labels (using ACMI parent IDs with automatic proximity-at-launch fallback when parent IDs are absent), and retain smoke trails.
- **Clean Light / Dark DTM Relief (Zero Satellite Clutter):** Hypsometric digital terrain relief adapts automatically to your Windows **Light** or **Dark** theme—delivering clear ridgelines and valley depth without noisy satellite imagery obscuring tracks or labels.
- **Independent `3D DTM Relief` & `Elevation Contours` Toggles:** Enable or disable 3D shaded relief and topographic elevation contour lines independently in either 2D or 3D mode.
- **Coalition Visibility Filters (`Blue` / `Red` / `Neutral`):** Toggle individual coalitions on or off in one click to isolate friendly formations, inspect enemy air picture, or run fog-of-war instructor reviews.
- **Right Vertical Control Rail & `Display` Popover:** Compact right-edge control rail opens crisp left-anchored **`Display`** and **`Layers`** popovers—putting `Radar Scope`, `Compass Rose`, `Airports` / `Heliports` / `Runways` / `Navaids`, `Label Style`, `Label Declutter`, `Ghost Tail`, `Lead Vector`, `3D DTM Relief`, `Elevation Contours`, and `DCS World` Terrain Profile controls within immediate reach without crowding the tactical display.

### Unified Camera Controls, 3D Tilt Presets & Keyboard Shortcuts
- **Unified Mouse Controls:** **Left-Drag** pans the map smoothly; **Right-Drag or Middle-Drag** orbits and tilts the camera in 3D; scroll wheel zooms cleanly toward the cursor.
- **Keyboard Navigation & Remapped Tactical Shortcuts:**
  - **`W` / `A` / `S` / `D`** pans horizontally, **`Q` / `E`** rotates heading, and **`R` / `F`** adjusts camera elevation/tilt in 3D.
  - Remapped tactical shortcuts keep camera keys conflict-free: **`Shift+A`** (Audio Command Palette), **`Shift+R`** (Return to Live), and **`Shift+Z`** (Focus Mode).
- **Compact 3D Tilt Presets (`0°` / `35°` / `55°` / `75°`) & Dismissible 3D Controls Hint:** Jump instantly between top-down (`0°`), tactical oblique (`35°` / `55°`), and low-angle horizon (`75°`) perspectives in one click, with a subtle **dismissible 3D controls hint** banner when entering 3D mode.
- **Altitude-Aware 3D Target Follow & Zoom Pivot:** When following or focusing an aircraft in 3D, AeroDebrief sets MapLibre's `centerElevation` to match the aircraft's exact rendered 3D flight altitude so orbiting and zooming pivot directly around the jet in mid-air rather than the ground below—resetting cleanly to `0` when returning to `2D` or `Free` camera.
- **Unified Zero-Overlap Bottom Map HUD:** `Lasso Listen` and pinned audio channel chips sit together in a single non-wrapping bottom-center bar (max `2` inline pinned chips + `+N` overflow and `Audio` (`Shift+A`)), with translucent BiDi (`dir="auto"`) live comms captions above it and lifted bottom-edge alerts so nothing overlaps at `1280×800` whether the right drawer is open or closed.
- **Camera Modes & Integrated `Cockpit (F5)`:**
  - **`Free Orbit`:** Pan, tilt, zoom, and orbit freely across the theatre (`fit-to-session` automatically frames active units when loading a mission).
  - **`Follow Unit` (Locked Primary Orbit):** Anchors the camera smoothly onto your selected **Primary** aircraft while letting you orbit `360°` around the jet.
  - **`Dogfight` (Locked Primary/Pair Orbit) & `Swap Pri/Sec` (`X`):** Keeps **both** your Primary aircraft and Secondary target framed together throughout merges, one-circle/two-circle fights, and missile defense—press **`X`** (or click **`Swap Pri/Sec`**) at any instant to flip Primary and Secondary perspective.
  - **Integrated `Cockpit (F5)`:** Press **`F5`** (or select **`Cockpit`**) to jump straight inside the Primary aircraft's 6-DOF attitude frame (pitch, bank, yaw) to inspect horizon references and bandit sightlines from the pilot's seat.

---

## 4. 2D/3D Tactical BRAA / Slant-Range Ruler, Shift Laser Pointer & Context Menu

![AeroDebrief 2D and 3D Tactical BRAA Slant-Range Ruler](images/tactical-braa-ruler.png)

Measure exact engagement geometry and guide squadron debrief discussions directly inside the 2D or 3D viewport:

- **2D/3D Tactical BRAA & Slant-Range Ruler:**
  - **Magnetic Unit Snap:** Click near any aircraft or ground unit to snap the ruler's start or end anchor magnetically to live moving tracks—or click any point on the map for static bullseye/waypoint measurements.
  - **Live Rubber-Band Preview:** After placing the first anchor, a live measurement beam follows your mouse cursor across the battlefield until you place the second anchor (press **`Escape`** or click **`Clear`** to dismiss cleanly).
  - **3D Slant-Range Right-Triangle & Callout Pill:** In 3D mode, AeroDebrief renders the full horizontal-plus-vertical right triangle between the two altitudes alongside a high-contrast tactical callout showing **`BRG`** (magnetic/true bearing), **`Ground Range`**, **`Slant Range`**, **`ΔALT`** (altitude separation), **`Elevation Angle`**, **`Aspect`**, **`Vc`** (closure velocity), and **`ETA`**.
- **Pure Red `Shift` Laser Pointer Dot & Geo-Anchored Attention Ping:**
  - **Hold `Shift`:** Replaces the standard OS pointer strictly over the tactical map canvas with a pure, glowing **red briefing laser dot** (with zero distracting outer ring or crosshair lines), making it effortless to point out flight paths, SAM envelopes, or crank points during live briefings. Leaving the map canvas or hovering toolbar/HUD controls immediately restores your normal cursor.
  - **`Shift + Left-Click`:** Drops an expanding geo-anchored attention ping directly on the battlefield coordinate for effortless visual callouts—and when clicked on an aircraft, automatically performs smart briefing selection (**Primary** if none is selected, **Secondary** if Primary is already active, or replaces **Secondary** with the newly clicked aircraft while leaving clicks on open terrain, ground units, or already-selected slots as ping-only).
- **Context-Aware Right-Click Menu & Editable Bullseye:** Right-click any track to assign **Primary** / **Secondary** target, measure **BRAA / Slant Range**, toggle **`Compass Rose`** or label modes, lock **Follow** or **Cockpit (F5)** view, or jump to the aircraft's radio channels. Right-click empty map terrain to **`Copy Coordinates`**, **`Set Bullseye Here`**, or **`Reset Bullseye`** (saved per mission; synthesized fallback bullseyes are labelled `BULLS (Est)`), complemented by a live **Cursor Lat/Lon + Bullseye BRAA HUD**.

---

## 5. Tactical Vectors, Altitude Curtains, Threat Domes & Engagement HUD

Use the **`Vectors`**, **`Alt History`**, and overlay controls to analyze energy state, sightlines, and weapon engagements:

- **Aircraft Tactical Vectors (`1` / `2` / `5` min):**
  - **`Heading` Vector:** Projects aircraft nose pointing direction over a `1`, `2`, or `5`-minute scale.
  - **`Velocity` (`Vector Line`):** Projects true 3D flight-path velocity (immediately revealing Angle-of-Attack / drift in high-G maneuvers).
  - **`Pilot LOS` (Line of Sight):** Displays the pilot's helmet/head look vector when recorded in ACMI telemetry.
- **90° Body-Frame G-Vector:** Displays a perpendicular canopy lift vector (`90°` in the aircraft's body frame) scaled to instantaneous G-load to compare turn-plane alignment during BFM.
- **Altitude History Curtains (`Alt History` `10s–300s`):** Renders translucent coalition-colored (`Blue` / `Red`) vertical curtains from each aircraft's track down to ground/sea level over a live-adjustable `10s–300s` trailing window.
- **3D SAM Threat Domes, Borderless DTM-Draped 2D SAMs, In-Zone Veil & DTM-Draped Bullseye:**
  - **2D Mode:** Borderless, ultra-translucent SAM engagement footprints and the Bullseye spiderweb drape directly onto the 3D DTM terrain so rings never clip under mountains.
  - **3D Mode:** Volumetric translucent 3D SAM domes visualize both horizontal range and per-system altitude ceilings (unclassified DCS approximations), while aircraft flying inside a **hostile** SAM envelope receive a subtle threat-tinted veil.
  - **NATO Ground Meshes, 3D Weapons & Live `ON AIR` Rings:** Visualizes ground and naval units with NATO symbology, coalition-colored 3D weapon silhouettes with `[Launcher]` labels and smoke trails, and pulsing **`ON AIR`** radio transmit rings.
- **Primary vs Secondary Target Engagement HUD:**
  - **`Telemetry 1 / Telemetry 2` Readout:** Side-by-side real-time comparison of IAS/Mach, Altitude, G-load, AoA, turn rate, slant range, aspect angle, closure rate, and altitude delta.
  - **Specific Mechanical Energy (`Energy Es`) Chart:** Tracks altitude plus kinetic energy trends across the merge to pinpoint exact energy-bleed or overtake moments.
  - **Synchronized Bottom Dock:** Resize or collapse the full-width bottom **`Activity Log & Spectral Analyzer`** dock directly below the viewport to jump straight to key radio calls or weapon events.

---

## 6. Native Desktop Tacview Bidirectional Sync & Live Radio Overlay

Already running **Tacview Desktop** on your Windows PC? Click **`Sync Tacview`** in the Debrief Studio toolbar to pair AeroDebrief's audio timeline with native Tacview Desktop—complete with automatic installation detection, bidirectional aircraft selection, green **`ON-AIR <freq> MHz`** aircraft beacons, and an interactive **`AERODEBRIEF RADIO`** pinned frequencies HUD (`LIVE` / `MUTE`).

See the full illustrated walkthrough in **[Live SRS & Tacview Recording — Native Desktop Tacview Sync & Live Radio Overlay](Live-SRS-and-Tacview-Recording#5-native-desktop-tacview-bidirectional-sync--live-radio-overlay)**.

---

*Applicable Release: v1.0.12 (beta) — Updated 2026-12-08T13:20:39Z*
