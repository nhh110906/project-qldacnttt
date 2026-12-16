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

### B.3. Issue mẫu 03 (bổ trợ) — `[WBS-1.1.4]` Cây WBS 3 cấp & Từ điển WBS (`#4`) và trạng thái các Issue đang vận hành

- **Issue `#4`** ([link](https://github.com/nhh110906/project-qldacnttt/issues/4) – `@dquyen14`, `Estimate: 5.08 h`): Commit `c293099` (`2026-12-09`, `docs(nhom4-66httt1): [task01] xay dung cay WBS 3 cap va tu dien WBS`), đạt 2/2 checklist Acceptance Criteria → **`Done` (`CLOSED`)**.
- **Trạng thái trực tiếp trên 04 cột Board hiện tại:**
  - `Done`: `#2`, `#3`, `#4`, `#5`, `#6`, `#7` *(06 WBS GĐ 1 đã nghiệm thu)* và `#31` *(`[CR-01]` đã xử lý)*
  - `In Review`: `#8` ([link](https://github.com/nhh110906/project-qldacnttt/issues/8) – `[WBS-1.1.6]` Kế hoạch tiến độ, Risk & Chốt Baseline, gắn với các commit hoàn thiện hồ sơ Task 02 `bec703d`, `3d521df` và Task 03 `958635d`)
  - `In Progress`: `#9` ([link](https://github.com/nhh110906/project-qldacnttt/issues/9) – `[WBS-1.2.1]` Khảo sát quy trình điểm danh & chốt `GĐ-01`–`GĐ-07`)
  - `Todo`: `#10`–`#30` *(21 gói công việc các giai đoạn tiếp theo)*

![Minh chứng Issue mẫu và trạng thái kiểm duyệt](images/issue_review_sample.png)

> **Quy tắc truy vết commit từ Task 02 trở đi:** Mọi commit cập nhật tài liệu hoặc mã nguồn gắn với một Issue cụ thể đều ghi kèm cú pháp `(Refs #<id>)` (hoặc `Closes #<id>` khi đóng gói công việc), ví dụ: `docs(nhom4-66httt1): [task02] hoan thien ho so github projects va bang anh xa wbs (Refs #8)`.

---

## Phần C. Báo cáo xử lý tình huống Change Request `[CR-01]` (Mô phỏng Scope Creep)

- **Link Issue chính thức:** https://github.com/nhh110906/project-qldacnttt/issues/31
- **Tiêu đề Issue:** `[CR-01] Đề xuất bổ sung điểm danh ra về (Check-out) cuối buổi học (Scope Creep – GĐ-05)`
- **Nhãn phân loại:** `type:change-request`, `out-of-scope`, `priority:medium`, `phase:3`
- **Trạng thái cuối cùng:** **`CLOSED (Close as not planned)`**

### C.1. Tóm tắt quy trình xử lý 04 mục theo chuẩn Nhiệm vụ 2.5

| Mục nội dung | Chi tiết xử lý trên Issue `#31` |
| :--- | :--- |
| **1. Nguồn phát sinh & mô tả yêu cầu mới** | Phát sinh trong quá trình rà soát luồng nghiệp vụ Giai đoạn 3 (cuối Tuần 6): đề xuất thêm lượt **điểm danh ra về (Check-out)** cuối buổi học để phát hiện sinh viên bỏ tiết giữa giờ, cập nhật trạng thái chuyên cần (*Có mặt đủ / Bỏ tiết / Vắng*) và biểu mẫu báo cáo. Yêu cầu này **phá vỡ giả định `GĐ-05`** (*chỉ điểm danh Check-in 01 lượt/buổi*) trong `02_tuyen_bo_pham_vi.md`. |
| **2. Phân tích tác động (WBS – Tiến độ – Nhân lực)** | - **Phạm vi (WBS):** Tác động trực tiếp tới **05 phân hệ (`F4`–`F8`)** và **07 gói WBS** (`#13`, `#17`, `#18`, `#19`, `#20`, `#22`, `#23`).<br>- **Nhân lực:** Phát sinh ước tính **`+12 giờ DEV`** (sửa CSDL, logic 2 lượt, báo cáo) và **`+20 giờ QA`** (viết lại >20 Test Cases & chạy lại toàn bộ Regression `F4`–`F8`) → tổng **`+32 giờ công`**.<br>- **Tiến độ:** Quỹ giờ khả dụng nhóm là `130.95 h`, trong khi Baseline + dự phòng 15% đã chiếm `129.18 h` (`98.7%`, chỉ còn dư `1.77 h`). Nếu nhận `CR-01`, tổng tải vượt **`> 123%`**, làm vỡ mốc Feature/Code Freeze (Tuần 8–9) và trễ Pilot Test (Tuần 9–10).<br>- **Điểm tác động (Mục 6.3 tệp `04`):** `3 + 3 + 2 + 3 + 2 =` **`13/15 điểm` → Mức 3 (Lớn)**. |
| **3. Đề xuất phương án xử lý** | - **Phương án 1 (Khuyến nghị):** Từ chối đưa vào phạm vi học phần hiện tại, bảo toàn Check-in 01 lượt theo `GĐ-05`, ghi nhận Check-out vào mục *Hướng phát triển* của `baocao_doan.pdf`.<br>- **Phương án 2:** Chỉ thực hiện nếu GVHD yêu cầu bắt buộc (CR Mức 3), phải cắt toàn bộ tính năng *Đề xuất* (nhập CSV, Audit Log, cảnh báo tự động) để bù quỹ giờ. |
| **4. Quyết định phê duyệt của PM / CCB** | Hội đồng CCB và PM (`@nhh110906`) thống nhất **TỪ CHỐI đưa vào giai đoạn hiện tại (Out-of-Scope)** theo Phương án 1; đã gắn nhãn `type:change-request` + `out-of-scope`, ghi rõ lý do trong phần bình luận của `#31` và đóng theo trạng thái **`Close as not planned`**, bảo vệ nguyên vẹn Scope Baseline `112.33 h` và mục tiêu `MT1`–`MT5`. |

### C.2. Bài học kinh nghiệm rút ra

- **Kiểm soát chặt Scope Baseline:** Việc gắn 100% gói WBS Cấp 3 vào GitHub Issues giúp nhóm nhìn rõ ngay chuỗi phụ thuộc (`Depends on`) và số giờ `Estimate` bị ảnh hưởng mỗi khi có yêu cầu phát sinh.
- **Ra quyết định bằng số liệu thay vì cảm tính:** Nhờ đối chiếu `+32 giờ` phát sinh với quỹ giờ khả dụng `130.95 h` (chỉ còn dư `1.77 h` sau dự phòng), Hội đồng CCB có căn cứ định lượng rõ ràng để chặn *Scope Creep* kịp thời và lưu vết đầy đủ bằng Issue `#31` (`Close as not planned`).
