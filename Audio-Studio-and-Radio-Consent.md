# Audio Studio & Radio Consent

> **Applicable Release:** `v1.0.5` (`beta`) — Updated `2026-12-02T12:40:13Z`

The **AeroDebrief Audio Studio** gives flight leads, tactical controllers, and debrief instructors studio-grade control over dozens of simultaneous **SimpleRadio Standalone (SRS)** frequencies and multi-crew intercoms.

![AeroDebrief Multi-Channel Audio Studio, Pinned Mix and Step-On Clash Radar](images/audio-studio-and-clash-radar.png)

*Multi-Channel Audio Studio showing the right-hand `PINNED MIX` (`L | C | R` stereo pan, `SOLO`, and `M` mute controls), `Active Comms` / `NETWORKS` directory, live `Spectral Analyzer`, and `Step-On Clash Radar` (`Split L/R`) alongside the synchronized multi-peak DVR waveform.*

---

## 1. Pinned Frequencies & Auto-Pinned Primary Control Channels

- **`PINNED MIX` Dock:** Pin your mission's key tactical frequencies (such as Strike Package Common, Marshall, or AWACS Tactical) or specific aircraft into the right-hand **`PINNED MIX`** panel. Each pinned card shows live speaker callsigns, per-channel volume, **`Mute`**, **`SOLO`**, **`L | C | R`** stereo pan, and collapsible per-aircraft **`CHANNELS (N)`** strips.
- **Automatic Primary Control Channel Pinning:** When opening a live or archived session, AeroDebrief automatically identifies and pins the primary active tactical control channel for each active coalition (**`Blue`** and **`Red`**)—excluding empty spectator-only channels and penalizing emergency Guard noise—so key package comms are front and center immediately without overriding your own changes.
- **Persistent Server Channel Preferences:** Your pinned channels and mute preferences are remembered per server across sessions, alongside a pre-fader **Master Volume (`0%–100%`)** slider in the playback transport bar and optional authentic **`Radio FX`** (PTT mic clicks, squelch tails, and VHF/UHF bandpass filtering).

---

## 2. `Mute All`, `SOLO` & Multi-Crew Intercom (`ICS`)

- **`Mute All` / `Unmute All` Master Pill:** One-click master toggle at the top of the Sidebar to silence every frequency at once (ideal before building a selective listening mix) or restore audible channels cleanly.
- **Non-Destructive `SOLO` (Single & Multi-Channel):**
  - Click **`SOLO`** on one or more frequencies in the **Sidebar**, **`PINNED MIX`**, or **Live Radio Rack (`ON-AIR`)** to isolate only those channels (`SOLOING N · CLEAR`).
  - Clearing `SOLO` (or exiting `POV` mode) losslessly restores your exact pre-solo mute and volume states.
- **Multi-Crew Aircraft & `ICS` (Intercom) Controls:**
  - Multi-seat aircraft (`F-14`, `F-15E`, `F-4E`, `AH-64D`, `OH-58D`, `UH-1H`, `Mi-24P`, etc.) group pilot and backseater/copilot crew (`RIO` / `WSO` / `CPG` / `Co-Pilot`) under a single airframe entry.
  - **Default-Muted `ICS` Privacy & Clarity:** Aircraft intercom (`ICS`) is hidden from the global waveform (`Show ICS` / `Hide ICS` toggle, default OFF) and muted by default during general playback, but automatically reveals and unmutes when you explicitly select that aircraft—complete with per-seat **`Mute`**, per-seat **`L | C | R`** stereo pan, and 1-click **`Split Crew L/R`** stereo separation.

---

## 3. `ACTIVE NOW` vs `HISTORY` Aircraft Roster & `ON-AIR` Radio Rack

- **Time-Synchronized `AIRCRAFT` Roster:**
  - **`ACTIVE NOW`:** Lists aircraft currently airborne or actively transmitting at your current playhead/live time, displaying mission callsigns, airframe silhouettes, and active transmit indicators.
  - **`HISTORY / OTHER TIME`:** Groups sorties from earlier or later phases of a multi-hour mission cleanly out of the way, with instant **`Jump`** actions to seek directly to when that flight was active, plus a separate collapsible **`SPECTATORS`** group for ground controllers (`GCI / ATC`, `AWACS`, `JTAC`).
- **High-Density `ON-AIR` Live Radio Rack:**
  - Priority-sorted live transceiver strips with real-time VU meters, a brief post-transmission hold so you never miss who just keyed the mic, **`SOLO`** buttons, and expandable drawers showing stepped-on speakers and listening receivers.

---

## 4. DVR Waveform Navigation, Clash Radar & Spectral Analyzer

- **Color- & Pattern-Coded Multi-Peak Waveform:**
  - Every frequency has an identical color and color-blind-friendly geometric pattern across the Sidebar, Waveform, and Frequency Graph.
  - Use the full-session **Minimap** (with clamped start/end viewport time badges) to zoom into busy 30-second merges or **`Reset` / `Zoom Fit`** across multi-hour missions.
  - **Right-Click Deconfliction Menu:** Right-click any transmission burst—even when multiple speakers overlap—to switch between overlapping bursts and **`Pin Aircraft (+ ICS)`**, **`Pin Frequency`**, or **`Mute Speaker`**.
- **Stepped-On Comms (`Clash Radar`) & `Auto-Marks`:**
  - Automatically flags simultaneous stepped-on transmissions on the same coalition frequency (`CLASH`), custom bookmarks (`MARK`), and high-activity clusters (`Auto-Marks ▾`), with optional automatic **L/R stereo Clash `Split`** so you can hear both overlapping speakers clearly.
- **Spectral Analyzer & Frequency History Graph:**
  - Inspect live real-time audio FFT spectrums in the **Spectral Analyzer**, or open **`Comms Analytics` -> `Open Frequency Graph`** to audit discrete frequency-change timelines, shared-channel windows, rapid-switch anomalies, and **`NETWORK DOMINANCE`** share across the entire package.

---

## 5. Automatic SRS `AllowRecord` Privacy & Voice Masking

AeroDebrief strictly respects pilot recording privacy in multiplayer communities:

- **Automatic Consent Enforcement:** Whenever an SRS participant disables **`Allow Record`** in their SimpleRadio client settings, AeroDebrief automatically applies real-time non-reversible voice masking (deep pitch-shifting and low-pass filtering) **before** live monitoring playout and **before** writing audio to disk.
- **Preserved Tactical Context (`NO-REC` / `MASKED` Indicators):**
  - You still see **when** and **on which frequency** a transmission occurred—waveform timing and amplitude envelopes remain intact so flight leads can still diagnose stepped-on comms or radio discipline—while speech content remains unintelligible.
  - Masked transmissions and non-consenting participants are clearly badged with **`NO-REC`** / **`MASKED`** indicators across the **Waveform**, **Sidebar Roster**, and **Interactive Activity Log**.

---

*Applicable Release: v1.0.5 (beta) — Updated 2026-12-02T12:40:13Z*
