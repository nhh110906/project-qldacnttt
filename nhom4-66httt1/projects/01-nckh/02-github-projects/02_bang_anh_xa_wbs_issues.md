# 02. BẢNG MA TRẬN TRUY VẾT PHẠM VI WBS → GITHUB ISSUES (TRACEABILITY MATRIX)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Bài thực hành số 02 (`[task02]`) – Ánh xạ phạm vi dự án NCKH vào GitHub Projects và Quản trị công việc nhóm
- **Liên kết GitHub Project (Public):** https://github.com/users/nhh110906/projects/18
- **Tài liệu nguồn đối chiếu:**
  - `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` (28 gói công việc WBS Cấp 3: `1.1.1`–`1.5.4`)
  - `01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI)
  - `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (Ước lượng giờ công PERT `E`, tổng `112.33 h`)
- **Ngày cập nhật:** 16/12/2026
---
## 1. Quy ước ánh xạ tài khoản GitHub thành viên

| Vai trò RACI | Họ và tên | MSV | Tài khoản GitHub (Assignee) |
| :-: | :--- | :-: | :--- |
| **PM** | Nguyễn Huy Hoàng | `2451160780` | `@nhh110906` |
| **BA** | Nguyễn Thị Ngọc Khánh | `2451160797` | `@ngockyanh206`|
| **DEV1** | Nguyễn Đăng Quyền | `2451160818` | `@dquyen14`|
| **DEV2** | Nguyễn Duy Kiên | `2451160799` | `@Duy-Kien1706`|
| **QA** | Nguyễn Thùy Dương | `2451160764` | `@ThuyDuong856`|
---
## 2. Ma trận truy vết 100% gói công việc WBS Cấp 3 sang GitHub Issues

> **Ghi chú đồng bộ tên gọi trên GitHub UI:**
> - Trên giao diện GitHub Projects (`66httt1-nhom4`), tiêu đề các Issue được rút gọn theo tiền tố `[WP-x.y.z]` (tương ứng `[WBS-x.y.z]` trong tài liệu), riêng gói kiểm soát thay đổi góc nhìn QA hiển thị là `[WP-1.1.5-QA]` (`#6`, tương ứng `1.1.5b`).
> - Để đảm bảo 100% thành viên (5/5) đều có Issue độc lập ngay trong Giai đoạn 1 theo cấu trúc 05 tệp của Task 01, gói `1.1.5` (`3.17 h`) được tách minh bạch thành `#5` (`2.38 h`, RACI & CR của `@Duy-Kien1706`) và `#6` (`0.79 h`, QA Gate của `@ThuyDuong856`). Tổng nỗ lực `2.38 + 0.79 = 3.17 h`, bảo toàn tuyệt đối tổng dự án **`112.33 h`**.

| Mã WBS | Tên gói công việc | Mã & Link Issue | Milestone | Người thực hiện (`R` – GitHub Username) | Estimate (h) | Start Date | Target Date | Phụ thuộc (`Depends on`) | Trạng thái |
| :-: | :--- | :-: | :--- | :--- | ---: | :-: | :-: | :--- | :-: |
| `1.1.1` | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh `nhom4-66httt1` | [#7](https://github.com/nhh110906/project-qldacnttt/issues/7) | `1.1 Khởi tạo & Xác định phạm vi` | `@nhh110906` | 2.58 | 2026-12-07 | 2026-12-08 | Không *(gói khởi tạo)* | **Done** |
| `1.1.2` | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | [#2](https://github.com/nhh110906/project-qldacnttt/issues/2) | `1.1 Khởi tạo & Xác định phạm vi` | `@nhh110906` | 3.08 | 2026-12-07 | 2026-12-10 | `Depends on #7` | **Done** |
| `1.1.3` | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | [#3](https://github.com/nhh110906/project-qldacnttt/issues/3) | `1.1 Khởi tạo & Xác định phạm vi` | `@ngockyanh206` | 4.17 | 2026-12-07 | 2026-12-12 | `Depends on #2` | **Done** |
| `1.1.4` | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | [#4](https://github.com/nhh110906/project-qldacnttt/issues/4) | `1.1 Khởi tạo & Xác định phạm vi` | `@dquyen14` | 5.08 | 2026-12-07 | 2026-12-13 | `Depends on #3` | **Done** |
| `1.1.5` | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | [#5](https://github.com/nhh110906/project-qldacnttt/issues/5) | `1.1 Khởi tạo & Xác định phạm vi` | `@Duy-Kien1706` | 2.38 | 2026-12-07 | 2026-12-13 | `Depends on #3, #4` | **Done** |
| `1.1.5b` | Kiểm soát thay đổi phạm vi dưới góc nhìn kiểm thử (QA Gate) | [#6](https://github.com/nhh110906/project-qldacnttt/issues/6) | `1.1 Khởi tạo & Xác định phạm vi` | `@ThuyDuong856` | 0.79 | 2026-12-07 | 2026-12-13 | `Depends on #3, #4, #5` | **Done** |
| `1.1.6` | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | [#8](https://github.com/nhh110906/project-qldacnttt/issues/8) | `1.1 Khởi tạo & Xác định phạm vi` | `@nhh110906`, `@ngockyanh206` | 3.08 | 2026-12-12 | 2026-12-20 | `Depends on #2, #3, #4, #5, #6` | **In Review** |
| `1.2.1` | Khảo sát quy trình điểm danh thực tế & xác nhận giả định `GĐ-01`–`GĐ-07` | [#9](https://github.com/nhh110906/project-qldacnttt/issues/9) | `1.2 Khảo sát, Phân tích & Thiết kế` | `@ngockyanh206` | 3.17 | 2026-12-21 | 2026-12-25 | `Depends on #3, #8` | **In Progress** |
| `1.2.2` | Soạn thảo Đặc tả yêu cầu phần mềm (SRS), Use Case & luồng nghiệp vụ `F1`–`F9` | [#10](https://github.com/nhh110906/project-qldacnttt/issues/10) | `1.2 Khảo sát, Phân tích & Thiết kế` | `@ngockyanh206` | 6.08 | 2026-12-22 | 2027-01-01 | `Depends on #9` | Todo |
| `1.2.3` | Đánh giá & chốt công nghệ (AI/CV, BE, FE, CSDL) và thiết bị/SDK vân tay | [#11](https://github.com/nhh110906/project-qldacnttt/issues/11) | `1.2 Khảo sát, Phân tích & Thiết kế` | `@dquyen14`, `@Duy-Kien1706` | 2.67 | 2026-12-21 | 2026-12-26 | `Depends on #9` | Todo |
| `1.2.4` | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | [#12](https://github.com/nhh110906/project-qldacnttt/issues/12) | `1.2 Khảo sát, Phân tích & Thiết kế` | `@dquyen14`, `@Duy-Kien1706` | 3.25 | 2026-12-27 | 2027-01-02 | `Depends on #10, #11` | Todo |
| `1.2.5` | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | [#13](https://github.com/nhh110906/project-qldacnttt/issues/13) | `1.2 Khảo sát, Phân tích & Thiết kế` | `@Duy-Kien1706` | 3.17 | 2026-12-27 | 2027-01-03 | `Depends on #10, #12` | Todo |
| `1.2.6` | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | [#14](https://github.com/nhh110906/project-qldacnttt/issues/14) | `1.2 Khảo sát, Phân tích & Thiết kế` | `@ngockyanh206`, `@Duy-Kien1706` | 2.67 | 2026-12-28 | 2027-01-03 | `Depends on #10` | Todo |
| `1.3.1` | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | [#15](https://github.com/nhh110906/project-qldacnttt/issues/15) | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | `@ngockyanh206`, `@ThuyDuong856` | 3.08 | 2027-01-04 | 2027-01-10 | `Depends on #9, #11` | Todo |
| `1.3.2` | Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | [#16](https://github.com/nhh110906/project-qldacnttt/issues/16) | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | `@Duy-Kien1706` | 2.58 | 2027-01-04 | 2027-01-08 | `Depends on #11, #13` | Todo |
| `1.3.3` | Phát triển Module nhận diện khuôn mặt (`F5`: đăng ký mẫu, trích xuất đặc trưng, check-in) | [#17](https://github.com/nhh110906/project-qldacnttt/issues/17) | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | `@dquyen14` | 7.17 | 2027-01-05 | 2027-01-24 | `Depends on #12, #15, #16` | Todo |
| `1.3.4` | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (`F6`: tích hợp SDK) | [#18](https://github.com/nhh110906/project-qldacnttt/issues/18) | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | `@dquyen14` | 5.67 | 2027-01-11 | 2027-01-24 | `Depends on #11, #12, #16` | Todo |
| `1.3.5` | Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`: sinh viên, lớp, RBAC, buổi học, báo cáo) | [#19](https://github.com/nhh110906/project-qldacnttt/issues/19) | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | `@Duy-Kien1706` | 7.17 | 2027-01-06 | 2027-01-24 | `Depends on #10, #12, #13, #16` | Todo |
| `1.3.6` | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (`F1`–`F9`) | [#20](https://github.com/nhh110906/project-qldacnttt/issues/20) | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | `@Duy-Kien1706` | 5.67 | 2027-01-12 | 2027-01-28 | `Depends on #14, #19` | Todo |
| `1.3.7` | Tích hợp toàn hệ thống (Camera + Vân tay + BE + FE + CSDL), Code Review & tối ưu | [#21](https://github.com/nhh110906/project-qldacnttt/issues/21) | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | `@dquyen14`, `@Duy-Kien1706` | 4.67 | 2027-01-25 | 2027-01-31 | `Depends on #17, #18, #19, #20` | Todo |
| `1.4.1` | Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | [#22](https://github.com/nhh110906/project-qldacnttt/issues/22) | `1.4 Kiểm thử & Chạy thử nghiệm` | `@ThuyDuong856` | 3.08 | 2027-01-26 | 2027-02-03 | `Depends on #10, #15` | Todo |
| `1.4.2` | Kiểm thử chức năng các phân hệ nghiệp vụ (`F1`–`F4`, `F7`–`F9`) & phân quyền RBAC | [#23](https://github.com/nhh110906/project-qldacnttt/issues/23) | `1.4 Kiểm thử & Chạy thử nghiệm` | `@ThuyDuong856` | 4.17 | 2027-02-01 | 2027-02-07 | `Depends on #21, #22` | Todo |
| `1.4.3` | Kiểm thử đo độ chính xác khuôn mặt (`F5`, `MT1 ≥ 90%`) & tỷ lệ xác thực vân tay (`F6`, `MT2 ≥ 95%`) | [#24](https://github.com/nhh110906/project-qldacnttt/issues/24) | `1.4 Kiểm thử & Chạy thử nghiệm` | `@ThuyDuong856` | 4.17 | 2027-02-02 | 2027-02-08 | `Depends on #15, #21, #22` | Todo |
| `1.4.4` | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | [#25](https://github.com/nhh110906/project-qldacnttt/issues/25) | `1.4 Kiểm thử & Chạy thử nghiệm` | `@dquyen14`, `@Duy-Kien1706`, `@ThuyDuong856` | 5.08 | 2027-02-06 | 2027-02-12 | `Depends on #23, #24` | Todo |
| `1.4.5` | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | [#26](https://github.com/nhh110906/project-qldacnttt/issues/26) | `1.4 Kiểm thử & Chạy thử nghiệm` | `@nhh110906`, `@ngockyanh206`, `@dquyen14`, `@Duy-Kien1706`, `@ThuyDuong856` | 3.58 | 2027-02-10 | 2027-02-14 | `Depends on #25` | Todo |
| `1.5.1` | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | [#27](https://github.com/nhh110906/project-qldacnttt/issues/27) | `1.5 Hoàn thiện tài liệu & Bàn giao` | `@ngockyanh206` | 4.17 | 2027-02-15 | 2027-02-21 | `Depends on #21, #26` | Todo |
| `1.5.2` | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | [#28](https://github.com/nhh110906/project-qldacnttt/issues/28) | `1.5 Hoàn thiện tài liệu & Bàn giao` | `@nhh110906`, `@ngockyanh206`, `@dquyen14`, `@Duy-Kien1706`, `@ThuyDuong856` | 5.67 | 2027-02-15 | 2027-02-25 | `Depends on #25, #26, #27` | Todo |
| `1.5.3` | Kiểm tra quy chuẩn kho GitHub (`.gitignore`, bảo mật dữ liệu) & mở Pull Request nộp bài | [#29](https://github.com/nhh110906/project-qldacnttt/issues/29) | `1.5 Hoàn thiện tài liệu & Bàn giao` | `@nhh110906` | 2.08 | 2027-02-24 | 2027-02-26 | `Depends on #27, #28` | Todo |
| `1.5.4` | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | [#30](https://github.com/nhh110906/project-qldacnttt/issues/30) | `1.5 Hoàn thiện tài liệu & Bàn giao` | `@nhh110906`, `@ngockyanh206`, `@dquyen14`, `@Duy-Kien1706`, `@ThuyDuong856` | 2.17 | 2027-02-26 | 2027-02-28 | `Depends on #28, #29` | Todo |
| **Tổng WBS** | **28/28 gói WBS Cấp 3 (`29` Issues thực thi)** | **`#2`–`#30`** | **05 Milestones** | **05 thành viên (`nhom4-66httt1`)** | **112.33 h** | **2026-12-07** | **2027-02-28** | **Chuỗi phụ thuộc khép kín** | **6 Done / 1 Review / 1 In Progress / 21 Todo** |

### 2.1. Tổng hợp tiến độ và nỗ lực theo 05 Milestones (WBS Cấp 2)

| Milestone | Tuần | Danh sách Issues WBS | Số gói WBS | Số Issues | Tổng `Estimate` (h) | Tỷ trọng nỗ lực |
| :--- | :-: | :--- | :-: | :-: | ---: | ---: |
| `1.1 Khởi tạo & Xác định phạm vi` | 1–2 | `#7, #2, #3, #4, #5, #6, #8` | 6 | 7 | 21.16 | 18.8% |
| `1.2 Khảo sát, Phân tích & Thiết kế` | 3–4 | `#9, #10, #11, #12, #13, #14` | 6 | 6 | 21.01 | 18.7% |
| `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | 5–8 | `#15, #16, #17, #18, #19, #20, #21` | 7 | 7 | 36.01 | 32.1% |
| `1.4 Kiểm thử & Chạy thử nghiệm` | 9–10 | `#22, #23, #24, #25, #26` | 5 | 5 | 20.08 | 17.9% |
| `1.5 Hoàn thiện tài liệu & Bàn giao` | 11–12 | `#27, #28, #29, #30` | 4 | 4 | 14.09 | 12.5% |
| **Tổng cộng Baseline** | **1–12** | **`#2`–`#30`** | **28** | **29** | **112.33** *(±0.02 làm tròn)* | **100%** |

*(Lưu ý: Trên ảnh chụp Board tại `01_cau_hinh_github_project.md`, Issue `#9` đã chuyển `Done` nên cột `Done` hiển thị `7` thẻ với tổng `21.25 h` = `#7` + `#2` + `#3` + `#4` + `#5` + `#6` + `#9`.)*

---

## 3. Các Issue Kiểm soát thay đổi phạm vi (Change Request – Tách riêng khỏi WBS Baseline)

| Mã CR | Tiêu đề Issue | Mã & Link Issue | Labels gắn | Kết quả xử lý |
| :-: | :--- | :-: | :--- | :--- |
| `CR-01` | `[CR-01] Đề xuất bổ sung điểm danh ra về (Check-out) cuối buổi học (Scope Creep – GĐ-05)` | [#31](https://github.com/nhh110906/project-qldacnttt/issues/31) | `type:change-request`, `out-of-scope`, `priority:medium`, `phase:3` | **Từ chối (Out-of-Scope)** – Đóng `Close as not planned` *(không cộng vào WBS Baseline `112.33 h`)* |
| `CR-000` *(Minh họa)* | `PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI: Kích hoạt Fingerprint Simulator & so khớp 1–1 (GĐ-02)` | Minh chứng tại `images/issue_review_sample.png` | `change-request`, `module:F6`, `phase:3`, `role:DEV1`, `role:QA` | **Chấp thuận có điều kiện (Mức 2 – 8/15 điểm)** *(theo Mục 7.2 tệp 04 & Mục 6.3 tệp 05; tách riêng để theo dõi rủi ro `GĐ-02`)* |

---

## 4. Kiểm chứng độ phủ 100%, ánh xạ phân hệ `F1`–`F9` và loại trừ Out-of-Scope

### 4.1. Ma trận truy xuất 09 phân hệ sản phẩm (`F1`–`F9`) & Mục tiêu SMART → GitHub Issues

| Mã phân hệ / Mục tiêu | Tên hạng mục | Gói WBS & GitHub Issues liên kết trực tiếp | Nhóm Deliverables (`02`) |
| :---: | :--- | :--- | :---: |
| **F1** (`MT3`, `MT4`) | Quản lý sinh viên & dữ liệu sinh trắc học | `#10` (`1.2.2`), `#13` (`1.2.5`), `#14` (`1.2.6`), `#16` (`1.3.2`), `#19` (`1.3.5`), `#20` (`1.3.6`), `#23` (`1.4.2`) | #1, #2, #3, #4, #5, #6 |
| **F2** (`MT3`, `MT4`) | Quản lý môn học và lớp học phần | `#10` (`1.2.2`), `#13` (`1.2.5`), `#14` (`1.2.6`), `#16` (`1.3.2`), `#19` (`1.3.5`), `#20` (`1.3.6`), `#23` (`1.4.2`) | #1, #2, #3, #4, #5, #6 |
| **F3** (`MT4`) | Quản lý tài khoản và phân quyền (RBAC) | `#10` (`1.2.2`), `#12` (`1.2.4`), `#13` (`1.2.5`), `#16` (`1.3.2`), `#19` (`1.3.5`), `#20` (`1.3.6`), `#23` (`1.4.2`) | #1, #2, #3, #4, #5, #6 |
| **F4** (`MT3`, `MT4`) | Quản lý buổi học | `#10` (`1.2.2`), `#13` (`1.2.5`), `#14` (`1.2.6`), `#19` (`1.3.5`), `#20` (`1.3.6`), `#23` (`1.4.2`) | #1, #2, #3, #4, #5, #6 |
| **F5** (`MT1 ≥ 90%`) | Điểm danh bằng nhận dạng khuôn mặt | `#11` (`1.2.3`), `#12` (`1.2.4`), `#15` (`1.3.1`), `#17` (`1.3.3`), `#21` (`1.3.7`), `#24` (`1.4.3`), `#25` (`1.4.4`), `#26` (`1.4.5`) | #2, #4, #5, #6 |
| **F6** (`MT2 ≥ 95%`) | Xác thực bằng vân tay & Simulator | `#11` (`1.2.3`), `#12` (`1.2.4`), `#15` (`1.3.1`), `#18` (`1.3.4`), `#21` (`1.3.7`), `#24` (`1.4.3`), `#25` (`1.4.4`), `#26` (`1.4.5`) | #2, #4, #5, #6 |
| **F7** (`MT3`) | Theo dõi và quản lý kết quả điểm danh | `#10` (`1.2.2`), `#13` (`1.2.5`), `#19` (`1.3.5`), `#20` (`1.3.6`), `#21` (`1.3.7`), `#23` (`1.4.2`) | #1, #2, #3, #4, #5, #6 |
| **F8** (`MT3`, `MT4`) | Thống kê và báo cáo | `#10` (`1.2.2`), `#14` (`1.2.6`), `#19` (`1.3.5`), `#20` (`1.3.6`), `#23` (`1.4.2`), `#26` (`1.4.5`) | #1, #2, #4, #5, #6 |
| **F9** (`MT4`) | Chức năng quản trị hệ thống | `#10` (`1.2.2`), `#12` (`1.2.4`), `#19` (`1.3.5`), `#20` (`1.3.6`), `#23` (`1.4.2`) | #1, #2, #4, #5, #6 |
| **Quản lý & Bàn giao** (`MT5`) | Hồ sơ QLDA, kiểm thử, HDSD, PR nộp bài | `#7, #2, #3, #4, #5, #6, #8, #9, #22, #26, #27, #28, #29, #30` | #1, #6, #7 |

### 4.2. Tổng kết kiểm chứng Baseline

- **Độ phủ WBS:** **28/28 gói công việc WBS Cấp 3 (`100%`)** đã được ánh xạ vào GitHub Issues `#2`–`#30` với đầy đủ 05 mục mô tả, checklist Acceptance Criteria (`≥ 2` mục/Issue), `Assignees`, `Milestone`, `Phase`, `Estimate`, `Start Date`, `Target Date` và `Depends on #<id>`.
- **Độ phủ sản phẩm:** Bao phủ đủ **09 phân hệ `F1`–`F9`**, **05 mục tiêu `MT1`–`MT5`** và **07 nhóm Deliverables** của `02_tuyen_bo_pham_vi.md`.
- **Loại trừ Out-of-Scope:** Không có Issue thực thi nào thuộc danh sách loại trừ (Mobile App, cổng sinh viên, CCTV toàn phòng, 3D Liveness, tích hợp LMS/SSO/cửa từ, SMS/Zalo OA, Cloud Server dài hạn). Yêu cầu phát sinh ngoài phạm vi (`[CR-01]`, `#31`) đã được gắn nhãn `out-of-scope` và đóng `Close as not planned`.
