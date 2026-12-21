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
| Bảng Available Hours & lịch tuần thi | `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` | `[x]` | `Focus Factor = 0.75`; giờ khả dụng/tuần lấy ở Mục 4.2 (tuần bình thường `2.25`–`2.63 h`, tuần thi `0.75`–`1.35 h`); tạm tính 02 tuần thi (Tuần 6, Tuần 12). |
| Bảng PERT đầy đủ $E, \sigma, V = \sigma^2$ | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` | `[x]` | **28 gói** `1.1.1`–`1.5.4`, Effort Baseline $\Sigma E = 400.00\text{ h}$ (Mục 2.3), $\sigma = 9.72\text{ h}$, $P90 = 412.45\text{ h}$. |
| Bảng phân công sau cân bằng tải | `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` | `[x]` | Người trực tiếp làm từng gói lấy theo Mục 3.4 & 7.2 (sau Resource Leveling). Duration dùng **cả** $E$ của gói, không dùng các dòng giờ cũ còn sót trong Mục 3.4. |

---

## 2. Quy ước lịch làm việc và lịch tuần thi

### 2.1. Khung lịch 12 tuần và các tuần thi / tuần bận

Khung lịch dự án kéo dài **12 tuần (84 ngày lịch)** từ `2026-12-07` đến `2027-02-28`, áp dụng **giả định tuần thi từ Task 03** (`01_co_cau_va_nang_luc_nguon_luc.md`, Mục 4.2 & 4.3):

| Giai đoạn / Tuần | Khoảng thời gian | Trạng thái | Quỹ giờ khả dụng TB/tuần/TV | Ghi chú tác động |
| :--- | :---: | :---: | :---: | :--- |
| **GĐ 1 (`1.1`) · Tuần 1–2** | `07/12/2026 – 20/12/2026` | Bình thường | `2.40 h/tuần` | Toàn nhóm sẵn sàng đủ `Focus Factor = 0.75`. |
| **GĐ 2 (`1.2`) · Tuần 3–4** | `21/12/2026 – 03/01/2027` | Bình thường | `2.40 h/tuần` | Hoàn tất SRS, chốt Tech Stack/SDK (`1.2.3`), ERD, Wireframe. |
| **GĐ 3 (`1.3`) · Tuần 5, 7, 8** | `04/01 – 10/01` & `18/01 – 31/01/2027` | Bình thường | `2.40 h/tuần` | Xây dựng dữ liệu, AI, Backend, UI và tích hợp. |
| **Tuần 6 (trong GĐ 3)** | `11/01/2027 – 17/01/2027` | **Tuần thi giữa kỳ** | `1.10 h/tuần` | Giảm ~54% công suất; các gói cốt lõi (`1.3.3`–`1.3.6`) bị giãn Duration. |
| **GĐ 4 (`1.4`) · Tuần 9–10** | `01/02/2027 – 14/02/2027` | Bình thường | `2.40 h/tuần` | Kiểm thử chức năng, độ chính xác `MT1/MT2`, sửa lỗi, Pilot. |
| **GĐ 5 (`1.5`) · Tuần 11** | `15/02/2027 – 21/02/2027` | Bình thường | `2.40 h/tuần` | Soạn HDSD, tổng hợp báo cáo và slide. |
| **Tuần 12 (trong GĐ 5)** | `22/02/2027 – 28/02/2027` | **Tuần thi / Bảo vệ** | `1.10 h/tuần` | Giảm công suất cho `1.5.2`, `1.5.3`, `1.5.4` khi chuẩn bị PR và bảo vệ. |

### 2.2. Quỹ giờ khả dụng thực tế từng thành viên (kế thừa từ Task 03)

| Thành viên | Vai trò | Tuần bình thường ($h/\text{tuần}$) | Tuần thi ($h/\text{tuần}$) | Gói giao thoa 1 tuần thi + 1 tuần bình thường ($0.5\,C_{\text{bt}} + 0.5\,C_{\text{thi}}$) |
| :--- | :---: | ---: | ---: | ---: |
| Nguyễn Huy Hoàng | **PM** | `2.25` | `1.275` (`1.28`) | `1.763` |
| Nguyễn Thị Ngọc Khánh | **BA** | `2.625` (`2.63`) | `0.75` | `1.688` |
| Nguyễn Đăng Quyền | **DEV1** | `2.40` | `1.35` | `1.875` |
| Nguyễn Duy Kiên | **DEV2** | `2.475` (`2.48`) | `0.975` (`0.98`) | `1.725` |
| Nguyễn Thùy Dương | **QA** | `2.25` | `1.125` (`1.13`) | `1.688` |

### 2.3. Công thức quy đổi chuẩn Effort → Duration

- **Thời lượng theo tuần:** $D_{\text{tuần}} = \dfrac{E_{\text{gói}}}{\sum (\text{Giờ khả dụng/tuần của các TV trực tiếp làm gói})}$
- **Thời lượng theo ngày lịch:** $D = \lceil D_{\text{tuần}} \times 7 \rceil$ *(làm tròn lên số nguyên ngày lịch; dùng thống nhất đơn vị **ngày lịch**, mốc khởi đầu tại **Ngày 0**).*
- **Nguồn $E$:** cột `E (h)` Mục 2.3 của `02_bang_uoc_luong_pert_wbs.md` (Scope Baseline đề xuất $\Sigma E = 400.00\text{ h}$). Mã gói và Issue `#` khớp `02_bang_anh_xa_wbs_issues.md` (`#2`–`#30`).
- **Người trực tiếp làm gói:** danh sách vai trò sau cân bằng tải ở Mục 3.4 tệp `03` (mọi vai trò có giờ $> 0$). Các dòng giờ trong Mục 3.4 vẫn là số liệu trước khi PERT được đồng bộ lên `400.00 h`, nên **không** dùng làm $E$.
- **Mẫu số quỹ giờ:** giờ khả dụng/tuần ở Mục 4.2 tệp `01` của Task 03 (`giờ rảnh × 0.75`), làm tròn hiển thị 2 chữ số thập phân. Không chia $E$ cho `8 giờ/ngày`.
- **Quy ước tác động tuần thi:** Các gói chạy qua tuần thi Tuần 6 (`1.3.3`–`1.3.6`) hoặc Tuần 12 (`1.5.2`–`1.5.4`) dùng quỹ giờ bình quân gia quyền ($0.5\,C_{\text{bt}} + 0.5\,C_{\text{thi}}$).
- **Ví dụ minh họa (`1.3.5` — Backend/API):** $E = 25.52\text{ h}$ (PERT Mục 2.3). Nhóm trực tiếp sau cân bằng là `DEV2` + `PM`, gói đi qua Tuần 6 $\Rightarrow \sum \text{Cap} = 1.73 + 1.76 = 3.49\text{ h/tuần} \Rightarrow D_{\text{tuần}} = 25.52 / 3.49 = 7.31\text{ tuần} \Rightarrow D = \lceil 7.31 \times 7 \rceil = \lceil 51.17 \rceil = \mathbf{52\text{ ngày lịch}}$.

---

## 3. Bảng quy đổi Effort (E) sang Duration (D) cho 28 gói WBS Cấp 3

> **Lưu ý Issue #:** 28 gói WBS ánh xạ đủ `#2`–`#30` trên GitHub Project `#18` (gói `1.1.5` gắn cặp `#5` và `#6` theo `02_bang_anh_xa_wbs_issues.md`). $E$ lấy từ PERT Mục 2.3 ($\Sigma E = 400.00\text{ h}$). Người phụ trách trực tiếp lấy theo Mục 3.4 & 7.2 của `03_danh_gia_va_can_bang_nguon_luc.md`.

| Mã WBS | Issue # | Tên gói công việc | Phụ trách trực tiếp sau cân bằng | Effort $E$ (h) | Tổng quỹ giờ/tuần ($h/w$) | Trùng tuần thi? | $D_{\text{tuần}}$ | $D$ (ngày lịch) |
| :-: | :-: | :--- | :--- | ---: | ---: | :-: | ---: | ---: |
| `1.1.1` | `#7` | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh `nhom4-66httt1` | `PM`, `DEV2`, `QA` | 9.20 | 6.98 | Không | 1.32 | **10** |
| `1.1.2` | `#2` | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | `PM`, `QA` | 10.98 | 4.50 | Không | 2.44 | **18** |
| `1.1.3` | `#3` | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | `BA`, `PM` | 14.84 | 4.88 | Không | 3.04 | **22** |
| `1.1.4` | `#4` | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | `DEV1`, `PM` | 18.10 | 4.65 | Không | 3.89 | **28** |
| `1.1.5` | `#5, #6` | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi *(gồm QA Gate)* | `DEV2`, `QA`, `PM` | 11.28 | 6.98 | Không | 1.62 | **12** |
| `1.1.6` | `#8` | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | `BA`, `PM`, `QA` | 10.98 | 7.13 | Không | 1.54 | **11** |
| `1.2.1` | `#9` | Khảo sát quy trình điểm danh thực tế & xác nhận giả định `GĐ-01`–`GĐ-07` | `BA`, `QA`, `PM` | 11.28 | 7.13 | Không | 1.58 | **12** |
| `1.2.2` | `#10` | Soạn thảo SRS, Use Case & luồng nghiệp vụ `F1`–`F9` | `BA`, `QA` | 21.66 | 4.88 | Không | 4.44 | **32** |
| `1.2.3` | `#11` | Đánh giá & chốt công nghệ (AI/CV, BE, FE, CSDL) và thiết bị/SDK vân tay | `DEV1`, `DEV2`, `PM` | 9.50 | 7.13 | Không | 1.33 | **10** |
| `1.2.4` | `#12` | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | `DEV1`, `DEV2` | 11.57 | 4.88 | Không | 2.37 | **17** |
| `1.2.5` | `#13` | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | `DEV2`, `PM`, `QA` | 11.28 | 6.98 | Không | 1.62 | **12** |
| `1.2.6` | `#14` | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | `BA`, `DEV2`, `PM` | 9.50 | 7.35 | Không | 1.29 | **10** |
| `1.3.1` | `#15` | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | `BA`, `QA`, `PM` | 10.98 | 7.13 | Không | 1.54 | **11** |
| `1.3.2` | `#16` | Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | `DEV2`, `PM` | 9.20 | 4.73 | Không | 1.95 | **14** |
| `1.3.3` | `#17` | Phát triển Module nhận diện khuôn mặt (`F5`: đăng ký mẫu, trích xuất đặc trưng, check-in) | `DEV1`, `QA`, `BA` | 25.52 | 5.25 | **Có (Tuần 6)** | 4.86 | **35** |
| `1.3.4` | `#18` | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (`F6`: tích hợp SDK) | `DEV1`, `PM` | 20.18 | 3.64 | **Có (Tuần 6)** | 5.54 | **39** |
| `1.3.5` | `#19` | Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`: sinh viên, lớp, RBAC, báo cáo) | `DEV2`, `PM` | 25.52 | 3.49 | **Có (Tuần 6)** | 7.31 | **52** |
| `1.3.6` | `#20` | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (`F1`–`F9`) | `DEV2`, `PM`, `BA` | 20.18 | 5.18 | **Có (Tuần 6)** | 3.90 | **28** |
| `1.3.7` | `#21` | Tích hợp toàn hệ thống (Camera + Vân tay + BE + FE + CSDL), Code Review & tối ưu | `DEV1`, `DEV2`, `PM`, `QA` | 16.62 | 9.38 | Không | 1.77 | **13** |
| `1.4.1` | `#22` | Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | `QA` | 10.98 | 2.25 | Không | 4.88 | **35** |
| `1.4.2` | `#23` | Kiểm thử chức năng các phân hệ nghiệp vụ (`F1`–`F4`, `F7`–`F9`) & phân quyền RBAC | `QA`, `BA`, `PM` | 14.84 | 7.13 | Không | 2.08 | **15** |
| `1.4.3` | `#24` | Kiểm thử đo độ chính xác khuôn mặt (`F5`, `MT1 ≥ 90%`) & vân tay (`F6`, `MT2 ≥ 95%`) | `QA`, `PM`, `BA` | 14.84 | 7.13 | Không | 2.08 | **15** |
| `1.4.4` | `#25` | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | `DEV2`, `DEV1`, `PM`, `QA` | 18.10 | 9.38 | Không | 1.93 | **14** |
| `1.4.5` | `#26` | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | `PM`, `BA`, `DEV1`, `DEV2`, `QA` | 12.76 | 12.00 | Không | 1.06 | **8** |
| `1.5.1` | `#27` | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | `BA`, `QA` | 14.84 | 4.88 | Không | 3.04 | **22** |
| `1.5.2` | `#28` | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | `PM`, `BA`, `QA`, `DEV1`, `DEV2` | 20.18 | 8.74 | **Có (Tuần 12)** | 2.31 | **17** |
| `1.5.3` | `#29` | Kiểm tra quy chuẩn kho GitHub (`.gitignore`, bảo mật dữ liệu) & mở Pull Request nộp bài | `PM` | 7.42 | 1.76 | **Có (Tuần 12)** | 4.22 | **30** |
| `1.5.4` | `#30` | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | `PM`, `BA`, `DEV1`, `DEV2`, `QA` | 7.67 | 8.74 | **Có (Tuần 12)** | 0.88 | **7** |
| | | **Tổng 28/28 gói WBS Cấp 3 In-Scope** | | **400.00** | | | | |

> **Điểm kiểm tra Bước 1 (3 gói kỹ thuật lõi):**
> - `1.3.3` ($E = 25.52\text{ h}$) $\rightarrow D = \mathbf{35\text{ ngày}}$; `1.3.4` ($E = 20.18\text{ h}$) $\rightarrow D = \mathbf{39\text{ ngày}}$; `1.3.5` ($E = 25.52\text{ h}$) $\rightarrow D = \mathbf{52\text{ ngày}}$. Không chia $E$ cho `8 giờ/ngày`. Nếu chia `8 giờ/ngày`, ba gói này chỉ còn khoảng `3`–`4` ngày và sai công suất sinh viên ở Task 03.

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
- Bảng **28 gói WBS** giữ nguyên mã `1.1.1`–`1.5.4`, Issue `#2`–`#30` và quan hệ PDM ở Mục 4. Cột $E$ và $D$ đã tính lại theo PERT $\Sigma E = 400.00\text{ h}$.
- $D$ dùng để duyệt xuôi (`ES`, `EF`), duyệt ngược (`LS`, `LF`), `TF`, `FF`, tô đường găng và tính `Z-score`. $\sigma$ từng gói lấy ở cột $\sigma$ Mục 2.3 tệp PERT (đơn vị giờ công; khi đưa vào $\sigma_{CP}$ cần quy đổi cùng đơn vị ngày lịch với $D$).
- Một số gói lõi đã dài hơn khung một giai đoạn (`1.2.2` = 32 ngày, `1.3.5` = 52 ngày, `1.4.1` = 35 ngày, `1.5.3` = 30 ngày). Nhiệm vụ 2 cần tính $T_{\text{dự án}} = \max(EF)$ trên mạng này, rồi đối chiếu hạn `84 ngày` (`2026-12-07` → `2027-02-28`) trước khi Nhiệm vụ 3 chốt Baseline và phương án nén tiến độ.
