# 02. QUẢN LÝ CHI PHÍ (BAC, PV, EVM) & SỔ ĐĂNG KÝ RỦI RO

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392` – Chương 5 & Chương 9)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Đề tài:** *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay* (`01-nckh`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu đầu vào:** `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (`400.00 h`), `03_danh_gia_va_can_bang_nguon_luc.md` (giờ công sau cân bằng tải), `05_du_toan_chi_phi_va_ha_tang.md` (chi phí hạ tầng/thiết bị)
- **Phân công phụ trách:**
  - **Phần 1 & Phần 2 (Chi phí, `BAC`, `PV`, `EVM`):** Nguyễn Duy Kiên (`DEV2`, MSV `2451160799`, `@Duy-Kien1706`) – `[FINAL-02]`
  - **Phần 3 (Sổ đăng ký rủi ro – Risk Register):** Nguyễn Đăng Quyền (`DEV1`, MSV `2451160818`, `@dquyen14`) – `[FINAL-03]`

---

## PHẦN 1. DỰ TOÁN CHI PHÍ, `BAC` & PHÂN BỔ `PV` *(Chương 5 – `[FINAL-02]`)*

### 1.1. Cơ sở tính toán và phân biệt với Task 03

Theo yêu cầu Đồ án Cuối kỳ `CSE392`, toàn bộ **400.00 giờ công PERT** (`E`) từ Task 03 sau cân bằng tải (`03_danh_gia_va_can_bang_nguon_luc.md`, Mục `4.1`) được quy đổi theo **đơn giá thị trường nhân sự Junior/Fresher IT Việt Nam (`150.000 – 250.000 VNĐ/h`)**, cộng chi phí hạ tầng/thiết bị thử nghiệm thực tế (`KB2` – phương án tự trang bị đầu đọc vân tay phổ thông từ Task 03 tệp `05`) và **Quỹ dự phòng rủi ro (Contingency Reserve) `10%`**.

> **Lưu ý nhất quán:** Tại Task 03 tệp `05`, nhóm áp dụng đơn giá học thuật (`50.000–65.000 VNĐ/h`) và dự phòng `15%` (`23.429.350 VNĐ` nhân công). Tại Đồ án Cuối kỳ `CSE392`, dự toán `BAC` sử dụng mặt bằng lương Junior/Fresher IT VN (`160.000–250.000 VNĐ/h`) và dự phòng `10%` để làm chuẩn lập **giá gói thầu** ở Tệp `04` (`04_ho_so_goi_thau_rut_gon.md`).

### 1.2. Dự toán chi phí nhân công (`400.00 h` sau cân bằng tải)

| Vai trò | Thành viên | Giờ công sau cân bằng (`h`) | Đơn giá Junior/Fresher IT VN (`VNĐ/h`) | Thành tiền (`VNĐ`) | Tỷ trọng giờ |
| :-: | :--- | ---: | ---: | ---: | ---: |
| **PM** | Nguyễn Huy Hoàng | `80.25` | `220.000` | `17.655.000` | `20.06%` |
| **BA** | Nguyễn Thị Ngọc Khánh | `77.95` | `180.000` | `14.031.000` | `19.49%` |
| **DEV1** | Nguyễn Đăng Quyền | `71.86` | `250.000` | `17.965.000` | `17.96%` |
| **DEV2** | Nguyễn Duy Kiên | `81.51` | `220.000` | `17.932.200` | `20.38%` |
| **QA** | Nguyễn Thùy Dương | `88.43` | `160.000` | `14.148.800` | `22.11%` |
| **Tổng** | **05 thành viên** | **`400.00`** | **Bình quân: `204.330`** | **`81.732.000`** | **`100.00%`** |

### 1.3. Chi phí hạ tầng, thiết bị và phần mềm trực tiếp

| Mã | Hạng mục | Milestone phát sinh | Số lượng | Chi phí dự toán (`VNĐ`) | Ghi chú |
| :-: | :--- | :-: | :-: | ---: | :--- |
| `DC-01` | Đầu đọc vân tay USB có SDK phổ thông | `1.2` | `01` bộ | `1.000.000` | Tham chiếu dải `KB2` Task 03 tệp `05` (`250k–1.200k`) |
| `DC-02` | Webcam / Camera `720p` | `1.2` | `01` chiếc | `0` | Tận dụng webcam laptop sẵn có |
| `RBS-2.2` | Cloud GPU dự phòng (Google Colab / Kaggle Free) | `1.3` | Gói Free | `0` | Phương án miễn phí; chạy AI chính trên máy cục bộ |
| `RBS-3` | Phần mềm, thư viện mã nguồn mở, GitHub | Toàn dự án | — | `0` | `100%` bản miễn phí / mã nguồn mở |
| `DC-03` | In ấn phiếu đồng thuận dữ liệu sinh trắc học | `1.3` | `~30` phiếu | `50.000` | Thu mẫu có đồng thuận (`GĐ-04`) |
| `DC-05` | Hậu cần chạy thử nghiệm Pilot Test | `1.4` | `01` buổi | `100.000` | Hỗ trợ lớp/nhóm sinh viên mẫu |
| `DC-04` | In ấn, đóng quyển báo cáo cuối kỳ | `1.5` | `02` quyển | `100.000` | Nộp bản cứng nếu khoa yêu cầu |
| **Cộng** | **Tổng chi phí trực tiếp (Hạ tầng & Thiết bị)** | — | — | **`1.250.000`** | — |

### 1.4. Tổng hợp ngân sách hoàn thành dự án (`BAC`)

| STT | Cấu phần ngân sách | Công thức | Giá trị (`VNĐ`) | Tỷ trọng trên `BAC` |
| :-: | :--- | :--- | ---: | ---: |
| **1** | Chi phí nhân công (`400.00 h`, đơn giá bình quân `204.330 VNĐ/h`) | Mục `1.2` | `81.732.000` | `89.54%` |
| **2** | Chi phí hạ tầng, thiết bị & trực tiếp | Mục `1.3` | `1.250.000` | `1.37%` |
| **3** | **Đường cơ sở chi phí công việc (`PMB = 1 + 2`)** | `81.732.000 + 1.250.000` | **`82.982.000`** | **`90.91%`** |
| **4** | **Quỹ dự phòng rủi ro (`10% × PMB`)** | `10% × 82.982.000` | **`8.298.200`** | **`9.09%`** |
| **5** | **TỔNG NGÂN SÁCH (`BAC`)** | `82.982.000 + 8.298.200` | **`91.280.200`** | **`100.00%`** |

### 1.5. Phân bổ Giá trị kế hoạch (`PV`) theo từng Milestone

Chi phí nhân công được phân bổ tỷ lệ thuận theo đúng giờ công PERT `E` của từng Milestone (`1.1`–`1.5`), cộng chi phí hạ tầng/trực tiếp theo đúng thời điểm giải ngân; cột Dự phòng `10%` được tách riêng theo chuẩn quản lý chi phí:

| Milestone | Giai đoạn | Lịch | Giờ PERT (`h`) | Nhân công (`VNĐ`) | Hạ tầng/TT (`VNĐ`) | `PMB` (`VNĐ`) | Dự phòng `10%` (`VNĐ`) | Tổng ngân sách Milestone (`VNĐ`) | `PMB` lũy kế (`VNĐ`) | Ngân sách lũy kế (`VNĐ`) |
| :-: | :--- | :-: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`1.1`** | Khởi tạo & Phạm vi | 07/12–20/12 | `75.38` | `15.452.000` | `0` | **`15.452.000`** | `1.545.200` | `16.997.200` | `15.452.000` | `16.997.200` |
| **`1.2`** | Phân tích & Thiết kế | 20/12–08/01 | `74.79` | `15.056.200` | `1.000.000` | **`16.056.200`** | `1.605.620` | `17.661.820` | `31.508.200` | `34.659.020` |
| **`1.3`** | Xây dựng & Tích hợp | 31/12–10/02 | `128.20` | `27.891.700` | `50.000` | **`27.941.700`** | `2.794.170` | `30.735.870` | `59.449.900` | `65.394.890` |
| **`1.4`** | Kiểm thử & Pilot | 03/01–12/02 | `71.52` | `13.565.800` | `100.000` | **`13.665.800`** | `1.366.580` | `15.032.380` | `73.115.700` | `80.427.270` |
| **`1.5`** | Tài liệu & Bàn giao | 11/02–21/02 | `50.11` | `9.766.300` | `100.000` | **`9.866.300`** | `986.630` | `10.852.930` | `82.982.000` | `91.280.200` |
| **Tổng** | **28 gói WBS** | 07/12–21/02 | **`400.00`** | **`81.732.000`** | **`1.250.000`** | **`82.982.000`** | **`8.298.200`** | **`91.280.200`** | — | — |

*Các Milestone gối nhau theo thời gian. `PV` tại một thời điểm lấy theo phân bổ giờ hằng tuần, không cộng trọn Milestone.*

---

## PHẦN 2. BÀI TOÁN EVM TẠI MỐC GIẢ LẬP `50%` THỜI GIAN (`17/01/2027`) *(Chương 5 – `[FINAL-02]`)*

### 2.1. Thiết lập kịch bản

- **Thời điểm đánh giá:** hết Tuần 6 (`17/01/2027`), tức `42/84` ngày = `50%` khung thời gian dự án (baseline dự kiến `77` ngày).
- **`PV`:** giờ theo kế hoạch của từng gói và vai trò từ W1 đến W6 × đơn giá, cộng chi phí trực tiếp đã đến hạn (`DC-01`, `DC-03`: `1.050.000`). **`PV = 49.255.800 VNĐ`**.
- **`EV` (giả lập):** các gói đạt đúng kế hoạch, trừ ba gói chậm do lịch thi và SDK vân tay: `1.3.3` đạt `30%` (kế hoạch `35.2%`), `1.3.4` đạt `40%` (kế hoạch `80.6%`), `1.3.5` đạt `35%` (kế hoạch `39.5%`). **`EV = 46.728.860 VNĐ`**.
- **`AC` (giả lập):** chi phí gỡ lỗi SDK và phụ kiện làm `AC` cao hơn `EV` `3.200.000 VNĐ`. **`AC = 49.928.860 VNĐ`**.

### 2.2. Tính toán chỉ số EVM

| STT | Chỉ số | Công thức | Kết quả | Đánh giá |
| :-: | :--- | :--- | ---: | :--- |
| 1 | `SV` | `EV − PV` | `−2.526.940 VNĐ` | Chậm tiến độ |
| 2 | `CV` | `EV − AC` | `−3.200.000 VNĐ` | Vượt chi phí |
| 3 | `SPI` | `EV / PV` | `0.9487` | `< 1` |
| 4 | `CPI` | `EV / AC` | `0.9359` | `< 1` |
| 5 | `EAC` | `BAC / CPI` | `97.531.083 VNĐ` | Vượt `BAC` nếu giữ hiệu suất |
| 6 | `VAC` | `BAC − EAC` | `−6.250.883 VNĐ` | Dự báo thâm hụt |

*`TCPI = (BAC − EV) / (BAC − AC) = 1.0774`. Dự báo thời gian theo `SPI`: `77 / 0.9487 ≈ 81 ngày`, trong hạn `84` ngày. `EAC` tính trên `BAC` có dự phòng nên là mức thận trọng.*

### 2.3. Hành động điều chỉnh

1. **Tiến độ:** dùng `FingerprintProvider` Simulator cho `1.3.4`, chốt API contract giữa `1.3.5` và `1.3.6`, ưu tiên ba gói đang chậm trong W7–W8. Theo dõi `SPI` hằng tuần; mục tiêu là phần chậm không ăn quá buffer `7 ngày`.
2. **Chi phí:** time-box việc gỡ lỗi SDK, làm cặp `DEV1`–`DEV2` khi cần, không nhận thêm phạm vi và không mua thiết bị ngoài danh mục. Phần vượt dùng Quỹ dự phòng `8.298.200 VNĐ`; nếu `VAC` không cải thiện sau 2 tuần thì lập Change Request.

---

## PHẦN 3. SỔ ĐĂNG KÝ RỦI RO (RISK REGISTER) *(Chương 9 – `[FINAL-03]`)*

> **Người phụ trách:** Nguyễn Đăng Quyền (`DEV1`, MSV `2451160818`, `@dquyen14`) — liên kết Issue **`[FINAL-03]` (#34)** và 03 Issue rủi ro cao **`#38`, `#39`, `#40`** mang nhãn `risk:high`.
> **Ngày hoàn thiện:** `30/12/2026` — Phiên bản `v1.0`.

### 3.1. Nguyên tắc lập Sổ đăng ký rủi ro và thang điểm đánh giá

Sổ đăng ký rủi ro tổng hợp **10 rủi ro thực tế** của dự án `01-nckh` từ các nguồn đầu vào đã khóa Baseline: 04 rủi ro ban đầu (`01_tong_quan_va_muc_tieu.md`, Mục 6), 07 giả định `GĐ-01`–`GĐ-07` (`02_tuyen_bo_pham_vi.md`), các gói có độ bất định cao (`02_bang_uoc_luong_pert_wbs.md`, Mục 5.3), đường găng và nút nghẽn `1.3.5` (`02_mang_cong_viec_va_duong_gang_cpm.md`), kịch bản EVM mốc `17/01/2027` (Phần 2 tệp này) và bài học sự cố Git thực tế (`01_tong_hop_du_an_va_baseline.md`, Mục 3.1).

- **Liên kết với kịch bản EVM (`17/01/2027`):** `R-01` (SDK vân tay) và `R-02` (quỹ giờ, tiến độ) là nguồn của `SPI = 0.9487` và `CPI = 0.9359`. Cùng với `R-03`, đây là **03 rủi ro mức `Cao`** theo dõi bằng Issue `risk:high`.
- **Thang điểm xác suất `P` (1–5):** `1` = Rất thấp (`< 10%`); `2` = Thấp (`10–30%`); `3` = Trung bình (`31–50%`); `4` = Cao (`51–70%`); `5` = Rất cao (`> 70%`).
- **Thang điểm tác động `I` (1–5):**

| Điểm `I` | Mức tác động | Quy đổi chi phí / tiến độ / chất lượng |
| :-: | :--- | :--- |
| `1` | Không đáng kể | `< 1% BAC` hoặc trễ `< 1 ngày`; không ảnh hưởng mục tiêu |
| `2` | Nhỏ | `~1–5% BAC` hoặc trễ `1–3 ngày`; xử lý trong tuần |
| `3` | Trung bình | `~6–10% BAC` hoặc trễ `4–7 ngày`; cần điều chỉnh kế hoạch tuần |
| `4` | Lớn | `~11–20% BAC` hoặc trễ `1–2 tuần`; ảnh hưởng mốc Milestone |
| `5` | Nghiêm trọng | `> 20% BAC`, trễ `> 2 tuần`, ảnh hưởng mục tiêu cốt lõi `MT1`–`MT5` hoặc vi phạm bảo mật/pháp lý |

- **Mức ưu tiên theo `P × I`:** **Cao (`15–25`, đỏ)** – bắt buộc có Issue GitHub gắn nhãn `risk:high`, theo dõi hàng tuần; **Trung bình (`8–14`, vàng)** – theo dõi tại họp nhóm hàng tuần; **Thấp (`1–7`, xanh)** – chấp nhận và rà soát định kỳ.
- **Chiến lược xử lý:** `Avoid` (né tránh), `Mitigate` (giảm thiểu), `Transfer` (chuyển giao), `Accept` (chấp nhận).
- **Nguyên tắc cập nhật:** mỗi rủi ro có **01 Risk Owner** chịu trách nhiệm theo dõi; khi `P × I` thay đổi hoặc vượt ngưỡng cảnh báo, Risk Owner cập nhật bảng và báo `PM` tại họp nhóm gần nhất.

### 3.2. Ma trận xác suất – tác động (`5 × 5`)

| `P` ↓ \ `I` → | `I=1` | `I=2` | `I=3` | `I=4` | `I=5` |
| :-: | :-: | :-: | :-: | :-: | :-: |
| **`P=5`** | 5 | 10 | 15 | 20 | 25 |
| **`P=4`** | 4 | 8 | 12 | 16 | **20** · `R-01`, `R-02` |
| **`P=3`** | 3 | 6 | 9 · `R-05` | 12 · `R-04`, `R-06`, `R-07`, `R-08`, `R-09` | **15** · `R-03` |
| **`P=2`** | 2 | 4 | 6 · `R-10` | 8 | 10 |
| **`P=1`** | 1 | 2 | 3 | 4 | 5 |

> **Chú thích:** Ô có điểm `15–25` là vùng **Cao** (đỏ); `8–14` là vùng **Trung bình** (vàng); `1–7` là vùng **Thấp** (xanh). Các ô có mã `R-xx` là vị trí hiện tại của rủi ro tương ứng.

### 3.3. Sổ đăng ký rủi ro (`R-01`–`R-10`)

| Mã rủi ro | Mô tả rủi ro | `P` (1–5) | `I` (1–5) | `P × I` | Mức độ | Chiến lược xử lý | Kế hoạch ứng phó / giảm thiểu | Risk Owner | GitHub Issue # (`risk:high`) |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :-: | :-: |
| `R-01` | **Thiết bị/SDK vân tay không tương thích hoặc giao trễ; kỹ năng `K4` (tích hợp SDK vân tay) của nhóm yếu (`2.0/5`)** — ảnh hưởng gói `1.2.3` (#11), `1.3.4` (#18) và mục tiêu `MT2 ≥ 95%`. | `4` | `5` | **`20`** | **Cao** | **Mitigate** | - Kiểm tra tài liệu SDK/driver trên Windows trước khi chốt mua `DC-01`; test mẫu sớm tại `1.2.3` (Tuần 3).<br>- Tách lớp `FingerprintProvider` kèm chế độ **Simulator** (`GĐ-02`) để không chặn `1.3.4`/`1.3.7`; chỉ công bố `MT2 ≥ 95%` khi đo trên thiết bị thật.<br>- Pair Work có time-box giữa `DEV1` và `DEV2`; nếu lỗi SDK/driver kéo dài `> 1 ngày`, chuyển sang Simulator và ghi rủi ro vào log. | `DEV1` (Nguyễn Đăng Quyền) | [`#38`](https://github.com/nhh110906/project-qldacnttt/issues/38) |
| `R-02` | **Quỹ giờ thực tế giảm so với baseline đã xác nhận làm trễ tiến độ** — baseline đã xác nhận `16 h` rảnh/tuần/người, có tuần thi W6/W12 và nghỉ Tết (`01–07/02`). Buffer chỉ `7 ngày`. | `4` | `5` | **`20`** | **Cao** | **Mitigate** | - Theo dõi giờ thực tế của từng thành viên mỗi tuần so với baseline đã xác nhận; đạt dưới `80%` kế hoạch trong 2 tuần liên tiếp thì lập CR xin giãn hạn hoặc giảm phạm vi.<br>- Cung cấp API contract/mock sớm; theo dõi mức dùng buffer; cặp backup `DEV1 ↔ DEV2`. | `DEV2` (Nguyễn Duy Kiên) — phối hợp `PM` | [`#39`](https://github.com/nhh110906/project-qldacnttt/issues/39) |
| `R-03` | **Dữ liệu sinh trắc học (ảnh khuôn mặt, mẫu vân tay): thời gian thu mẫu ngắn, thiếu phiếu đồng thuận hoặc lộ lọt dữ liệu** — ảnh hưởng `1.3.1` (#15), `1.4.3` (#24), giả định `GĐ-04` và mục tiêu `MT1`/`MT2`. | `3` | `5` | **`15`** | **Cao** | **Avoid** | - Chỉ thu mẫu sau khi có phiếu đồng thuận (`DC-03`); giải thích mục đích, quyền rút và thời hạn lưu; không thu thập dữ liệu ngoài phạm vi.<br>- Lưu cục bộ dạng đặc trưng/mã hóa, phân quyền truy cập tối thiểu; kiểm tra `.gitignore`, tuyệt đối không commit ảnh/mẫu thật lên GitHub.<br>- Thu mẫu đa dạng ánh sáng/góc mặt/khẩu trang; nếu thiếu mẫu, bổ sung buổi thu và ghi rõ giới hạn trong báo cáo. | `BA` (Nguyễn Thị Ngọc Khánh) — `QA` kiểm tra | [`#40`](https://github.com/nhh110906/project-qldacnttt/issues/40) |
| `R-04` | **Độ chính xác nhận diện khuôn mặt `F5` giảm dưới ngưỡng `MT1 ≥ 90%`** khi ánh sáng yếu, đeo khẩu trang, đeo kính hoặc góc camera bất lợi (`1.3.3` #17, `1.4.3` #24). | `3` | `4` | **`12`** | **Trung bình** | **Mitigate** | - Làm prototype sớm tại `1.3.3`; đo accuracy trên tập test đa điều kiện ngay từ Tuần 7.<br>- Bổ sung ảnh mẫu khó, tiền xử lý ảnh và chọn mô hình nhẹ phù hợp; luôn có fallback vân tay/Simulator.<br>- Nếu accuracy nội bộ `< 90%`, điều chỉnh ngưỡng/thu thập bổ sung và ghi rõ giới hạn trước Pilot. | `DEV1` (Nguyễn Đăng Quyền) | — |
| `R-05` | **Cấu hình laptop/GPU của thành viên không đủ chạy mô hình AI hoặc demo**; phụ thuộc Google Colab/Kaggle miễn phí (`RBS-2.1`, `RBS-2.2`). | `3` | `3` | **`9`** | **Trung bình** | **Mitigate** | - Xác nhận cấu hình máy thật của 05 thành viên trong Tuần 1–2; đo thời gian inference trên máy `DEV1`/`DEV2`.<br>- Dùng mô hình nhẹ (ONNX/lượng tử hóa), tối ưu pipeline; chỉ dùng Colab/Kaggle cho thử nghiệm không chứa dữ liệu sinh trắc thật.<br>- Chuẩn bị sẵn 01 máy dự phòng và video/ảnh demo cho buổi bảo vệ. | `DEV2` (Nguyễn Duy Kiên) — phối hợp `DEV1` | — |
| `R-06` | **Scope Creep / yêu cầu thay đổi ngoài Baseline** (ví dụ `#31 [CR-01]` Check-out `GĐ-05`) làm tăng khối lượng và vỡ tiến độ `12 tuần`. | `3` | `4` | **`12`** | **Trung bình** | **Avoid** | - Khóa Scope Baseline: đúng `F1`–`F9`, `28` gói WBS, `400.00 h`; mọi thay đổi phải lập phiếu CR theo quy trình `04_raci_va_kiem_soat_pham_vi.md` / `05_kiem_soat_thay_doi_pham_vi.md`.<br>- `PM`/CCB từ chối CR ngoài phạm vi hoặc không đủ quỹ giờ (như `#31 [CR-01]` đã đóng *not planned*); ghi tính năng đề xuất vào *Hướng phát triển*.<br>- Kiểm tra phạm vi tại mỗi mốc Milestone trước khi chuyển giai đoạn. | `PM` (Nguyễn Huy Hoàng) | — |
| `R-07` | **Thành viên quá tải, trùng lịch thi/ốm đột xuất hoặc phụ thuộc một người (SPOF)** — trước cân bằng có `6/25` ô giai đoạn × vai trò vượt công suất; rủi ro tăng ở Tuần 6 & Tuần 12. | `3` | `4` | **`12`** | **Trung bình** | **Mitigate** | - Giữ kết quả cân bằng tải: không thành viên nào `> 100%`; cặp backup chéo `DEV1 ↔ DEV2`, `PM ↔ BA`, `QA ↔ BA`.<br>- Chốt lịch thi thật và cập nhật quỹ giờ tuần; ưu tiên công việc đường găng, time-box công việc phát sinh.<br>- Khi có người vắng `> 2 ngày`, `PM` điều phối lại việc hoặc xin hỗ trợ qua `Contingency Reserve`. | `PM` (Nguyễn Huy Hoàng) | — |
| `R-08` | **Lỗi tích hợp/hồi quy sau `1.3.7` và bộ kiểm thử chưa đủ độ bao phủ (`~40` Test Cases)** khiến sản phẩm không đạt DoD trước Pilot/bàn giao. | `3` | `4` | **`12`** | **Trung bình** | **Mitigate** | - Soạn Test Case sớm từ cuối GĐ3; áp dụng DoD, kiểm thử hồi quy theo `F1`–`F9` và log lỗi có phân loại Severity.<br>- Code Review chéo, `Feature Freeze` `31/01/2027` (cuối Tuần 8), `Code Freeze` `10/02/2027` (sau tích hợp `1.3.7`); QA gate trước khi chuyển sang `1.5`.<br>- Giữ bộ dữ liệu test cố định và chạy lại sau mỗi bản build tích hợp. | `QA` (Nguyễn Thùy Dương) | — |
| `R-09` | **Sự cố Git/GitHub: ghi đè hoặc xóa nhầm tệp, xung đột nhánh, commit nhầm dữ liệu sinh trắc học** — bài học từ commit `3d2651d` làm mất `.gitignore`/`README.md` và ghi đè tệp PERT (đã khôi phục ở `0e14175`, `c2fea2b`). | `3` | `4` | **`12`** | **Trung bình** | **Mitigate** | - Quy ước commit rõ ràng (`[final]`, `Refs #`, `Closes #`); mọi thay đổi lớn đi qua nhánh phụ/PR và được review trước khi merge vào `nhom4-66httt1`; không force-push lên nhánh chính.<br>- Kiểm tra `git status`/`git diff` trước khi commit; kiểm tra `.gitignore` và quét dữ liệu nhạy cảm trước khi push.<br>- Duy trì backup và quy trình khôi phục từ lịch sử khi xảy ra sự cố. | `PM` (Nguyễn Huy Hoàng) — `DEV2` hỗ trợ | — |
| `R-10` | **Chi phí phát sinh ngoài dự toán** (mua thêm thiết bị, phụ kiện, in ấn, giá biến động) làm giảm hoặc vượt Quỹ dự phòng `10%`. | `2` | `3` | **`6`** | **Thấp** | **Accept** | - Chấp nhận trong biên độ `Contingency Reserve = 8.298.200 VNĐ`; ưu tiên mượn/thiết bị sẵn có (KB1), chỉ mua `DC-01` sau khi kiểm tra SDK và so sánh báo giá.<br>- `PM` phê duyệt mọi khoản chi; theo dõi `AC`, `CPI` hàng tuần; nếu dự báo `EAC > BAC` hoặc vượt dự phòng thì lập CR để tái lập Baseline.<br>- Không mua thiết bị/dịch vụ trả phí ngoài danh mục `DC-01`–`DC-05` khi chưa có phê duyệt. | `PM` (Nguyễn Huy Hoàng) | — |

> **Ghi chú cột Issue:** Chỉ **03 rủi ro mức `Cao`** được gắn Issue `risk:high` tương ứng (`#38`, `#39`, `#40`). Các rủi ro `Trung bình`/`Thấp` được theo dõi trong Sổ đăng ký này và cập nhật tại họp nhóm định kỳ (`HW-1`); khi `P × I` tăng lên `≥ 15`, `PM` mở Issue mới gắn nhãn `risk:high` và cập nhật lại bảng.

### 3.4. Liên kết 03 GitHub Issue mức `risk:high`

| Mã rủi ro | GitHub Issue | Tiêu đề Issue | Người được giao (`Assignee`) | Nhãn `risk:high` | Trạng thái tại thời điểm lập Sổ |
| :-: | :-: | :--- | :--- | :-: | :-: |
| `R-01` | [`#38`](https://github.com/nhh110906/project-qldacnttt/issues/38) | `[RISK-01] Thiết bị/SDK vân tay không tương thích & kỹ năng K4 yếu (1.2.3, 1.3.4)` | `@dquyen14` | Có (`#B60205`) | Open – Todo |
| `R-02` | [`#39`](https://github.com/nhh110906/project-qldacnttt/issues/39) | `[RISK-02] Quỹ giờ không đạt giả định làm trễ tiến độ` | `@Duy-Kien1706` | Có (`#B60205`) | Open – In Progress |
| `R-03` | [`#40`](https://github.com/nhh110906/project-qldacnttt/issues/40) | `[RISK-03] Dữ liệu sinh trắc học: thời gian thu mẫu ngắn, thiếu đồng thuận & lộ lọt` | `@ngockyanh206`, `@ThuyDuong856` | Có (`#B60205`) | Open – Todo |

> Cả 03 Issue trên đều thuộc Milestone **`M_FINAL - Đồ án Cuối kỳ CSE392`**, gắn nhãn `final-project`, `priority:high`, `risk:high` và được tạo ngày `30/12/2026`; được đối chiếu định kỳ khi nghiệm thu `[FINAL-03]` (#34).

### 3.5. Tổng hợp phân bổ và nguyên tắc theo dõi – kích hoạt

**a) Phân bổ theo mức độ rủi ro**

| Mức độ | Số lượng | Mã rủi ro |
| :-: | :-: | :--- |
| **Cao** (`15–25`) | **3** | `R-01`, `R-02`, `R-03` |
| **Trung bình** (`8–14`) | **6** | `R-04`, `R-05`, `R-06`, `R-07`, `R-08`, `R-09` |
| **Thấp** (`1–7`) | **1** | `R-10` |
| **Tổng** | **10** | `R-01`–`R-10` |

**b) Phân bổ theo chiến lược xử lý**

| Chiến lược | Số lượng | Mã rủi ro |
| :-: | :-: | :--- |
| `Avoid` | `2` | `R-03`, `R-06` |
| `Mitigate` | `7` | `R-01`, `R-02`, `R-04`, `R-05`, `R-07`, `R-08`, `R-09` |
| `Accept` | `1` | `R-10` |
| `Transfer` | `0` | — |

**c) Phân bổ theo Risk Owner (người chủ trì)**

| Risk Owner | Số rủi ro | Mã rủi ro |
| :-: | :-: | :--- |
| `PM` – Nguyễn Huy Hoàng | `4` | `R-06`, `R-07`, `R-09`, `R-10` |
| `DEV1` – Nguyễn Đăng Quyền | `2` | `R-01`, `R-04` |
| `DEV2` – Nguyễn Duy Kiên | `2` | `R-02`, `R-05` |
| `BA` – Nguyễn Thị Ngọc Khánh | `1` | `R-03` |
| `QA` – Nguyễn Thùy Dương | `1` | `R-08` |

**d) Nguyên tắc theo dõi, kích hoạt và sử dụng dự phòng**

1. **Nhịp theo dõi:** Rà soát Sổ đăng ký rủi ro tại họp nhóm định kỳ hàng tuần (`HW-1`); Risk Owner cập nhật trạng thái, `P`, `I`, `P × I` và tiến độ hành động ứng phó; `PM` tổng hợp và báo cáo toàn nhóm.
2. **Ngưỡng kích hoạt chung:** `P × I ≥ 15` → mở/cập nhật Issue `risk:high`; gói công việc vượt `> 20%` giờ `E` → rà soát và báo `PM`; `SPI < 0.95` hoặc `CPI < 0.95` → kích hoạt hành động điều chỉnh tại Mục 2.3; sự cố dữ liệu sinh trắc học hoặc commit nhầm dữ liệu nhạy cảm → dừng thao tác và báo `PM` ngay.
3. **Quỹ dự phòng rủi ro:** `Contingency Reserve = 10% × PMB = 8.298.200 VNĐ` (trong `BAC = 91.280.200 VNĐ`); chỉ `PM` được phê duyệt sử dụng, ghi rõ lý do, số giờ/`VNĐ` và gói WBS bị ảnh hưởng; cập nhật ngay `AC`/EVM sau khi sử dụng.
4. **Escalation:** Nếu dự báo `EAC > BAC` (kịch bản `17/01/2027`: `EAC = 97.531.083 VNĐ`, `VAC = −6.250.883 VNĐ`) hoặc rủi ro `Cao` đã xảy ra, `PM` họp nhóm, xem xét phương án ứng phó/dùng dự phòng hoặc lập CR để tái lập Baseline; không tự ý thay đổi phạm vi.
5. **Liên kết chất lượng:** Mỗi rủi ro `Cao` phải có hành động ứng phó cụ thể trong Issue tương ứng (`#38`, `#39`, `#40`) và được đối chiếu khi nghiệm thu `[FINAL-03]` (#34).

### 3.6. Lịch sử phiên bản

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi |
| :-: | :-: | :--- | :--- |
| `v1.0` | `30/12/2026` | Nguyễn Đăng Quyền (`DEV1`, MSV `2451160818`, `@dquyen14`) | Hoàn thiện **Phần 3 – Sổ đăng ký rủi ro** gồm `10` rủi ro (`R-01`–`R-10`), thang điểm `P`/`I`, ma trận `5 × 5`, liên kết `03` Issue `risk:high` (`#38`, `#39`, `#40`), kế hoạch theo dõi/ứng phó và tổng hợp phân bổ; gắn `[FINAL-03]`, `Refs #34`. |
| `v1.1` | `01/01/2027` | Rà soát chung | Cập nhật số liệu theo baseline mới (`R-02`, `R-07`, dự phòng, EVM); giữ nguyên điểm `P`, `I` của Sổ `v1.0`. |