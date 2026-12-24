# User Manual — IEDProbe (v2.2.0)

**IEDProbe** is an **IEC 61850** engineering, commissioning, and simulation software suite built for protection, substation automation, and SCADA/HMI engineers. All screenshots in this manual are captured directly from live operation on standard IEC 61850 substation configuration files.

---

## Table of Contents
1. [Installation, License Activation & System Requirements](#1-installation-license-activation--system-requirements)
2. [Workspace 1: Start Screen](#2-workspace-1-start-screen)
3. [Workspace 2: Browser & Activity Monitor](#3-workspace-2-browser--activity-monitor)
4. [Workspace 3: IED Simulator (Single & Multi-IED)](#4-workspace-3-ied-simulator-single--multi-ied)
5. [Measurement, Sequence & Logic Simulator](#5-measurement-sequence--logic-simulator)
6. [Workspace 4: Analyzer, Live GOOSE Matrix & PCAP](#6-workspace-4-analyzer-live-goose-matrix--pcap)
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
   - Switch between the 4 workspaces: **Start**, **Browser**, **Simulator**, **Analyzer**.
   - **⚙ Network Config:** Select the physical network adapter used for GOOSE Publishing and Analyzer capture.
   - **Layer 2 Capture Driver / Virtual Bus indicator:** Shows the current Layer 2 capture driver status.
2. **Quick Start:**
   - **📂 Open SCL File (.icd/.cid/.scd):** Load a substation SCL file into **Browser** for offline inspection or Fast Connect.
   - **🔍 Discover / Connect IED (TCP 102):** Open the connection dialog to connect directly to a live IED by IP.
   - **▶ Simulate IED from SCL:** Load an `.scd`/`.cid`/`.icd` file to simulate one or multiple IEDs simultaneously.
   - **📡 Open Analyzer (MMS + GOOSE):** Jump directly to the packet analyzer & dissector workspace.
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
- **100-Message BRCB Ring-Buffer:** Each BRCB instance maintains a 100-message ring buffer and replays missed reports by `EntryID` when a SCADA client reconnects.

---

## 5. Measurement, Sequence & Logic Simulator

In the **Simulator** toolbar, IEDProbe provides three specialized tools for 3-phase analog testing, timed multi-step event sequences, and PLC-style conditional logic simulation.

### 5.1. Measurement Simulator (3-Phase Analog Testing)
Click **📊 Measurement Simulator** to open the synchronized 14-signal 3-phase measurement injector (`Ua, Ub, Uc, Uab, Ubc, Uca, Ia, Ib, Ic, f, cosφ, P, Q, S`):

![Measurement Simulator Window](images/05_measurement_simulator.png)
*Figure 7: Measurement Simulator (v2.0.2) — automatic `MMXU` mapping, editable `Angle φ (deg)`, `Realistic Test Set` mode, `Sync Angles & Derived`, `Test Set (Micro-Jitter)`, and `Deadband Filter`.*

- **Auto-Map MMXU & Browse:** Automatically detects `MMXU` attributes (prioritizing `PriMMXU` > `SecMMXU`), or click **Browse** on one phase (e.g. `Ua`) to auto-infer the remaining phases (`Ub`, `Uc`).
- **Presets & Bidirectional Editing (including `Angle φ`):** Pick a voltage level from **Preset** (`500 kV`, `220 kV`, `110 kV`, `22 kV`, `Secondary Test`, `Zero`), enable **Balanced 3-Phase**, **Sync Uph ↔ Ull**, and **Auto-calculate P, Q, S from U, I, cosφ**. You can also edit **`Angle φ (deg)`** directly (`-180°..+180°`, positive = Inductive `+Q`, negative = Capacitive `−Q`) to automatically recalculate `cosφ`, `Ind/Cap`, `P`, `Q`, and `S`.
- **🎯 Realistic Test Set (Enabled by default):** Emulates a real secondary-injection test set — applies tiny per-channel calibration offsets (`±0.05%` magnitude, `±0.05°` angle), independent 3-phase Gaussian micro-noise, `±0.0015 Hz` frequency stability, automatic `Frequency → 0 Hz` on undervoltage (`Zero`), and a **200 ms RMS settling soft-ramp** (3 steps) on large step changes.
- **🔗 Sync Angles & Derived + Sync `cVal ↔ instCVal`:** Automatically discovers and injects phasor angles (`ang.f`), per-phase power & power factor (`W/VAr/VA/PF .phsA/B/C`), neutral/residual quantities (`PhV.neut`, `A.neut`), `MSQI` symmetrical components (`SeqV/SeqA .c1/c2/c3`), `MMTR` energy counters (`TotWh`, `SupWh`, `DmdWh`, `TotVArh`, `TotVAh`), and mirrors `cVal/mag ↔ instCVal/instMag` (total derived points shown in the **`Derived`** badge).
- **Auto-Fluctuate / Ramp & 🎚 Deadband Filter (`DB %`):** Enable the bottom bar to periodically vary values using **`Test Set (Micro-Jitter)`**, **`Random (±%)`**, **`Sine Wave (±%)`**, or **`Auto-Ramp (±%)`** by amplitude `%` and interval `(s)`. When **`Deadband Filter`** is enabled (default `0.1%`), instantaneous values (`instCVal`/`instMag`) continue updating live, while `cVal`/`mag`, timestamp `t`, and MMS `dchg` Reports are only triggered for attributes that exceed the deadband threshold.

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

### 5.3. Logic Simulator (Conditional PLC Diagram & Multi-IED Interlocking)
Click **🧩 Logic Simulator** (to the right of **⚡ Sequence Simulator**) to design and execute **IEC 61131-3 Function Block Diagrams (FBD)** acting like a compact PLC across all currently **Running** simulated IEDs:

![Logic Simulator Window](images/06b_logic_simulator.png)
*Figure 8b: Logic Simulator — compact Function Blocks with external `+ DA` pills, stub connectors, real-time DA value badges, `DBPOS Conv` 2-bit decoder, and live Execution Log.*

#### 5.3.1. Step-by-Step Workflow
1. **Start Simulated IEDs:** Ensure one or more IEDs are **Running** in the **Simulator** workspace, then click **🧩 Logic Simulator** (or right-click an IED in the Simulator tree → **Logic Simulator...**).
2. **Add Function Blocks:** Click any block in the left **PLC Function Blocks** toolbox to place it on the grid-snapped canvas. Drag blocks to arrange them; use `Ctrl + MouseWheel` or **`🔍- / 100% / 🔍+`** to zoom (`50%–180%`), or load a starter layout from **`📋 Templates ▾`** (*Overcurrent Delay Trip*, *Interlock Latch*, *Threshold Alarm*).
3. **Wire Blocks Together:** Drag from any right-side **Output** socket to any left-side **Input** socket on another block to create a smooth Bezier wire. Feedback loops (e.g., seal-in latches) are supported automatically by reading the previous scan cycle's output.
4. **Click Directly on Any Input / Output Pin to Browse & Bind a DA:**
   - Every bindable pin displays an external **`+ DA`** pill connected to the block by a horizontal stub line (keeping the FB compact and unobstructed).
   - Click **`+ DA`** (or the bound DA pill) directly to open **Select DataAttribute**, choose the source/target IED from **`Target IED (Running)`**, and pick any leaf `DataAttribute`.
   - When an Input pin receives a wire, its external `+ DA` pill hides automatically to keep the canvas clean.
5. **Configure Pin Mapping, Constants & Parameters (Right Inspector):**
   - Select any block to edit its **Block Label**, **Input Pins (`2–8`)** for multi-input gates, **Preset Time `PT (ms)`** for timers, **`Pulse Duration (ms)`** for `CTRL Oper`, **`Fixed EN = TRUE (Always Run)`** for `MATH` blocks, **`Step Size (±)`** for `INC/DEC`, or **Operator / Threshold / Hysteresis** for `CMP`.
   - Select any pin to toggle **`Invert Pin Logic (Negate ●)`**, enter **`Constant Value`** (fixed numeric/boolean value when an input pin is not wired or DA-bound), set **`Active When`** (input TRUE condition, e.g., `on` or `true`), or set **`Write Value when TRUE`** / **`Write Value when FALSE`** (with `✏` pickers for `BOOLEAN`, `Dbpos`, and `Enum`).
6. **Run PLC & Monitor Real-Time Values:**
   - Select **`Scan (ms)`** (`20`, `50`, `100`, `200`, `500 ms`) and click **`▶ Run PLC`** (or **`⏭ Step`** for single-scan debugging, **`↻ Reset`** to clear internal timer/latch/counter states).
   - **Live Monitoring:** Active boolean wires turn green (numeric wires turn blue), timers show `ET / PT ms` progress bars, and every external pill displays a **real-time value badge** (`on`, `off`, `true`, `false`, `450.5`, `EN = TRUE`, or `= Constant`) right next to the DA name. Every output change is recorded in **Logic Execution Log** and dispatched per IED via `NotifyDataBatchChanged` (only when values actually change).
   - **Stop Behavior:** By default, **`⏹ Stop`** keeps current output values on the IED (like a real PLC entering STOP). Check **`Revert outputs on Stop`** if you want `Stop` to automatically restore all bound output DAs to their pre-Run values.
   - **Save / Reload:** Use **`💾 Export Config`** and **`📂 Import Config`** to save and share `.json` logic diagrams.

> **License Edition Note (`Standard` vs. `Advanced`):** Opening **Logic Simulator**, building diagrams, binding DataAttributes, loading templates, and Exporting/Importing `.json` configs are available on all editions (**Trial / Standard**). Executing **`▶ Run PLC`** and **`⏭ Step`** requires **IEDProbe Advanced** (click **`▶ Run PLC`** or the **`🔒 Standard · Upgrade to Advanced`** badge to request an Advanced key via email or paste your key to unlock immediately without restarting).

#### 5.3.2. Complete Reference of All 24 Function Blocks — Pins & Behavior

| Category | Block | Detailed Input & Output Pins | Behavior & Engineering Purpose |
| :--- | :--- | :--- | :--- |
| **Logic Gates** | **`AND`** | **In:** `IN1..INn` (2–8 Boolean inputs)<br>**Out:** `Q` (Boolean) | `Q = TRUE` only when **all** `IN1..INn` inputs are `TRUE`. Used for protection trip supervision / permissive interlocking. |
| **Logic Gates** | **`OR`** | **In:** `IN1..INn` (2–8 Boolean inputs)<br>**Out:** `Q` (Boolean) | `Q = TRUE` when **at least one** `IN` is `TRUE`. Used for common alarms or multi-source trip initiation. |
| **Logic Gates** | **`NOT`** | **In:** `IN` (Boolean)<br>**Out:** `Q` (Boolean) | Inverts the input boolean signal (`Q = !IN`). |
| **Logic Gates** | **`NAND`** | **In:** `IN1..INn` (2–8 Boolean inputs)<br>**Out:** `Q` (Boolean) | Inverted AND (`Q = FALSE` only when all inputs are `TRUE`). |
| **Logic Gates** | **`NOR`** | **In:** `IN1..INn` (2–8 Boolean inputs)<br>**Out:** `Q` (Boolean) | Inverted OR (`Q = TRUE` only when all inputs are `FALSE`). |
| **Logic Gates** | **`XOR`** | **In:** `IN1..INn` (2–8 Boolean inputs)<br>**Out:** `Q` (Boolean) | Exclusive OR (`Q = TRUE` when an **odd** number of inputs are `TRUE`, e.g. discrepancy check). |
| **Latches** | **`SR`** | **In:** `S1` (dominant Set), `R` (Reset)<br>**Out:** `Q1` (latched state) | **Set-dominant** flip-flop: `S1=1` sets `Q1=1` (overrides `R=1`); `R=1` resets `Q1=0` when `S1=0`; holds state when both are `0`. |
| **Latches** | **`RS`** | **In:** `S` (Set), `R1` (dominant Reset)<br>**Out:** `Q1` (latched state) | **Reset-dominant** flip-flop: `R1=1` resets `Q1=0` (overrides `S=1`); `S=1` sets `Q1=1` when `R1=0`; ideal for safety trip lockouts. |
| **Timers** | **`TON`** | **In:** `IN` (timer enable)<br>**Out:** `Q` (delayed output) | **On-Delay Timer:** `ET` counts up while `IN=1`; `Q=1` once `ET ≥ PT (ms)`. Resets immediately if `IN` drops before `PT`. |
| **Timers** | **`TOF`** | **In:** `IN` (hold input)<br>**Out:** `Q` (off-delayed output) | **Off-Delay Timer:** `Q=1` immediately when `IN=1`; after `IN` drops to `0`, `Q` stays `1` for `PT (ms)` before turning `0`. |
| **Timers** | **`TP`** | **In:** `IN` (pulse trigger)<br>**Out:** `Q` (fixed-width pulse) | **Pulse Timer:** On a rising edge `0→1` of `IN`, outputs a fixed-width `TRUE` pulse of `PT (ms)` even if `IN` drops early. |
| **Edge & Counter** | **`R_TRIG`** | **In:** `IN` (Boolean)<br>**Out:** `Q` (1-scan pulse) | **Rising Edge Detector:** Outputs `Q = TRUE` for **1 scan cycle** on `0 → 1` transition. |
| **Edge & Counter** | **`F_TRIG`** | **In:** `IN` (Boolean)<br>**Out:** `Q` (1-scan pulse) | **Falling Edge Detector:** Outputs `Q = TRUE` for **1 scan cycle** on `1 → 0` transition. |
| **Edge & Stepper** | **`INC/DEC`** | **In:** `INC` (step up `+Step`), `DEC` (step down `−Step`)<br>**Out:** `DA` (`Numeric`, writes to target DataAttribute) | On each rising edge (`0→1`) of `INC`, updates `DA = DA + Step`; on each rising edge of `DEC`, updates `DA = DA − Step` (configurable `Step Size (±)`, default `1`). |
| **Converter & Control** | **`DBPOS Conv`** | **In:** `IN` (2-bit `Dbpos`)<br>**Out:** `OPEN`, `CLOSE`, `INTERM`, `FAULTY` (4×1-bit) | Decodes a 2-bit IEC 61850 `Dbpos` signal into 4 mutually exclusive boolean outputs: **`OPEN`** (`off`/`01`), **`CLOSE`** (`on`/`10`), **`INTERM`** (`intermediate`/`00`), **`FAULTY`** (`faulty`/`11`). |
| **Converter & Control** | **`CTRL Oper`** | **In:** `CTRL` (Control DA `CO/Oper.ctlVal` for `DPC/SPC/BSC-Tcmd`)<br>**Out:** `ON/R` (`On`/`Raise` pulse), `OFF/L` (`Off`/`Lower` pulse) | Receives MMS `Oper` events from the Simulator (`0x83` BOOL or `0x84` Tcmd) and emits a timed `TRUE` pulse for **`Pulse Duration (ms)`** (default `500 ms`) on `ON/R` or `OFF/L`. |
| **Math** | **`ADD`** | **In:** `EN` (Enable; supports `Fixed EN = TRUE`), `IN1`, `IN2` (wire, DA, or `Constant Value`)<br>**Out:** `OUT` (`Numeric`) | Computes **`OUT = IN1 + IN2`** while `EN = TRUE`. When `EN = FALSE`, holds the previous `OUT` value. |
| **Math** | **`SUB`** | **In:** `EN`, `IN1`, `IN2`<br>**Out:** `OUT` (`Numeric`) | Computes **`OUT = IN1 − IN2`** while `EN = TRUE`. When `EN = FALSE`, holds the previous `OUT` value. |
| **Math** | **`MULT`** | **In:** `EN`, `IN1`, `IN2`<br>**Out:** `OUT` (`Numeric`) | Computes **`OUT = IN1 × IN2`** while `EN = TRUE`. When `EN = FALSE`, holds the previous `OUT` value. |
| **Math** | **`DIV`** | **In:** `EN`, `IN1`, `IN2`<br>**Out:** `OUT` (`Numeric`) | Computes **`OUT = IN1 ÷ IN2`** while `EN = TRUE`. If `EN = FALSE` or `IN2 = 0` (`ERR: DIV/0`), holds the previous `OUT` value. |
| **Compare & I/O** | **`CMP`** | **In:** `IN` (`Numeric` analog input)<br>**Out:** `Q` (Boolean) | Compares analog DA against **`Threshold`** using `>`, `>=`, `<`, `<=`, `==`, `!=` plus **`Hysteresis`** deadband. |
| **Compare & I/O** | **`IN Signal`** | **In:** `DA` (bound source DataAttribute)<br>**Out:** `OUT` (fans out to blocks) | Reads one input `DataAttribute` (boolean, numeric, or `Dbpos`) and distributes it to multiple downstream blocks. |
| **Compare & I/O** | **`OUT Signal`** | **In:** `IN` (logic signal)<br>**Out:** `DA` (target DataAttribute) | Writes the resulting logic/numeric value back to a target `DataAttribute` on any running IED. |
| **Compare & I/O** | **`Manual Switch`** | **In:** None (interactive `ON/OFF` button)<br>**Out:** `OUT` (Boolean) | Interactive `ON/OFF` toggle switch on the canvas for quick manual testing or driving a `MATH` block's `EN` pin. |

---

## 6. Workspace 4: Analyzer, Live GOOSE Matrix & PCAP

The **Analyzer** workspace captures, filters, and decodes **IEC 61850** traffic at the **ACSI** level without manual ASN.1 BER hex inspection.

### 6.1. Packet Capture & Deep ACSI Dissection

![Analyzer capturing MMS TCP/102 and Layer 2 GOOSE](images/08_sniffer_acsi_details.png)
*Figure 9: Analyzer in CAPTURING state, decoding MMS Client/Server (`CS`) and Layer 2 GOOSE (`G`) traffic with 3-part Details / Request / Response inspection.*

1. **Capture Controls:** Click **▶ Start** (`● CAPTURING`), **⏸ Pause**, **⏹ Stop**, or **🗑 Clear**.
2. **Quick Filters & Hide Retransmissions (`Retrans.`):**
   - Category toggles: **`G GOOSE`** (green), **`R Report`** (amber), **`CS C/S`** (MMS Client/Server, blue), **`! Error`** (red).
   - **Pro Tip:** Toggle **off `Retrans.`** to hide periodic GOOSE heartbeats (`sqNum > 0`) and isolate exact state transitions (`stNum++`, `sqNum = 0`).
3. **`Details (ACSI Investigation)` Pane:**
   - **`Details`:** Shows `ACSI model class`, service name (`SendGOOSEMessage`, `SelectWithValue`, `Operate`, `InformationReport`), MAC/IP addresses, UTC timestamp, `Duration`, and frame size.
   - **`Request / Payload`:** Decodes `gocbRef`, `goID`, `APPID`, `stNum`, `sqNum`, `Simulation`, `ConfRev`, `TAL`, `Entries`, or MMS Report fields (`RptID`, `OptFlds`, `EntryID`, `Inclusion-bitstring`, `ReasonCode`).
   - **`Response`:** Confirms IED response (`Success` or `DataAccessError`).

### 6.2. `Live GOOSE Matrix` (Real-Time Stream Health)
Switch to the **`📡 Live GOOSE Matrix`** sub-tab to monitor GOOSE streams grouped by `gocbRef`:

![Live GOOSE Matrix Tab](images/09_sniffer_live_goose_matrix.png)
*Figure 10: Live GOOSE Matrix monitoring streams by `gocbRef` with stNum, sqNum, TAL, Δt, Sim, Frames, and real-time anomaly alerts.*

- Columns: `Status` (`OK` / `WARN`), `gocbRef`, `APPID`, `Source MAC`, `stNum`, `sqNum`, `TAL(ms)`, `Δt`, `Sim`, `NdsCom`, `Frames`, `AllData (Live)`, and `Alerts / Warnings`.
- Automatically detects **lost `sqNum` frames**, **duplicates/out-of-order**, **`stNum` jumps/reversals**, **`ConfRev` changes**, **`NdsCom=true`**, **`Simulation=true`**, and **`TAL` timeouts**.

### 6.3. Wireshark `.pcap` Interoperability
- **📤 Export PCAP:** Save captured traffic to standard **Libpcap (`.pcap`)** for Wireshark or commissioning reports.
- **📥 Import PCAP:** Open `.pcap` files from substation switch port-mirroring or Wireshark for offline ACSI decoding in IEDProbe.

---

## 7. Troubleshooting Common Issues

| Symptom | Common Cause | Resolution |
| :--- | :--- | :--- |
| **Cannot capture GOOSE from physical relays** | Layer 2 Capture Driver not installed or wrong NIC selected (e.g., Wi-Fi instead of LAN) | Install **Npcap** (with *WinPcap API-compatible Mode*) → open **⚙ Network Config** → select the `● UP` Ethernet adapter → **Stop** and **Start** Analyzer again |
| **Error assigning static substation IP in Simulator** | IEDProbe is not running as Administrator | Click **Restart as Admin...** in `Select IEDs to Simulate` or `Listen IP Not Found Locally`, or use **127.0.0.1** |
| **Analyzer table scrolls too fast with GOOSE frames** | Relays retransmit GOOSE heartbeats every 1–2s | Toggle **off `Retrans.`** on the Analyzer filter bar |
| **Imported Wireshark `.pcapng` shows no packets** | IEDProbe supports standard **`.pcap` (Libpcap)** format | In Wireshark choose *File → Save As* and select **Wireshark/tcpdump/... - pcap** |
| **Browser disconnects unexpectedly from IED** | Cable disconnect or IED reboot | Badge turns `ON → OFF` (red). Once network recovers, click **`↻ Reconnect`** to restore the session without losing your tree or Activity Monitor |
