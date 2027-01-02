# 01. CẤU HÌNH GITHUB PROJECT, LABELS, MILESTONES, CUSTOM FIELDS VÀ ISSUE TEMPLATE

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Bài thực hành số 02 (`[task02]`) – Ánh xạ phạm vi dự án NCKH vào GitHub Projects và Quản trị công việc nhóm
- **Ngày cập nhật:** 16/12/2026

---

## 1. Thông tin định danh và đường dẫn truy cập (Public)

| Hạng mục | Thông tin cấu hình thực tế |
| :--- | :--- |
| **Tên GitHub Project** | `[QLDACNTT] nhom4-66httt1 - Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay` |
| **URL GitHub Project (Public)** | https://github.com/users/nhh110906/projects/18 |
| **Chế độ hiển thị (Visibility)** | **Public** *(Giảng viên và mọi thành viên đều truy cập trực tiếp được)* |
| **Kho lưu trữ Fork liên kết** | https://github.com/nhh110906/project-qldacnttt |
| **URL Tab Issues của kho Fork** | https://github.com/nhh110906/project-qldacnttt/issues |
| **Nhánh làm việc của nhóm** | `nhom4-66httt1` *(chữ thường, không commit vào nhánh `main`)* |
| **Thành viên có quyền Write (5/5)** | `nhh110906` (PM – Hoàng), `ngockyanh206` (BA – Khánh), `dquyen14` (DEV1 – Quyền), `Duy-Kien1706` (DEV2 – Kiên), `ThuyDuong856` (QA – Dương) |

---

## 2. Danh sách Milestones (Ánh xạ 05 giai đoạn WBS Cấp 2)

Toàn bộ lộ trình 12 tuần (`07/12/2026` – `28/02/2027`) được tổ chức thành **05 Milestones** gắn ngày hoàn thành dự kiến (*Due date*):

| STT | Tên Milestone | Giai đoạn tương ứng | Thời gian dự kiến | Due Date | Số lượng Issues |
| :-: | :--- | :-: | :-: | :-: | :-: |
| 1 | `1.1 Khởi tạo & Xác định phạm vi` | GĐ 1 (Tuần 1–2) | 07/12/2026 – 20/12/2026 | `2026-12-20` | 7 *(6 Done, 1 In Review)* |
| 2 | `1.2 Khảo sát, Phân tích & Thiết kế` | GĐ 2 (Tuần 3–4) | 20/12/2026 – 08/01/2027 | `2027-01-08` | 6 *(1 Done, 5 Todo)* |
| 3 | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | GĐ 3 (Tuần 5–8) | 31/12/2026 – 10/02/2027 | `2027-02-10` | 8 *(7 WBS + 1 `[CR-01]`)* |
| 4 | `1.4 Kiểm thử & Chạy thử nghiệm` | GĐ 4 (Tuần 9–10) | 03/01/2027 – 12/02/2027 | `2027-02-12` | 5 *(Todo)* |
| 5 | `1.5 Hoàn thiện tài liệu & Bàn giao` | GĐ 5 (Tuần 11–12) | 11/02/2027 – 21/02/2027 | `2027-02-21` | 4 *(Todo)* |

---

## 3. Bộ nhãn phân loại chuẩn (Labels)

Nhóm đã thiết lập đầy đủ **11 Labels chuẩn bắt buộc** theo đúng 3 nhóm của Task 02, kết hợp thêm nhãn bổ trợ theo giai đoạn/vai trò/phân hệ để lọc nhanh trên bảng `Table` và `Board`:

### 3.1. Nhóm Labels bắt buộc (11 nhãn chuẩn Task 02)

| Nhóm phân loại | Tên Label | Mã màu | Mục đích sử dụng |
| :--- | :--- | :---: | :--- |
| **Loại công việc** | `type:research` | `#1D76DB` | Khảo sát nghiệp vụ, nghiên cứu công nghệ/SDK, thu thập dữ liệu mẫu |
| **Loại công việc** | `type:docs` | `#0075CA` | Tài liệu quản lý dự án, SRS, HDSD, báo cáo tổng kết, quy chuẩn Git |
| **Loại công việc** | `type:design` | `#D4C5F9` | Thiết kế kiến trúc hệ thống (SAD), CSDL (ERD), Wireframe/UI Flow |
| **Loại công việc** | `type:dev` | `#0E8A16` | Lập trình CSDL, Module khuôn mặt `F5`, Vân tay/Simulator `F6`, Backend, UI, tích hợp |
| **Loại công việc** | `type:test` | `#FBCA04` | Lập Test Plan/Test Cases, kiểm thử chức năng/RBAC, đo `MT1`/`MT2`, sửa lỗi hồi quy, Pilot |
| **Loại công việc** | `type:change-request` | `#B60205` | Yêu cầu thay đổi phạm vi phát sinh (Change Request – `[CR-01]`) |
| **Mức độ ưu tiên** | `priority:high` | `#D93F0B` | Gói công việc đường găng / cốt lõi (`P0`) |
| **Mức độ ưu tiên** | `priority:medium` | `#FBCA04` | Gói công việc ưu tiên trung bình (`P1`) |
| **Mức độ ưu tiên** | `priority:low` | `#0E8A16` | Gói công việc ưu tiên thấp (`P2`) |
| **Kiểm soát trạng thái / phạm vi** | `blocked` | `#000000` | Công việc đang bị chặn bởi phụ thuộc kỹ thuật hoặc phần cứng |
| **Kiểm soát trạng thái / phạm vi** | `out-of-scope` | `#E99695` | Hạng mục nằm ngoài phạm vi cam kết (Scope Creep bị từ chối) |

### 3.2. Nhóm Labels bổ trợ quản trị dự án

- **Theo giai đoạn:** `phase:1`, `phase:2`, `phase:3`, `phase:4`, `phase:5`
- **Theo vai trò RACI:** `role:PM`, `role:BA`, `role:DEV1`, `role:DEV2`, `role:QA`
- **Theo phân hệ sản phẩm:** `module:F1-F4`, `module:F5`, `module:F6`, `module:F7-F9`, `work-package`

---

## 4. Cấu hình Custom Fields trên GitHub Project #18

| Tên Field | Kiểu dữ liệu | Giá trị / Tùy chọn cấu hình | Vai trò quản trị |
| :--- | :---: | :--- | :--- |
| **Status** | Single select | `Todo` → `In Progress` → `In Review` → `Done` | 04 cột luồng công việc chuẩn trên Kanban Board |
| **Phase** | Single select | `GĐ1 - Khởi tạo & Phạm vi`, `GĐ2 - Khảo sát & Thiết kế`, `GĐ3 - Dữ liệu & Xây dựng`, `GĐ4 - Kiểm thử & Pilot`, `GĐ5 - Tài liệu & Bàn giao` | Nhóm dòng (*Group by*) theo 05 giai đoạn WBS Cấp 2 |
| **Priority** | Single select | `P0` *(High)*, `P1` *(Medium)*, `P2` *(Low)* | Sắp xếp thứ tự ưu tiên xử lý |
| **Size** | Single select | `XS` (`<9.0h`), `S` (`9.0–12.0h`), `M` (`12.1–18.0h`), `L` (`18.1–22.0h`), `XL` (`>22.0h`) | Phân nhóm kích thước gói công việc theo Baseline `400.00 h` |
| **Estimate** | Number | Giờ công kỳ vọng `E` theo PERT (`02_bang_uoc_luong_pert_wbs.md`) | Tổng hợp nỗ lực (`ΣE = 400.00 h` cho 28 gói WBS) |
| **Start date** | Date | Định dạng `YYYY-MM-DD` (`2026-12-07` → `2027-02-21`) | Ngày bắt đầu hiển thị trên Roadmap |
| **Target date** | Date | Định dạng `YYYY-MM-DD` (`2026-12-16` → `2027-02-21`) | Hạn hoàn thành dự kiến trên Roadmap |
| **Milestone / Assignees / Labels** | Built-in | Đồng bộ trực tiếp từ Issues của kho `nhh110906/project-qldacnttt` | Truy xuất RACI, phân loại và tiến độ giai đoạn |

---

## 4A. Trạng thái đồng bộ GitHub với Baseline 400 giờ

> **Lưu ý (`01/01/2027`):** GitHub Project `#18` đã đồng bộ ngày cập nhật `01/01/2027`, kết thúc baseline `21/02/2027`, Milestone due date, nhãn `critical-path` và ảnh minh chứng.

- GitHub Project `#18` (`66httt1-nhom4`) và 29 Issues thực thi (`#2`–`#30`, tương ứng 28 gói WBS Cấp 3) đã đồng bộ đầy đủ với Baseline **`400.00 h`**:
  - `Estimate`: tổng đúng **`400.00 h`** (gói `1.1.5` = `11.28 h` tách thành `#5 = 8.46 h` [75%] và `#6 = 2.82 h` [25%]).
  - `Size`: theo thang `XS (<9.0h)`, `S (9.0–12.0h)`, `M (12.1–18.0h)`, `L (18.1–22.0h)`, `XL (>22.0h)`.
  - Mô tả thân Issue (`Ước lượng PERT:`): khớp `O / M / P / E / σ` tại Mục `2.3` tệp `02_bang_uoc_luong_pert_wbs.md`.
  - `Status` (theo Board ngày 01/01/2027, tính toàn Project): 8 Done, 2 In Progress, 4 In Review, 25 Todo.
  - `Start date` / `Target date`, `Milestone`, `Phase`, `Priority` và `Assignees` đã đồng bộ với baseline `2026-12-07` → `2027-02-21`.

---

## 5. Biểu mẫu mô tả Issue chuẩn (Issue Template)

### 5.1. Mẫu Issue cho gói công việc WBS Cấp 3 (`[WBS-x.y.z]`)

Mọi Issue thực thi trong phạm vi (In-Scope) đều áp dụng thống nhất **05 mục bắt buộc**:

```markdown
Tiêu đề: [WBS-x.y.z] <Tên gói công việc>

## 1. Mã WBS
- **Mã WBS:** `x.y.z`
- **Giai đoạn (Milestone):** <Tên Milestone>
- **Phụ trách (RACI):** A: <Vai trò (@username)> | R: <Vai trò (@username)>
- **Ước lượng PERT:** O=<..>h | M=<..>h | P=<..>h | **E=<..>h** | σ=<..>h

## 2. Mô tả công việc
<Mô tả chi tiết phạm vi thực hiện trích từ Từ điển WBS>

## 3. Sản phẩm đầu ra (Deliverable)
<Tên tệp tài liệu, mã nguồn hoặc biên bản bàn giao cụ thể>

## 4. Phụ thuộc công việc
Depends on #<số-issue>  (hoặc "Không có" đối với gói khởi tạo)

## 5. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] Tiêu chí kiểm chứng 1 (đo lường được)
- [ ] Tiêu chí kiểm chứng 2 (đo lường được)
```

### 5.2. Mẫu Issue cho Yêu cầu thay đổi phạm vi (`[CR-01]`)

```markdown
Tiêu đề: [CR-XX] <Tên yêu cầu thay đổi phát sinh>
Labels bắt buộc: type:change-request (hoặc change-request) + phase:x (+ out-of-scope nếu bị từ chối)

## 1. Nguồn phát sinh, mã WBS/phân hệ và giả định bị tác động
## 2. Đánh giá tác động đa chiều (5 tiêu chí: Phạm vi, Tiến độ, Kỹ thuật, QA, Bảo mật – thang 1..3)
## 3. Quyết định CCB & điều kiện kiểm soát QA Gate (Checklist)
## 4. Nhận xét Review độc lập (Reviewer comment trước khi đóng/chốt)
```

---

## 6. Cấu hình 03 khung nhìn (Views) và Minh chứng chụp màn hình

Trên Project `66httt1-nhom4` (`#18`), nhóm cấu hình đủ **03 khung nhìn trọng tâm** (`Table`, `Board`, `Roadmap`) bên cạnh các view mặc định (`Backlog`, `My items`). Toàn bộ 04 ảnh minh chứng được lưu tại `images/` với dung lượng đều nhỏ hơn giới hạn `2 MB/ảnh` (`table_view.png`: `176.2 KB`, `board_view.png`: `154.3 KB`, `roadmap_view.png`: `208.9 KB`, `issue_review_sample.png`: `134.8 KB`).

### 6.1. View 1 — Table (Danh mục WBS chi tiết)
- Hiển thị đầy đủ các cột: `Title` (`[WBS-x.y.z]`), `Assignees`, `Status`, `Milestone`, `Phase`, `Labels`, `Priority`, `Estimate`, `Start date`, `Target date`, `Linked pull requests`, `Sub-issues progress`; nhóm (*Group by*) theo `Phase` / `Milestone`.

![Table View – Danh mục WBS chi tiết trên GitHub Projects](images/table_view.png)

### 6.2. View 2 — Board (Bảng Kanban theo Status)
- Hiển thị trực quan luồng trạng thái gồm 04 cột: `Todo` → `In Progress` → `In Review` → `Done`, kèm bộ đếm tổng `Estimate` trên đầu mỗi cột (ảnh cập nhật ngày `01/01/2027`: `Done` gồm `8` thẻ = `77.68 h`; `In Progress` gồm `2` thẻ = `0 h`; `In Review` gồm `4` thẻ = `10.98 h`; `Todo` gồm `25` thẻ = `313.34 h`).

![Board View – Bảng Kanban quản trị trạng thái công việc](images/board_view.png)

### 6.3. View 3 — Roadmap (Biểu đồ tiến độ 12 tuần)
- Cấu hình thanh thời gian theo cặp trường `Start date` → `Target date`, bao phủ trọn vẹn 05 giai đoạn từ `07/12/2026` đến `28/02/2027` cùng mốc đường ngày hiện tại và thanh cuộn ngang theo tháng/tuần.

![Roadmap View – Biểu đồ tiến độ theo Start Date và Target Date](images/roadmap_view.png)

### 6.4. Minh chứng Issue chuẩn và quy trình Review / Change Request
- Ảnh minh họa thực tế phiếu **Change Request mô phỏng `CR-000`** *(Kích hoạt Fingerprint Simulator – phân hệ `F6`)* do `@Duy-Kien1706` khởi tạo và review cho `@dquyen14`, thể hiện đầy đủ bảng đánh giá 5 chiều (`8/15 điểm – Mức 2`), 03 checkbox điều kiện *QA Gate*, nhãn phân loại (`change-request`, `module:F6`, `phase:3`, `role:DEV1`, `role:QA`), Milestone `1.3` và phần nhận xét Review độc lập ở bình luận.

![Issue Review Sample – Minh chứng Issue chuẩn trên GitHub](images/issue_review_sample.png)