# User Manual — IEDProbe (v2.0.3)

**IEDProbe** is an **IEC 61850** engineering, commissioning, and simulation software suite built for protection, substation automation, and SCADA/HMI engineers. All screenshots in this manual are captured directly from live operation on standard IEC 61850 substation configuration files.

---

## Table of Contents
1. [Installation, License Activation & System Requirements](#1-installation-license-activation--system-requirements)
2. [Workspace 1: Start Screen](#2-workspace-1-start-screen)
3. [Workspace 2: Browser & Activity Monitor](#3-workspace-2-browser--activity-monitor)
4. [Workspace 3: IED Simulator (Single & Multi-IED)](#4-workspace-3-ied-simulator-single--multi-ied)
5. [Measurement Simulator & Sequence Simulator](#5-measurement-simulator--sequence-simulator)
6. [Workspace 4: Sniffer, Live GOOSE Matrix & PCAP](#6-workspace-4-sniffer-live-goose-matrix--pcap)
7. [Troubleshooting Common Issues](#7-troubleshooting-common-issues)

---

## 1. Installation, License Activation & System Requirements

### 1.1. System Requirements
- **Operating System:** Windows 10 or Windows 11 (64-bit).
- **Layer 2 Capture Driver (optional, for physical Layer 2 GOOSE):** Install **Npcap** (with *WinPcap API-compatible Mode* enabled) or **Wireshark** separately if you need to capture or publish Layer 2 GOOSE (`EtherType 0x88B8`) on a physical Ethernet NIC. No external driver is required for MMS TCP/102 or the internal **Virtual Substation Bus**.
  - **With Layer 2 Capture Driver:** Capture and publish live Layer 2 GOOSE frames directly on the physical Ethernet adapter connected to the substation switch.
  - **Without Layer 2 Capture Driver:** Full MMS TCP/102 and internal **Virtual Substation Bus** communication between **Browser ↔ Simulator** work out-of-the-box.

### 1.2. License Activation
- On first launch, the **License Activation** window displays your hardware-bound **Machine ID** (`IP-*` / `IPVM-*`).
- Start a **30-Day Free Trial (Online)** at `https://iedprobe.dpdns.org/` or enter your **License Key** (or load a `.lic` file) and click **Activate & Launch**.
- Click **🔑 License** (top-right title bar) at any time to view license details, expiration date, or **Deactivate License** on the current machine. Note: each license key is bound to a specific hardware `Machine ID`.

---

## 2. Workspace 1: Start Screen

When launching IEDProbe, the **Start** workspace provides quick-start shortcuts, network adapter status, and recent files/IEDs.

![IEDProbe Start Screen](images/01_start_view.png)
*Figure 1: Start screen — Quick Start actions, Network Adapters (Layer 2 Capture Driver status), and Recently Opened Files & IEDs.*

### Main Areas on the Start Screen
1. **Top Navigation Bar:**
   - Switch between the 4 workspaces: **Start**, **Browser**, **Simulator**, **Sniffer**.
   - **⚙ Network Config:** Select the physical network adapter used for GOOSE Publishing and Sniffer capture.
   - **Layer 2 Capture Driver / Virtual Bus indicator:** Shows the current Layer 2 capture driver status.
2. **Quick Start:**
   - **📂 Open SCL File (.icd/.cid/.scd):** Load a substation SCL file into **Browser** for offline inspection or Fast Connect.
   - **🔍 Discover / Connect IED (TCP 102):** Open the connection dialog to connect directly to a live IED by IP.
   - **▶ Simulate IED from SCL:** Load an `.scd`/`.cid`/`.icd` file to simulate one or multiple IEDs simultaneously.
   - **📡 Open Sniffer (MMS + GOOSE):** Jump directly to the packet sniffer & dissector workspace.
3. **Available Devices / Network Adapters:**
   - Lists local network adapters with link state (`●` UP / `○` DOWN), IPv4 address, and link speed.
4. **Recently Opened Files & IEDs:**
   - Stores recent SCL files (`SCL`), simulation sessions (`SIM`), and connected IEDs (`IED`). **Double-click** any row to reopen or reconnect immediately.

---

## 3. Workspace 2: Browser & Activity Monitor

The **Browser** workspace acts as a full-featured **IEC 61850 MMS Client** for live TCP/102 device discovery, control, reporting, and SCL/CSV engineering export.

### 3.1. Connecting to an IED (Discover / Fast Connect)
Click **🔍 Discover IED** on the Browser toolbar (or from the Start screen) to open **Connect to IEC 61850 IED**:

![Discover / Connect IED Dialog](images/07a_connect_ied_dialog.png)
*Figure 2: Connect to IEC 61850 IED dialog supporting Fast Connect SCL and Advanced OSI / MMS Settings.*

- **IP Address & MMS Port (TCP):** Enter the physical relay/BCU IP or simulated IED IP (e.g. `172.31.78.28`), default port `102`.
- **Fast Connect SCL (optional):** Attach an `.scd`/`.cid` file to skip slow network `GetNameList` discovery and preserve engineering descriptions. Multi-IED `.scd` files allow selecting the target IED and auto-filling its IP.
- **Advanced OSI / MMS Settings:** Expand to customize `OSI-TSEL`, `OSI-SSEL`, `OSI-PSEL`, `OSI-AP-Title`, `OSI-AE-Qualifier`, `Connect Timeout`, and `Max MMS PDU / COTP TPDU`.

### 3.2. Exploring the Data Model, Search & Live Monitoring
Once connected (or after loading an SCL file), the IED displays a green **`ON`** badge in the left navigation tree.

![Browser connected to simulated IED over real IP](images/02_browser_yen_dung_tree.png)
*Figure 3: Browser workspace connected to an IED over IP (`172.31.78.28:102`) — displaying Logical Devices, Reports, DataSets, and GOOSE Control Blocks.*

1. **Ribbon Toolbar:**
   - **📂 Open SCL / 💾 Save SCL:** Open an SCL file or export the IED model to XSD-validated **IEC 61850-6 Edition 1 / Edition 2 (2007B)** SCL for SCADA systems (EcoSUI, MicroSCADA, SYS600).
   - **📑 Export Signals (CSV):** Export all DataSet / Report / GOOSE signal points (`IED, LD, LN, DO, DA, FC, CDC, BType, Reference, MMS_Reference, Description, DataSet, ControlBlock...`) to **UTF-8 BOM CSV** for Excel.
   - **↻ Reconnect:** Reconnect in-place after a network drop while preserving the data tree and pinned Activity Monitor tiles.
   - **▶ Simulate IED:** Send the opened IED model directly to the **Simulator** workspace.
   - **↻ Read / ✎ Write / ⚡ Control (SBO/Direct):** Read live attributes, write parameters, or execute breaker/disconnector commands via **Direct Operate** or **Select-Before-Operate (`SBOw → Operate / Cancel`)** (with `Test`, `Synchrocheck`, `Interlock` flags).
   - **📋 Enable Report / 📡 Subscribe GOOSE:** Enable **BRCB / URCB** with General Interrogation (GI). Enabled `ReportControlBlock` nodes display an **orange lock icon** in the tree.
2. **Left-Pane Tree Search:**
   - Type into **`🔍 Search IED / LN / DO...`** to filter Logical Nodes or Data Objects instantaneously (with **Expand All / Collapse All** buttons for large multi-IED SCD files).
3. **Activity Monitor (Right Pane):**
   - Drag and drop any `DataObject`, `DataAttribute`, `Report`, or `GOOSE` item into **Activity Monitor** to track live values (`Poll: 1s / 2s / 5s / Off`).
   - **Activity Log (Live Value Changes)** records all value transitions in real time.

> **Quick Tip:** Right-click an IED node in the Browser tree for the context menu: *Reconnect/Connect*, *Disconnect*, *Simulate IED*, *Save SCL...*, *Export Signals (CSV)...*, *Close IED*.

---

## 4. Workspace 3: IED Simulator (Single & Multi-IED)

The **Simulator** workspace turns your PC into one or more live IEC 61850 IEDs listening on TCP MMS Port 102 and publishing Layer 2 GOOSE (`0x88B8`).

### 4.1. Launching Multi-IED Simulation from SCD
Click **▶ Simulate IED from SCL** (or **Load SCL to Simulate** in Simulator) and select a multi-IED `.scd` file to open **Select IEDs to Simulate**:

![Select IEDs to Simulate Dialog](images/03_simulator_multi_ied_dialog.png)
*Figure 4: Select IEDs to Simulate dialog (Administrator mode) — enable `Auto-assign IP(s) to adapter` to bind real SCD IP addresses to your NIC and automatically restore them on exit.*

- **Select IEDs:** Check one or more IEDs to simulate (use **Filter** or **Select All / Deselect All**).
- **Network & Time Zone:**
  - `Listen IP` and `Subnet Mask` are pre-populated from the `<Communication>` section of the SCD file.
  - **Time zone:** Configure the simulated IED time zone (defaults to host time zone).
  - **Auto-assign IP(s) to adapter:** Requires **Administrator** privileges (click **Restart as Admin...** if needed) to bind substation IPs directly to your NIC so external SCADA/HMIs can connect. On exit, IEDProbe removes temporary IPs and **automatically restores DHCP**.
- Click **Start Selected (N)** to launch.

### 4.2. Handling Unassigned Listen IPs
If the configured SCD IP is not present on any local adapter and *Auto-assign IP* is unchecked, **Listen IP Not Found Locally** appears:

![Listen IP Not Found Locally Dialog](images/03b_unassigned_ip_dialog.png)
*Figure 5: Listen IP Not Found Locally dialog — switch to `127.0.0.1` or auto-assign the IP onto a network adapter.*

- **Use 127.0.0.1 (Loopback):** Run locally on `127.0.0.1` (auto-allocating ports `102`, `10102`, `10103`... for multiple IEDs).
- **Auto-assign IP to network adapter:** Pick the target adapter and restart as Administrator to assign the IP.

### 4.3. Running the Simulator & Live Value Injection

![Simulator running with live activity](images/04_simulator_live_activity.png)
*Figure 6: Simulator running an IED on its configured IP (`172.31.78.28:102`) in `[Running]` state with automatic adapter IP assignment logged.*

- **Edit Signal Values:** Select a Logical Device / Logical Node on the left tree and **double-click** any attribute in the center table (or click **Toggle / Edit Value**):
  - `BOOLEAN`: Toggles `true ↔ false`.
  - `Dbpos` (`Pos.stVal`): Opens a 4-state picker (`on`, `off`, `intermediate`, `faulty`).
  - `Enum` (`Mod`, `Beh`, `Health`, `dirGeneral`...): Opens the standard `<EnumType>` picker.
  - Numeric (`FLOAT32`, `INT32`, `INT64`, `INT128`): Enter the new value directly.
- **Automatic Report & GOOSE Publishing:** Updating a value automatically refreshes sibling timestamp `t`, increments `stNum` with a GOOSE burst, and sends `InformationReport` to connected clients.
- **100-Message BRCB Ring-Buffer & IEC 61850-8-1 Contention Rejection:** Each BRCB instance maintains a 100-message ring buffer and replays missed reports by `EntryID` when a SCADA client reconnects. If another client attempts to write `RptEna = true` / `Resv` to an instance already owned by another client (`OwnerClientId`), the Simulator rejects it with **`DataAccessError = 2` (`temporarily-unavailable`)** so SCADA falls back to the next instance (`02`, `03`...) and logs both Client IDs & IPs to the **Simulator Activity Log**.
- **Failed Connection Diagnostics:** Every failed TCP/TPKT/COTP/OSI/MMS connection or handshake attempt is logged to the Simulator Activity Log with **Client ID, IP:Port, and exact failure reason**.

---

## 5. Measurement Simulator & Sequence Simulator

In the **Simulator** toolbar, IEDProbe provides two specialized tools for 3-phase analog testing and timed multi-step event sequences.

### 5.1. Measurement Simulator (3-Phase Analog Testing — 20 Signals)
Click **📊 Measurement Simulator** to open the synchronized **20-signal** injector covering 14 `MMXU` signals (`Ua, Ub, Uc, Uab, Ubc, Uca, Ia, Ib, Ic, f, cosφ, P, Q, S`) and **6 `MSQI` symmetrical components** (`U1, U2, 3U0, I1, I2, 3I0`):

![Measurement Simulator Window](images/05_measurement_simulator.png)
*Figure 7: Measurement Simulator (v2.0.3) — automatic 20-signal mapping (`MMXU` + `PriMSQI`), editable `Angle φ (deg)`, `Realistic Test Set` mode, `Sync Angles & Derived`, default `Test Set (Micro-Jitter)`, and `Deadband Filter`.*

- **Auto-Map MMXU & MSQI (`PriMSQI`) + Browse:** Automatically detects `MMXU` attributes (prioritizing `PriMMXU` > `SecMMXU`) and `MSQI` (`SeqV`, `SeqA`, prioritizing `PriMSQI` / `PrimMSQI`; left blank if absent). Clicking **Browse** on any single phase or sequence component (`Ua`, `Uab`, `Ia`, `U1`, `I1`...) auto-infers the remaining variables in that group (`Ub/Uc`, `Ubc/Uca`, `Ib/Ic`, `U2/3U0`, `I2/3I0`).
- **Presets & Bidirectional Editing (including `Angle φ`):** Pick a voltage level from **Preset** (`500 kV`, `220 kV`, `110 kV`, `22 kV`, `Secondary Test`, `Zero`), enable **Balanced 3-Phase**, **Sync Uph ↔ Ull**, and **Auto-calculate P, Q, S from U, I, cosφ**. You can also edit **`Angle φ (deg)`** directly (`-180°..+180°`, positive = Inductive `+Q`, negative = Capacitive `−Q`) to automatically recalculate `cosφ`, `Ind/Cap`, `P`, `Q`, and `S`.
- **🎯 Realistic Test Set (Enabled by default):** Emulates a real secondary-injection test set — applies tiny per-channel calibration offsets (`±0.05%` magnitude, `±0.05°` angle), independent 3-phase Gaussian micro-noise, `±0.0015 Hz` frequency stability, automatic `Frequency → 0 Hz` on undervoltage (`Zero`), and a **200 ms RMS settling soft-ramp** (3 steps) on large step changes.
- **🔗 Sync Angles & Derived + Sync `cVal ↔ instCVal`:** Automatically discovers and injects phasor angles (`ang.f`), per-phase power & power factor (`W/VAr/VA/PF .phsA/B/C`), neutral/residual quantities (`PhV.neut`, `A.neut`), `MSQI` symmetrical components (`SeqV/SeqA .c1/c2/c3`), `MMTR` energy counters (`TotWh`, `SupWh`, `DmdWh`, `TotVArh`, `TotVAh`), and mirrors `cVal/mag ↔ instCVal/instMag` (total derived points shown in the **`Derived`** badge).
- **Auto-Fluctuate / Ramp & 🎚 Deadband Filter (`DB %`):** The bottom bar (defaulting to **`Test Set (Micro-Jitter)`**) periodically varies values over time to test SCADA/HMI displays without overwriting your base setpoints:

![Auto-Fluctuate Modes Value vs Time Chart](images/05b_fluctuate_modes_chart.png)
*Figure 7b: Value vs. Time characteristics of the 4 Auto-Fluctuate modes (Base = `400 A`, Amplitude = `±2%`, Interval = `2.0 s`, `DB = ±0.3%`).*

| Mode | Value vs. Time Behavior | Best Testing Use Case |
| :--- | :--- | :--- |
| **`Test Set (Micro-Jitter)` *(Default)*** | Gaussian micro-noise (`σ = Amplitude / 3`) around the base value. Combined with **`Deadband Filter` (`DB %`)**, `instCVal` updates continuously while `cVal`/`t`/MMS `dchg` Reports only fire when crossing `±DB` (red markers). | Emulating a real secondary-injection test set, verifying SCADA display stability and relay deadband filtering. |
| **`Random (±%)`** | Uniform random step jumps across `[-Amplitude%, +Amplitude%]` every `Interval (s)`. | Testing immediate HMI responsiveness and erratic fluctuation alarms. |
| **`Sine Wave (±%)`** | Smooth sinusoidal oscillation between `-Amplitude%` and `+Amplitude%`. | Verifying SCADA/HMI trend charts and periodic Report continuity. |
| **`Auto-Ramp (±%)`** | Linear triangular ramp up and down (`-Amplitude% → +Amplitude% → -Amplitude%`). | Verifying exact alarm/pickup/dropoff thresholds on SCADA/HMI. |

### 5.2. Sequence Simulator (TreeGrid Multi-Signal Timed Scenarios)
Click **⚡ Sequence Simulator** to build multi-step protection/control test sequences in a parent/child **TreeGrid**:

![Sequence Simulator Window](images/06_sequence_simulator.png)
*Figure 8: Sequence Simulator — parent/child TreeGrid scenarios firing multiple signals at the exact same timestamp per step, with `Latch` / `Pulse` modes and JSON Export/Import.*

- **Parent/Child TreeGrid (Simultaneous Signals per Timestamp):**
  - Each **Parent Step** (`#1`, `#2`, …) represents **one exact timestamp** and holds **`Next Delay (ms)`** before advancing to the next step.
  - Click **`➕ Add Step`** to create a step, then use **`➕ Add Signal`** (or **`+ Signal`** on a step row) or **`➕ Add Multi`** (hold `Ctrl`/`Shift` to pick multiple `DataAttribute`s at once) to add child signals. When executed, all child signals in a step fire at the **exact same timestamp** (identical sibling `t`, batched into one MMS Report `TimeOfEntry` and one GOOSE `StNum` + `t`).
  - Use **`⤢ Expand All` / `⤡ Collapse All`** (or `▾/▸` per step) to toggle details; collapsed steps display a signal-count badge (`N signals · Same Timestamp`) and compact preview.
- **Initial Value ↔ Target Value:** Configure initial and target values per signal (use **`⇄`** to swap quickly).
- **Mixed `Latch` / `Pulse` in the Same Step:**
  - **`Latch`:** Transitions to `Target Value` and holds.
  - **`Pulse`:** Holds `Target Value` for **`Pulse (ms)`**, then reverts to `Initial Value` (signals sharing the same `Pulse (ms)` revert together in one batch) before the step counts **`Next Delay (ms)`**.
- **Loop & Safe Stop:** Enable **Loop** for continuous cycling. Clicking **⏹ Stop** automatically reverts all participating attributes back to `Initial Value` at a shared timestamp (`Stopped (Reverted)`).
- **Export / Import Config:** Save and reload hierarchical scenarios (`Steps[].Signals[]`) as `.json` files.

---

## 6. Workspace 4: Sniffer, Live GOOSE Matrix & PCAP

The **Sniffer** workspace captures, filters, and decodes **IEC 61850** traffic at the **ACSI** level without manual ASN.1 BER hex inspection.

### 6.1. Packet Capture & Deep ACSI Dissection

![Sniffer capturing MMS TCP/102 and Layer 2 GOOSE](images/08_sniffer_acsi_details.png)
*Figure 9: Sniffer in CAPTURING state, decoding MMS Client/Server (`CS`) and Layer 2 GOOSE (`G`) traffic with 3-part Details / Request / Response inspection.*

1. **Capture Controls:** Click **▶ Start** (`● CAPTURING`), **⏸ Pause**, **⏹ Stop**, or **🗑 Clear**.
2. **Quick Filters & Search (`Filter`):** The Sniffer toolbar provides 5 category/retransmission toggles plus a live text search box:

| Filter | Badge / Color | Meaning & Usage Notes |
| :--- | :--- | :--- |
| **`G GOOSE`** | Green (`G`) | Shows **Layer 2 GOOSE (`EtherType 0x88B8`)** frames captured from a physical NIC or internal Virtual Bus. |
| **`Retrans.`** | Toggle | **ON (default):** Shows periodic GOOSE heartbeats (`sqNum > 0`). **OFF:** Hides all retransmissions and isolates exact **state transitions (`stNum++`, `sqNum = 0`)** — ideal during trip/protection testing. |
| **`R Report`** | Amber (`R`) | Shows **MMS `InformationReport`** messages from BRCBs/URCBs (`dchg`, `qchg`, `dupd`, `intg`, `GI`, and `CommandTermination`). |
| **`CS C/S`** | Blue (`CS`) | Shows **MMS Client/Server** exchanges (`Initiate`, `GetNameList`, `Read`, `Write`, `SBOw/Operate/Cancel`, `SetRCBValues`, `Conclude`). |
| **`! Error`** | Red (`!`) | Shows **protocol error** frames (`ServiceError`, `DataAccessError` such as `temporarily-unavailable` on RCB contention / `object-access-denied`, `RejectPDU`, BER/GOOSE decode errors). |
| **`Search messages`** | Search box | Filters in real time across `Source`, `Destination`, `IedName`, `Description`, `AcsiService`, and `Request/Response` payloads. |
3. **`Details (ACSI Investigation)` Pane:**
   - **`Details`:** Shows `ACSI model class`, service name (`SendGOOSEMessage`, `SelectWithValue`, `Operate`, `InformationReport`), MAC/IP addresses, UTC timestamp, `Duration`, and frame size.
   - **`Request / Payload`:** Decodes `gocbRef`, `goID`, `APPID`, `stNum`, `sqNum`, `Simulation`, `ConfRev`, `TAL`, `Entries`, or MMS Report fields (`RptID`, `OptFlds`, `EntryID`, `Inclusion-bitstring`, `ReasonCode`).
   - **`Response`:** Confirms IED response (`Success` or `DataAccessError`).

### 6.2. `Live GOOSE Matrix` (Real-Time Stream Health)
Switch to the **`📡 Live GOOSE Matrix`** sub-tab to monitor GOOSE streams grouped by `gocbRef`:

![Live GOOSE Matrix Tab](images/09_sniffer_live_goose_matrix.png)
*Figure 10: Live GOOSE Matrix monitoring streams by `gocbRef` with stNum, sqNum, TAL, Δt, Sim, Frames, and real-time anomaly alerts.*

- Columns: `Status` (`OK` / `WARN` / `ERROR` / `TIMEOUT`), `gocbRef`, `APPID`, `Source MAC`, `stNum`, `sqNum`, `TAL(ms)`, `Δt`, `Sim`, `NdsCom`, `Frames`, `AllData (Live)`, and `Alerts / Warnings`.

#### Reading Normal & Error States in `Live GOOSE Matrix`
- **Normal Steady State (`OK` — Green):**
  - `Alerts / Warnings` shows **`Healthy`** (zero historical alerts) or **`OK (prev alerts: N)`** (stream is currently healthy again after `N` previously recorded alerts).
  - IEC 61850-8-1 rule: During steady state, `stNum` stays constant, `sqNum` increments by `+1` (`1, 2, 3...`), `Δt < TAL`, `Sim = false`, and `NdsCom = false`. On a data change, `stNum` increments by `+1` and `sqNum` resets to `0`.

| Status | `Alerts / Warnings` Message | Common Root Cause & Troubleshooting |
| :--- | :--- | :--- |
| **`OK`** *(Green)* | `Healthy` or `OK (prev alerts: N)` | Stream is healthy and within `TAL`. If `prev alerts: N` appears, select the row to inspect past alert timestamps in the right pane. |
| **`WARN`** *(Amber)* | `Duplicate/out-of-order sqNum (prev → cur)` | Duplicate or reordered frames (typically **RSTP/PRP** dual-path delivery or duplicate switch port-mirroring). |
| **`WARN`** *(Amber)* | `stNum jump (prev → cur)` | `stNum` jumped by > 1 — an intermediate state-change frame was lost on the network or the relay rebooted. |
| **`WARN`** *(Amber)* | `State change with sqNum=X (expected 0)` | `stNum` incremented without resetting `sqNum = 0` (non-compliant publisher or dropped `sqNum = 0` frame). |
| **`WARN`** *(Amber)* | `Simulation/Test flag active` | `Simulation = true` flag is set (test-set or simulator injection; verify isolation if on a live substation LAN). |
| **`ERROR`** *(Red)* | `Packet loss: K frame(s) missed (sqNum A → B)` | **`K` consecutive frames dropped** due to switch congestion, fiber/RJ45 link errors, misconfigured **VLAN / Multicast MAC filtering (IGMP/GMRP)**, or capture NIC overload. |
| **`ERROR`** *(Red)* | `stNum reversal (prev → cur)` | `stNum` decreased — typically caused by **duplicate `gocbRef` / `APPID` on two IEDs** or an unexpected relay power cycle. |
| **`ERROR`** *(Red)* | `ConfRev changed (old → new)` | **Configuration Revision** mismatch after reloading CID/SCD on the publisher without updating subscribers. |
| **`ERROR`** *(Red)* | `NdsCom=true (Needs Commissioning)` | **`NdsCom = true`** — `GoCB` is not fully commissioned (missing valid `DatSet` or uncommissioned CID). |
| **`ERROR`** *(Red)* | `numDatSetEntries=X != decoded=Y` | Header entry count mismatches decoded `AllData` items (truncated frame or malformed ASN.1 BER encoding). |
| **`TIMEOUT`** *(Red)* | `TAL expired (X ms elapsed without frame)` | **`TimeAllowedToLive (TAL)`** expired with no frames received — publisher powered off, link disconnected, `GoEna` disabled, or `TAL < MaxTime`. |

### 6.3. Wireshark `.pcap` Interoperability
- **📤 Export PCAP:** Save captured traffic to standard **Libpcap (`.pcap`)** for Wireshark or commissioning reports.
- **📥 Import PCAP:** Open `.pcap` files from substation switch port-mirroring or Wireshark for offline ACSI decoding in IEDProbe.

---

## 7. Troubleshooting Common Issues

| Symptom | Common Cause | Resolution |
| :--- | :--- | :--- |
| **Cannot capture GOOSE from physical relays** | Layer 2 Capture Driver not installed or wrong NIC selected (e.g., Wi-Fi instead of LAN) | Install **Npcap** (with *WinPcap API-compatible Mode*) → open **⚙ Network Config** → select the `● UP` Ethernet adapter → **Stop** and **Start** Sniffer again |
| **Error assigning static substation IP in Simulator** | IEDProbe is not running as Administrator | Click **Restart as Admin...** in `Select IEDs to Simulate` or `Listen IP Not Found Locally`, or use **127.0.0.1** |
| **Sniffer table scrolls too fast with GOOSE frames** | Relays retransmit GOOSE heartbeats every 1–2s | Toggle **off `Retrans.`** on the Sniffer filter bar |
| **Imported Wireshark `.pcapng` shows no packets** | IEDProbe supports standard **`.pcap` (Libpcap)** format | In Wireshark choose *File → Save As* and select **Wireshark/tcpdump/... - pcap** |
| **Browser disconnects unexpectedly from IED** | Cable disconnect or IED reboot | Badge turns `ON → OFF` (red). Once network recovers, click **`↻ Reconnect`** to restore the session without losing your tree or Activity Monitor |
