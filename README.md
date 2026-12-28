# IEDProbe — IEC 61850 Engineering, Commissioning & Simulation Tool

[![Download Latest Release](https://img.shields.io/github/v/release/nvlong248/IEDProbe-Releases?label=Download%20IEDProbe&color=0E4D8A)](https://github.com/nvlong248/IEDProbe-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-blue)](https://iedprobe.io.vn/)
[![Standard](https://img.shields.io/badge/IEC%2061850-Ed.1%20%2F%20Ed.2%20(2007B)-15803D)](https://iedprobe.io.vn/)

**IEDProbe** is an **Interactive IEC 61850 Browser, IED Simulator & Traffic Analyzer** for Windows x64, purpose-built for protection relay engineers, substation automation specialists, and SCADA/HMI integrators (110kV–500kV).

🌐 **Official Website & 30-Day Free Trial:** https://iedprobe.io.vn/  
📥 **Latest Windows Installer (`v2.3.0`):** https://github.com/nvlong248/IEDProbe-Releases/releases/latest  
📖 **User Manual (English):** [Markdown](docs/IEDProbe_User_Manual_EN.md) | [PDF](docs/IEDProbe_User_Manual_EN.pdf)  
📖 **Tài liệu Hướng dẫn (Tiếng Việt):** [Markdown](docs/IEDProbe_User_Manual_VI.md) | [PDF](docs/IEDProbe_User_Manual_VI.pdf)  
📧 **Support & Licensing:** iedprobeteam@gmail.com

---

## Core Workspaces & Capabilities

1. **Browser & Device Discovery (MMS TCP/102)**
   - Live self-description discovery (`GetNameList`, `GetVariableAccessAttributes`) or Fast Connect from `.scd`, `.cid`, `.icd`, and `.iid` files.
   - Customizable ISO/OSI & MMS selectors (`TSEL`, `SSEL`, `PSEL`, `AP-Title`, `AE-Qualifier`).
   - Direct Operate & Select-Before-Operate (`SBOw`), BRCB/URCB enablement with lock indicator, in-place Reconnect, and drag-and-drop Activity Monitor.
   - Export XSD-validated **SCL (Ed.1 / Ed.2 2007B)** for SCADA/HMI and 1-click **Signal List CSV** (UTF-8 BOM) for Excel.

2. **Multi-IED Simulator (SCD / CID / ICD)**
   - Simulate multiple IEDs simultaneously with per-IED IP, Subnet Mask, TCP Port, and Time Zone.
   - Temporary adapter IP auto-assignment with automatic DHCP restoration on exit.
   - Per-instance BRCB client ownership, 100-message ring buffer, and `EntryID` replay on reconnect.

3. **3-Phase Measurement & Sequence Simulator**
   - **Measurement Simulator:** Auto-maps 14 `MMXU` values (`Ua..Uc`, `Uab..Uca`, `Ia..Ic`, `f`, `cosφ`, `P`, `Q`, `S`) with editable **Angle φ (deg)**, **Realistic Test Set** mode (per-channel offsets, Gaussian micro-noise, 200 ms RMS settling soft-ramp, `0 Hz` on undervoltage), **Sync Angles & Derived** (`ang.f`, per-phase `W/VAr/VA/PF`, `PhV.neut`/`A.neut`, `MSQI`, `MMTR`), `cVal ↔ instCVal` sync, and `Test Set (Micro-Jitter)` / `Random` / `Sine Wave` / `Auto-Ramp`.
   - **Sequence Simulator:** Timed multi-step `Latch` / `Pulse` fault & control scenarios with `Initial ↔ Target` values, auto-revert on Stop, Loop, and JSON Export/Import.

4. **Analyzer, Deep ACSI Dissector, GOOSE Matrix, Data Flow, Explore GOOSE, System Checker & GOOSE Performance**
   - Captures Layer 2 GOOSE (`EtherType 0x88B8`) + MMS TCP/102 alongside internal Virtual Substation Bus traffic, with quick NIC selector, auto-saved NIC preference, and `Hide IEDProbe TX` filter.
   - Deep decoding of `InformationReport`, `SBOw/Operate`, `SetRCBValues`, and `GOOSE` payloads, plus Wireshark `.pcap` Import/Export.
   - **Dual Publisher / Subscriber Live GOOSE Matrix:** Tracks `stNum`, `sqNum`, `TAL`, `Δt`, `AllData` changes when `stNum` is unchanged, subscriber health, and full `Details` inspection.
   - **Data Flow View:** Interactive IED communication topology with `.scd` seeding, circular/grid auto-layout for large substations, hover/click edge highlighting, and zoom-aware labels.
   - **Explore GOOSE:** Time-synchronized multi-signal waveform viewer with `All / 10s / 30s / 60s / 5m / 15m` windows and edge-snapping `T1 / T2` measurement cursors.
   - **System Checker (Partial):** Read-only `.scd` vs. live IED/network audit (rate-limited `≤ 20 req/s`) with per-IED `PASS / WARN / FAIL` rows (`Reachability`, `Identify`, `LD`, `ConfRev`, `AllData`). *(Partial scope: no `bType` check, no extra-LD check, LN/DO/DA spot-check only, no MAC/VLAN comparison.)*
   - **GOOSE Performance:** NIC Self-Check (persistent per-NIC cache), configurable Ping-Pong (`SCD` picker + `Simulation` safety guard + FAT/SAT traceability), Avalanche Storm (spin pacing), Redundancy (`PRP/HSR` Dual-NIC TX/RX & Lab Codec), and Emergency Stop (`< 5 ms` on ASIX AX88179; AR8171 may exceed `5 ms` during kernel Transmit stalls; SW timestamps are indicative only).

---

## Installation (Windows 10 / 11 64-bit)

1. Download `IEDProbe_Setup_2.3.0.exe` (58.36 MB) from the [Latest Release](https://github.com/nvlong248/IEDProbe-Releases/releases/latest).
2. Verify the **SHA-256** checksum (`c010ab62255e0104aa5dd45cbc2d9260ea9f4eb7e4d330e4841a6abb032cfc37` or check `.sha256` asset).
3. Run the installer (if Windows SmartScreen appears, click **More info → Run anyway**).
4. Launch **IEDProbe** and activate a **30-Day Free Trial** at https://iedprobe.io.vn/.

---

## Keywords

`IEC 61850`, `IEC 61850 Tool`, `IEC 61850 Simulator`, `IED Simulator`, `MMS Client TCP 102`, `GOOSE Analyzer`, `Live GOOSE Matrix`, `SCL Editor`, `SCD Simulator`, `Substation Automation`, `SCADA Commissioning`, `Protection Relay Testing`, `PCAP Analyzer`


