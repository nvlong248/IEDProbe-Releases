# IEDProbe — IEC 61850 Engineering, Commissioning & Simulation Tool

[![Download Latest Release](https://img.shields.io/github/v/release/nvlong248/IEDProbe-Releases?label=Download%20IEDProbe&color=0E4D8A)](https://github.com/nvlong248/IEDProbe-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-blue)](https://iedprobe.dpdns.org/)
[![Standard](https://img.shields.io/badge/IEC%2061850-Ed.1%20%2F%20Ed.2%20(2007B)-15803D)](https://iedprobe.dpdns.org/)

**IEDProbe** is an all-in-one **IEC 61850 engineering, testing, commissioning, and simulation tool** for Windows x64, purpose-built for protection relay engineers, substation automation specialists, and SCADA/HMI integrators (110kV–500kV).

🌐 **Official Website & 30-Day Free Trial:** https://iedprobe.dpdns.org/  
📥 **Latest Windows Installer (`v2.0.3`):** https://github.com/nvlong248/IEDProbe-Releases/releases/latest  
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

4. **Sniffer, Deep ACSI Dissector & Live GOOSE Matrix**
   - Captures Layer 2 GOOSE (`EtherType 0x88B8`) + MMS TCP/102 alongside internal Virtual Substation Bus traffic.
   - Deep decoding of `InformationReport`, `SBOw/Operate`, `SetRCBValues`, and `GOOSE` payloads.
   - Real-time **Live GOOSE Matrix** (`stNum`, `sqNum`, `TAL`, `Δt`, anomaly alerts) and Wireshark `.pcap` Import/Export.

---

## Installation (Windows 10 / 11 64-bit)

1. Download `IEDProbe_Setup_2.0.3.exe` from the [Latest Release](https://github.com/nvlong248/IEDProbe-Releases/releases/latest).
2. Verify the **SHA-256** checksum (`f05aea8df42924bd678b90ad47dc109e5117cddf6742472bbb9d8c392703f201` or check `.sha256` asset).
3. Run the installer (if Windows SmartScreen appears, click **More info → Run anyway**).
4. Launch **IEDProbe** and activate a **30-Day Free Trial** at https://iedprobe.dpdns.org/.

---

## Keywords

`IEC 61850`, `IEC 61850 Tool`, `IEC 61850 Simulator`, `IED Simulator`, `MMS Client TCP 102`, `GOOSE Sniffer`, `Live GOOSE Matrix`, `SCL Editor`, `SCD Simulator`, `Substation Automation`, `SCADA Commissioning`, `Protection Relay Testing`, `PCAP Analyzer`


