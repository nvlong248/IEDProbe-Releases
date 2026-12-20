# Tài liệu Hướng dẫn Sử dụng — IEDProbe (v2.0.3)

**IEDProbe** là phần mềm kỹ thuật, thí nghiệm và mô phỏng chuẩn **IEC 61850** dành cho kỹ sư bảo vệ, tự động hóa và tích hợp SCADA/HMI tại trạm biến áp. Toàn bộ ảnh minh họa trong tài liệu này được trích xuất trực tiếp từ quá trình vận hành thực tế trên dữ liệu cấu hình trạm biến áp chuẩn IEC 61850.

---

## Mục lục
1. [Cài đặt, Kích hoạt Bản quyền & Yêu cầu Hệ thống](#1-cài-đặt-kích-hoạt-bản-quyền--yêu-cầu-hệ-thống)
2. [Không gian làm việc 1: Màn hình Start](#2-không-gian-làm-việc-1-màn-hình-start)
3. [Không gian làm việc 2: Browser & Activity Monitor](#3-không-gian-làm-việc-2-browser--activity-monitor)
4. [Không gian làm việc 3: IED Simulator (Đơn & Đa IED)](#4-không-gian-làm-việc-3-ied-simulator-đơn--đa-ied)
5. [Measurement Simulator & Sequence Simulator](#5-measurement-simulator--sequence-simulator)
6. [Không gian làm việc 4: Sniffer, Live GOOSE Matrix & PCAP](#6-không-gian-làm-việc-4-sniffer-live-goose-matrix--pcap)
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
   - Chuyển đổi nhanh giữa 4 thẻ: **Start**, **Browser**, **Simulator**, **Sniffer**.
   - Nút **⚙ Network Config**: Chọn card mạng vật lý dùng cho GOOSE Publisher và Sniffer.
   - Chỉ báo **Layer 2 Capture Driver: Active / Virtual Bus**: Cho biết trạng thái driver bắt gói Layer 2.
2. **Nhóm Quick Start:**
   - **📂 Open SCL File (.icd/.cid/.scd):** Nạp file cấu hình trạm vào thẻ **Browser** để tra cứu cây dữ liệu offline hoặc kết nối nhanh.
   - **🔍 Discover / Connect IED (TCP 102):** Mở hộp thoại kết nối trực tiếp tới IED qua địa chỉ IP.
   - **▶ Simulate IED from SCL:** Nạp file `.scd`/`.cid`/`.icd` để khởi chạy giả lập IED (hỗ trợ chọn nhiều IED cùng lúc).
   - **📡 Open Sniffer (MMS + GOOSE):** Chuyển thẳng sang thẻ phân tích gói tin.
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
- **Cơ chế BRCB Ring-Buffer 100 bản tin & Chống tranh chấp RCB chuẩn IEC 61850-8-1:** Mỗi instance BRCB lưu riêng **100 bản tin** gần nhất ngay cả khi client mất kết nối tạm thời và tự động phát bù khi client kết nối lại kèm `EntryID` cũ. Nếu một client khác ghi `RptEna = true` / `Resv` vào instance đang bị client khác giữ quyền (`OwnerClientId`), Simulator trả về **`DataAccessError = 2` (`temporarily-unavailable`)** để SCADA tự chuyển sang instance kế tiếp (`02`, `03`...) và ghi rõ Client ID + IP tranh chấp ra **Simulator Activity Log**.
- **Log chi tiết mọi kết nối lỗi:** Mọi trường hợp client kết nối hoặc bắt tay TPKT/COTP/OSI/MMS thất bại đều được ghi rõ **Client ID, IP:Port và nguyên nhân lỗi** ra Simulator Activity Log.

---

## 5. Measurement Simulator & Sequence Simulator

Trong thanh công cụ của thẻ **Simulator**, IEDProbe cung cấp 2 công cụ chuyên sâu để thử nghiệm đo lường 3 pha và kịch bản chuỗi sự kiện tự động.

### 5.1. Measurement Simulator (Mô phỏng Đo lường 3 Pha — 20 Tín hiệu)
Bấm **📊 Measurement Simulator** để mở cửa sổ mô phỏng đồng bộ **20 đại lượng** gồm 14 tín hiệu `MMXU` (`Ua, Ub, Uc, Uab, Ubc, Uca, Ia, Ib, Ic, f, cosφ, P, Q, S`) và **6 tín hiệu thành phần đối xứng `MSQI`** (`U1, U2, 3U0, I1, I2, 3I0`):

![Cửa sổ Measurement Simulator tự động ánh xạ các biến đo lường MMXU và MSQI](images/05_measurement_simulator.png)
*Hình 7: Cửa sổ Measurement Simulator (v2.0.3) — tự động nhận diện 20 tín hiệu (`MMXU` + `PriMSQI`), ô nhập góc pha `Angle φ (deg)`, chế độ `Realistic Test Set`, đồng bộ biến phái sinh `Sync Angles & Derived`, mặc định `Test Set (Micro-Jitter)` và `Deadband Filter`.*

- **Auto-Map MMXU & MSQI (`PriMSQI`) + Browse:** Tự động nhận diện các biến đo lường `MMXU` (ưu tiên `PriMMXU` > `SecMMXU`) và `MSQI` (`SeqV`, `SeqA`, ưu tiên `PriMSQI` / `PrimMSQI`; để trống nếu IED không có). Khi bấm **Browse** chọn 1 pha hoặc 1 thành phần bất kỳ (`Ua`, `Uab`, `Ia`, `U1`, `I1`...), phần mềm tự suy luận nốt các biến còn lại trong nhóm (`Ub/Uc`, `Ubc/Uca`, `Ib/Ic`, `U2/3U0`, `I2/3I0`).
- **Preset & Nhập liệu hai chiều (bao gồm `Angle φ`):** Chọn nhanh cấp điện áp mẫu tại ô **Preset** (ví dụ `220 kV`, `110 kV`, `22 kV`), bật **Balanced 3-Phase**, **Sync Uph ↔ Ull** và **Auto-calculate P, Q, S from U, I, cosφ**. Đặc biệt, có thể nhập trực tiếp góc pha tại ô **`Angle φ (deg)`** (`-180°..+180°`, dương = cảm kháng `+Q`, âm = dung kháng `−Q`) để phần mềm tự tính ngược `cosφ`, `Ind/Cap` và `P, Q, S`.
- **🎯 Realistic Test Set (Mặc định bật):** Mô phỏng sát hành vi bơm bằng hợp bộ thử nghiệm thật — tự động thêm offset hiệu chuẩn cực nhỏ theo từng kênh (`±0.05%` biên độ, `±0.05°` góc pha), nhiễu Gaussian độc lập 3 pha, ổn định tần số `±0.0015 Hz`, tự đưa `Frequency → 0 Hz` khi mất áp (`Zero`), và cửa sổ **Soft-Ramp 200 ms** (3 bước quá độ RMS) khi thay đổi giá trị đột ngột.
- **🔗 Sync Angles & Derived + Sync `cVal ↔ instCVal`:** Tự động dò và bơm đồng bộ góc pha (`ang.f`), công suất & hệ số công suất từng pha (`W/VAr/VA/PF .phsA/B/C`), trung tính (`PhV.neut`, `A.neut`), thành phần đối xứng `MSQI` (`SeqV/SeqA .c1/c2/c3`), tích lũy điện năng `MMTR` (`TotWh`, `SupWh`, `DmdWh`, `TotVArh`, `TotVAh`), và đồng bộ song song `cVal/mag ↔ instCVal/instMag` (hiển thị số biến phái sinh ở badge **`Derived`**).
- **Auto-Fluctuate / Ramp & 🎚 Deadband Filter (`DB %`):** Thanh dưới cùng (mặc định **`Test Set (Micro-Jitter)`**) cho phép tự động biến thiên giá trị theo thời gian để kiểm tra SCADA/HMI mà không làm thay đổi giá trị gốc trên giao diện:

![Đồ thị Giá trị - Thời gian của 4 chế độ Auto-Fluctuate trong Measurement Simulator](images/05b_fluctuate_modes_chart.png)
*Hình 7b: Minh họa đường đặc tính Giá trị – Thời gian của 4 chế độ Auto-Fluctuate (giá trị đặt `400 A`, biên độ `±2%`, chu kỳ `2.0 s`, `DB = ±0.3%`).*

| Chế độ (`Mode`) | Quy luật biến thiên (Giá trị – Thời gian) | Mục đích thử nghiệm phù hợp |
| :--- | :--- | :--- |
| **`Test Set (Micro-Jitter)` *(Mặc định)*** | Nhiễu phân phối chuẩn Gaussian (`σ = Amplitude / 3`) quanh giá trị đặt. Kết hợp **`Deadband Filter` (`DB %`)**, `instCVal` cập nhật liên tục nhưng `cVal`/`t`/Report `dchg` chỉ bắn khi vượt ngưỡng `±DB` (điểm đỏ trên đồ thị). | Giả lập sát tín hiệu bơm từ hợp bộ thật, kiểm tra độ ổn định hiển thị SCADA và lọc nhiễu deadband của rơ-le. |
| **`Random (±%)`** | Nhảy bậc ngẫu nhiên phân phối đều trong dải `[-Amplitude%, +Amplitude%]` sau mỗi chu kỳ `Interval (s)`. | Kiểm tra khả năng đáp ứng tức thời của màn hình HMI và cảnh báo dao động bất thường. |
| **`Sine Wave (±%)`** | Dao động điều hòa hình sin mượt từ `-Amplitude%` lên `+Amplitude%` qua các bước đều. | Kiểm tra đồ thị xu hướng (Trend Chart) trên SCADA/HMI và tính liên tục của Report theo chu kỳ. |
| **`Auto-Ramp (±%)`** | Tăng/giảm tuyến tính dạng tam giác (`-Amplitude% → +Amplitude% → -Amplitude%`). | Kiểm tra chính xác **ngưỡng tác động / ngưỡng cảnh báo** (High/Low Alarm, Overload Pick-up/Drop-off) trên SCADA. |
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

---

## 6. Không gian làm việc 4: Sniffer, Live GOOSE Matrix & PCAP

Thẻ **Sniffer** giúp bắt, lọc và giải mã toàn bộ lưu lượng **IEC 61850** ở mức **ACSI** mà không cần đọc mã hex ASN.1 BER thủ công.

### 6.1. Bắt gói tin & Giải mã ACSI Investigation

![Thẻ Sniffer bắt đồng thời gói MMS TCP/102 và GOOSE Layer 2](images/08_sniffer_acsi_details.png)
*Hình 9: Thẻ Sniffer đang ở trạng thái CAPTURING, bắt đồng thời lưu lượng MMS Client/Server (`CS`) trên IP thực và luồng GOOSE (`G`), kèm giải mã 3 phần Details / Request / Response.*

1. **Điều khiển phiên bắt gói:** Bấm **▶ Start** để bắt đầu (`● CAPTURING`), **⏸ Pause** để tạm dừng hiển thị khi muốn đọc kỹ, **⏹ Stop** để dừng, **🗑 Clear** để xóa sạch bảng trước mỗi lần thử nghiệm mới.
2. **Bộ lọc nhanh & Tìm kiếm (`Filter`):** Thanh công cụ phía trên bảng Sniffer cung cấp 5 nút bật/tắt theo loại bản tin và 1 ô tìm kiếm văn bản:

| Bộ lọc | Màu / Ký hiệu | Ý nghĩa & Lưu ý sử dụng |
| :--- | :--- | :--- |
| **`G GOOSE`** | Xanh lá (`G`) | Hiển thị các gói tin **Layer 2 GOOSE (`EtherType 0x88B8`)** thu từ card mạng vật lý hoặc Virtual Bus nội bộ. |
| **`Retrans.`** | Nút gạt | **Bật (mặc định):** Hiện cả gói GOOSE lặp lại định kỳ (`sqNum > 0`). **Tắt:** Ẩn toàn bộ gói heartbeat lặp lại, chỉ giữ lại đúng khoảnh khắc **GOOSE vừa đổi trạng thái (`stNum++`, `sqNum = 0`)** — cực kỳ hữu ích khi thử nghiệm cắt bảo vệ/trip. |
| **`R Report`** | Vàng cam (`R`) | Hiển thị các bản tin **MMS `InformationReport`** từ BRCB/URCB (`dchg`, `qchg`, `dupd`, `intg`, `GI`, và `CommandTermination`). |
| **`CS C/S`** | Xanh dương (`CS`) | Hiển thị lưu lượng **MMS Client/Server** (`Initiate`, `GetNameList`, `Read`, `Write`, `SBOw/Operate/Cancel`, `SetRCBValues`, `Conclude`). |
| **`! Error`** | Đỏ (`!`) | Hiển thị các gói **lỗi giao thức** (`ServiceError`, `DataAccessError` như `temporarily-unavailable` khi tranh chấp RCB / `object-access-denied`, `RejectPDU`, lỗi giải mã BER/GOOSE). |
| **`Search messages`** | Ô tìm kiếm | Lọc tức thì theo chuỗi bất kỳ xuất hiện trong `Source`, `Destination`, `IedName`, `Description`, `AcsiService` hoặc `Request/Response`. |
3. **Khung `Details (ACSI Investigation)` bên phải:**
   - **`Details`:** Hiển thị `ACSI model class` (`GSSE / GOOSE`, `CONTROL`, `REPORT`, `DATA`), tên dịch vụ (`SendGOOSEMessage`, `SelectWithValue`, `Operate`, `InformationReport`), địa chỉ MAC/IP, thời gian UTC, độ trễ `Duration` và kích thước frame.
   - **`Request / Payload`:** Giải mã toàn bộ thông số (`gocbRef`, `goID`, `APPID`, `stNum`, `sqNum`, `Simulation`, `ConfRev`, `TAL`, `Entries`, hoặc `RptID`, `OptFlds`, `EntryID`, `Inclusion-bitstring`, `ReasonCode` đối với MMS Report).
   - **`Response`:** Xác nhận kết quả trả về từ IED (`Success` hoặc mã lỗi `DataAccessError`).

### 6.2. Bảng `Live GOOSE Matrix` (Giám sát luồng thời gian thực)
Chuyển sang tab phụ **`📡 Live GOOSE Matrix`** để theo dõi trạng thái sức khỏe của từng luồng GOOSE được gom nhóm theo `gocbRef`:

![Tab Live GOOSE Matrix giám sát luồng GOOSE thời gian thực](images/09_sniffer_live_goose_matrix.png)
*Hình 10: Tab Live GOOSE Matrix giám sát luồng GOOSE theo `gocbRef` với stNum, sqNum, TAL, Δt, Sim, Frames và cảnh báo bất thường.*

- Hiển thị các cột: `Status` (`OK` / `WARN` / `ERROR` / `TIMEOUT`), `gocbRef`, `APPID`, `Source MAC`, `stNum`, `sqNum`, `TAL(ms)`, `Δt`, `Sim`, `NdsCom`, `Frames`, `AllData (Live)` và `Alerts / Warnings`.

#### Cách đọc trạng thái bình thường và các trạng thái lỗi trong `Live GOOSE Matrix`
- **Trạng thái bình thường (`OK` — màu xanh lá):**
  - Cột `Alerts / Warnings` hiển thị **`Healthy`** (chưa từng có lỗi) hoặc **`OK (prev alerts: N)`** (luồng hiện tại đã ổn định trở lại nhưng trước đó từng ghi nhận `N` cảnh báo trong lịch sử).
  - Quy luật chuẩn IEC 61850-8-1: Khi không có sự kiện đổi trạng thái, `stNum` giữ nguyên, `sqNum` tăng đều `+1` (`1, 2, 3...`), `Δt < TAL`, `Sim = false`, `NdsCom = false`. Khi có sự kiện đổi trạng thái, `stNum` tăng `+1` và `sqNum` reset về `0`.

| Trạng thái (`Status`) | Thông báo trong `Alerts / Warnings` | Nguyên nhân phổ biến & Cách xử lý |
| :--- | :--- | :--- |
| **`OK`** *(Xanh lá)* | `Healthy` hoặc `OK (prev alerts: N)` | Luồng GOOSE hoạt động bình thường đúng chu kỳ. Nếu có `prev alerts: N`, click vào dòng để xem lại lịch sử cảnh báo bên khung phải. |
| **`WARN`** *(Vàng cam)* | `Duplicate/out-of-order sqNum (prev → cur)` | Trùng hoặc đảo thứ tự gói (thường do **STP/RSTP/PRP** gửi lặp 2 đường hoặc port-mirroring bị trùng port). |
| **`WARN`** *(Vàng cam)* | `stNum jump (prev → cur)` | `stNum` nhảy cóc hơn 1 đơn vị — mất đúng gói đổi trạng thái trung gian trên mạng hoặc rơ-le vừa khởi động lại. |
| **`WARN`** *(Vàng cam)* | `State change with sqNum=X (expected 0)` | Thiết bị phát tăng `stNum` nhưng không reset `sqNum = 0` (vi phạm quy chuẩn IEC 61850-8-1 hoặc mất gói `sqNum = 0`). |
| **`WARN`** *(Vàng cam)* | `Simulation/Test flag active` | Cờ `Simulation = true` đang bật (rơ-le hoặc hợp bộ đang phát gói GOOSE thử nghiệm, cần cẩn trọng nếu chạy trên mạng trạm đang vận hành). |
| **`ERROR`** *(Đỏ)* | `Packet loss: K frame(s) missed (sqNum A → B)` | **Mất `K` gói GOOSE liên tiếp** do nghẽn Switch, lỗi cáp quang/RJ45, sai cấu hình **VLAN / Multicast MAC filtering (IGMP/GMRP)** hoặc CPU máy bắt gói quá tải. |
| **`ERROR`** *(Đỏ)* | `stNum reversal (prev → cur)` | `stNum` bị quay ngược về số nhỏ hơn (thường do **trùng `gocbRef` / `APPID` giữa 2 IED**, hoặc IED bị reset nguồn đột ngột). |
| **`ERROR`** *(Đỏ)* | `ConfRev changed (old → new)` | Thay đổi **Configuration Revision** do nạp lại file CID/SCD không đồng bộ giữa IED phát và các IED nhận. |
| **`ERROR`** *(Đỏ)* | `NdsCom=true (Needs Commissioning)` | Bit **`NdsCom = true`** — `GoCB` chưa được cấu hình đầy đủ (thiếu `DatSet` hợp lệ hoặc chưa commission trong file CID). |
| **`ERROR`** *(Đỏ)* | `numDatSetEntries=X != decoded=Y` | Số lượng phần tử khai báo trong header GOOSE lệch với dữ liệu `AllData` thực tế (gói tin bị cắt cụt hoặc sai cấu trúc ASN.1 BER). |
| **`TIMEOUT`** *(Đỏ)* | `TAL expired (X ms elapsed without frame)` | Quá thời hạn **`TimeAllowedToLive (TAL)`** mà không nhận được gói tin nào — mất nguồn IED phát, đứt cáp mạng, tắt `GoEna`, hoặc `TAL` cấu hình nhỏ hơn chu kỳ `MaxTime`. |

### 6.3. Liên thông file `.pcap` với Wireshark
- **📤 Export PCAP:** Lưu toàn bộ lưu lượng đã bắt ra file `.pcap` chuẩn **Libpcap (`0xA1B2C3D4`)** để mở kiểm tra trên Wireshark hoặc đính kèm hồ sơ thí nghiệm.
- **📥 Import PCAP:** Nhập file `.pcap` thu từ switch port-mirror tại trạm hoặc từ Wireshark để giải mã offline toàn bộ gói GOOSE và MMS TCP/102 trên IEDProbe.

---

## 7. Xử lý Sự cố Thường gặp

| Hiện tượng | Nguyên nhân phổ biến | Cách khắc phục |
| :--- | :--- | :--- |
| **Không bắt được gói GOOSE từ rơ-le thật bên ngoài** | Máy chưa cài Layer 2 Capture Driver hoặc chọn nhầm card Wi-Fi thay vì card Ethernet cắm dây LAN trạm | Cài đặt **Layer 2 Capture Driver** (tích chế độ *WiLayer 2 Capture Driver API-compatible*) → vào **⚙ Network Config** chọn đúng card Ethernet đang `● UP` → bấm **⏹ Stop** rồi **▶ Start** lại ở thẻ Sniffer |
| **Báo lỗi khi gán IP tĩnh trạm cho Simulator** | Chưa chạy IEDProbe với quyền Administrator | Trong hộp thoại `Select IEDs to Simulate` hoặc `Listen IP Not Found Locally`, bấm **Restart as Admin...** (hoặc chọn tạm **Use 127.0.0.1**) |
| **Bảng Sniffer trôi quá nhanh toàn gói GOOSE** | Rơ-le phát heartbeat GOOSE lặp lại định kỳ mỗi 1–2s | Bấm tắt nút **`Retrans.`** trên thanh Filter để ẩn gói lặp lại |
| **Import file `.pcapng` của Wireshark không hiện gói** | IEDProbe hỗ trợ định dạng **`.pcap` (Libpcap)** | Trong Wireshark chọn *File → Save As*, đổi định dạng sang **Wireshark/tcpdump/... - pcap** rồi Import lại |
| **Mất kết nối đột ngột với IED trên Browser** | Đứt cáp mạng hoặc IED khởi động lại | Quan sát badge chuyển `ON` → `OFF` (đỏ) và cảnh báo trong Activity Log; sau khi mạng thông lại, bấm nút **`↻ Reconnect`** để khôi phục phiên mà không mất cây dữ liệu & Activity Monitor |
