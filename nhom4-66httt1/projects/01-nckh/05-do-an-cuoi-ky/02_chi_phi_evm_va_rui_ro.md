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
| **PM** | Nguyễn Huy Hoàng | `81.75` | `220.000` | `17.985.000` | `20.44%` |
| **BA** | Nguyễn Thị Ngọc Khánh | `84.45` | `180.000` | `15.201.000` | `21.11%` |
| **DEV1** | Nguyễn Đăng Quyền | `81.86` | `250.000` | `20.465.000` | `20.47%` |
| **DEV2** | Nguyễn Duy Kiên | `80.01` | `220.000` | `17.602.200` | `20.00%` |
| **QA** | Nguyễn Thùy Dương | `71.93` | `160.000` | `11.508.800` | `17.98%` |
| **Tổng** | **05 thành viên** | **`400.00`** | **Bình quân: `206.905`** | **`82.762.000`** | **`100.00%`** |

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
| **1** | Chi phí nhân công (`400.00 h` × đơn giá bình quân `206.905 VNĐ/h`) | Mục `1.2` | `82.762.000` | `89.56%` |
| **2** | Chi phí hạ tầng, thiết bị & trực tiếp | Mục `1.3` | `1.250.000` | `1.35%` |
| **3** | **Đường cơ sở chi phí thực hiện công việc (`PMB = 1 + 2`)** | `82.762.000 + 1.250.000` | **`84.012.000`** | **`90.91%`** |
| **4** | **Quỹ dự phòng rủi ro (`Contingency Reserve = 10% × PMB`)** | `10% × 84.012.000` | **`8.401.200`** | **`9.09%`** |
| **5** | **TỔNG NGÂN SÁCH DỰ ÁN (`BAC = PMB + Dự phòng 10%`)** | `84.012.000 + 8.401.200` | **`92.413.200`** | **`100.00%`** |

### 1.5. Phân bổ Giá trị kế hoạch (`PV`) theo từng Milestone

Chi phí nhân công được phân bổ tỷ lệ thuận theo đúng giờ công PERT `E` của từng Milestone (`1.1`–`1.5`), cộng chi phí hạ tầng/trực tiếp theo đúng thời điểm giải ngân; cột Dự phòng `10%` được tách riêng theo chuẩn quản lý chi phí:

| Milestone | Giai đoạn | Tuần | Giờ PERT (`h`) | Nhân công (`VNĐ`) | Hạ tầng/TT (`VNĐ`) | `PV` công việc (`PMB`, `VNĐ`) | Dự phòng `10%` (`VNĐ`) | Tổng ngân sách Milestone (`VNĐ`) | `PV` lũy kế (`PMB`, `VNĐ`) | Ngân sách lũy kế (`VNĐ`) |
| :-: | :--- | :-: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`1.1`** | Khởi tạo & Xác định phạm vi | W1–W2 | `75.38` | `15.596.499` | `0` | **`15.596.499`** *(18.56%)* | `1.559.650` | `17.156.149` | `15.596.499` | `17.156.149` |
| **`1.2`** | Khảo sát, Phân tích & Thiết kế | W3–W4 | `74.79` | `15.474.425` | `1.000.000` | **`16.474.425`** *(19.61%)* | `1.647.443` | `18.121.868` | `32.070.924` | `35.278.017` |
| **`1.3`** | Dữ liệu mẫu, Xây dựng & Tích hợp | W5–W8 | `128.20` | `26.525.221` | `50.000` | **`26.575.221`** *(31.63%)* | `2.657.522` | `29.232.743` | `58.646.145` | `64.510.760` |
| **`1.4`** | Kiểm thử & Chạy thử nghiệm | W9–W10 | `71.52` | `14.797.846` | `100.000` | **`14.897.846`** *(17.73%)* | `1.489.785` | `16.387.631` | `73.543.991` | `80.898.391` |
| **`1.5`** | Hoàn thiện tài liệu & Bàn giao | W11–W12 | `50.11` | `10.368.009` | `100.000` | **`10.468.009`** *(12.46%)* | `1.046.800` | `11.514.809` | **`84.012.000`** | **`92.413.200`** |
| **Tổng** | **Toàn dự án (`28` gói WBS)** | **12 tuần** | **`400.00`** | **`82.762.000`** | **`1.250.000`** | **`84.012.000`** | **`8.401.200`** | **`92.413.200`** | — | — |

---

## PHẦN 2. BÀI TOÁN EVM TẠI MỐC GIẢ LẬP `50%` THỜI GIAN *(Chương 5 – `[FINAL-02]`)*

### 2.1. Thiết lập kịch bản giả lập tại mốc `50%` (cuối Tuần 6 – `17/01/2027`)

- **Thời điểm đánh giá:** Hết **Tuần 6 / 12 tuần** (`42 / 84` ngày lịch = **50% thời gian**).
- **Kế hoạch đến hết Tuần 6 (`PV`):** Hoàn thành `100%` Milestone `1.1`, `100%` Milestone `1.2` và `50%` Milestone `1.3` (nửa đầu W5–W8):
  - `PV = 15.596.499 + 16.474.425 + round(0.50 × 26.575.221)` = **`45.358.535 VNĐ`** *(`53.99%` PMB / `49.08%` BAC)*.
- **Tình huống thực tế giả lập (`EV`):** Do **trùng lịch thi Tuần 6** và **kỹ năng `K4` (tích hợp SDK vân tay)** còn yếu khiến module `1.3.4` chậm tiến độ, nhóm hoàn thành `100%` Milestone `1.1`, `100%` Milestone `1.2`, nhưng chỉ đạt **`38%`** khối lượng Milestone `1.3` (thay vì `50%`):
  - `EV = 15.596.499 + 16.474.425 + round(0.38 × 26.575.221)` = **`42.169.508 VNĐ`** *(`50.19%` PMB / `45.63%` BAC)*.
- **Chi phí thực tế phát sinh (`AC`):** Nhóm phải bỏ thêm giờ công gỡ lỗi driver/SDK vân tay và mua cáp chuyển/phụ kiện kiểm thử, làm chi phí thực tế vượt `EV` đúng **`3.200.000 VNĐ`**:
  - `AC = 42.169.508 + 3.200.000` = **`45.369.508 VNĐ`**.

### 2.2. Tính toán đầy đủ 06 chỉ số EVM

| STT | Chỉ số EVM | Công thức | Thay số (`VNĐ` / tỷ số) | Kết quả | Đánh giá trạng thái |
| :-: | :--- | :--- | :--- | ---: | :--- |
| **1** | **Schedule Variance (`SV`)** | `EV − PV` | `42.169.508 − 45.358.535` | **`−3.189.027 VNĐ`** | **Chậm tiến độ** (`SV < 0`) |
| **2** | **Cost Variance (`CV`)** | `EV − AC` | `42.169.508 − 45.369.508` | **`−3.200.000 VNĐ`** | **Vượt chi phí** (`CV < 0`) |
| **3** | **Schedule Performance Index (`SPI`)** | `EV / PV` | `42.169.508 / 45.358.535` | **`0.9297`** *(`92.97%`)* | **Trễ tiến độ ~7%** (`SPI < 1`) |
| **4** | **Cost Performance Index (`CPI`)** | `EV / AC` | `42.169.508 / 45.369.508` | **`0.9295`** *(`92.95%`)* | **Kém hiệu quả chi phí** (`1 đ` chi chỉ thu `0.93 đ` giá trị) |
| **5** | **Estimate at Completion (`EAC`)** | `BAC / CPI` | `92.413.200 / 0.9295` | **`99.425.903 VNĐ`** | Dự báo tổng chi vượt `BAC` nếu giữ nguyên hiệu suất hiện tại |
| **6** | **Variance at Completion (`VAC`)** | `BAC − EAC` | `92.413.200 − 99.425.903` | **`−7.012.703 VNĐ`** | **Dự báo thâm hụt ~7.01 triệu VNĐ** (`VAC < 0`) |

*(Chỉ số tham chiếu bổ sung: Thời gian dự báo hoàn thành theo xu hướng hiện tại $= 84 / 0.9297 \approx \mathbf{90\text{ ngày}}$ — trễ **+6 ngày** so với mốc `28/02/2027`; chỉ số hiệu suất chi phí cần đạt cho phần việc còn lại `TCPI (to BAC) = (BAC − EV) / (BAC − AC) = 1.0680`; nếu tính `EAC` trên `PMB` chưa dự phòng: `PMB / CPI = 90.387.185 VNĐ`.)*

### 2.3. Chẩn đoán và 02 hành động điều chỉnh cụ thể

1. **Hành động 1 — Khắc phục `SPI = 0.9297` bằng Fast-tracking & cô lập rủi ro SDK (`1.3.4`, `1.3.5`, `1.3.6`):**
   - Kích hoạt ngay lớp **`FingerprintProvider` Simulator** (`GĐ-02`) cho `1.3.4` (`#18`) và cố định **API Contract / Mock stub** giữa `1.3.5` (`#19`) và `1.3.6` (`#20`) để giao diện và tích hợp hệ thống (`1.3.7`) **không bị chặn** chờ phần cứng vân tay thật.
   - Đẩy sớm việc soạn thảo Test Case (`1.4.1`, `#22`) song song với cuối Giai đoạn 3 để bù lại độ trễ **6 ngày**, đưa dự báo tiến độ về đúng mốc `84 ngày` (`28/02/2027`).
2. **Hành động 2 — Khắc phục `CPI = 0.9295` & `VAC = −7.012.703 VNĐ` bằng tối ưu phân công và khóa trần chi phí:**
   - Áp dụng **Pair Work có giới hạn thời gian (time-box 4 h/ngày)** giữa `DEV1` (`#18`) và `DEV2` (`#19`) khi xử lý SDK vân tay, tránh kéo dài giờ công dò lỗi không hiệu quả; **khóa phạm vi tuyệt đối** (chặn các CR ngoài phạm vi như `#31 [CR-01]`) và không mua thêm thiết bị ngoài `DC-01`.
   - Mục tiêu nâng hiệu suất phần việc còn lại đạt `TCPI ≥ 1.07` để kiểm soát `AC` cuối dự án nằm gọn trong ngân sách **`BAC = 92.413.200 VNĐ`** (tối thiểu bảo toàn `Contingency Reserve 10%` ở mức an toàn).

---

## PHẦN 3. SỔ ĐĂNG KÝ RỦI RO (RISK REGISTER) *(Chương 9 – `[FINAL-03]`)*

> **Người phụ trách:** Nguyễn Đăng Quyền (`DEV1`, MSV `2451160818`, `@dquyen14`) — liên kết Issue **`[FINAL-03]`**.

*[Phần này dành cho `DEV1` hoàn thiện trực tiếp bằng commit `[final]` của cá nhân: lập bảng **tối thiểu 08–10 rủi ro thực tế**, chấm điểm `P` (1–5), `I` (1–5), `P × I`, chọn chiến lược `Avoid / Mitigate / Transfer / Accept`, ghi rõ `Risk Owner`, và gắn số `Issue #` của tối thiểu **03 GitHub Issues mang nhãn `risk:high`**.]*

| Mã rủi ro | Mô tả rủi ro | `P` (1–5) | `I` (1–5) | `P × I` | Mức độ | Chiến lược xử lý | Kế hoạch ứng phó / giảm thiểu | Risk Owner | GitHub Issue # (`risk:high`) |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :-: | :-: |
| `R-01` | *(DEV1 bổ sung: thiết bị/SDK vân tay – kỹ năng `K4` yếu)* | — | — | — | — | — | — | `DEV1` | `#38` |
| `R-02` | *(DEV1 bổ sung: quỹ giờ ít khiến trễ đường găng `1.3.5`)* | — | — | — | — | — | — | `DEV2`/`PM` | `#39` |
| `R-03` | *(DEV1 bổ sung: dữ liệu sinh trắc học – đồng thuận & lưu trữ nội bộ)* | — | — | — | — | — | — | `BA`/`QA` | `#40` |
| `R-04`..`R-10` | *(DEV1 bổ sung tối thiểu 5–7 rủi ro khác)* | — | — | — | — | — | — | — | — |
