# 01. QUAN HỆ PHỤ THUỘC PDM VÀ QUY ĐỔI THỜI LƯỢNG (EFFORT → DURATION)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Kho Fork (URL):** `https://github.com/nhh110906/project-qldacnttt`
- **Nhánh làm bài:** `nhom4-66httt1`
- **GitHub Project (URL):** https://github.com/users/nhh110906/projects/18
- **Ngày bắt đầu dự án (Ngày 0):** `2026-12-07` *(Thứ Hai, Tuần 1)*
- **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$):** `2027-02-28` *(Chủ nhật, Tuần 12 — Tổng số ngày lịch: **84 ngày**)*
- **Nhiệm vụ:** Bài thực hành 04 (Task 04) – Lập lịch biểu dự án, mạng PDM và đường găng (CPM)
- **Người phụ trách tệp:** Nguyễn Huy Hoàng (`PM`, MSV `2451160780`, `@nhh110906`)
- **Phiên bản tài liệu:** `v1.2 – Baseline giả lập 84 ngày (lập lại từ 2026-12-07)` *(Áp dụng nén tiến độ: san linh hoạt + Fast-tracking 16 cạnh + chia lại gói nghẽn + tăng ca `12.00 h/w` tại 7 tuần không thi; giữ nguyên `ΣE = 400.00 h` và tuần thi `W6`, `W12` ở `5.25 h/w`.)*

---

## MỤC LỤC

1. [Đối chiếu đầu vào bắt buộc từ TH1–TH3](#1-đối-chiếu-đầu-vào-bắt-buộc-từ-th1th3)
2. [Quy ước lịch làm việc và lịch tuần thi](#2-quy-ước-lịch-làm-việc-và-lịch-tuần-thi)
3. [Bảng quy đổi Effort (E) sang Duration (D) cho 28 gói WBS Cấp 3](#3-bảng-quy-đổi-effort-e-sang-duration-d-cho-28-gói-wbs-cấp-3)
4. [Bảng quan hệ phụ thuộc kỹ thuật PDM (28 gói WBS Cấp 3)](#4-bảng-quan-hệ-phụ-thuộc-kỹ-thuật-pdm-28-gói-wbs-cấp-3)
5. [Kiểm tra tính hợp lệ mạng DAG và ghi chú bàn giao cho tệp 02](#5-kiểm-tra-tính-hợp-lệ-mạng-dag-và-ghi-chú-bàn-giao-cho-tệp-02)

---

## 1. Đối chiếu đầu vào bắt buộc từ TH1–TH3

| Tài liệu đầu vào | Vị trí đối chiếu trong kho Fork | Trạng thái | Giá trị kế thừa chính sang Task 04 |
| :--- | :--- | :---: | :--- |
| Cây WBS 3 cấp (100% In-Scope) | `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` | `[x]` | 05 giai đoạn (`1.1`–`1.5`), **28 gói WBS Cấp 3** (`1.1.1`–`1.5.4`), 0 gói Out-of-Scope. |
| GitHub Issues khớp 1–1 WBS Cấp 3 | `02-github-projects/02_bang_anh_xa_wbs_issues.md` | `[x]` | Issues `#2`–`#30` trên Project `#18` (`1.1.5` gắn `#5`, `#6` gồm QA Gate). |
| Bảng Available Hours & lịch tuần thi | `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` | `[x]` | `Focus Factor = 0.75`; tuần thường `9.00 h/w` (`12 h` rảnh), 7 tuần tăng ca `W1,W2,W3,W5,W9,W10,W11`: `12.00 h/w`, tuần thi `W6, W12`: `5.25 h/w` (`7 h` rảnh). |
| Bảng PERT đầy đủ $E, \sigma, V = \sigma^2$ | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` | `[x]` | **28 gói** `1.1.1`–`1.5.4`, Effort Baseline $\Sigma E = 400.00\text{ h}$ (Mục 2.3), $\sigma = 9.72\text{ h}$, $P90 = 412.45\text{ h}$. |
| Bảng phân công sau cân bằng & nén | `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` | `[x]` | Baseline `84 ngày` dùng phân công sau chia lại gói nghẽn (`PM 80.25 | BA 77.95 | DEV1 71.86 | DEV2 81.51 | QA 88.43`, `BAC = 91.280.200 VNĐ`). |

---

## 2. Quy ước lịch làm việc và lịch tuần thi

### 2.1. Khung lịch 12 tuần và các tuần thi / tuần bận

Khung lịch dự án kéo dài **12 tuần (84 ngày lịch)** từ `2026-12-07` đến `2027-02-28`, áp dụng **giả định tuần thi từ Task 03** (`01_co_cau_va_nang_luc_nguon_luc.md`, Mục 4.2 & 4.3):

| Giai đoạn / Tuần | Khoảng thời gian | Trạng thái | Công suất khả dụng/tuần/TV | Ghi chú tác động |
| :--- | :---: | :---: | :---: | :--- |
| **GĐ 1 (`1.1`) · Tuần 1–2** | `07/12/2026 – 20/12/2026` | **Tăng ca (`OT`)** | `12.00 h/tuần` | `PM` (`12.00 h` W1, `10.74 h` W2) & `BA` (`9.18 h` W2) dồn việc sớm. |
| **GĐ 2 (`1.2`) · Tuần 3** | `21/12/2026 – 27/12/2026` | **Tăng ca (`OT`)** | `12.00 h/tuần` | `BA` (`11.23 h`), `QA` (`9.68 h`). |
| **GĐ 2 (`1.2`) · Tuần 4** | `28/12/2026 – 03/01/2027` | Bình thường | `9.00 h/tuần` | Giữ trần chuẩn `9.00 h/w`. |
| **GĐ 3 (`1.3`) · Tuần 5** | `04/01/2027 – 10/01/2027` | **Tăng ca (`OT`)** | `12.00 h/tuần` | `BA` (`9.43 h`), `DEV2` (`12.00 h`). |
| **Tuần 6 (trong GĐ 3)** | `11/01/2027 – 17/01/2027` | **Tuần thi giữa kỳ** | **`5.25 h/tuần`** | Giữ nguyên công suất tuần thi (`7.0 h × 0.75`). |
| **GĐ 3 (`1.3`) · Tuần 7–8** | `18/01/2027 – 31/01/2027` | Bình thường | `9.00 h/tuần` | Giữ trần chuẩn `9.00 h/w`. |
| **GĐ 4 (`1.4`) · Tuần 9–10** | `01/02/2027 – 14/02/2027` | **Tăng ca (`OT`)** | `12.00 h/tuần` | W9: `DEV1/DEV2/QA` (`12.00 h`); W10: `DEV2` (`9.50 h`), `QA` (`11.40 h`). |
| **GĐ 5 (`1.5`) · Tuần 11** | `15/02/2027 – 21/02/2027` | **Tăng ca (`OT`)** | `12.00 h/tuần` | `BA` (`12.00 h`). |
| **Tuần 12 (trong GĐ 5)** | `22/02/2027 – 28/02/2027` | **Tuần thi / Bảo vệ** | **`5.25 h/tuần`** | Giữ nguyên công suất tuần thi (`7.0 h × 0.75`). |

### 2.2. Quỹ giờ khả dụng thực tế từng thành viên (`v1.2`, Baseline`84 ngày`)

Áp dụng thống nhất cho **cả 05 thành viên** (`PM`, `BA`, `DEV1`, `DEV2`, `QA`):
- **Tuần bình thường (`W4, W7, W8`):** `9.00 h/tuần` *(12 h rảnh × 0.75)*.
- **Tuần tăng ca (`W1, W2, W3, W5, W9, W10, W11`):** **`12.00 h/tuần`** *(16 h rảnh × 0.75 — không vượt trần `12 h` khả dụng/tuần/người)*.
- **Tuần thi (`W6, W12`):** **`5.25 h/tuần`** *(7 h rảnh × 0.75)*.
- **Gói giao thoa tuần thi (`1.3.3`–`1.3.6`, `1.5.2`–`1.5.4`):** `0.5 × 12.00 + 0.5 × 5.25 =` **`8.625 h/tuần/người`** *(hoặc `7.125 h/tuần/người` ở chế độ cơ sở `9.00 h/w` chưa tăng ca)*.

### 2.3. Công thức quy đổi chuẩn Effort → Duration (Phương án B — theo người gánh nặng nhất)

- **Thời lượng theo người gánh nặng nhất (`D12` trên CPM thuần sau nén):** $D = \left\lceil \dfrac{\max_r(\text{giờ vai trò } r)}{C_{\text{cá nhân}}} \times 7 \right\rceil$ *(đảm bảo không vai trò nào vượt công suất ngay cả khi gói chạy riêng lẻ).*
- **Thời lượng thực tế trên lịch san nguồn lực `84 ngày` (`Dur_LVL`):** tính bằng mô phỏng san tải linh hoạt ngày-theo-ngày, cộng tất cả gói chạy song song, bảo đảm **`0` cặp `(Tuần, Vai trò)` vượt công suất**.
- **Nguồn $E$:** cột `E (h)` Mục 2.3 của `02_bang_uoc_luong_pert_wbs.md` ($\Sigma E = 400.00\text{ h}$ — giữ nguyên).
- **Tổng hợp các phương án đã phân tích:** `104 ngày` *(CPM thuần `9 h/w` chưa nén)* → `147 ngày` *(RCPSP không ngắt quãng, `0` quá tải)* → `130 ngày` *(san linh hoạt)* → `113 ngày` *(+ Fast-tracking 16 cạnh)* → `101 ngày` *(+ chia lại gói nghẽn)* → **`84 ngày`** *(+ tăng ca `12 h/w` tại 7 tuần không thi — **Baseline lập lại từ `07/12/2026`**)*.

---

## 3. Bảng quy đổi Effort (E) sang Duration (D) cho 28 gói WBS Cấp 3

> **Lưu ý Issue #:** 28 gói WBS ánh xạ đủ `#2`–`#30` trên GitHub Project `#18` (gói `1.1.5` gắn cặp `#5` và `#6` theo `02_bang_anh_xa_wbs_issues.md`). $E$ lấy từ PERT Mục 2.3 ($\Sigma E = 400.00\text{ h}$). Người phụ trách trực tiếp lấy theo Mục 3.4 & 7.2 của `03_danh_gia_va_can_bang_nguon_luc.md`.

| Mã WBS | Issue # | Tên gói công việc | Phụ trách sau cân bằng & chia lại | Effort $E$ (h) | Vai trò nặng nhất (h) | Trùng tuần thi? | $D_{\text{CPM}}$ (`12 h/w`) | `Dur_LVL` (lịch `84d`) |
| :-: | :-: | :--- | :--- | ---: | ---: | :-: | ---: | ---: |
| `1.1.1` | `#7` | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh `nhom4-66httt1` | `PM`, `DEV2`, `QA` | 9.20 | `PM` (4.58) | Không | **3** | **3** |
| `1.1.2` | `#2` | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | `PM`, `QA` | 10.98 | `PM` (8.23) | Không | **5** | **7** |
| `1.1.3` | `#3` | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | `BA`, `PM` | 14.84 | `BA` (12.61) | Không | **8** | **8** |
| `1.1.4` | `#4` | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | `DEV1`, `PM`, `QA` *(+3.00h)* | 18.10 | `DEV1` (12.38) | Không | **8** | **8** |
| `1.1.5` | `#5, #6` | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi *(gồm QA Gate)* | `DEV2`, `QA`, `PM` | 11.28 | `DEV2` (6.78) | Không | **4** | **5** |
| `1.1.6` | `#8` | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | `BA`, `PM`, `QA` | 10.98 | `BA` (4.37) | Không | **3** | **3** |
| `1.2.1` | `#9` | Khảo sát quy trình điểm danh thực tế & xác nhận giả định `GĐ-01`–`GĐ-07` | `BA`, `QA`, `PM` | 11.28 | `BA` (6.78) | Không | **4** | **4** |
| `1.2.2` | `#10` | Soạn thảo SRS, Use Case & luồng nghiệp vụ `F1`–`F9` | `BA`, `QA`, `PM` *(chia lại)* | 21.66 | `BA` (10.83) | Không | **7** | **10** |
| `1.2.3` | `#11` | Đánh giá & chốt công nghệ (AI/CV, BE, FE, CSDL) và thiết bị/SDK vân tay | `DEV1`, `DEV2`, `PM` | 9.50 | `DEV1` (4.27) | Không | **3** | **3** |
| `1.2.4` | `#12` | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | `DEV1`, `DEV2` | 11.57 | `DEV1` (7.51) | Không | **5** | **6** |
| `1.2.5` | `#13` | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | `DEV2`, `PM`, `QA` | 11.28 | `DEV2` (7.35) | Không | **5** | **5** |
| `1.2.6` | `#14` | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | `BA`, `DEV2`, `PM` | 9.50 | `BA` (6.17) | Không | **4** | **9** |
| `1.3.1` | `#15` | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | `BA`, `QA`, `PM` | 10.98 | `BA/QA` (4.94) | Không | **3** | **11** |
| `1.3.2` | `#16` | Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | `DEV2`, `PM` | 9.20 | `DEV2` (5.06) | Không | **3** | **3** |
| `1.3.3` | `#17` | Phát triển Module nhận diện khuôn mặt (`F5`: đăng ký mẫu, trích xuất đặc trưng, check-in) | `DEV1`, `QA`, `BA` *(chia lại)* | 25.52 | `DEV1` (12.16) | **Có (Tuần 6)** | **10** | **13** |
| `1.3.4` | `#18` | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (`F6`: tích hợp SDK) | `DEV1`, `PM` | 20.18 | `DEV1` (16.15) | **Có (Tuần 6)** | **14** | **15** |
| `1.3.5` | `#19` | Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`: sinh viên, lớp, RBAC, báo cáo) | `DEV2`, `PM` | 25.52 | `DEV2` (16.58) | **Có (Tuần 6)** | **14** | **17** |
| `1.3.6` | `#20` | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (`F1`–`F9`) | `DEV2`, `PM`, `BA` | 20.18 | `DEV2` (13.09) | **Có (Tuần 6)** | **11** | **20** |
| `1.3.7` | `#21` | Tích hợp toàn hệ thống (Camera + Vân tay + BE + FE + CSDL), Code Review & tối ưu | `DEV1`, `DEV2`, `PM`, `QA` | 16.62 | `DEV1` (7.48) | Không | **5** | **12** |
| `1.4.1` | `#22` | Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | `QA` | 10.98 | `QA` (10.98) | Không | **7** | **17** |
| `1.4.2` | `#23` | Kiểm thử chức năng các phân hệ nghiệp vụ (`F1`–`F4`, `F7`–`F9`) & phân quyền RBAC | `QA`, `BA`, `PM` | 14.84 | `QA` (9.65) | Không | **6** | **6** |
| `1.4.3` | `#24` | Kiểm thử đo độ chính xác khuôn mặt (`F5`, `MT1 ≥ 90%`) & vân tay (`F6`, `MT2 ≥ 95%`) | `QA`, `PM`, `BA` | 14.84 | `QA` (8.90) | Không | **6** | **11** |
| `1.4.4` | `#25` | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | `DEV2`, `DEV1`, `PM`, `QA` | 18.10 | `DEV2` (6.34) | Không | **4** | **9** |
| `1.4.5` | `#26` | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | `PM`, `BA`, `DEV1`, `DEV2`, `QA` | 12.76 | `PM` (4.45) | Không | **3** | **3** |
| `1.5.1` | `#27` | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | `BA`, `QA` *(+2.00h)* | 14.84 | `BA` (10.60) | Không | **7** | **7** |
| `1.5.2` | `#28` | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | `PM`, `BA`, `QA`, `DEV1`, `DEV2` | 20.18 | `PM` (5.06) | **Có (Tuần 12)** | **5** | **10** |
| `1.5.3` | `#29` | Kiểm tra quy chuẩn kho GitHub (`.gitignore`, bảo mật dữ liệu) & mở Pull Request nộp bài | `PM`, `QA`, `DEV2` *(chia lại)* | 7.42 | `PM` (3.92) | **Có (Tuần 12)** | **4** | **5** |
| `1.5.4` | `#30` | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | `PM`, `BA`, `DEV1`, `DEV2`, `QA` | 7.67 | `BA/DEV1` (1.54) | **Có (Tuần 12)** | **2** | **3** |
| | | **Tổng 28/28 gói WBS Cấp 3 In-Scope** | | **400.00** | | | | |

> **Ghi chú:** Cột `D_CPM (12 h/w)` là Duration theo người nặng nhất trên CPM thuần sau nén; cột `Dur_LVL` là số ngày lịch trải dài thực tế của gói trên **Schedule Baseline san nguồn lực `84 ngày`** (`0` quá tải tuần).

---

## 4. Bảng quan hệ phụ thuộc kỹ thuật PDM (28 gói WBS Cấp 3)

| Mã WBS | Tên gói công việc | Tiền nhiệm (`Predecessors`) | Loại | Lead / Lag (ngày) | Lý do phụ thuộc kỹ thuật |
| :-: | :--- | :--- | :---: | :---: | :--- |
| `1.1.1` | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh | `—` *(Khởi đầu)* | `—` | `0` | Gói mở đầu dự án (Ngày 0). |
| `1.1.2` | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | `1.1.1` | `SS` | `+1d` | Sau ngày đầu chốt tên đề tài & vai trò ở `1.1.1`, PM bắt đầu viết Tổng quan song song lúc hoàn thiện Collaborators. |
| `1.1.3` | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Acceptance) | `1.1.2` | `SS` | `+2d` | Sau khi mục tiêu SMART sơ bộ hình thành (2 ngày đầu của `1.1.2`), BA bắt đầu cụ thể hóa phân hệ `F1`–`F9` và phạm vi. |
| `1.1.4` | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | `1.1.3` | `SS` | `+2d` | Khi danh mục Deliverables & In-Scope sơ bộ hoàn thành ở `1.1.3`, DEV1 triển khai tách gói WBS 3 cấp song song. |
| `1.1.5` | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | `1.1.3`, `1.1.4` | `SS` | `+2d` (`1.1.3`), `+2d` (`1.1.4`) | Khi khung WBS bước đầu thành hình (sau 2 ngày của `1.1.4`), DEV2/QA ghép vai trò RACI và viết quy trình Change Request. |
| `1.1.6` | Lập kế hoạch tiến độ, Sổ đăng ký rủi ro & Chốt Scope Baseline | `1.1.2`, `1.1.3`, `1.1.4`, `1.1.5` | `FS` | `0` | Phải chốt xong toàn bộ tài liệu `01`–`05` của GĐ 1 mới đóng gói Scope Baseline. |
| `1.2.1` | Khảo sát quy trình điểm danh thực tế & xác nhận giả định | `1.1.3`, `1.1.6` | `FS` | `0` | Bắt đầu GĐ 2 sau khi Scope Baseline đã khóa để đối chiếu đúng giả định `GĐ-01`–`GĐ-07`. |
| `1.2.2` | Soạn thảo SRS, Use Case & luồng nghiệp vụ `F1`–`F9` | `1.2.1` | `SS` | `+2d` | Sau 2 ngày thu thập thông tin đầu tiên từ khảo sát `1.2.1`, BA bắt đầu viết khung SRS & Use Case. |
| `1.2.3` | Đánh giá & chốt công nghệ và thiết bị/SDK vân tay | `1.2.1` | `SS` | `+1d` | Ngay khi có kết quả khảo sát hiện trạng thiết bị/phòng học ở ngày 1 của `1.2.1`, DEV1/DEV2 tiến hành thử SDK & chốt Tech Stack. |
| `1.2.4` | Thiết kế kiến trúc tổng thể & bảo mật dữ liệu sinh trắc học | `1.2.2`, `1.2.3` | `SS` (`1.2.2`), `FS` (`1.2.3`) | `+4d` (`1.2.2`), `0` (`1.2.3`) | Cần chốt Tech Stack/SDK (`1.2.3`) hoàn chỉnh và nắm được các luồng Use Case lõi của SRS (`1.2.2` sau 4 ngày). |
| `1.2.5` | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | `1.2.2`, `1.2.4` | `FS` (`1.2.2`), `SS` (`1.2.4`) | `-2d` (`1.2.2`), `+2d` (`1.2.4`) | Chạy khi SRS gần xong phần thực thể (`FS-2d`) và kiến trúc dữ liệu ở `1.2.4` đã định hình (`SS+2d`). |
| `1.2.6` | Thiết kế giao diện mẫu (Wireframe/UI Flow) | `1.2.2` | `FS` | `-2d` | Khi các Use Case chính trong SRS `1.2.2` đã định hình (2 ngày trước khi đóng SRS), BA/DEV2 vẽ Wireframe song song. |
| `1.3.1` | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm | `1.2.1`, `1.2.3` | `FS` | `0` | Cần chốt xong quy trình & thông số camera/đầu đọc vân tay ở `1.2.3` mới thu mẫu đúng chuẩn. |
| `1.3.2` | Thiết lập môi trường phát triển, khởi tạo CSDL & Seed Data | `1.2.3`, `1.2.5` | `FS` | `0` | Phải chốt Tech Stack (`1.2.3`) và lược đồ ERD (`1.2.5`) mới chạy DDL khởi tạo CSDL. |
| `1.3.3` | Phát triển Module nhận diện khuôn mặt (`F5`) | `1.2.4`, `1.3.1`, `1.3.2` | `FS` | `0` | Cần kiến trúc `1.2.4`, ảnh mẫu `1.3.1` và CSDL `1.3.2` để lưu vector embedding. |
| `1.3.4` | Phát triển Module xác thực vân tay & Simulator (`F6`) | `1.2.3`, `1.2.4`, `1.3.2` | `FS` | `0` | Cần SDK/thiết bị (`1.2.3`), interface `FingerprintProvider` (`1.2.4`) và CSDL (`1.3.2`). |
| `1.3.5` | Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`) | `1.2.2`, `1.2.4`, `1.2.5`, `1.3.2` | `FS` | `0` | Cần đầy đủ SRS, kiến trúc API, ERD và môi trường CSDL đã khởi tạo. |
| `1.3.6` | Phát triển Giao diện người dùng (`F1`–`F9`) | `1.2.6`, `1.3.5` | `FS` (`1.2.6`), `SS` (`1.3.5`) | `0` (`1.2.6`), `+4d` (`1.3.5`) | Sau khi chốt Wireframe `1.2.6` và Backend hoàn thành API Contract/khung đầu (`SS+4d` từ `1.3.5`), Frontend phát triển song song. |
| `1.3.7` | Tích hợp toàn hệ thống, Code Review & tối ưu | `1.3.3`, `1.3.4`, `1.3.5`, `1.3.6` | `FS` | `0` | Phải hoàn thành cả 4 module lõi (`F5`, `F6`, Backend, Frontend) mới tích hợp đầu-cuối. |
| `1.4.1` | Lập Kế hoạch kiểm thử (Test Plan) & Test Cases | `1.2.2`, `1.3.1` | `FS` | `0` | Bám sát SRS (`1.2.2`) và bộ dữ liệu mẫu (`1.3.1`) để viết trước Test Plan song song GĐ 3 (`B10`). |
| `1.4.2` | Kiểm thử chức năng nghiệp vụ (`F1`–`F4`, `F7`–`F9`) & RBAC | `1.3.7`, `1.4.1` | `FS` | `0` | Cần bản dựng tích hợp `1.3.7` và bộ Test Cases `1.4.1`. |
| `1.4.3` | Kiểm thử đo độ chính xác `MT1` (khuôn mặt) & `MT2` (vân tay) | `1.3.1`, `1.3.7`, `1.4.1` | `FS` | `0` | Cần bản dựng `1.3.7`, bộ mẫu `1.3.1` và kịch bản đo `1.4.1`. |
| `1.4.4` | Sửa lỗi (Bug Fixing) & Kiểm thử hồi quy (Regression Testing) | `1.4.2`, `1.4.3` | `FS` | `0` | Tổng hợp toàn bộ log lỗi từ kiểm thử chức năng & kiểm thử độ chính xác để sửa và retest. |
| `1.4.5` | Chạy thử nghiệm thực tế (Pilot Test) & lập biên bản | `1.4.4` | `FS` | `0` | Chỉ chạy Pilot trên lớp mẫu sau khi đã sửa lỗi và vượt qua Regression Testing. |
| `1.5.1` | Biên soạn Tài liệu hướng dẫn cài đặt & HDSD | `1.3.7`, `1.4.5` | `FS` (`1.3.7`), `SS` (`1.4.5`) | `0` (`1.3.7`), `+1d` (`1.4.5`) | Hệ thống đã đóng tính năng ở `1.3.7` và ngay sau ngày đầu chạy Pilot (`SS+1d`), BA hoàn thiện HDSD thực tế. |
| `1.5.2` | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết & Slide thuyết trình | `1.4.4`, `1.4.5`, `1.5.1` | `FS` (`1.4.4`, `1.4.5`), `SS` (`1.5.1`) | `0` (`1.4.4`, `1.4.5`), `+2d` (`1.5.1`) | Phải có kết quả sửa lỗi, biên bản Pilot xong và phần khung đầu của HDSD (`SS+2d`). |
| `1.5.3` | Kiểm tra quy chuẩn kho GitHub (`.gitignore`, bảo mật) & mở PR | `1.5.1`, `1.5.2` | `FS` (`1.5.1`), `FF` (`1.5.2`) | `0` | Chỉ mở PR nộp bài sau khi HDSD xong (`1.5.1`) và đồng thời hoàn tất cùng lúc chốt báo cáo/slide (`FF` với `1.5.2`). |
| `1.5.4` | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với GVHD | `1.5.2`, `1.5.3` | `FS` | `0` | Phải có Slide/Báo cáo hoàn chỉnh và PR đã mở trên GitHub mới bước vào bảo vệ. |

---

## 5. Kiểm tra tính hợp lệ mạng DAG và ghi chú bàn giao cho tệp 02

### 5.1. Kết quả kiểm tra tính hợp lệ DAG (Bước 2.3)
- **Không tồn tại vòng lặp (Cycle):** Mọi quan hệ chỉ hướng về gói cùng cấp sau hoặc giai đoạn kế tiếp (`1.1` → `1.2` → `1.3` → `1.4` → `1.5`) — **0 vòng lặp**.
- **Không tồn tại nút mồ côi:**
  - Duy nhất gói khởi đầu `1.1.1` không có tiền nhiệm.
  - Duy nhất gói kết thúc `1.5.4` không có kế tiếp (`1.5.4` phụ thuộc `1.5.2`, `1.5.3`).
  - Mọi gói trung gian còn lại (`1.1.2`–`1.5.3`) đều có ít nhất 1 `Predecessor` và ít nhất 1 `Successor`.
- **Giải trình đầy đủ quan hệ đặc biệt:** Toàn bộ `SS`, `FF` và `Lead/Lag` đều có lý do kỹ thuật gắn với tiến độ thực tế của nhóm.

### 5.2. Đầu vào bàn giao cho Nhiệm vụ 2 (`02_mang_cong_viec_va_duong_gang_cpm.md`)
- Bảng **28 gói WBS** giữ nguyên mã `1.1.1`–`1.5.4`, Issue `#2`–`#30` và giữ nguyên toàn bộ quan hệ bắt buộc; **16 cạnh `FS`** đã được chuyển sang `SS/lead` trong bước Fast-tracking (liệt kê đầy đủ tại Mục 4 tệp `02` và Mục 4 tệp `03`).
- Baseline  lập lại từ `2026-12-07` → `2027-02-28` (`84 ngày lịch`, `0` quá tải tuần với `12 h/w` tại 7 tuần tăng ca `W1,W2,W3,W5,W9,W10,W11`, giữ `W6, W12` ở `5.25 h/w`), **`P(đúng hạn) ≈ 50%`, không có buffer**.

---

## 6. Nhật ký phiên bản

| Phiên bản | Ngày | Người thực hiện | Nội dung |
| :-: | :-: | :--- | :--- |
| `v1.2` | 30/12/2026 | Nhóm `nhom4-66httt1` | **Thay đổi giả định quỹ giờ & chốt Baseline `84 ngày` (lập lại từ `07/12/2026`):** cập nhật công suất tuần thường `9.00 h/w`, tuần thi `W6/W12: 5.25 h/w`, 7 tuần OT `12.00 h/w`; Duration theo người nặng nhất (Phương án B) và `Dur_LVL` trên lịch san tải `84 ngày`. |
