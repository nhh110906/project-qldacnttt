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

Tổng nỗ lực của **28 gói WBS Cấp 3** (`29` Issues `#2`–`#30`, không tính `#31 [CR-01]` đã đóng *not planned*) là **`400.00 giờ`**, đối chiếu trực tiếp với **quỹ giờ khả dụng thực tế (`Available Hours = 500.00 giờ`)** đã xác định trong hồ sơ ước lượng nguồn lực (`01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md`, `03_danh_gia_va_can_bang_nguon_luc.md`):

| STT | Thành viên | Vai trò | GitHub Username | Số Issue tham gia (`Assignees`) | `Estimate` chia đều theo Assignees (h) | `Estimate` theo tỷ trọng RACI gốc (h) | Quỹ giờ khả dụng (h) | Tải trước cân bằng (`Utilization`) | Tải sau cân bằng (`Task 03`) | Đánh giá cân bằng tải |
| :-: | :--- | :-: | :--- | :-: | ---: | ---: | ---: | ---: | ---: | :--- |
| 1 | Nguyễn Huy Hoàng | **PM** | `@nhh110906` | **7** (`#2,#7,#8,#26,#28,#29,#30`) | 11.56 | 55.98 | 100.00 | 56.0% *(Dư tải nhẹ)* | **81.8%** *(81.75 h)* | Nhận thêm phần việc điều phối, CSDL/API báo cáo & Pair Work SDK |
| 2 | Nguyễn Thị Ngọc Khánh | **BA** | `@ngockyanh206` | **10** (`#3,#8,#9,#10,#14,#15,#26,#27,#28,#30`) | 24.29 | 83.33 | 100.00 | 83.3% *(Tối ưu)* | **84.5%** *(84.45 h)* | Ổn định, hỗ trợ test nghiệp vụ & chuẩn hóa dữ liệu mẫu |
| 3 | Nguyễn Đăng Quyền | **DEV1** | `@dquyen14` | **10** (`#4,#11,#12,#17,#18,#21,#25,#26,#28,#30`) | 27.19 | 93.94 | 100.00 | **93.9%** *(Cận biên)* | **81.9%** *(81.86 h)* | Giảm áp lực nhờ QA/PM hỗ trợ đánh giá AI & SDK vân tay |
| 4 | Nguyễn Duy Kiên | **DEV2** | `@Duy-Kien1706` | **13** (`#5,#11,#12,#13,#14,#16,#19,#20,#21,#25,#26,#28,#30`) | 31.58 | 103.52 | 100.00 | **103.5%** *(Quá tải)* | **80.0%** *(80.01 h)* | Đã xử lý triệt để quá tải (`−6.60 h` ròng sang PM/BA/QA) |
| 5 | Nguyễn Thùy Dương | **QA** | `@ThuyDuong856` | **9** (`#6,#15,#22,#23,#24,#25,#26,#28,#30`) | 17.73 | 63.23 | 100.00 | 63.2% *(Tối ưu)* | **71.9%** *(71.93 h)* | Nhận thêm viết Test Cases sớm (Tuần 7–8) & đánh giá mô hình |
| | **Tổng toàn nhóm** | **05 TV** | | **29 WBS Issues** *(có gói phối hợp nhiều người)* | **400.00 h** | **400.00 h** | **500.00 h** | **80.0%** *(Chênh Max–Min: 47.5%)* | **80.0%** *(Chênh Max–Min: 10.0%)* | **0/5 thành viên quá tải, đạt chuẩn `≤ 20%`** |

### A.2. Nhận xét mức độ cân bằng tải và biện pháp điều phối

1. **Phát hiện trước cân bằng:** Nhóm phát triển (`DEV2` – `13` Issues, tải `103.5%` và `DEV1` – `10` Issues, tải `93.9%`) tập trung khối lượng rất cao ở **Giai đoạn 3 (Tuần 5–8)**, trong khi `PM` (`56.0%`) và `QA` (`63.2%`) còn dư quỹ giờ; đồng thời `QA` bị dồn tải cục bộ ở **Giai đoạn 4 (Tuần 9–10)**. Chênh lệch tải lớn nhất – nhỏ nhất ban đầu là **`47.5 điểm %`**.
2. **Biện pháp điều phối đã chốt (đồng bộ với `03_danh_gia_va_can_bang_nguon_luc.md`):**
   - **San tải giữa các thành viên (Resource Leveling):** `PM` (`K5=3.5`, `K6=3.5`, `K4=3.0`) hỗ trợ khởi tạo môi trường/Seed Data (`#16`), API báo cáo (`#19`), màn hình phụ (`#20`) và `Pair Work` SDK vân tay (`#18`); `QA` (`K3=4.0`) hỗ trợ tập đánh giá nhận diện khuôn mặt (`#17`) và kiểm thử sớm; `BA` hỗ trợ kiểm thử luồng nghiệp vụ theo Use Case (`#23`).
   - **Dời tiến độ nội bộ (Resource Smoothing):** Khởi động viết Test Plan & Test Cases (`#22`) song song từ Tuần 7–8; cho `DEV1` nghiên cứu SDK vân tay (`#18`) sớm từ Tuần 4; giữ mốc `Feature Freeze` cuối Tuần 8 và `Code Freeze` cuối Tuần 9.
3. **Kết quả sau cân bằng:** **0/5 thành viên vượt 100%** (tất cả nằm trong khoảng **`71.9%` – `81.8%`**), **0/25 ô giai đoạn × vai trò vượt 100%**, và chênh lệch Max–Min giảm mạnh từ **`47.5%` xuống còn `10.0 điểm %`** (đạt tiêu chuẩn `≤ 20%`).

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

### B.3. Issue mẫu 03 — `[WP-1.1.5-QA]` Kiểm soát thay đổi phạm vi dưới góc nhìn kiểm thử QA (`#6`)

- **Link Issue:** https://github.com/nhh110906/project-qldacnttt/issues/6
- **Người thực hiện (`R` – Assignee):** Nguyễn Thùy Dương (`@ThuyDuong856`)
- **Người kiểm duyệt (`A` – Accountable):** Nguyễn Huy Hoàng (`@nhh110906`)
- **Minh chứng 04 bước vòng đời:**
  1. **Bước 1 (Nhận việc):** `@ThuyDuong856` nhận Issue `#6` (`Start date: 2026-12-07`, `Estimate: 0.79 h`, nhãn `type:docs`, `role:QA`, `phase:1`) sau khi `#3`, `#4`, `#5` tạo xong khung Baseline, chuyển trạng thái sang `In Progress`.
  2. **Bước 2 (Liên kết Commit):** Thành viên soạn thảo và bổ sung quy định Code Freeze vào tệp `05_kiem_soat_thay_doi_pham_vi.md` trên nhánh `nhom4-66httt1` qua các commit thực tế:
     - `43b4fe5` (`2026-12-07`) — `docs(nhom4-66httt1): [task05] Kiem soat thay doi pham vi du an`
     - `82a8b0c` (`2026-12-09`) — `docs(nhom4-66httt1): [task01] kiem soat thay doi pham vi` *(bổ sung Mục 5.3 kiểm soát Code Freeze, Release Freeze và hậu bàn giao)*
  3. **Bước 3 (Kiểm duyệt – Review):** Chuyển sang `In Review`; đối chiếu ma trận RTM `F1`–`F9`, khung chấm điểm QA Impact Analysis và bảng phụ thuộc Regression khớp 100% với tệp `02`, `03`, `04`.
  4. **Bước 4 (Đóng hoàn tất):** Đánh dấu `[x]` đủ checklist Acceptance Criteria, chuyển sang **`Done`** và đóng Issue (`CLOSED`).

### B.4. Luồng chuyển tiếp Giai đoạn 1 → Giai đoạn 2 (`#8`, `#9`, `#10`)

- **Chốt Scope Baseline (`#8` – `[WBS-1.1.6]`):** Hiện ở trạng thái `In Review` *(tại bảng đối chiếu Task 02)* để `PM` (`@nhh110906`) và `BA` (`@ngockyanh206`) hoàn tất rà soát chéo 05 tệp `01`–`05` cùng Gantt/Risk Register trước mốc `2026-12-20`.
- **Khảo sát & chốt giả định (`#9` – `[WP-1.2.1]`):** Đã được `@ngockyanh206` triển khai tiếp nối (`In Progress` trong bảng Task 02 → `Done` tại thời điểm chụp `table_view.png` và `roadmap_view.png`, đưa tổng `Done` trên Board lên `7` thẻ = `21.25 h`), mở khóa chuỗi phụ thuộc cho `#10` (`[WP-1.2.2]`) và `#11` (`[WP-1.2.3]`).

---

## Phần C. Báo cáo xử lý Change Request (CR)

Để kiểm chứng cơ chế chống *Scope Creep* đã thiết kế ở `04_raci_va_kiem_soat_pham_vi.md` và `05_kiem_soat_thay_doi_pham_vi.md`, nhóm đã mô phỏng thực tế **02 tình huống Change Request** trên GitHub Issues / GitHub Projects `#18`:

### C.1. Trường hợp 1 — `[CR-01]` Đề xuất bổ sung điểm danh ra về (Check-out) cuối buổi học (`#31` – Từ chối Out-of-Scope)

- **Link Issue:** https://github.com/nhh110906/project-qldacnttt/issues/31
- **Nhãn phân loại:** `type:change-request`, `out-of-scope`, `priority:medium`, `phase:3`
- **Tóm tắt xử lý theo quy trình 06 bước:**
  1. **Bước 1–2 (Tiếp nhận & Sàng lọc):** Đề xuất yêu cầu sinh viên phải điểm danh 02 lượt/buổi (Check-in đầu giờ + Check-out cuối giờ) để kiểm soát bỏ tiết giữa giờ. `PM` và `BA` đối chiếu ngay với **Giả định `GĐ-05`** trong `02_tuyen_bo_pham_vi.md` (*"Điểm danh thực hiện 01 lượt mỗi buổi học – Check-in"*).
  2. **Bước 3 (Phân tích tác động đa chiều):**
     - *BA (`@ngockyanh206`):* Làm thay đổi logic trạng thái buổi học (`F4`), trạng thái chuyên cần (`F7`) và biểu mẫu tổng hợp (`F8`).
     - *DEV (`@dquyen14`, `@Duy-Kien1706`):* Phải sửa lược đồ CSDL, API điểm danh và tăng thời gian chạy phiên điểm danh cuối buổi ở GĐ `1.3` (khi tải `DEV1`/`DEV2` đã đạt `84%–86%` sau cân bằng).
     - *QA (`@ThuyDuong856`):* Theo Mục 6.3 (Tình huống B) tệp `05`, phát sinh thêm `> 20` Test Cases, phải chạy lại toàn bộ Regression cho `F4`–`F8` (~`20 h` công QA), đẩy tải QA vượt trần quỹ giờ `100.00 h` và đe dọa trực tiếp mốc Pilot Test Tuần 10.
  3. **Bước 4 (Quyết định CCB & Đóng Issue):** Hội đồng CCB thống nhất **Từ chối (Rejected – Out-of-Scope)** trong phạm vi học phần 12 tuần; gắn nhãn `out-of-scope`, ghi nhận vào mục *Hướng phát triển* của báo cáo cuối kỳ và đóng Issue theo trạng thái **`Close as not planned`**.
- **Kết quả kiểm soát:** Bảo toàn tuyệt đối **Baseline `400.00 h`**, không làm xáo trộn 28 gói WBS (`#2`–`#30`) và không gây quá tải cho `DEV`/`QA`.

### C.2. Trường hợp 2 — `CR-000` (Mô phỏng Mức 2) Kích hoạt Fingerprint Simulator & so khớp 1–1 (`images/issue_review_sample.png`)

- **Nguồn minh chứng:** Ảnh chụp thực tế tại `images/issue_review_sample.png` *(mô phỏng theo Mục 7.2 tệp `04` và Mục 6.3 Tình huống A tệp `05`)*.
- **Thông tin Issue:** Khởi tạo bởi `@Duy-Kien1706`, giao cho `@dquyen14`, Milestone `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` (`Due: 2027-01-31`), Labels: `change-request`, `module:F6`, `phase:3`, `role:DEV1`, `role:QA`.
- **Kết quả đánh giá 05 chiều & Review độc lập:**
  - *Điểm tác động:* Phạm vi (`1`), Tiến độ & Nỗ lực (`2` – phát sinh `~2 h` viết Adapter/Simulator), Kỹ thuật & Phần cứng (`2` – chuẩn hóa interface `FingerprintProvider`), QA (`2` – tách bộ Test Case logic trên Simulator và bộ đo `MT2 ≥ 95%` trên thiết bị thật), Bảo mật (`1` – dữ liệu mô phỏng an toàn cho GitHub) → **Tổng `8/15` điểm – Phân loại Mức 2 (Trung bình)**.
  - *Quyết định CCB & QA Gate:* **Chấp thuận có điều kiện (Approved with Conditions)** kèm 03 checkbox ràng buộc: (1) `DEV1` hoàn tất `FingerprintProvider` + Simulator trước Tuần 7; (2) `QA` cập nhật Test Cases `1–1` nhưng **không dùng kết quả Simulator để ký đạt `MT2 ≥ 95%`**; (3) Nếu đến đầu Tuần 9 vẫn chưa có thiết bị thật, bắt buộc nâng lên **CR Mức 3** báo cáo GVHD Đỗ Oanh Cường.
  - *Review bình luận bởi `@Duy-Kien1706`:* Xác nhận *Đạt có điều kiện*, đề nghị mô tả rõ các phương thức của `FingerprintProvider` và tiêu chí nghiệm thu riêng cho Simulator.

---

## Phần D. Tổng kết đối chiếu Checklist hoàn thành Bài thực hành 02 (`[task02]`)

| STT | Tiêu chí kiểm tra Bài thực hành 02 | Minh chứng trong thư mục `02-github-projects/` | Trạng thái |
| :-: | :--- | :--- | :-: |
| 1 | GitHub Project chế độ Public, 5/5 thành viên có quyền Write | `01_cau_hinh_github_project.md` (Mục 1 – URL Project `#18`) | **Đạt** |
| 2 | Cấu hình đủ Milestones (05), Labels (11 chuẩn + bổ trợ), Custom Fields & Workflows | `01_cau_hinh_github_project.md` (Mục 2–4, Mục 7) | **Đạt** |
| 3 | Ánh xạ 100% 28 gói WBS Cấp 3 (`#2`–`#30`) đủ 05 mục mô tả, AC, Estimate, Dates & `Depends on` | `02_bang_anh_xa_wbs_issues.md` (Mục 2 & Mục 4) | **Đạt** |
| 4 | Không đưa hạng mục Out-of-Scope vào thực thi; mô phỏng xử lý Change Request | `02_bang_anh_xa_wbs_issues.md` (Mục 3) & Phần C tài liệu này | **Đạt** |
| 5 | Cân bằng tải giữa 05 thành viên (`Utilization ≤ 100%`, chênh lệch Max–Min `≤ 20%`) | Phần A (`71.9%` – `81.8%`, chênh lệch `10.0%`) | **Đạt** |
| 6 | Mô phỏng đầy đủ vòng đời 04 bước cho ≥ 03 Issue hoàn tất + 04 ảnh minh chứng (`< 2 MB`) | Phần B (`#5`, `#3`, `#6`) & `images/*.png` (`134.8–208.9 KB`) | **Đạt** |

---

## Nhật ký phiên bản tài liệu

| Phiên bản | Ngày | Người thực hiện | Nội dung cập nhật |
| :-: | :-: | :--- | :--- |
| `v1.0` | 16/12/2026 | Nhóm: `nhom4-66httt1` | Khởi tạo Phần A (Cân bằng tải) và Phần B (`B.1` `#5`, `B.2` `#3`). |
| `v1.1` | 16/12/2026 | Nhóm: `nhom4-66httt1` | Bổ sung hoàn chỉnh `B.3` (`#6`), `B.4` (`#8`, `#9`), **Phần C** (Báo cáo xử lý `CR-01` & mô phỏng `CR-000` khớp ảnh `issue_review_sample.png`) và **Phần D** (Checklist nghiệm thu Task 02). |
