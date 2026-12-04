# 3D Tacview Debrief & Tactical Vectors

> **Applicable Release:** `v1.0.10` (`beta`) — Updated `2026-12-04T07:32:07Z`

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

## 2. 2D Flat Military Radar Scope & 4-Edge Perimeter Military Compass (Default View)

![AeroDebrief 2D Military Radar Scope and Perimeter Compass](images/radar-scope-2d-overview.png)

By default, Debrief Studio opens in a crisp **2D Flat North-Up Military Radar Scope** engineered for instant AWACS / GCI situational awareness, BVR timeline geometry, and zero-clutter air picture analysis:

- **4-Edge Rectangular Viewport-Perimeter Military Compass Frame:**
  - Wraps all four edges of the tactical viewport in a translucent military radar bezel with corner L-brackets, inward `5°` / `10°` / `30°` bearing ticks, edge-aligned cardinals (`N` / `E` / `S` / `W`) and `030`–`330` numeric labels, keeping the center of the tactical scope completely unobstructed.
  - Features a prominent outward **North (`000°`)** orientation chevron, a fixed top-center lubber notch (**`UP XXX°`**) that updates continuously as you rotate the camera, and coalition-colored Primary/Secondary **3-digit heading bugs & pills** projected cleanly onto the perimeter bezel.
  - Toggleable anytime from the **`Display`** popover or the right-click map context menu (**`Compass Rose`**), with your preference persisted automatically across sessions.
- **C2 Tactical Track Symbology:** Coalition-coded (`Blue`, `Red`, `Neutral`) military track icons with live heading/velocity orientation, active missile tracks, and pulsing **`ON AIR`** radio rings whenever a pilot transmits on SRS.
- **Adjustable `Ghost Tail` (`0–12`) Slider:** Dial discrete trailing track history dots (`0` through `12` steps) to read turn radius, crank geometry, and cold/hot transitions at a glance without cluttering the scope.
- **Time-Based `Lead Vector` (`0–120s`) Slider:** Project each aircraft's predicted future position over a live-adjustable `0–120s` lookahead window to visualize intercept geometry and lead-pursuit tracks.
- **3 Military Label Styles (`Radar Block` / `Tactical Full` / `Minimal`):**
  - **`Radar Block`** *(auto-linked by default in 2D Radar Scope)* — Compact C2/ATC data block displaying callsign, flight level/altitude, and airspeed.
  - **`Tactical Full`** — Expanded combat readout including airframe type, altitude, Mach/IAS, heading, and tactical state.
  - **`Minimal`** — Ultra-clean callsign tags for dense multi-flight engagements.
- **`Label Declutter` Toggle:** Automatic 2D spatial de-confliction prevents overlapping data blocks inside crowded merges while keeping primary and transmitting aircraft prioritized.
- **Persistent Preferences:** Your preferred 2D/3D view mode, compass frame, label style, declutter state, `Ghost Tail` length, `Lead Vector` duration, and map overlays are saved automatically on your workstation across sessions.

---

## 3. 3D DTM Terrain, Independent Elevation Contours, Display Controls & Camera Modes

![AeroDebrief 3D DTM Terrain and Elevation Contours](images/terrain-3d-dtm-contours.png)

Switch seamlessly from the 2D Radar Scope into full **3D DTM Terrain** to evaluate low-level terrain masking, mountain valley approaches, and vertical BFM geometry:

### Theme-Adaptive 3D DTM, Independent Contours & Radar Display Controls

![AeroDebrief Radar Display, DCS Terrain Profile and Scope Controls](images/radar-display-controls.png)

- **Clean Light / Dark DTM Relief (Zero Satellite Clutter):** Hypsometric digital terrain relief adapts automatically to your Windows **Light** or **Dark** theme—delivering clear ridgelines and valley depth without noisy satellite imagery obscuring tracks or labels.
- **Independent `3D DTM Relief` & `Elevation Contours` Toggles:** Enable or disable 3D shaded relief and topographic elevation contour lines independently in either 2D or 3D mode.
- **`DCS World` Terrain Profile & Local Caching:** Theatre-aware elevation rendering with automatic local tile caching keeps panning, orbiting, and zooming fluid throughout long multi-hour sorties.
- **Coalition Visibility Filters (`Blue` / `Red` / `Neutral`):** Toggle individual coalitions on or off in one click to isolate friendly formations, inspect enemy air picture, or run fog-of-war instructor reviews.
- **Right Vertical Control Rail & `Display` Popover:** Compact right-edge control rail opens crisp left-anchored **`Display`** and **`Layers`** popovers—putting `Radar Scope`, `Compass Rose`, `Label Style`, `Label Declutter`, `Ghost Tail`, `Lead Vector`, `3D DTM Relief`, `Elevation Contours`, and `DCS World` Terrain Profile controls within immediate reach without crowding the tactical display.

### Camera Modes & Integrated `Cockpit (F5)`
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
- **Context-Aware Right-Click Menu:** Right-click any track or map location to immediately assign **Primary** / **Secondary** target, measure **BRAA / Slant Range** from that unit, toggle **`Compass Rose`** or label modes, lock **Follow** or **Cockpit (F5)** view, or jump straight to the aircraft's radio channels.

---

## 5. Tactical Vectors, Altitude Curtains, Threat Domes & Engagement HUD

Use the **`Vectors`**, **`Alt History`**, and overlay controls to analyze energy state, sightlines, and weapon engagements:

- **Aircraft Tactical Vectors (`1` / `2` / `5` min):**
  - **`Heading` Vector:** Projects aircraft nose pointing direction over a `1`, `2`, or `5`-minute scale.
  - **`Velocity` (`Vector Line`):** Projects true 3D flight-path velocity (immediately revealing Angle-of-Attack / drift in high-G maneuvers).
  - **`Pilot LOS` (Line of Sight):** Displays the pilot's helmet/head look vector when recorded in ACMI telemetry.
- **90° Body-Frame G-Vector & Wingtip Ribbons:** Displays a perpendicular canopy lift vector (`90°` in the aircraft's body frame) scaled to instantaneous G-load, paired with 3D wingtip maneuver ribbons to compare turn-plane alignment during BFM.
- **Altitude History Curtains (`Alt History` `10s–300s`):** Renders translucent coalition-colored (`Blue` / `Red`) vertical curtains from each aircraft's track down to ground/sea level over a live-adjustable `10s–300s` trailing window.
- **NATO Ground Meshes, 3D SAM Threat Domes & Live `ON AIR` Rings:** Visualizes ground and naval units with NATO symbology, translucent 3D Surface-to-Air Missile engagement domes, active weapon trajectories, and pulsing **`ON AIR`** radio transmit rings.
- **Primary vs Secondary Target Engagement HUD:**
  - **`Telemetry 1 / Telemetry 2` Readout:** Side-by-side real-time comparison of IAS/Mach, Altitude, G-load, AoA, turn rate, slant range, aspect angle, closure rate, and altitude delta.
  - **Specific Mechanical Energy (`Energy Es`) Chart:** Tracks altitude plus kinetic energy trends across the merge to pinpoint exact energy-bleed or overtake moments.
  - **Synchronized Bottom Dock:** Resize or collapse the full-width bottom **`Activity Log & Spectral Analyzer`** dock directly below the viewport to jump straight to key radio calls or weapon events.

---

## 6. Native Desktop Tacview Bidirectional Sync & Live Radio Overlay

Already running **Tacview Desktop** on your Windows PC? Click **`Sync Tacview`** in the Debrief Studio toolbar to pair AeroDebrief's audio timeline with native Tacview Desktop—complete with automatic installation detection, bidirectional aircraft selection, green **`ON-AIR <freq> MHz`** aircraft beacons, and an interactive **`AERODEBRIEF RADIO`** pinned frequencies HUD (`LIVE` / `MUTE`).

See the full illustrated walkthrough in **[Live SRS & Tacview Recording — Native Desktop Tacview Sync & Live Radio Overlay](Live-SRS-and-Tacview-Recording#5-native-desktop-tacview-bidirectional-sync--live-radio-overlay)**.

---

*Applicable Release: v1.0.10 (beta) — Updated 2026-12-04T07:32:07Z*
