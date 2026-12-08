# Scheduled Recordings

> **Applicable Release:** `v1.0.13` (`beta`) — Updated `2026-12-08T18:40:30Z`

Squadron commanders, instructors, and mission planners can automate unattended mission recordings in advance using **Scheduled Tasks** in **Connect Hub**.

![AeroDebrief Connect Hub with Local Background Engine and Scheduled Tasks](images/hub-and-debrief-archive.png)

*Connect Hub showing the top `Local Background Engine: Ready` tray bar together with navigation between the DCS Server Browser, Direct IP / LAN, `Scheduled Tasks`, and the Offline Debriefs Archive.*

---

## 1. Prerequisites for Unattended Capture

- **Keep the System Tray Daemon Running:** Scheduled recordings are executed by the background `AeroDebrief.exe` System Tray Daemon. Your browser does **not** need to stay open, as long as AeroDebrief is running in the Windows System Tray (enable **`Start with Windows`** from the tray icon menu for automatic startup after reboots) and your PC does not enter Sleep/Hibernate during the mission window.
- **Per-Port Isolation:** Each schedule targets a specific `(Host, DcsPort, SrsPort)` server instance, so squadrons running primary and training servers on the same IP address with different ports are tracked independently.

---

## 2. Creating a Scheduled Recording

You can create a schedule in two ways inside **Connect Hub**:

1. **From the Server Browser:** Right-click any online server row and choose **`Schedule`** (or click its schedule action) to pre-populate the server's name, host, SRS port, and Tacview port.
2. **From the `Scheduled Tasks` Tab:** Open the **`Scheduled Tasks`** tab in Connect Hub and use the inline **New Schedule** form:
   - **Label / Mission Name:** A clear title for your archive (for example, ` Operation Red Flag — Sortie 2`).
   - **Server Host & Ports:** Target IP/hostname, **SRS Port**, and optional **Tacview Port**.
   - **Start Time & End Time (or Duration):** Set when the daemon should automatically connect and when it should execute `Stop & Save`.
   - **Save Schedule:** Adds the task to the daemon's persistent schedule catalog and displays a **`Scheduled`** badge next to matching servers in the Server Browser.

---

## 3. Viewing, Editing & Toggling Schedules

Open **`Connect Hub` -> `Scheduled Tasks`** at any time to review upcoming, active, and completed recording windows:

- **Live Countdowns:** Active and upcoming schedules refresh their countdown timers automatically so you can verify exact time-to-start and time-remaining at a glance.
- **`Enable` / `Disable`:** Temporarily pause a recurring or tentative mission slot without deleting its server and port configuration.
- **`Edit`:** Update the mission label, server address/ports, or start/stop window inline before or during planning.
- **`Connect`:** Jump straight into the live Debrief Studio for a server associated with a schedule.
- **`Delete`:** Permanently remove a schedule entry (existing saved mission archives are never deleted when removing a schedule).

---

## 4. Stopping an Active Scheduled Recording Early

If a squadron mission finishes ahead of its planned end window:

1. Click **`End Session ▾` -> `Stop & Save`** in the Debrief Studio top bar, or stop the active recorder from **Connect Hub**.
2. AeroDebrief finalizes and saves the mission archive immediately **and** marks that manual stop on the schedule so the scheduler will not unexpectedly re-launch a duplicate recording during the remainder of the original window.

---

*Applicable Release: v1.0.13 (beta) — Updated 2026-12-08T18:40:30Z*
