# 03. PHÂN CÔNG, CÂN BẰNG TẢI, MÔ PHỎNG VÒNG ĐỜI ISSUE VÀ BÁO CÁO XỬ LÝ CHANGE REQUEST `[CR-01]`

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Bài thực hành số 02 (`[task02]`) – Ánh xạ phạm vi dự án NCKH vào GitHub Projects và Quản trị công việc nhóm
- **Liên kết GitHub Project (Public):** https://github.com/users/nhh110906/projects/18
- **Ngày cập nhật:** 16/12/2026

---

## Phần A. Bảng thống kê và đánh giá cân bằng tải công việc theo thành viên

### A.1. Thống kê số lượng Issue và tổng `Estimate` trên GitHub Projects (29 Issues WBS `#2`–`#30`)

Tổng nỗ lực của **28 gói WBS Cấp 3** (`29` Issues `#2`–`#30`, không tính `#31 [CR-01]` đã đóng *not planned*) là **`112.33 giờ`**, đối chiếu trực tiếp với **quỹ giờ khả dụng thực tế (`Available Hours = 130.95 giờ`)** đã xác định trong hồ sơ ước lượng nguồn lực (`01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md`, `03_danh_gia_va_can_bang_nguon_luc.md`):

| STT | Thành viên | Vai trò | GitHub Username | Số Issue tham gia (`Assignees`) | `Estimate` chia đều theo Assignees (h) | `Estimate` theo tỷ trọng RACI gốc (h) | Quỹ giờ khả dụng (h) | Tải trước cân bằng (`Utilization`) | Tải sau cân bằng (`Task 03`) | Đánh giá cân bằng tải |
| :-: | :--- | :-: | :--- | :-: | ---: | ---: | ---: | ---: | ---: | :--- |
| 1 | Nguyễn Huy Hoàng | **PM** | `@nhh110906` | **7** (`#2,#7,#8,#26,#28,#29,#30`) | 11.56 | 15.72 | 25.05 | 62.8% *(Dư tải nhẹ)* | **91.7%** *(22.96 h)* | Nhận thêm phần việc điều phối, CSDL/API báo cáo & Pair Work SDK |
| 2 | Nguyễn Thị Ngọc Khánh | **BA** | `@ngockyanh206` | **10** (`#3,#8,#9,#10,#14,#15,#26,#27,#28,#30`) | 24.29 | 23.40 | 27.75 | 84.3% *(Tối ưu)* | **85.5%** *(23.72 h)* | Ổn định, hỗ trợ test nghiệp vụ & chuẩn hóa dữ liệu mẫu |
| 3 | Nguyễn Đăng Quyền | **DEV1** | `@dquyen14` | **10** (`#4,#11,#12,#17,#18,#21,#25,#26,#28,#30`) | 27.19 | 26.38 | 26.70 | **98.8%** *(Cận biên)* | **86.1%** *(22.99 h)* | Giảm áp lực nhờ QA/PM hỗ trợ đánh giá AI & SDK vân tay |
| 4 | Nguyễn Duy Kiên | **DEV2** | `@Duy-Kien1706` | **13** (`#5,#11,#12,#13,#14,#16,#19,#20,#21,#25,#26,#28,#30`) | 31.58 | 29.07 | 26.70 | **108.9%** *(Quá tải)* | **84.1%** *(22.47 h)* | Đã xử lý triệt để quá tải (`−6.60 h` ròng sang PM/BA/QA) |
| 5 | Nguyễn Thùy Dương | **QA** | `@ThuyDuong856` | **9** (`#6,#15,#22,#23,#24,#25,#26,#28,#30`) | 17.73 | 17.76 | 24.75 | 71.8% *(Tối ưu)* | **81.6%** *(20.20 h)* | Nhận thêm viết Test Cases sớm (Tuần 7–8) & đánh giá mô hình |
| | **Tổng toàn nhóm** | **05 TV** | | **29 WBS Issues** *(có gói phối hợp nhiều người)* | **112.33 h** | **112.33 h** | **130.95 h** | **85.8%** *(Chênh Max–Min: 46.1%)* | **85.8%** *(Chênh Max–Min: 10.0%)* | **0/5 thành viên quá tải, đạt chuẩn `≤ 20%`** |

### A.2. Nhận xét mức độ cân bằng tải và biện pháp điều phối

1. **Phát hiện trước cân bằng:** Nhóm phát triển (`DEV2` – `13` Issues, tải `108.9%` và `DEV1` – `10` Issues, tải `98.8%`) tập trung khối lượng rất cao ở **Giai đoạn 3 (Tuần 5–8)**, trong khi `PM` (`62.8%`) và `QA` (`71.8%`) còn dư quỹ giờ; đồng thời `QA` bị dồn tải cục bộ ở **Giai đoạn 4 (Tuần 9–10)**. Chênh lệch tải lớn nhất – nhỏ nhất ban đầu là **`46.1 điểm %`**.
2. **Biện pháp điều phối đã chốt (đồng bộ với `03_danh_gia_va_can_bang_nguon_luc.md`):**
   - **San tải giữa các thành viên (Resource Leveling):** `PM` (`K5=3.5`, `K6=3.5`, `K4=3.0`) hỗ trợ khởi tạo môi trường/Seed Data (`#16`), API báo cáo (`#19`), màn hình phụ (`#20`) và `Pair Work` SDK vân tay (`#18`); `QA` (`K3=4.0`) hỗ trợ tập đánh giá nhận diện khuôn mặt (`#17`) và kiểm thử sớm; `BA` hỗ trợ kiểm thử luồng nghiệp vụ theo Use Case (`#23`).
   - **Dời tiến độ nội bộ (Resource Smoothing):** Khởi động viết Test Plan & Test Cases (`#22`) song song từ Tuần 7–8; cho `DEV1` nghiên cứu SDK vân tay (`#18`) sớm từ Tuần 4; giữ mốc `Feature Freeze` cuối Tuần 8 và `Code Freeze` cuối Tuần 9.
3. **Kết quả sau cân bằng:** **0/5 thành viên vượt 100%** (tất cả nằm trong khoảng **`81.6%` – `91.7%`**), **0/25 ô giai đoạn × vai trò vượt 100%**, và chênh lệch Max–Min giảm mạnh từ **`46.1%` xuống còn `10.0 điểm %`** (đạt tiêu chuẩn `≤ 20%`).

---

## Phần B. Báo cáo kết quả mô phỏng vòng đời Issue (03 Issue hoàn tất + luồng đang chạy)

Nhóm đã thực hiện vận hành vòng đời chuẩn 04 bước (**Nhận việc `Todo → In Progress` → Liên kết Commit → Kiểm duyệt `In Review` & Checklist Acceptance Criteria → Đóng hoàn tất `Done`**) trên các Issue thuộc Giai đoạn khởi đầu (`1.1` & `1.2`):

### B.1. Issue mẫu 01 — `[WBS-1.1.5]` Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi (`#5`)

- **Link Issue:** https://github.com/nhh110906/project-qldacnttt/issues/5
- **Người thực hiện (`R` – Assignee):** Nguyễn Duy Kiên (`@Duy-Kien1706`)
- **Người kiểm duyệt (`A` – Accountable):** Nguyễn Huy Hoàng (`@nhh110906`)
- **Minh chứng 04 bước vòng đời:**
  1. **Bước 1 (Nhận việc):** `@Duy-Kien1706` nhận Issue `#5` trên GitHub Projects (`Start date: 2026-12-07`, `Estimate: 2.38 h`, nhãn `type:docs`, `priority:high`) và chuyển trạng thái sang `In Progress`.
  2. **Bước 2 (Liên kết Commit):** Thành viên thực hiện biên soạn và hiệu chỉnh tệp `04_raci_va_kiem_soat_pham_vi.md` trên nhánh `nhom4-66httt1` qua các commit thực tế:
     - `ee64efb` (`2026-12-07`) — `docs(nhom4-66httt1): [task01] lap ma tran RACI va quy trinh kiem soat pham vi`
     - `debcaa8` (`2026-12-07`) — `fix(nhom4-66httt1): [task01] lap ma tran RACI va quy trinh kiem soat pham vi` *(đồng bộ ký hiệu `F1`–`F9`, giả định `GĐ-01`–`GĐ-07` và Mục `10.2` khớp tệp `02`)*
  3. **Bước 3 (Kiểm duyệt – Review):** Chuyển sang `In Review`; đối chiếu đầy đủ 02 tiêu chí Acceptance Criteria (28/28 gói WBS có đúng `1A` và `≥1R`, đồng bộ 100% với tệp `02` và `03`) và tích `[x]` toàn bộ checklist.
  4. **Bước 4 (Đóng hoàn tất):** Chuyển trạng thái sang **`Done`** và đóng Issue (`CLOSED`, hoàn thành đúng hạn).

### B.2. Issue mẫu 02 — `[WBS-1.1.3]` Tuyên bố phạm vi dự án (`#3`)

- **Link Issue:** https://github.com/nhh110906/project-qldacnttt/issues/3
- **Người thực hiện (`R` – Assignee):** Nguyễn Thị Ngọc Khánh (`@ngockyanh206`)
- **Người kiểm duyệt (`A` – Accountable):** Nguyễn Huy Hoàng (`@nhh110906`)
- **Minh chứng 04 bước vòng đời:**
  1. **Bước 1 (Nhận việc):** `@ngockyanh206` nhận Issue `#3` (`Estimate: 4.17 h`, nhãn `type:docs`, `priority:high`) và triển khai biên soạn tuyên bố phạm vi.
  2. **Bước 2 (Liên kết Commit):** Đẩy tệp `02_tuyen_bo_pham_vi.md` lên nhánh `nhom4-66httt1` với các commit:
     - `303ec2e` (`2026-12-09`) — `docs(nhom4-66httt1): [task01] cap nhat tuyen bo pham vi du an`
     - `68f9b8a` (`2026-12-09`) — `docs(nhom4-66httt1): [task01] cap nhat tuyen bo pham vi du an`
  3. **Bước 3 (Kiểm duyệt – Review):** Rà soát chéo toàn bộ 09 phân hệ `F1`–`F9`, danh mục Out-of-Scope, 07 giả định `GĐ-01`–`GĐ-07` và bảng tiêu chí nghiệm thu; đánh dấu `[x]` đủ 02/02 tiêu chí nghiệm thu.
  4. **Bước 4 (Đóng hoàn tất):** Chuyển sang **`Done`** và đóng Issue (`CLOSED`).

