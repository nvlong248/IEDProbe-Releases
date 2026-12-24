# Tài liệu Hướng dẫn Sử dụng — IEDProbe (v2.2.0)

**IEDProbe** là phần mềm kỹ thuật, thí nghiệm và mô phỏng chuẩn **IEC 61850** dành cho kỹ sư bảo vệ, tự động hóa và tích hợp SCADA/HMI tại trạm biến áp. Toàn bộ ảnh minh họa trong tài liệu này được trích xuất trực tiếp từ quá trình vận hành thực tế trên dữ liệu cấu hình trạm biến áp chuẩn IEC 61850.

---

## Mục lục
1. [Cài đặt, Kích hoạt Bản quyền & Yêu cầu Hệ thống](#1-cài-đặt-kích-hoạt-bản-quyền--yêu-cầu-hệ-thống)
2. [Không gian làm việc 1: Màn hình Start](#2-không-gian-làm-việc-1-màn-hình-start)
3. [Không gian làm việc 2: Browser & Activity Monitor](#3-không-gian-làm-việc-2-browser--activity-monitor)
4. [Không gian làm việc 3: IED Simulator (Đơn & Đa IED)](#4-không-gian-làm-việc-3-ied-simulator-đơn--đa-ied)
5. [Measurement, Sequence & Logic Simulator](#5-measurement-sequence--logic-simulator)
6. [Không gian làm việc 4: Analyzer, Live GOOSE Matrix & PCAP](#6-không-gian-làm-việc-4-analyzer-live-goose-matrix--pcap)
7. [Xử lý Sự cố Thường gặp](#7-xử-lý-sự-cố-thường-gặp)

---

## 1. Cài đặt, Kích hoạt Bản quyền & Yêu cầu Hệ thống

### 1.1. Yêu cầu hệ thống
- **Hệ điều hành:** Windows 10 hoặc Windows 11 (64-bit).
- **Driver mạng (tùy chọn khi dùng GOOSE L2 trên NIC thật):** **Npcap** hoặc **Wireshark** (người dùng tự cài riêng từ trang chủ chính thức; `IEDProbe` không đóng gói sẵn driver bên thứ ba). Không cần driver này khi dùng MMS TCP/102 hoặc Virtual Bus nội bộ.
  - Nếu **có Layer 2 Capture Driver**: Bắt và phát trực tiếp gói tin GOOSE Layer 2 (`EtherType 0x88B8`) trên card mạng Ethernet vật lý kết nối vào Switch trạm biến áp.
  - Nếu **chưa cài Layer 2 Capture Driver**: Phần mềm vẫn hoạt động đầy đủ với giao thức MMS TCP/102 và **Virtual Substation Bus** nội bộ giữa **Browser ↔ Simulator**.

### 1.2. Kích hoạt bản quyền
- Ở lần khởi chạy đầu tiên, cửa sổ **License Activation** sẽ hiển thị **Machine ID** của máy.
- Nhập **License Key** được cấp và bấm **Activate**.
- Bấm nút **🔑 License** (góc trên bên phải thanh tiêu đề) bất kỳ lúc nào để xem thông tin chủ sở hữu, loại bản quyền, ngày hết hạn hoặc **Deactivate License** (gỡ bỏ bản quyền đã lưu trên máy hiện tại). Lưu ý: mỗi License Key được cấp gắn cố định với `Machine ID` phần cứng của từng máy; khi cài đặt trên máy tính khác, cần gửi `Machine ID` của máy mới cho nhà cung cấp để được cấp khóa tương ứng.

---

## 2. Không gian làm việc 1: Màn hình Start

Khi mở IEDProbe, màn hình **Start** hiển thị toàn bộ lối tắt thao tác nhanh, trạng thái card mạng và lịch sử làm việc gần đây.

![Màn hình Start của IEDProbe](images/01_start_view.png)
*Hình 1: Màn hình Start — Quick Start, danh sách Network Adapters (Layer 2 Capture Driver Active) và Recently Opened Files & IEDs.*

### Các khu vực chính trên màn hình Start
1. **Thanh điều hướng trên cùng (Top Brand Bar):**
   - Chuyển đổi nhanh giữa 4 thẻ: **Start**, **Browser**, **Simulator**, **Analyzer**.
   - Nút **⚙ Network Config**: Chọn card mạng vật lý dùng cho GOOSE Publisher và Analyzer.
   - Chỉ báo **Layer 2 Capture Driver: Active / Virtual Bus**: Cho biết trạng thái driver bắt gói Layer 2.
2. **Nhóm Quick Start:**
   - **📂 Open SCL File (.icd/.cid/.scd):** Nạp file cấu hình trạm vào thẻ **Browser** để tra cứu cây dữ liệu offline hoặc kết nối nhanh.
   - **🔍 Discover / Connect IED (TCP 102):** Mở hộp thoại kết nối trực tiếp tới IED qua địa chỉ IP.
   - **▶ Simulate IED from SCL:** Nạp file `.scd`/`.cid`/`.icd` để khởi chạy giả lập IED (hỗ trợ chọn nhiều IED cùng lúc).
   - **📡 Open Analyzer (MMS + GOOSE):** Chuyển thẳng sang thẻ phân tích gói tin.
3. **Available Devices / Network Adapters:**
   - Liệt kê các card mạng trên máy tính kèm trạng thái liên kết (`●` đang kết nối / `○` ngắt kết nối), địa chỉ IP và tốc độ đường truyền.
4. **Recently Opened Files & IEDs:**
   - Lưu lịch sử các file SCL (`SCL`), phiên mô phỏng (`SIM`) và IED đã kết nối (`IED`). **Double-click** vào bất kỳ dòng nào để mở lại hoặc kết nối lại ngay lập tức.

---

## 3. Không gian làm việc 2: Browser & Activity Monitor

Thẻ **Browser** đóng vai trò là một **IEC 61850 MMS Client** chuyên nghiệp, cho phép kết nối thiết bị thật qua TCP Port 102 hoặc mở file SCL để phân tích và xuất hồ sơ tín hiệu.

### 3.1. Kết nối tới IED (Discover / Fast Connect)
Bấm **🔍 Discover IED** trên thanh công cụ Browser (hoặc từ màn hình Start) để mở hộp thoại **Connect to IEC 61850 IED**:

![Hộp thoại Discover / Connect IED](images/07a_connect_ied_dialog.png)
*Hình 2: Hộp thoại kết nối IED qua TCP/102 với tùy chọn Fast Connect SCL và Advanced OSI / MMS Settings.*

- **IP Address & MMS Port (TCP):** Nhập địa chỉ IP thực của rơ-le/BCU hoặc IP của IED đang được mô phỏng trên card mạng (ví dụ `172.31.78.28`), cổng mặc định `102`.
- **Fast Connect SCL (tùy chọn):** Đính kèm file `.scd`/`.cid` để bỏ qua bước quét `GetNameList` chậm trên mạng, đồng thời giữ nguyên mô tả chuẩn từ file thiết kế. Nếu chọn file `.scd` đa IED, phần mềm sẽ tự điền IP và cho phép chọn đúng IED cần kết nối.
- **Advanced OSI / MMS Settings:** Mở rộng để tinh chỉnh `OSI-TSEL`, `OSI-SSEL`, `OSI-PSEL`, `OSI-AP-Title`, `OSI-AE-Qualifier`, `Connect Timeout` và `Max MMS PDU / COTP TPDU` khi kết nối các thiết bị đặc thù.

### 3.2. Khám phá cây dữ liệu, Tìm kiếm & Giám sát trực tiếp
Sau khi kết nối thành công (hoặc mở file SCL), IED hiển thị trạng thái **`ON`** màu xanh lá trên cây điều hướng bên trái.

![Browser kết nối trực tiếp tới IED mô phỏng qua IP thực](images/02_browser_yen_dung_tree.png)
*Hình 3: Thẻ Browser đang kết nối trực tiếp tới IED qua địa chỉ IP thực (`172.31.78.28:102`) — hiển thị cây Logical Devices, Reports, DataSets và GOOSE.*

1. **Thanh công cụ Ribbon:**
   - **📂 Open SCL / 💾 Save SCL:** Mở file SCL mới hoặc xuất lại mô hình IED ra file SCL chuẩn **IEC 61850-6 Edition 1 / Edition 2 (2007B)** tương thích với các hệ thống SCADA (EcoSUI, MicroSCADA, SYS600).
   - **📑 Export Signals (CSV):** Xuất toàn bộ điểm tín hiệu trong `DataSet` / `Report` / `GOOSE` (`IED, LD, LN, DO, DA, FC, CDC, BType, Reference, MMS_Reference, Description, DataSet, ControlBlock...`) ra file CSV chuẩn **UTF-8 BOM** mở trực tiếp trên Excel.
   - **↻ Reconnect:** Kết nối lại tại chỗ khi mất kết nối mạng, giữ nguyên cây dữ liệu và các tín hiệu đang ghim trong Activity Monitor.
   - **▶ Simulate IED:** Chuyển nhanh mô hình IED đang mở sang tab **Simulator** để giả lập.
   - **↻ Read / ✎ Write / ⚡ Control (SBO/Direct):** Đọc giá trị mới nhất, ghi giá trị tham số hoặc thực hiện lệnh điều khiển máy cắt/dao cách ly theo trình tự **Direct Operate** hoặc **Select-Before-Operate (`SBOw → Operate / Cancel`)** (có tùy chọn cờ `Test`, `Synchrocheck`, `Interlock`).
   - **📋 Enable Report / 📡 Subscribe GOOSE:** Kích hoạt **BRCB / URCB** (kèm General Interrogation — GI). Các `ReportControlBlock` đang được kích hoạt/khóa bởi client sẽ hiển thị **biểu tượng ổ khóa nhỏ màu cam** bên cạnh tên trên cây dữ liệu.
2. **Tìm kiếm nhanh trên cây (Left-Pane Search):**
   - Gõ từ khóa vào ô **`🔍 Search IED / LN / DO...`** để lọc tức thì Logical Node hoặc Data Object trên cây điều hướng (rất hữu ích với file SCD lớn có hàng chục IED). Khi mở file > 2 IED, thanh nút **Expand All / Collapse All** sẽ tự động xuất hiện.
3. **Activity Monitor (Cột bên phải):**
   - Kéo-thả bất kỳ `DataObject`, `DataAttribute`, `Report` hoặc `GOOSE` từ cây/bảng giữa sang khung **Activity Monitor** để theo dõi giá trị thay đổi theo chu kỳ (`Poll: 1s / 2s / 5s / Off`).
   - Khung **Activity Log (Live Value Changes)** bên dưới ghi nhận mọi biến động giá trị theo thời gian thực.

> **Mẹo thao tác nhanh:** Click chuột phải vào tên IED trên cây Browser để mở menu ngữ cảnh: *Reconnect/Connect*, *Disconnect*, *Simulate IED*, *Save SCL...*, *Export Signals (CSV)...*, *Close IED*.

---

## 4. Không gian làm việc 3: IED Simulator (Đơn & Đa IED)

Thẻ **Simulator** biến máy tính thành một hoặc nhiều thiết bị IED thật hoạt động đồng thời trên mạng (lắng nghe TCP MMS Port 102 và phát gói GOOSE Layer 2 `0x88B8`).

### 4.1. Khởi tạo mô phỏng từ file SCD (Hỗ trợ Multi-IED)
Khi bấm **▶ Simulate IED from SCL** (hoặc **Load SCL to Simulate** trong thẻ Simulator) và chọn file `.scd` đa thiết bị, hộp thoại **Select IEDs to Simulate** sẽ xuất hiện:

![Hộp thoại chọn đa IED để mô phỏng từ file SCD với Auto-assign IP](images/03_simulator_multi_ied_dialog.png)
*Hình 4: Hộp thoại Select IEDs to Simulate (chế độ Administrator) — bật tùy chọn `Auto-assign IP(s) to adapter` để tự động gán IP thực từ SCD lên card mạng và tự gỡ khi dừng.*

- **Chọn IED:** Tick chọn một hoặc nhiều IED cần giả lập (dùng ô **Filter** hoặc nút **Select All / Deselect All** để lọc nhanh).
- **Cấu hình mạng & Thời gian:**
  - Mặc định phần mềm đọc sẵn `Listen IP` và `Subnet Mask` từ mục `<Communication>` của file SCD.
  - **Time zone:** Tùy chỉnh múi giờ cho IED mô phỏng (mặc định theo múi giờ máy tính `(UTC+07:00) Bangkok, Hanoi, Jakarta`).
  - **Auto-assign IP(s) to adapter:** Nếu muốn máy tính nhận đúng địa chỉ IP trạm (ví dụ `172.31.78.94`) để SCADA ngoài kết nối vào, tick tùy chọn này (yêu cầu quyền **Administrator** — bấm **Restart as Admin...** nếu chưa chạy quyền Admin). Khi thoát IEDProbe, phần mềm tự động gỡ IP tạm và **khôi phục lại cấu hình DHCP** ban đầu cho card mạng.
- Bấm **Start Selected (N)** để khởi chạy.

### 4.2. Xử lý khi Listen IP chưa được gán trên máy
Nếu IP cấu hình trong file SCD chưa tồn tại trên card mạng máy tính và bạn chưa bật *Auto-assign IP*, IEDProbe sẽ mở hộp thoại **Listen IP Not Found Locally**:

![Hộp thoại xử lý Listen IP chưa được gán trên máy](images/03b_unassigned_ip_dialog.png)
*Hình 5: Hộp thoại Listen IP Not Found Locally cho phép chuyển nhanh sang `127.0.0.1` hoặc tự gán IP lên card mạng.*

- **Use 127.0.0.1 (Loopback):** Chạy mô phỏng cục bộ trên `127.0.0.1` (tự động cấp phát cổng `102`, `10102`, `10103`... nếu chọn nhiều IED).
- **Auto-assign IP to network adapter:** Chọn card mạng đích và khởi động lại với quyền Administrator để tự gán IP.

### 4.3. Vận hành Simulator & Thay đổi giá trị trực tiếp

![Giao diện Simulator đang chạy mô phỏng IED với IP tự gán trên card mạng](images/04_simulator_live_activity.png)
*Hình 6: Thẻ Simulator đang vận hành IED trên đúng IP cấu hình (`172.31.78.28:102`) ở trạng thái `[Running]`, nhật ký ghi nhận đã tự động gán IP tạm lên card mạng.*

- **Thay đổi giá trị tín hiệu:** Chọn Logical Device / Logical Node ở cây bên trái, sau đó **double-click** vào một dòng trong bảng giữa (hoặc bấm **Toggle / Edit Value**):
  - Biến `BOOLEAN`: Tự động đảo `true ↔ false`.
  - Biến `Dbpos` (vị trí máy cắt/dao cách ly `Pos.stVal`): Mở hộp thoại chọn đủ 4 trạng thái chuẩn (`on`, `off`, `intermediate`, `faulty`).
  - Biến `Enum` (`Mod`, `Beh`, `Health`, `dirGeneral`...): Mở danh sách chọn giá trị chuẩn theo `<EnumType>` trong SCL.
  - Biến số (`FLOAT32`, `INT32`, `INT64`, `INT128`): Nhập trực tiếp giá trị mới.
- **Tự động phát Report & GOOSE:** Ngay khi giá trị thay đổi, Simulator tự cập nhật timestamp `t`, tăng `stNum` phát burst GOOSE và gửi `InformationReport` tới tất cả SCADA/Browser đang bật Report.
- **Cơ chế BRCB Ring-Buffer 100 bản tin:** Mỗi instance BRCB lưu riêng **100 bản tin** gần nhất ngay cả khi client mất kết nối tạm thời và tự động phát bù khi client kết nối lại kèm `EntryID` cũ.

---

## 5. Measurement, Sequence & Logic Simulator

Trong thanh công cụ của thẻ **Simulator**, IEDProbe cung cấp 3 công cụ chuyên sâu để thử nghiệm đo lường 3 pha, kịch bản chuỗi sự kiện tự động và mô phỏng logic điều kiện kiểu PLC.

### 5.1. Measurement Simulator (Mô phỏng Đo lường 3 Pha)
Bấm **📊 Measurement Simulator** để mở cửa sổ mô phỏng đồng bộ 14 đại lượng đo lường (`Ua, Ub, Uc, Uab, Ubc, Uca, Ia, Ib, Ic, f, cosφ, P, Q, S`):

![Cửa sổ Measurement Simulator tự động ánh xạ các biến đo lường MMXU](images/05_measurement_simulator.png)
*Hình 7: Cửa sổ Measurement Simulator (v2.0.2) — tự động nhận diện biến đo lường `MMXU`, ô nhập góc pha `Angle φ (deg)`, chế độ `Realistic Test Set`, đồng bộ biến phái sinh `Sync Angles & Derived`, `Test Set (Micro-Jitter)` và `Deadband Filter`.*

- **Auto-Map MMXU & Browse:** Tự động nhận diện các biến đo lường `MMXU` trong IED (ưu tiên `PriMMXU` > `SecMMXU`), hoặc bấm **Browse** ở một pha bất kỳ (ví dụ `Ua`) để phần mềm tự suy luận nốt các pha còn lại (`Ub`, `Uc`).
- **Preset & Nhập liệu hai chiều (bao gồm `Angle φ`):** Chọn nhanh cấp điện áp mẫu tại ô **Preset** (ví dụ `220 kV`, `110 kV`, `22 kV`), bật **Balanced 3-Phase**, **Sync Uph ↔ Ull** và **Auto-calculate P, Q, S from U, I, cosφ**. Đặc biệt, có thể nhập trực tiếp góc pha tại ô **`Angle φ (deg)`** (`-180°..+180°`, dương = cảm kháng `+Q`, âm = dung kháng `−Q`) để phần mềm tự tính ngược `cosφ`, `Ind/Cap` và `P, Q, S`.
- **🎯 Realistic Test Set (Mặc định bật):** Mô phỏng sát hành vi bơm bằng hợp bộ thử nghiệm thật — tự động thêm offset hiệu chuẩn cực nhỏ theo từng kênh (`±0.05%` biên độ, `±0.05°` góc pha), nhiễu Gaussian độc lập 3 pha, ổn định tần số `±0.0015 Hz`, tự đưa `Frequency → 0 Hz` khi mất áp (`Zero`), và cửa sổ **Soft-Ramp 200 ms** (3 bước quá độ RMS) khi thay đổi giá trị đột ngột.
- **🔗 Sync Angles & Derived + Sync `cVal ↔ instCVal`:** Tự động dò và bơm đồng bộ góc pha (`ang.f`), công suất & hệ số công suất từng pha (`W/VAr/VA/PF .phsA/B/C`), trung tính (`PhV.neut`, `A.neut`), thành phần đối xứng `MSQI` (`SeqV/SeqA .c1/c2/c3`), tích lũy điện năng `MMTR` (`TotWh`, `SupWh`, `DmdWh`, `TotVArh`, `TotVAh`), và đồng bộ song song `cVal/mag ↔ instCVal/instMag` (hiển thị số biến phái sinh ở badge **`Derived`**).
- **Auto-Fluctuate / Ramp & 🎚 Deadband Filter (`DB %`):** Tick chọn ở thanh dưới cùng để tự động biến thiên giá trị theo chế độ **`Test Set (Micro-Jitter)`**, **`Random (±%)`**, **`Sine Wave (±%)`** hoặc **`Auto-Ramp (±%)`** theo biên độ `%` và chu kỳ giây `(s)`. Khi bật **`Deadband Filter`** (mặc định `0.1%`), giá trị tức thời (`instCVal`/`instMag`) vẫn biến thiên liên tục, nhưng chỉ những biến vượt ngưỡng deadband mới cập nhật `cVal`/`mag`, làm mới timestamp `t` và phát MMS Report `dchg` lẻ tẻ như rơ-le thật.
- Bấm **▶ Apply Values to Simulator** (hoặc bật **Live Auto-Apply**) để đẩy toàn bộ 14 giá trị thành một gói cập nhật duy nhất.

### 5.2. Sequence Simulator (Mô phỏng Kịch bản Chuỗi TreeGrid)
Bấm **⚡ Sequence Simulator** để tạo chuỗi sự kiện đóng/cắt hoặc sự cố nhiều bước dạng **TreeGrid cha/con** theo thời gian chính xác:

![Cửa sổ Sequence Simulator](images/06_sequence_simulator.png)
*Hình 8: Cửa sổ Sequence Simulator — thiết lập kịch bản TreeGrid cha/con với nhiều tín hiệu lên cùng timestamp trong mỗi Step, Latch / Pulse và Export/Import JSON.*

- **Cấu trúc TreeGrid Cha/Con (Nhiều biến cùng timestamp):**
  - Mỗi **Step cha** (`#1`, `#2`, …) đại diện cho **1 mốc thời điểm (timestamp)** duy nhất và có ô **`Next Delay (ms)`** để chờ trước khi chuyển sang Step kế tiếp.
  - Bấm **`➕ Add Step`** để tạo bước mới, sau đó bấm **`➕ Add Signal`** (hoặc nút **`+ Signal`** ngay trên dòng Step) hay **`➕ Add Multi`** (giữ `Ctrl`/`Shift` để chọn nhiều `DataAttribute` cùng lúc) để thêm nhiều biến con vào cùng Step. Khi chạy, toàn bộ biến con trong Step **lên giá trị đồng thời tại đúng 1 timestamp** (đồng bộ thuộc tính `t`, gom 1 bản tin MMS Report `TimeOfEntry` và 1 GOOSE `StNum` + `t`).
  - Dùng **`⤢ Expand All` / `⤡ Collapse All`** (hoặc nút `▾/▸` ở từng Step) để đóng/mở nhanh danh sách tín hiệu con; khi thu gọn, Step vẫn hiển thị badge số lượng tín hiệu (`N signals · Same Timestamp`) và preview rút gọn.
- **Initial Value ↔ Target Value:** Thiết lập giá trị ban đầu và giá trị mục tiêu cho từng tín hiệu con (dùng nút **`⇄`** để đảo nhanh).
- **Trộn `Latch` / `Pulse` trong cùng Step:**
  - **`Latch`:** Chuyển sang `Target Value` và giữ nguyên trạng thái.
  - **`Pulse`:** Chuyển sang `Target Value` trong khoảng thời gian **`Pulse (ms)`**, sau đó tự động hoàn nguyên về `Initial Value` (các biến có cùng `Pulse (ms)` sẽ cùng nhả về tại 1 timestamp) trước khi Step đếm **`Next Delay (ms)`**.
- **Loop & Stop an toàn:** Tick **Loop** để chạy lặp vòng tròn. Khi bấm **⏹ Stop**, toàn bộ biến tham gia kịch bản tự động hoàn nguyên về `Initial Value` tại cùng 1 mốc thời gian (cột Status báo `Stopped (Reverted)`).
- **Export / Import Config:** Lưu và nạp kịch bản phân cấp (`Steps[].Signals[]`) ra file `.json` để tái sử dụng cho các đợt thí nghiệm sau.

### 5.3. Logic Simulator (Mô phỏng Mạch Logic PLC & Liên động Đa IED)
Bấm **🧩 Logic Simulator** (nằm bên phải nút **⚡ Sequence Simulator**) để thiết kế và chạy **sơ đồ khối hàm FBD chuẩn IEC 61131-3** hoạt động như một PLC thu nhỏ trên toàn bộ các IED đang **Running** trong Simulator:

![Cửa sổ Logic Simulator](images/06b_logic_simulator.png)
*Hình 8b: Cửa sổ Logic Simulator — các khối FB gọn gàng với thẻ `+ DA` và badge giá trị thời gian thực đặt bên ngoài khối, bộ giải mã `DBPOS Conv` 2-bit→4×1-bit và nhật ký thực thi trực tiếp.*

#### 5.3.1. Quy trình sử dụng chi tiết
1. **Khởi chạy IED giả lập:** Đảm bảo có ít nhất 1 IED đang ở trạng thái **Running** trong thẻ **Simulator**, sau đó bấm **🧩 Logic Simulator** (hoặc chuột phải lên node IED → **Logic Simulator...**).
2. **Thêm & Sắp xếp khối FB:** Bấm chọn khối trong bảng **PLC Function Blocks** bên trái để đặt lên vùng vẽ (tự động bám lưới). Kéo thả để di chuyển khối; dùng `Ctrl + Cuộn chuột` hoặc **`🔍- / 100% / 🔍+`** để thu phóng (`50%–180%`), hoặc nạp nhanh mạch mẫu từ **`📋 Templates ▾`** (*Overcurrent Delay Trip*, *Interlock Latch*, *Threshold Alarm*).
3. **Nối dây giữa các khối:** Kéo từ chấm tròn **Output** (bên phải khối nguồn) sang chấm tròn **Input** (bên trái khối đích) để vẽ đường cong Bezier. Hệ thống hỗ trợ **vòng lặp hồi tiếp (feedback loop)** như mạch tự giữ bằng cách đọc giá trị đầu ra của chu kỳ quét trước.
4. **Click trực tiếp vào chân Input / Output để Browse & Gán DA:**
   - Mọi chân hỗ trợ gán biến đều có thẻ **`+ DA`** đặt **bên ngoài** khối FB và nối với chân bằng đoạn nối ngang (giúp khối FB luôn gọn gàng, không bị che khuất).
   - Click trực tiếp vào nút **`+ DA`** (hoặc thẻ DA đã gán) để mở hộp thoại **Select DataAttribute**, chọn IED nguồn/đích tại **`Target IED (Running)`** (chỉ liệt kê các IED đang chạy) và chọn bất kỳ `DataAttribute` lá nào.
   - Khi một chân Input đã được nối dây từ khối khác, thẻ `+ DA` của chân đó tự động ẩn để sơ đồ sạch sẽ.
5. **Cấu hình tham số, Hằng số & Ánh xạ giá trị (Bảng Properties bên phải):**
   - Chọn một khối để chỉnh **`Block Label`**, **`Input Pins (2–8)`** cho các cổng logic nhiều ngõ vào, **`Preset Time PT (ms)`** cho Timer, **`Pulse Duration (ms)`** cho `CTRL Oper`, **`Fixed EN = TRUE (Always Run)`** cho nhóm `MATH`, **`Step Size (±)`** cho `INC/DEC`, hoặc **`Operator / Threshold / Hysteresis`** cho khối so sánh `CMP`.
   - Chọn một chân để bật/tắt **`Invert Pin Logic (Negate ●)`**, nhập **`Constant Value`** (hằng số cho chân Input khi không nối dây/DA), đặt **`Active When`** (điều kiện `TRUE` của ngõ vào, ví dụ `on` hoặc `true`), hoặc đặt **`Write Value when TRUE`** / **`Write Value when FALSE`** (có nút `✏` chọn nhanh cho `BOOLEAN`, `Dbpos`, `Enum`).
6. **Chạy PLC & Giám sát giá trị thời gian thực:**
   - Chọn chu kỳ quét **`Scan (ms)`** (`20`, `50`, `100`, `200`, `500 ms`) rồi bấm **`▶ Run PLC`** (hoặc **`⏭ Step`** để chạy từng 1 chu kỳ quét, **`↻ Reset`** để xóa trạng thái timer/latch/counter).
   - **Giám sát trực tiếp (Live Monitoring):** Dây nối có tín hiệu `TRUE` chuyển xanh lá (dây `Numeric` màu xanh dương), Timer hiển thị thanh tiến trình `ET / PT ms`, và mọi thẻ bên ngoài hiển thị **badge giá trị thời gian thực** (`on`, `off`, `true`, `false`, `450.5`, `EN = TRUE` hoặc `= Constant`) ngay bên cạnh tên DA. Mọi thay đổi ngõ ra được ghi vào **Logic Execution Log** và đẩy theo lô về từng IED qua `NotifyDataBatchChanged` (chỉ ghi khi giá trị thực sự thay đổi).
   - **Hành vi khi Stop:** Mặc định, **`⏹ Stop`** giữ nguyên giá trị ngõ ra hiện tại trên IED (giống PLC chuyển sang STOP). Tick **`Revert outputs on Stop`** nếu muốn tự động trả các DA ngõ ra về giá trị ban đầu trước khi Run.
   - **Lưu / Nạp sơ đồ:** Dùng **`💾 Export Config`** và **`📂 Import Config`** để lưu/nạp sơ đồ `.json`.

> **Lưu ý về phân hạng bản quyền (`Standard` vs. `Advanced`):** Ở bản **Trial / Standard**, người dùng vẫn mở được **Logic Simulator**, thiết kế mạch, nối dây, browse/gán DA, dùng Templates và Export/Import `.json` bình thường. Khi bấm **`▶ Run PLC`** hoặc **`⏭ Step`**, phần mềm yêu cầu nâng cấp lên gói **IEDProbe Advanced** (hộp thoại nâng cấp cho phép gửi email yêu cầu cấp key hoặc dán key `Advanced` để mở khóa tức thì không cần khởi động lại ứng dụng).

#### 5.3.2. Ý nghĩa & Chi tiết từng chân Input / Output của 24 khối FB

| Nhóm | Khối | Chi tiết từng chân Input / Output | Tác dụng & Hành vi kỹ thuật |
| :--- | :--- | :--- | :--- |
| **Logic Gates** | **`AND`** | **In:** `IN1..INn` (2–8 chân Boolean)<br>**Out:** `Q` (Boolean) | `Q = TRUE` chỉ khi **tất cả** chân `IN1..INn` đều `TRUE`. Dùng cho điều kiện cắt liên động / cho phép thao tác. |
| **Logic Gates** | **`OR`** | **In:** `IN1..INn` (2–8 chân Boolean)<br>**Out:** `Q` (Boolean) | `Q = TRUE` khi có **ít nhất 1** chân `IN` bằng `TRUE`. Dùng gom cảnh báo chung hoặc khởi động cắt từ nhiều bảo vệ. |
| **Logic Gates** | **`NOT`** | **In:** `IN` (Boolean)<br>**Out:** `Q` (Boolean) | Đảo trạng thái logic ngõ vào (`Q = !IN`). |
| **Logic Gates** | **`NAND`** | **In:** `IN1..INn` (2–8 chân Boolean)<br>**Out:** `Q` (Boolean) | Đảo của AND (`Q = FALSE` chỉ khi tất cả `IN` đều `TRUE`). |
| **Logic Gates** | **`NOR`** | **In:** `IN1..INn` (2–8 chân Boolean)<br>**Out:** `Q` (Boolean) | Đảo của OR (`Q = TRUE` chỉ khi tất cả `IN` đều `FALSE`). |
| **Logic Gates** | **`XOR`** | **In:** `IN1..INn` (2–8 chân Boolean)<br>**Out:** `Q` (Boolean) | Exclusive OR (`Q = TRUE` khi số lượng `IN = TRUE` là số lẻ, dùng kiểm tra sai khác trạng thái). |
| **Latches** | **`SR`** | **In:** `S1` (Set ưu tiên), `R` (Reset)<br>**Out:** `Q1` (trạng thái nhớ) | Flip-Flop **ưu tiên Set**: `S1=1` đặt `Q1=1` (thắng cả khi `R=1`); `R=1` xóa `Q1=0` khi `S1=0`; giữ nguyên khi cả hai bằng `0`. |
| **Latches** | **`RS`** | **In:** `S` (Set), `R1` (Reset ưu tiên)<br>**Out:** `Q1` (trạng thái nhớ) | Flip-Flop **ưu tiên Reset**: `R1=1` xóa `Q1=0` (thắng cả khi `S=1`); `S=1` đặt `Q1=1` khi `R1=0` (khóa liên động an toàn / lockout). |
| **Timers** | **`TON`** | **In:** `IN` (kích hoạt đếm)<br>**Out:** `Q` (ngõ ra trễ) | **On-Delay Timer (Trễ đóng):** `ET` tăng khi `IN=1`; `Q=1` khi `ET ≥ PT (ms)`. Nếu `IN` về `0` trước `PT`, `ET` và `Q` reset ngay về `0`. |
| **Timers** | **`TOF`** | **In:** `IN` (tín hiệu duy trì)<br>**Out:** `Q` (ngõ ra kéo dài) | **Off-Delay Timer (Trễ cắt):** `Q=1` ngay khi `IN=1`; khi `IN` về `0`, `Q` giữ `1` thêm `PT (ms)` rồi mới về `0`. |
| **Timers** | **`TP`** | **In:** `IN` (sườn kích xung)<br>**Out:** `Q` (xung độ rộng cố định) | **Pulse Timer (Tạo xung chuẩn):** Sườn lên `0→1` của `IN` tạo xung `Q=1` đúng `PT (ms)` bất kể `IN` về `0` sớm. |
| **Edge & Counter** | **`R_TRIG`** | **In:** `IN` (Boolean)<br>**Out:** `Q` (xung 1 scan) | **Phát hiện sườn lên:** Xuất `Q = TRUE` trong đúng **1 chu kỳ quét** khi `IN` chuyển `0 → 1`. |
| **Edge & Counter** | **`F_TRIG`** | **In:** `IN` (Boolean)<br>**Out:** `Q` (xung 1 scan) | **Phát hiện sườn xuống:** Xuất `Q = TRUE` trong đúng **1 chu kỳ quét** khi `IN` chuyển `1 → 0`. |
| **Edge & Stepper** | **`INC/DEC`** | **In:** `INC` (tăng `+Step`), `DEC` (giảm `−Step`)<br>**Out:** `DA` (`Numeric`, ghi ra DataAttribute đích) | Tại mỗi sườn lên (`0→1`) của `INC`, thực hiện `DA = DA + Step`; tại sườn lên của `DEC`, thực hiện `DA = DA − Step` (cấu hình `Step Size (±)`, mặc định `1`). |
| **Converter & Control** | **`DBPOS Conv`** | **In:** `IN` (2-bit `Dbpos`)<br>**Out:** `OPEN`, `CLOSE`, `INTERM`, `FAULTY` (4 chân 1-bit) | Giải mã biến 2-bit `Dbpos` chuẩn IEC 61850 thành 4 đầu ra 1-bit độc lập: **`OPEN`** (`off`/`01`), **`CLOSE`** (`on`/`10`), **`INTERM`** (`intermediate`/`00`), **`FAULTY`** (`faulty`/`11`). |
| **Converter & Control** | **`CTRL Oper`** | **In:** `CTRL` (Control DA `CO/Oper.ctlVal` của `DPC/SPC/BSC-Tcmd`)<br>**Out:** `ON/R` (xung `On`/`Raise`), `OFF/L` (xung `Off`/`Lower`) | Nhận sự kiện MMS `Oper` từ Simulator (`0x83` BOOL hoặc `0x84` Tcmd) và phát xung `TRUE` theo **`Pulse Duration (ms)`** (mặc định `500 ms`) lên chân `ON/R` hoặc `OFF/L`. |
| **Math** | **`ADD`** | **In:** `EN` (cho phép tính; có `Fixed EN = TRUE`), `IN1`, `IN2` (nối dây, DA hoặc `Constant Value`)<br>**Out:** `OUT` (`Numeric`) | Thực hiện phép cộng **`OUT = IN1 + IN2`** khi `EN = TRUE`. Khi `EN = FALSE`, giữ nguyên giá trị `OUT` trước đó. |
| **Math** | **`SUB`** | **In:** `EN`, `IN1`, `IN2`<br>**Out:** `OUT` (`Numeric`) | Thực hiện phép trừ **`OUT = IN1 − IN2`** khi `EN = TRUE`. Khi `EN = FALSE`, giữ nguyên giá trị `OUT` trước đó. |
| **Math** | **`MULT`** | **In:** `EN`, `IN1`, `IN2`<br>**Out:** `OUT` (`Numeric`) | Thực hiện phép nhân **`OUT = IN1 × IN2`** khi `EN = TRUE`. Khi `EN = FALSE`, giữ nguyên giá trị `OUT` trước đó. |
| **Math** | **`DIV`** | **In:** `EN`, `IN1`, `IN2`<br>**Out:** `OUT` (`Numeric`) | Thực hiện phép chia **`OUT = IN1 ÷ IN2`** khi `EN = TRUE`. Nếu `EN = FALSE` hoặc `IN2 = 0` (`ERR: DIV/0`), giữ nguyên giá trị `OUT` trước đó. |
| **Compare & I/O** | **`CMP`** | **In:** `IN` (`Numeric`)<br>**Out:** `Q` (Boolean) | So sánh DA đo lường với **`Threshold`** theo phép toán `>`, `>=`, `<`, `<=`, `==`, `!=` kèm vùng trễ **`Hysteresis`**. |
| **Compare & I/O** | **`IN Signal`** | **In:** `DA` (gán DataAttribute nguồn)<br>**Out:** `OUT` (rẽ nhánh) | Đọc 1 `DataAttribute` đầu vào (boolean, số hoặc `Dbpos`) để phân phối tới nhiều khối logic phía sau. |
| **Compare & I/O** | **`OUT Signal`** | **In:** `IN` (tín hiệu logic)<br>**Out:** `DA` (DataAttribute đích) | Ghi kết quả logic/số cuối cùng ra một `DataAttribute` trên IED đang chạy. |
| **Compare & I/O** | **`Manual Switch`** | **In:** Không có (nút `ON/OFF` trên thẻ)<br>**Out:** `OUT` (Boolean) | Công tắc bật/tắt `ON/OFF` trực tiếp trên sơ đồ để kích thử nhanh mạch logic hoặc nối vào chân `EN` của khối `MATH`. |

---

## 6. Không gian làm việc 4: Analyzer, Live GOOSE Matrix & PCAP

Thẻ **Analyzer** giúp bắt, lọc và giải mã toàn bộ lưu lượng **IEC 61850** ở mức **ACSI** mà không cần đọc mã hex ASN.1 BER thủ công.

### 6.1. Bắt gói tin & Giải mã ACSI Investigation

![Thẻ Analyzer bắt đồng thời gói MMS TCP/102 và GOOSE Layer 2](images/08_sniffer_acsi_details.png)
*Hình 9: Thẻ Analyzer đang ở trạng thái CAPTURING, bắt đồng thời lưu lượng MMS Client/Server (`CS`) trên IP thực và luồng GOOSE (`G`), kèm giải mã 3 phần Details / Request / Response.*

1. **Điều khiển phiên bắt gói:** Bấm **▶ Start** để bắt đầu (`● CAPTURING`), **⏸ Pause** để tạm dừng hiển thị khi muốn đọc kỹ, **⏹ Stop** để dừng, **🗑 Clear** để xóa sạch bảng trước mỗi lần thử nghiệm mới.
2. **Bộ lọc nhanh & Ẩn gói GOOSE lặp lại (`Retrans.`):**
   - Các nút phân loại: **`G GOOSE`** (xanh lá), **`R Report`** (vàng cam), **`CS C/S`** (MMS Client/Server, xanh dương), **`! Error`** (lỗi giao thức, đỏ).
   - **Mẹo quan trọng:** Rơ-le thật phát lặp lại gói GOOSE mỗi 1–2 giây làm trôi màn hình. Hãy bấm **tắt nút `Retrans.`** để Analyzer ẩn toàn bộ gói lặp lại (`sqNum > 0`), chỉ giữ lại đúng thời điểm **GOOSE vừa đổi trạng thái (`stNum` tăng, `sqNum = 0`)**.
3. **Khung `Details (ACSI Investigation)` bên phải:**
   - **`Details`:** Hiển thị `ACSI model class` (`GSSE / GOOSE`, `CONTROL`, `REPORT`, `DATA`), tên dịch vụ (`SendGOOSEMessage`, `SelectWithValue`, `Operate`, `InformationReport`), địa chỉ MAC/IP, thời gian UTC, độ trễ `Duration` và kích thước frame.
   - **`Request / Payload`:** Giải mã toàn bộ thông số (`gocbRef`, `goID`, `APPID`, `stNum`, `sqNum`, `Simulation`, `ConfRev`, `TAL`, `Entries`, hoặc `RptID`, `OptFlds`, `EntryID`, `Inclusion-bitstring`, `ReasonCode` đối với MMS Report).
   - **`Response`:** Xác nhận kết quả trả về từ IED (`Success` hoặc mã lỗi `DataAccessError`).

### 6.2. Bảng `Live GOOSE Matrix` (Giám sát luồng thời gian thực)
Chuyển sang tab phụ **`📡 Live GOOSE Matrix`** để theo dõi trạng thái sức khỏe của từng luồng GOOSE được gom nhóm theo `gocbRef`:

![Tab Live GOOSE Matrix giám sát luồng GOOSE thời gian thực](images/09_sniffer_live_goose_matrix.png)
*Hình 10: Tab Live GOOSE Matrix giám sát luồng GOOSE theo `gocbRef` với stNum, sqNum, TAL, Δt, Sim, Frames và cảnh báo bất thường.*

- Hiển thị các cột: `Status` (`OK` / `WARN`), `gocbRef`, `APPID`, `Source MAC`, `stNum`, `sqNum`, `TAL(ms)`, `Δt`, `Sim`, `NdsCom`, `Frames`, `AllData (Live)` và `Alerts / Warnings`.
- Tự động phát hiện và cảnh báo tức thì các lỗi: **mất gói `sqNum`**, **trùng/sai thứ tự gói**, **đảo ngược/nhảy `stNum`**, **thay đổi `ConfRev`**, **`NdsCom=true`**, **`Simulation=true`**, hoặc **quá hạn `TAL` timeout**.

### 6.3. Liên thông file `.pcap` với Wireshark
- **📤 Export PCAP:** Lưu toàn bộ lưu lượng đã bắt ra file `.pcap` chuẩn **Libpcap (`0xA1B2C3D4`)** để mở kiểm tra trên Wireshark hoặc đính kèm hồ sơ thí nghiệm.
- **📥 Import PCAP:** Nhập file `.pcap` thu từ switch port-mirror tại trạm hoặc từ Wireshark để giải mã offline toàn bộ gói GOOSE và MMS TCP/102 trên IEDProbe.

---

## 7. Xử lý Sự cố Thường gặp

| Hiện tượng | Nguyên nhân phổ biến | Cách khắc phục |
| :--- | :--- | :--- |
| **Không bắt được gói GOOSE từ rơ-le thật bên ngoài** | Máy chưa cài Layer 2 Capture Driver hoặc chọn nhầm card Wi-Fi thay vì card Ethernet cắm dây LAN trạm | Cài đặt **Layer 2 Capture Driver** (tích chế độ *WiLayer 2 Capture Driver API-compatible*) → vào **⚙ Network Config** chọn đúng card Ethernet đang `● UP` → bấm **⏹ Stop** rồi **▶ Start** lại ở thẻ Analyzer |
| **Báo lỗi khi gán IP tĩnh trạm cho Simulator** | Chưa chạy IEDProbe với quyền Administrator | Trong hộp thoại `Select IEDs to Simulate` hoặc `Listen IP Not Found Locally`, bấm **Restart as Admin...** (hoặc chọn tạm **Use 127.0.0.1**) |
| **Bảng Analyzer trôi quá nhanh toàn gói GOOSE** | Rơ-le phát heartbeat GOOSE lặp lại định kỳ mỗi 1–2s | Bấm tắt nút **`Retrans.`** trên thanh Filter để ẩn gói lặp lại |
| **Import file `.pcapng` của Wireshark không hiện gói** | IEDProbe hỗ trợ định dạng **`.pcap` (Libpcap)** | Trong Wireshark chọn *File → Save As*, đổi định dạng sang **Wireshark/tcpdump/... - pcap** rồi Import lại |
| **Mất kết nối đột ngột với IED trên Browser** | Đứt cáp mạng hoặc IED khởi động lại | Quan sát badge chuyển `ON` → `OFF` (đỏ) và cảnh báo trong Activity Log; sau khi mạng thông lại, bấm nút **`↻ Reconnect`** để khôi phục phiên mà không mất cây dữ liệu & Activity Monitor |
