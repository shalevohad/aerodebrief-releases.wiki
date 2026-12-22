# Audio Studio & Radio Consent

> **Applicable Release:** `v1.5.5` (`beta`) — Updated `2026-12-22T06:29:15Z`

The **AeroDebrief Audio Studio** gives flight leads, tactical controllers, and debrief instructors studio-grade control over dozens of simultaneous **SimpleRadio Standalone (SRS)** frequencies and multi-crew intercoms.

![AeroDebrief Multi-Channel Audio Studio, Pinned Mix and Step-On Clash Radar](images/audio-studio-and-clash-radar.png)

*Multi-Channel Audio Studio showing the right-hand `PINNED MIX` (`L | C | R` stereo pan, `SOLO`, and `M` mute controls), `Active Comms` / `NETWORKS` directory, live `Spectral Analyzer`, and `Step-On Clash Radar` (`Split L/R`) alongside the synchronized multi-peak DVR waveform.*

---

## 1. Pinned Frequencies & Auto-Pinned Primary Control Channels

- **`PINNED MIX` Dock:** Pin your mission's key tactical frequencies (such as Strike Package Common, Marshall, or AWACS Tactical) or specific aircraft into the right-hand **`PINNED MIX`** panel. Each pinned card shows live speaker callsigns, per-channel volume, **`Mute`**, **`SOLO`**, **`L | C | R`** stereo pan, and collapsible per-aircraft **`CHANNELS (N)`** strips.
- **Automatic Primary Control Channel Pinning:** When opening a live or archived session, AeroDebrief automatically identifies and pins the primary active tactical control channel for each active coalition (**`Blue`** and **`Red`**)—excluding empty spectator-only channels and penalizing emergency Guard noise—so key package comms are front and center immediately without overriding your own changes.
- **Persistent Server Channel Preferences & Top-Bar Quick Access:** Your pinned channels and mute preferences are remembered per server across sessions, alongside a pre-fader **Master Volume (`0%–100%`)** slider in the playback transport bar and direct **top-bar `Radio FX` & `Settings` access** (toggle authentic PTT mic clicks, squelch tails, and VHF/UHF bandpass filtering or jump straight into Engine Settings without leaving the studio).
- **Pilots-Per-Frequency Chips & Right-Click Mixer Menu:** Each frequency row displays live **pilots-per-frequency chips** so you can see who is tuned to or transmitting on each net at a glance—and **right-click** any frequency or pilot chip for instant mixer actions (`Pin`, `Mute`, `Solo`, stereo pan, or jump to aircraft).

---

## 2. `Mute All`, `SOLO` & Multi-Crew Intercom (`ICS`)

- **`Mute All` / `Unmute All` Master Pill:** One-click master toggle at the top of the Sidebar to silence every frequency at once (ideal before building a selective listening mix) or restore audible channels cleanly.
- **Non-Destructive `SOLO` (Single & Multi-Channel) & `Solo Comms` Speaker Allow-List Isolation:**
  - Click **`SOLO`** on one or more frequencies in the **Sidebar**, **`PINNED MIX`**, or **Live Radio Rack (`ON-AIR`)** to isolate only those channels (`SOLOING N · CLEAR`).
  - Use **`Solo Comms`** speaker allow-list isolation to listen strictly to selected pilots/speakers across frequencies—silencing background chatter while keeping your chosen flight lead or GCI crystal clear.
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
  - **Right-Click Deconfliction Menu:** Right-click any transmission burst—even when multiple speakers overlap—to switch between overlapping bursts, toggle Clash **`Split L/R`** / **`Reset L/R`** stereo separation directly on stepped-on bursts, **`Pin Aircraft (+ ICS)`**, **`Pin Frequency`**, or **`Mute Speaker`**.
- **Stepped-On Comms (`Clash Radar`), `Auto-Marks` & Non-Blocking Bookmarks:**
  - Automatically flags simultaneous stepped-on transmissions on the same coalition frequency (`CLASH`), custom bookmarks (`MARK` via a non-blocking inline composer), and high-activity clusters (`Auto-Marks ▾`), with one-click **L/R stereo Clash `Split L/R`** available across the Waveform right-click menu, `Auto-Marks ▾` clash rows, and the **`Clashes`** popover so you can isolate overlapping speakers cleanly.
- **Comms Log Vertical Time Rail & Page-Jump Auto-Scroll:** The synchronized Comms / Activity Log features a **vertical time rail** anchored to the current playhead and smooth **page-jump Auto-Scroll**—advancing cleanly by page as playback progresses without jarring micro-jitter, and pausing automatically whenever you scroll manually to inspect earlier calls.
- **Spectral Analyzer, Frequency Load / Comms Density Heatmap & Frequency History Graph:**
  - Inspect live real-time audio FFT spectrums in the **Spectral Analyzer**, or open **`Comms Analytics`** to review the **Frequency Load / Comms Density Heatmap** (time-bucketed duty cycle, peak concurrent speakers, step-on clash badges, `Peak Choke` jump pill, and click-to-jump directly to `Timeline & Map`) alongside **`Open Frequency Graph`** for discrete frequency-change timelines, shared-channel windows, rapid-switch anomalies, and **`NETWORK DOMINANCE`** share across the entire package.

---

## 5. Local Offline Whisper Speech AI & Live/Archive Subtitles

AeroDebrief includes optional 100% local, offline speech-to-text intelligence—no cloud APIs or external subscriptions required:

- **Local Vulkan GPU / CPU Engine & Quick Toggles:** Enable or disable Speech AI anytime from the **Windows System Tray (`✓` checkmark)** or **Engine Settings** (`Base`, recommended `Small`, **`Large-v3 (1.03 GB)`**, or **`Large-v3-Turbo`**—all stored locally under `%APPDATA%\AeroDebrief\models\whisper`).
- **Mission Languages:** In **Engine Settings → `Speech AI`**, choose which languages your missions use (for example **English** only, or **Hebrew + English**). Speech AI then only considers those languages, so short or noisy radio calls are no longer misidentified as an unrelated language.
- **Language Specialists:** Optionally download dedicated specialist models—a **Hebrew** model (ivrit.ai `Large-v3-Turbo`, ~1.6 GB) and an **English-only** model (`Medium.en`, ~540 MB). Each transmission is automatically routed to the matching specialist when installed, falling back to your general multilingual model otherwise.
- **Aviation Context & Custom Vocabulary:** Speech AI is primed with aviation brevity, Hebrew aviation terms (when Hebrew is enabled), the callsigns in your current session, and any **Custom Vocabulary** you add (squadron callsigns, airfield names, etc.) for more accurate transcripts. A built-in safeguard discards output that merely repeats this context during silence or static.
- **Accurate Source-Language Transcripts & Optional Audio Translation:** Non-English radio calls (for example Hebrew) are shown as **accurate transcripts in the language that was actually spoken** by default. If you want an English rendering anyway, enable **`Audio Translation to English (Experimental)`** in **Engine Settings → `Speech AI`** (off by default; translation models are only downloaded when you turn it on). More accurate text-based English translation is planned together with the upcoming built-in local reasoning model.
- **Inline Activity Log & Spoken-Word Search:** Transcribed radio calls appear inline on the same row in the **Interactive Activity Log** (showing the English translation first whenever one is available), with instant **spoken-word search** to jump directly to key moments and editable tactical **brevity auto-bookmarks** (`Fox 1/2/3`, `Rifle`, `Magnum`, `Splash`, `Spike`, `Mayday`, `Knock It Off`, etc.).
- **Waveform Dual-Language Context Menu & Floating Subtitles:**
  - Right-click any transmission on the DVR Waveform to view the original **Transcript** and, when available, its **English Translation** (or transcribe a single burst on demand).
  - Toggle floating live/replay captions with **`Show Subtitles` / `Hide Subtitles`** and switch **`Lang: English | Original | Both`** right next to `Show ICS` on the Waveform toolbar—or press **`C`** anytime.
- **Portable Embedded Transcripts & Privacy Compliance:** Saved `.aerodebrief.zip` and `.zip.acmi` archives embed transcripts and bookmarks directly inside the file, so squadron mates see transcripts immediately even if Whisper is disabled and no models are installed. Any burst marked `NO-REC` / `MASKED` (`Allow Record` disabled) is strictly skipped by Speech AI.

---

## 6. Unified Opt-Out Consent Redaction (`AllowRecord` Privacy & Voice Masking)

AeroDebrief strictly respects pilot recording privacy in multiplayer communities with **unified fail-closed opt-out consent redaction across every view and audio path**:

- **Automatic Consent Enforcement Across Live & Replay Audio:** Whenever an SRS participant disables **`Allow Record`** in their SimpleRadio client settings, AeroDebrief automatically replaces their speech in real time with an **audible, non-reversible synthetic scrambled radio voice** (a frame-quantized digital scrambled-radio vocoder driven solely by speech amplitude cadence and pauses inside the aviation VHF/UHF passband) **before** live monitoring playout and **before** writing audio to disk—and enforces the same fail-closed synthetic scrambling during both live audio streaming and archived burst playback so original words cannot be reconstructed while transmission rhythm and step-on timing remain clear by ear.
- **Unified Redaction Across All Visual Surfaces (`NO-REC` / `MASKED`):**
  - Opted-out transmissions are consistently redacted across the **Comms Log**, **Interactive Activity Log**, **DVR Waveform & Hover Tooltips**, **Map Speech Bubbles**, **Floating Subtitles / Ticker**, **Events Timeline**, and **Brevity Radar**—and are strictly skipped by **Whisper Speech AI** transcription.
  - You still see **when** and **on which frequency** a transmission occurred—waveform timing and amplitude envelopes remain intact so flight leads can still diagnose stepped-on comms or radio discipline—while speech content remains private and clearly badged with **`NO-REC`** / **`MASKED`** indicators.

---

*Applicable Release: v1.5.5 (beta) — Updated 2026-12-22T06:29:15Z*
