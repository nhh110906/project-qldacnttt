# 03. QUẢN LÝ CHẤT LƯỢNG (ISO/IEC 25010, DoD, REVIEW LOG) & TRUYỀN THÔNG DỰ ÁN

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392` – Chương 8 & Chương 10)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Đề tài:** *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay* (`01-nckh`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Kho Fork:** `https://github.com/nhh110906/project-qldacnttt` *(nhánh `nhom4-66httt1`)*
- **GitHub Project:** `https://github.com/users/nhh110906/projects/18` *(Milestone `M_FINAL - Đồ án Cuối kỳ CSE392`)*
- **Nhãn kiểm soát chất lượng áp dụng:** `quality-gate` (`#0E8A16`), `final-project` (`#1D76DB`), `risk:high` (`#B60205`)
- **Người phụ trách tệp:** Nguyễn Thùy Dương (`QA`, MSV `2451160764`, `@ThuyDuong856`) – **`[FINAL-04]`**
- **Tài liệu đầu vào:** `01_tong_hop_du_an_va_baseline.md`, `02_chi_phi_evm_va_rui_ro.md`, `02_tuyen_bo_pham_vi.md` (`v1.3`), `04_raci_va_kiem_soat_pham_vi.md` (`v1.2`), `05_kiem_soat_thay_doi_pham_vi.md` (`v1.1`), `02_bang_anh_xa_wbs_issues.md`, `03_phan_cong_va_can_bang_tai.md`, `04_checklist_kiem_tra_uoc_luong.md` (`v1.1`), `04_checklist_kiem_tra_lich_bieu.md` (`v1.2`) và lịch sử Git nhánh `nhom4-66httt1`
- **Phiên bản:** `v1.0` — **Ngày lập:** `30/12/2026`

---

## MỤC LỤC

1. [Phần 1. Quản lý chất lượng theo tiêu chuẩn ISO/IEC 25010](#phần-1-quản-lý-chất-lượng-theo-tiêu-chuẩn-isoiec-25010)
2. [Phần 2. Tiêu chuẩn hoàn thành (Definition of Done – DoD) & Quality Gate](#phần-2-tiêu-chuẩn-hoàn-thành-definition-of-done--dod--quality-gate)
3. [Phần 3. Nhật ký rà soát chất lượng (Review Log)](#phần-3-nhật-ký-rà-soát-chất-lượng-review-log)
4. [Phần 4. Quản lý truyền thông & Tính kênh giao tiếp](#phần-4-quản-lý-truyền-thông--tính-kênh-giao-tiếp)
5. [Phần 5. Hai biên bản họp thực tế của nhóm](#phần-5-hai-biên-bản-họp-thực-tế-của-nhóm)
6. [Phần 6. Xác nhận rà soát và nhật ký phiên bản](#phần-6-xác-nhận-rà-soát-và-nhật-ký-phiên-bản)

---

## PHẦN 1. QUẢN LÝ CHẤT LƯỢNG THEO TIÊU CHUẨN ISO/IEC 25010

### 1.1. Mô hình chất lượng ISO/IEC 25010 áp dụng cho dự án `01-nckh`

Nhóm áp dụng đầy đủ **08 đặc tính chất lượng cốt lõi** của tiêu chuẩn **ISO/IEC 25010:2011** cho hệ thống *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay* (stack `Python/FastAPI + React + PostgreSQL + OpenCV/Face Embedding + FingerprintProvider Simulator`, chạy cục bộ/LAN theo `GĐ-01`, `GĐ-06`). Mọi ngưỡng định lượng đều kế thừa trực tiếp từ `MT1`–`MT5` và Tiêu chí nghiệm thu tại `02_tuyen_bo_pham_vi.md`:

| Mã | Đặc tính ISO/IEC 25010 *(Đặc tính con trọng tâm)* | Phân hệ / Mục tiêu liên kết | Chỉ số đo lường (Quality Metric) | Ngưỡng chấp nhận (Target) | Phương pháp kiểm chứng | Phụ trách kiểm tra | Ưu tiên |
| :-: | :--- | :---: | :--- | :--- | :--- | :-: | :-: |
| **`Q-01`** | **Functional Suitability** *(Phù hợp chức năng)*<br>Completeness · Correctness | `F1`–`F9`<br>`MT1`–`MT4` | - Tỷ lệ hoàn thành yêu cầu cốt lõi In-Scope<br>- Độ chính xác nhận diện khuôn mặt (`F5`)<br>- Tỷ lệ xác thực vân tay đã đăng ký (`F6`)<br>- Độ khớp báo cáo xuất ra so với CSDL (`F8`) | - **`100%`** test case mức High/Critical đạt `Pass`<br>- **`MT1 ≥ 90%`** trên tập ảnh kiểm thử<br>- **`MT2 ≥ 95%`** trên đầu đọc USB thật *(không dùng Simulator để ký đạt)*<br>- Khớp **`100%`** bản ghi & tổng hợp chuyên cần | Thực thi bộ ~40 Test Cases (`1.4.2`), báo cáo đo độ chính xác (`1.4.3`), đối chiếu SQL trực tiếp với file báo cáo | `QA` *(phối hợp `BA`, `DEV1`)* | **Rất cao** |
| **`Q-02`** | **Performance Efficiency** *(Hiệu năng)*<br>Time Behaviour · Resource Utilization | `F5`, `F6`, `F7`<br>`GĐ-01` | - Thời gian phản hồi nhận diện/xác thực 01 lượt điểm danh<br>- Thời gian tải bảng điểm danh / xuất báo cáo lớp mẫu (~20–50 SV)<br>- Mức sử dụng tài nguyên máy trạm demo | - Khuôn mặt: **`≤ 3 giây/lượt`** trên CPU máy trạm phổ thông<br>- Vân tay: **`≤ 2 giây/lượt`** qua SDK/Simulator<br>- Tải danh sách & xuất báo cáo: **`≤ 3 giây`**<br>- Không treo/tràn RAM khi chạy liên tục 01 buổi demo (`~45 phút`) | Đo thời gian phản hồi thực tế bằng log Backend/DevTools trong `1.4.3` & buổi Pilot `1.4.5` | `QA` + `DEV1` + `DEV2` | **Cao** |
| **`Q-03`** | **Compatibility** *(Tương thích)*<br>Interoperability · Co-existence | `F5`, `F6`, `F8`<br>`GĐ-01`, `GĐ-02` | - Tương thích luồng API giữa `React` Frontend, `FastAPI` Backend & `PostgreSQL`<br>- Tương thích webcam phổ thông (`720p`) và trình duyệt hiện hành<br>- Đổi linh hoạt giữa **thiết bị vân tay thật** và **`FingerprintProvider` Simulator** | - `100%` endpoint API đúng contract JSON/REST<br>- Hoạt động ổn định trên Chrome/Edge bản mới nhất<br>- Chuyển chế độ `Real SDK ↔ Simulator` bằng cấu hình, **không phải sửa logic nghiệp vụ `F4`/`F7`** | Kiểm thử tích hợp (`1.3.7`), test API (Swagger/Postman) và kịch bản hoán đổi `FingerprintProvider` | `DEV1` + `DEV2` + `QA` | **Cao** |
| **`Q-04`** | **Usability** *(Dễ sử dụng)*<br>Learnability · Operability · Error Protection | `F1`–`F9`<br>`MT4`, `MT5` | - Khả năng tự thao tác của Giảng viên/QTV không cần dòng lệnh<br>- Tỷ lệ sinh viên hoàn thành điểm danh trong Pilot Test mà không cần hỗ trợ lại<br>- Thông báo lỗi & gợi ý chuyển phương thức rõ ràng | - **`≥ 85%`** người dùng thử nghiệm (`~20 SV` & GV mẫu) hoàn thành luồng chính ở lần đầu<br>- Mọi lỗi quét khuôn mặt/mất kết nối thiết bị hiển thị thông báo tiếng Việt rõ + gợi ý chuyển sang vân tay<br>- `0` lỗi nhập liệu gây sập form | Chạy thử nghiệm Pilot Test (`1.4.5`) + phiếu khảo sát ngắn sau buổi thử nghiệm | `QA` + `BA` | **Cao** |
| **`Q-05`** | **Reliability** *(Độ tin cậy)*<br>Availability · Fault Tolerance · Recoverability | `F4`–`F7`<br>`GĐ-02` | - Tính toàn vẹn chống ghi trùng lượt điểm danh trong cùng buổi<br>- Khả năng xử lý lỗi phần cứng (rút webcam/đầu đọc USB đột ngột, timeout)<br>- Tỷ lệ lỗi nghiêm trọng còn mở trước bàn giao | - **`0`** bản ghi trùng `(student_id, session_id)` khi quét lặp<br>- Không crash ứng dụng khi ngắt thiết bị; cho phép thử lại hoặc chuyển phương thức khác<br>- **`0`** lỗi `Blocker`/`Critical` mở tại mốc khóa kho | Test biên & kịch bản lỗi (negative testing), test ngắt thiết bị, Regression sau sửa lỗi (`1.4.4`) | `QA` + `DEV1` + `DEV2` | **Rất cao** |
| **`Q-06`** | **Security** *(Bảo mật & Quyền riêng tư)*<br>Confidentiality · Integrity · Accountability | `F1`, `F3`, `F7`, `F9`<br>`GĐ-04` | - Lưu trữ mật khẩu & phân quyền `RBAC`<br>- Bảo vệ dữ liệu sinh trắc học cá nhân<br>- Kiểm soát kho GitHub công khai<br>- Lưu vết sửa điểm danh thủ công | - `100%` mật khẩu băm an toàn (bcrypt/Argon2), không lưu plaintext<br>- `100%` truy cập chéo trái phép giữa giảng viên bị chặn (`HTTP 403`)<br>- **`0`** ảnh khuôn mặt/mẫu vân tay thật hoặc `.env`/API key trên GitHub<br>- Chỉ thu mẫu khi có **phiếu đồng thuận** (`DC-03`), lưu dạng vector đặc trưng/mã hóa; sửa thủ công có ghi lý do & người/thời gian sửa | Review code & schema CSDL, test phân quyền RBAC, quét lịch sử Git & `.gitignore` (`1.5.3`) | `QA` + `PM` + `DEV2` | **Rất cao** |
| **`Q-07`** | **Maintainability** *(Dễ bảo trì)*<br>Modularity · Testability · Reusability | Kiến trúc `src/` & Tài liệu `01`–`05` | - Tách lớp rõ ràng (UI / API / Service / Hardware Adapter `FingerprintProvider` / DB)<br>- Truy vết 100% từ WBS → Issue → Commit/PR<br>- Tuân thủ chuẩn tài liệu & đặt tên nhánh/thư mục | - `100%` module cốt lõi tách lớp, không hard-code thông số ngưỡng trong logic<br>- `100%` gói WBS (`28` gói) ánh xạ sang GitHub Issues (`#2`–`#30`) và commit có tham chiếu `#id`<br>- Không sửa tệp gốc repo (`README.md`, `.gitignore`, `_template_nhom/`) | Code review chéo (`DEV1 ↔ DEV2`), kiểm tra `git diff main...HEAD` và cấu trúc thư mục theo `README.md` | `DEV1` + `DEV2` + `PM` | **Trung bình** |
| **`Q-08`** | **Portability** *(Khả năng chuyển đổi môi trường)*<br>Installability · Adaptability | `1.3.2`, `1.5.1`<br>`GĐ-01`, `GĐ-06` | - Khả năng cài đặt & chạy lại trên máy trạm mới của GVHD/thành viên khác dựa trên hướng dẫn `HDSD` | - Cài đặt hoàn chỉnh (DB + Seed Data + Backend + Frontend) trong **`≤ 20 phút`** theo đúng `1.5.1` trên máy sạch (Windows 10/11)<br>- Có tệp cấu hình mẫu `.env.example` (không commit `.env` thật) | Kiểm thử cài đặt chéo trên máy thành viên không phải người viết module (`QA` hoặc `BA`) | `QA` + `BA` + `DEV2` | **Trung bình** |

> **Lưu ý quan trọng về `MT2` (`Q-01`):** Theo `GĐ-02` và minh chứng `CR-000` (`issue_review_sample.png`), nhóm **tách bạch hai bộ kiểm thử cho `F6`**: (1) kiểm thử luồng nghiệp vụ, timeout và lưu vết CSDL trên `FingerprintProvider` Simulator; (2) đo tỷ lệ xác thực `MT2 ≥ 95%` **chỉ hợp lệ trên đầu đọc vân tay vật lý thật**. Nếu đến trước buổi nghiệm thu vẫn thiếu thiết bị thật, nhóm bắt buộc ghi rõ giới hạn này trong báo cáo & slide (mở CR Mức 3 trình GVHD).

### 1.2. Phân bổ bộ kịch bản kiểm thử dự kiến (~40 Test Cases – Gói `1.4.1`–`1.4.5`)

| Nhóm kiểm thử | Đặc tính ISO 25010 kiểm chứng | Phân hệ / Mục tiêu | Số TC dự kiến | Tiêu chí đạt |
| :--- | :--- | :---: | :-: | :--- |
| Chức năng nghiệp vụ & ràng buộc dữ liệu | `Q-01`, `Q-05` | `F1`, `F2`, `F4`, `F7`, `F8`, `F9` | ~14 TC | `100%` mức High/Critical đạt `Pass` |
| Phân quyền `RBAC` & bảo mật cơ bản | `Q-06` | `F3`, `F7`, `F9` | ~6 TC | `0` lỗ hổng truy cập chéo / lưu plaintext |
| Nhận diện khuôn mặt & chống ghi trùng | `Q-01`, `Q-02`, `Q-05` | `F5` (`MT1`) | ~8 TC | Accuracy **`≥ 90%`**, `0` bản ghi trùng |
| Xác thực vân tay / Fallback / Simulator | `Q-01`, `Q-03`, `Q-05` | `F6` (`MT2`) | ~7 TC | Tỷ lệ thành công **`≥ 95%`** *(trên phần cứng thật)* |
| Hồi quy (Regression) & cài đặt/sử dụng | `Q-04`, `Q-07`, `Q-08` | Toàn luồng `F1`–`F9` (`MT5`) | ~5 TC | `0` lỗi hồi quy Blocker/Critical; Pilot ≥ 1 nhóm (~20 SV) |
| **Tổng cộng** | — | **`F1`–`F9`, `MT1`–`MT5`** | **~40 TC** | — |

### 1.3. Phân loại mức độ lỗi (Defect Severity) & SLA khắc phục

| Mức độ lỗi | Mô tả nhận diện | SLA phản hồi / sửa lỗi | Chặn phát hành (`Quality Gate`) |
| :-: | :--- | :-: | :-: |
| **`Blocker / Critical`** | Sập ứng dụng, mất/sai lệch dữ liệu điểm danh trong CSDL, lộ mật khẩu/dữ liệu sinh trắc học, không thể chạy luồng chính Demo (`F3`, `F4`, `F5`/`F6`, `F7`). | Xử lý ngay trong **`≤ 24 giờ`** | **BẮT BUỘC `= 0`** trước khi đóng Milestone / bảo vệ |
| **`Major / High`** | Sai chức năng cốt lõi hoặc sai công thức báo cáo `F8`, `RBAC` chặn sai quyền nhưng có cách lách tạm thời, `MT1 < 90%` hoặc `MT2 < 95%`. | Sửa trong **`≤ 48 giờ`** | Không được vượt quá ngưỡng cam kết; cần CR Mức 3 nếu hạ chuẩn |
| **`Minor / Medium`** | Lỗi giao diện cục bộ, thiếu cảnh báo phụ, sắp xếp/lọc chưa tối ưu, không ảnh hưởng kết quả điểm danh. | Sửa trong **tuần kiểm thử (`1.4.4`)** | Được phép tồn đọng có ghi nhận *Known Issues* nếu đã gần Release Freeze |
| **`Trivial / Low`** | Lỗi chính tả nhỏ, căn lề/màu sắc, gợi ý cải tiến ngoài phạm vi cam kết. | Gộp vào lần cập nhật kế tiếp / *Hướng phát triển* | Không chặn `Done` |

---

## PHẦN 2. TIÊU CHUẨN HOÀN THÀNH (DEFINITION OF DONE – DoD) & QUALITY GATE

### 2.1. Quy tắc cổng chất lượng (`quality-gate`) trên GitHub Project `#18`

Mọi thẻ công việc trên GitHub Project `#18` đi qua luồng **04 cột chuẩn**: `Todo` → `In Progress` → `In Review` → `Done`. Khi thẻ bước vào `In Review`, người kiểm duyệt (tách bạch với người làm khi có thể; gắn nhãn **`quality-gate` `#0E8A16`** cho các hạng mục trọng yếu/đồ án cuối kỳ) đối chiếu **DoD tương ứng bên dưới** trước khi cho phép chuyển sang `Done`.

### 2.2. Bảng Definition of Done (DoD) theo 04 nhóm đầu ra

#### DoD-1. Tài liệu quản lý dự án & hồ sơ Markdown *(Task 01–04 và Đồ án Cuối kỳ tệp `01`–`05`)*
- [ ] Đúng vị trí thư mục nhóm `nhom4-66httt1/projects/01-nckh/...`, đặt tên tệp đúng chuẩn chữ thường không dấu.
- [ ] Đủ thông tin metadata đầu tệp (học phần `CSE392`, lớp `66HTTT1`, nhóm, đề tài, GVHD, người phụ trách, mã Issue liên kết).
- [ ] Số liệu **nhất quán 100%** với 3 Baseline đã khóa tại `01_tong_hop_du_an_va_baseline.md` và `02_chi_phi_evm_va_rui_ro.md` (`28` gói WBS, `29` Issues `#2`–`#30`, `400.00 h`, `592.50 h`, `BAC = 91.280.200 VNĐ`, `PMB = 82.982.000 VNĐ`).
- [ ] Đáp ứng đủ nội dung bắt buộc theo đề bài / rubric (không để đoạn placeholder bỏ trống khi đã đóng `Done`).
- [ ] Định dạng Markdown chuẩn (bảng không vỡ cột, sơ đồ Mermaid không lỗi cú pháp, ảnh minh chứng `< 2 MB` và đúng đường dẫn tương đối).
- [ ] Đã được **ít nhất 01 thành viên khác rà soát chéo** (ưu tiên `PM` hoặc `QA`) và ghi nhận vào **Nhật ký phiên bản / Review Log**.

#### DoD-2. Mã nguồn, CSDL & Module sinh trắc học *(`1.3.2`–`1.3.7`)*
- [ ] Code chạy thành công không lỗi biên dịch/runtime trên môi trường chuẩn đã chốt (`GĐ-01`, `GĐ-06`).
- [ ] Đáp ứng đầy đủ tiêu chí nghiệm thu của phân hệ (`F1`–`F9`), không chứa tính năng **Out-of-Scope / Gold Plating** chưa qua `CR`.
- [ ] Đã tách lớp giao tiếp phần cứng (`FingerprintProvider`) cho cả thiết bị thật và Simulator (`GĐ-02`), có xử lý lỗi timeout/ngắt thiết bị.
- [ ] Bảo mật đạt chuẩn `Q-06`: mật khẩu băm an toàn, kiểm tra quyền `RBAC`, không commit `.env`/API key/ảnh khuôn mặt/mẫu vân tay thật.
- [ ] Đã được review chéo giữa `DEV1 ↔ DEV2` và cập nhật tài liệu hướng dẫn chạy/API nếu có thay đổi.

#### DoD-3. Kiểm thử, đo độ chính xác & Pilot Test *(`1.4.1`–`1.4.5`)*
- [ ] `100%` Test Case mức High/Critical của gói việc đã chạy và có bằng chứng kết quả (`Pass/Fail`, ảnh/log).
- [ ] Đã chạy kiểm thử hồi quy (`Regression`) theo đúng ma trận phụ thuộc Mục 4.2 của `05_kiem_soat_thay_doi_pham_vi.md`.
- [ ] Số liệu `MT1` (≥ 90%) và `MT2` (≥ 95%) có nguồn đo trung thực, tách rõ giữa kết quả **Simulator** và **phần cứng thật**.
- [ ] `0` lỗi **`Blocker`/`Critical`** còn mở; các lỗi `Minor`/`Known Issues` (nếu có) đã được liệt kê công khai.
- [ ] Buổi Pilot Test (`1.4.5`) có biên bản ghi nhận số lượng sinh viên tham gia (`≥ 01 lớp/nhóm mẫu ~20 SV`), tỷ lệ thành công và góp ý thực tế.

#### DoD-4. Kỷ luật Git, GitHub Issues & Milestone `M_FINAL`
- [ ] Commit thực hiện trên **nhánh `nhom4-66httt1`** từ **tài khoản GitHub cá nhân** của người phụ trách (cấm commit trực tiếp lên `main`).
- [ ] Thông điệp commit tuân thủ cú pháp: `<loại>(nhom4-66httt1): [final] <mô-tả> (Refs #id)` hoặc `(Closes #id)`.
- [ ] Không vô tình xóa/sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`) hoặc tệp của thành viên khác; **0 tệp rác** (`node_modules/`, `venv/`, `~$*`, `*.zip`…).
- [ ] Trước khi `git push`, đã chạy `git pull --rebase origin nhom4-66httt1` để tránh ghi đè ngược lịch sử của nhóm.
- [ ] Issue tương ứng trên GitHub Project `#18` có đủ: **Assignee, Milestone (`M_FINAL`), Start/Target Date, Labels** (bao gồm `final-project` / `risk:high` / `quality-gate` đúng mục đích) và đã tích `[x]` Acceptance Criteria.

### 2.3. Điều kiện chặn — Tuyệt đối KHÔNG chuyển thẻ sang `Done` khi:
1. Chỉ commit hình thức (sửa 1–2 dòng chữ ký, đổi khoảng trắng) mà chưa có nội dung thực chất theo phân công `[FINAL-01]`–`[FINAL-06]`.
2. Số liệu trong tài liệu mâu thuẫn với Baseline khóa ở tệp `01`/`02` mà chưa có `CR` hoặc giải trình rõ.
3. Dùng kết quả `FingerprintProvider` Simulator để tuyên bố đạt **`MT2 ≥ 95%`**.
4. Còn lỗi `Blocker`/`Critical` chưa đóng, hoặc còn tệp nhạy cảm / dữ liệu sinh trắc học thật / tệp rác trong `git status`.
5. Commit trực tiếp vào nhánh `main`, ghi đè xóa tệp nhóm, hoặc thiếu liên kết `Refs #id` / `Closes #id`.

---

## PHẦN 3. NHẬT KÝ RÀ SOÁT CHẤT LƯỢNG (REVIEW LOG)

### 3.1. Nhật ký rà soát thực tế trên nhánh `nhom4-66httt1` & GitHub Project `#18`

Toàn bộ các mục dưới đây được đối chiếu trực tiếp từ **lịch sử commit thực tế**, **GitHub Issues**, **Checklist tự kiểm tra Task 03/04** và **ảnh minh chứng** đang lưu trong kho lưu trữ nhóm:

| Mã | Ngày | Đối tượng rà soát *(Tệp / Issue / Commit)* | Tác giả | Người review | Phát hiện / Kết quả rà soát chính | Mức độ | Trạng thái | Minh chứng xử lý |
| :-: | :-: | :--- | :--- | :--- | :--- | :-: | :-: | :--- |
| **`REV-01`** | `09/12/2026` | `02_tuyen_bo_pham_vi.md` (`#3`, `303ec2e`, `68f9b8a`) | BA *(Khánh)* | PM *(Hoàng)* & cả nhóm | Rà soát chéo 09 phân hệ `F1`–`F9`, Out-of-Scope, `GĐ-01`–`GĐ-07` và tiêu chí nghiệm thu; đồng bộ lại mốc thời gian dự án ở `da9add5`. | Thấp | **Đạt (`Done`)** | `#3` CLOSED; `v1.3` (`21/12`) |
| **`REV-02`** | `07/12/2026` | `04_raci_va_kiem_soat_pham_vi.md` (`#5`, `ee64efb`, `debcaa8`) | DEV2 *(Kiên)* | PM *(Hoàng)* | Đạt quy tắc 28/28 gói WBS có đúng `1A` và `≥1R`; điều chỉnh đồng bộ ký hiệu `F1`–`F9`, `GĐ-01`–`GĐ-07` khớp tệp `02`; sau bổ sung Change Log ở `v1.2`. | Thấp | **Đạt (`Done`)** | `#5` CLOSED; `218a966` (`28/12`) |
| **`REV-03`** | `09/12/2026` | `05_kiem_soat_thay_doi_pham_vi.md` (`#6`, `43b4fe5`, `82a8b0c`) | QA *(Dương)* | PM *(Hoàng)* | Đầy đủ ma trận RTM, QA Gate 6 bước và Regression Matrix; bổ sung Mục `5.3` (*Code Freeze, Release Freeze & Hậu bàn giao*); lưu ý nhỏ: tệp `04` mục `1.2.1` từng ghi `GĐ-01`–`GĐ-08` cần đồng bộ về `GĐ-07`. | Thấp | **Đạt (`Done`)** | `#6` CLOSED |
| **`REV-04`** | `16/12/2026` | `[CR-01]` Đề xuất điểm danh ra về Check-out (`#31`) | Nhóm *(mô phỏng)* | CCB & QA *(Dương)* | Vi phạm `GĐ-05` (*1 lượt Check-in*); ước tính phát sinh `> 20` Test Cases (~`20 h` QA), làm vỡ trần quỹ giờ `100 h` và đe dọa mốc Pilot Tuần 10 (`13/15` điểm — Mức 3). | Cao | **Đã chặn (Từ chối)** | `#31` *Closed as not planned*; ghi vào Change Log `v1.2` |
| **`REV-05`** | `14/12/2026` | `CR-000` (Mô phỏng Mức 2 – `FingerprintProvider` Simulator, `images/issue_review_sample.png`) | DEV1 *(Quyền)* | DEV2 *(Kiên)* | Đánh giá 5 chiều = `8/15` (Mức 2); **Đạt có điều kiện** — yêu cầu đặc tả rõ phương thức interface `FingerprintProvider`, tách riêng tiêu chí Simulator và không dùng Simulator ký đạt `MT2 ≥ 95%`. | TB | **Đạt có điều kiện** | Commit `3d521df`, `03_phan_cong...` Phần C.2 |
| **`REV-06`** | `21/12/2026` | Nhóm commit Task 04 (`443e415`, `b49b16d`) & Task 03 (`5c03a74` ngày `22/12`) | BA *(Khánh)*, DEV1 *(Quyền)* | PM *(Hoàng)* / DEV2 *(Kiên)* | **Lỗi quy ước commit:** 03 commit của Task 04 (Gantt, ảnh Roadmap) bị gắn nhầm nhãn `[task03]` trong commit message (ngoài ra `06f8ce2` ngày `28/12` gắn nhầm `[task02]`). Không làm sai dữ liệu nhưng khó truy vết tự động. | Thấp | **Ghi nhận rút kinh nghiệm** | Không rewrite lịch sử Git; siết DoD-4 cho `[final]` |
| **`REV-07`** | `22/12/2026` | `04_checklist_kiem_tra_lich_bieu.md` (`v1.0` → `v1.2`, `a3cb723`, `c2fea2b`) | QA *(Dương)* | PM *(Hoàng)*, DEV2 *(Kiên)* | Kiểm tra trung thực phát hiện CPM trước nén cho **`D_CP = 256 ngày`**, vượt hạn `84 ngày` (`Z = -16.62`). Đạt `15/20`, **giữ nguyên `[ ]` 05 tiêu chí `S16`–`S20`** (không chấm ảo `Đạt`). | **Cao** | **Mở (chuyển `[FINAL-03]`)** | Cần tính lại CPM sau nén & xác nhận `01_co_cau...` |
| **`REV-08`** | `26/12/2026` | Đồng bộ số liệu giữa Task 01–04 và GitHub Project `#18` (`553669b`) | DEV2 *(Kiên)* | QA *(Dương)* & PM *(Hoàng)* | Phát hiện lệch giờ công cũ so với Baseline `400.00 h`; đã đồng bộ đủ 29 Issues (`#5 = 8.46 h`, `#6 = 2.82 h`, `#9 = Done`), cập nhật `#31` (`460.00 h / 500.00 h = 92.0%`), gắn `critical-path` (`#B60205`) đủ 18 Issues tại mốc `26/12/2026`. | Cao | **Đã khắc phục** | Commit `553669b` |
| **`REV-09`** | `28/12/2026` | **Sự cố commit `3d2651d`** (ghi đè kho & xóa tệp gốc nhóm) | BA *(Khánh)* | DEV2 *(Kiên)*, PM *(Hoàng)* | Commit `3d2651d` vô tình xóa `.gitignore`, `README.md`, `danhsachnhom.md` và ghi đè ngược `02_bang_uoc_luong_pert_wbs.md`. Phát hiện ngay trong ngày khi rà soát repo. | **Nghiêm trọng (`Blocker`)** | **Đã khắc phục** | `0e14175` (khôi phục 3 tệp gốc nhóm) & `c2fea2b` (khôi phục tệp `02` PERT `400.00 h`) |
| **`REV-10`** | `28/12/2026` | `04_checklist_kiem_tra_uoc_luong.md` (`v1.1`, `1273c82`) & `05_du_toan...` (`c2fea2b`) | DEV2 *(Kiên)* | QA *(Dương)* | Xác nhận kết quả Task 03; đồng bộ tổng nhân công Task 03 `C = 23.429.350 VNĐ` + dự phòng `15% = 3.514.403 VNĐ` sang tệp `05`; giờ rảnh, lịch thi, Skill Matrix và cấu hình laptop của 05 thành viên đã được xác nhận. | TB | **Đã khắc phục** | Checklist cuối chốt `15/15` |
| **`REV-11`** | `30/12/2026` | Tệp `02` Phần 1 & 2 (`d8f68f4` – `Refs #33 [FINAL-02]`) | *(Kết quả tại thời điểm `30/12/2026`, trước khi đổi baseline; số hiện hành xem tệp `02`)* DEV2 *(Kiên)* | QA *(Dương)* | Kiểm chứng số học độc lập: nhân công `82.762.000 VNĐ` + trực tiếp `1.250.000 VNĐ` = `PMB 84.012.000 VNĐ` + dự phòng `10%` (`8.401.200 VNĐ`) = **`BAC 92.413.200 VNĐ`**; `PV` 5 Milestone khớp `100%`; `SV = -3.189.027`, `CV = -3.200.000`, `SPI = 0.9297`, `CPI = 0.9295`, `EAC = 99.425.903`, `VAC = -7.012.703` — **chính xác**. *(Ghi chú nhỏ: sai lệch làm tròn `≤ 1 VNĐ` do `round()` hợp lệ.)* | Thấp | **Đạt (`quality-gate`)** | Commit `d8f68f4`; sẵn sàng chuyển `Done` sau PM duyệt |
| **`REV-12`** | `30/12/2026` | Tệp `01` (`0d17914` – `Closes #41 [FINAL-01]`) | PM *(Hoàng)* | QA *(Dương)* | Kiểm tra Charter rút gọn (`MT1`, `MT2`, `MT5`), bảng 3 Baseline khớp hoàn toàn Task 01–04, nhật ký sửa lỗi dẫn đúng 6 cụm Commit SHA thực tế (`553669b` → `c2fea2b`) và liệt kê trung thực 4 tồn đọng còn mở. *(Lưu ý nhỏ: ghi rõ liên kết từ `03_chat_luong...` khi tổng hợp tệp `05`.)* | Thấp | **Đạt (`quality-gate`)** | Commit `0d17914` |
| **`REV-13`** | *Chờ thực hiện* | `[FINAL-03]` Risk Register (8–10 rủi ro) & 3 Issues `risk:high` (`#38`, `#39`, `#40`); `[FINAL-05]` HSMT & chấm thầu; `[FINAL-06]` tệp `05`, slide, `board_final.png`, `roadmap_final.png` | DEV1 *(Quyền)*, BA *(Khánh)*, PM *(Hoàng)* | QA *(Dương)* & PM *(Hoàng)* | Đang chờ các commit `[final]` hoàn thiện để thực hiện cổng `quality-gate` trước hạn khóa kho. | Cao | **Đang theo dõi** | Gắn nhãn `quality-gate` khi vào `In Review` |

### 3.2. Bài học chất lượng cốt lõi rút ra từ Review Log
1. **Phòng ngừa ghi đè Git (`REV-09`):** Luôn chạy `git status` + `git pull --rebase origin nhom4-66httt1` trước khi chỉnh sửa và **chỉ stage đúng thư mục `nhom4-66httt1/`** (`git add nhom4-66httt1/`), tuyệt đối không dùng `git add .` ở root.
2. **Kỷ luật gắn nhãn commit (`REV-06`):** Thống nhất mẫu commit cho giai đoạn cuối kỳ: `docs(nhom4-66httt1): [final] <mô-tả> (Refs #id / Closes #id)` để dễ kiểm đếm đóng góp và truy vết `quality-gate`.
3. **Trung thực số liệu & Checklist (`REV-07`, `REV-10`):** Cập nhật kết quả xác nhận Task 03 thành `C11`, `C12` đã đạt; tiếp tục giữ rõ dấu `[ ]` đối với các tiêu chí Task 04 chưa được cung cấp bằng chứng hoàn tất.

---

## PHẦN 4. QUẢN LÝ TRUYỀN THÔNG & TÍNH KÊNH GIAO TIẾP

### 4.1. Tính toán số kênh truyền thông theo công thức $K = \frac{n(n-1)}{2}$

Số lượng kênh giao tiếp tiềm năng tăng theo cấp số bậc hai khi số bên tham gia ($n$) tăng lên:

$$
K = \frac{n(n - 1)}{2}
$$

| Phạm vi giao tiếp | Thành phần tham gia | $n$ | Phép tính $K = \frac{n(n-1)}{2}$ | Số kênh ($K$) | Ý nghĩa quản trị |
| :--- | :--- | :-: | :-: | :-: | :--- |
| **1. Nội bộ nhóm dự án** | `PM`, `BA`, `DEV1`, `DEV2`, `QA` (`nhom4-66httt1`) | `5` | `5 × 4 / 2` | **`10` kênh** | Quản lý trực tiếp hàng ngày qua nhóm chat chung + GitHub Issues/PR |
| **2. Nhóm + GVHD** | 05 thành viên + **GVHD Đỗ Oanh Cường** | **`6`** | `6 × 5 / 2` | **`15` kênh** | Tăng **+5 kênh (+50%)**; **chỉ `PM` làm đầu mối chính** làm việc với GVHD để thống nhất thông tin |
| **3. Hệ sinh thái đại diện** *(theo `01` Mục 5.1)* | 05 TV + GVHD + 04 đại diện ngoài (*GV giảng dạy, Đại diện SV mẫu, QTV đào tạo, Nhà cung cấp thiết bị*) | `10` | `10 × 9 / 2` | **`45` kênh** | **Bắt buộc áp dụng mô hình Hub-and-Spoke** (không giao tiếp chéo tự phát 1–1 ra ngoài) |
| **4. Khi chạy Pilot Test** *(tham chiếu)* | 05 TV + GVHD + `~20 SV` nhóm mẫu (`MT5`) | `26` | `26 × 25 / 2` | **`325` kênh** | Tuyệt đối không trao đổi phân tán; gom qua 01 biểu mẫu đồng thuận + 01 thông báo/phiếu phản hồi do `BA`/`QA` điều phối |

```mermaid
flowchart LR
    subgraph CORE["Nội bộ nhóm nhom4-66httt1 (n = 5 → K = 10 kênh)"]
        PM["PM - Hoàng"]
        BA["BA - Khánh"]
        DEV1["DEV1 - Quyền"]
        DEV2["DEV2 - Kiên"]
        QA["QA - Dương"]

        PM <--> BA
        PM <--> DEV1
        PM <--> DEV2
        PM <--> QA
        BA <--> DEV1
        BA <--> DEV2
        BA <--> QA
        DEV1 <--> DEV2
        DEV1 <--> QA
        DEV2 <--> QA
    end

    GVHD["GVHD - Đỗ Oanh Cường\n(n = 6 → K = 15 kênh lý thuyết)"]
    EXT["Bên liên quan ngoài\n(GV giảng dạy, ~20 SV mẫu,\nQTV, NCC thiết bị)"]

    PM <-->|"Đầu mối chính thức"| GVHD
    PM -.->|"Điều phối qua BA/QA"| EXT
```

### 4.2. Danh mục 10 kênh nội bộ & 5 kênh kết nối GVHD

| Nhóm | Mã kênh | Cặp kết nối | Trọng tâm trao đổi chính |
| :---: | :-: | :--- | :--- |
| **Nội bộ (10)** | `C1` | `PM ↔ BA` | Khóa phạm vi (`F1`–`F9`), Change Request, tiến độ tài liệu HDSD / HSMT (`FINAL-05`) |
| | `C2` | `PM ↔ DEV1` | Rủi ro thiết bị/SDK vân tay (`K4`), đường găng kỹ thuật, `risk:high` (`#38`–`#40`) |
| | `C3` | `PM ↔ DEV2` | Tiến độ Backend/API (`1.3.5`), dự toán `BAC`, phân bổ `PV` & chỉ số EVM (`FINAL-02`) |
| | `C4` | `PM ↔ QA` | Cổng `quality-gate`, Review Log, biên bản họp, lịch chạy Pilot Test (`FINAL-04`) |
| | `C5` | `BA ↔ DEV1` | Luồng nghiệp vụ sinh trắc học (`F5`, `F6`), giả định phần cứng `GĐ-02`, hợp đồng API |
| | `C6` | `BA ↔ DEV2` | Use Case/Wireframe khớp `ERD`, màn hình nghiệp vụ (`F1`–`F4`, `F7`–`F9`), HDSD |
| | `C7` | `BA ↔ QA` | Truy xuất RTM (`F1`–`F9` → Test Cases), khảo sát Pilot Test, đồng thuận `GĐ-04` |
| | `C8` | `DEV1 ↔ DEV2` | Code review chéo, contract API + `FingerprintProvider`, `Pair Work` xử lý SDK |
| | `C9` | `DEV1 ↔ QA` | Bản build test `F5`/`F6`, tách môi trường Simulator vs thiết bị thật, tái hiện lỗi |
| | `C10` | `DEV2 ↔ QA` | Bản build test `F1`–`F4`, `F7`–`F9`, kiểm chứng đối khớp CSDL & Regression |
| **GVHD (5)** | `C11` | `PM ↔ GVHD` | **Kênh chính thức:** báo cáo mốc giai đoạn, trình duyệt `CR` Mức 3, PR nộp bài |
| | `C12`–`C15` | `BA / DEV1 / DEV2 / QA ↔ GVHD` | Trao đổi **khi cần** trong buổi hướng dẫn/bảo vệ đồ án hoặc phản hồi trực tiếp trên GitHub Issues/PR |

### 4.3. Ma trận kế hoạch truyền thông (Communication Matrix)

| Loại thông tin / Hoạt động | Người gửi | Người nhận | Kênh / Công cụ | Tần suất | Định dạng / Minh chứng | SLA phản hồi |
| :--- | :---: | :--- | :--- | :---: | :--- | :-: |
| **Họp rà soát tiến độ tuần (Weekly Sync)** | `PM` *(chủ trì)* | 5/5 thành viên | Google Meet / Zalo Call *(ghi lại)* | `01 lần/tuần` *(hoặc đột xuất cuối giai đoạn)* | Biên bản họp Markdown (`BBH-xx`), cập nhật Board `#18` | Có mặt / xác nhận trước `12 giờ` |
| **Trao đổi tác nghiệp nhanh & Blocker** | Mọi thành viên | Cả nhóm | Nhóm chat Zalo `nhom4-66httt1` | Hằng ngày *(khi phát sinh)* | Tin nhắn ngắn kèm `@tag` và `#id` Issue | **`≤ 4 giờ`** *(giờ học/làm việc)*; **`≤ 1 giờ`** nếu khẩn |
| **Theo dõi công việc, review & `quality-gate`** | Người thực hiện (`R`) | Người review (`A` / `QA`) | GitHub Project `#18`, Issues & PR (`nhh110906/project-qldacnttt`) | Liên tục khi đổi trạng thái | Issue comment, commit có `Refs #id`/`Closes #id`, nhãn `quality-gate` | **`≤ 24 giờ`** |
| **Yêu cầu thay đổi phạm vi (`CR-XXX`)** | Người đề xuất | `CCB` (5 TV) + `GVHD` *(Mức 3)* | GitHub Issue (`type:change-request`) + Họp CCB | Khi phát sinh | Phiếu `CR` + Phụ lục QA Impact + Change Log (`04_raci...`) | Mức 1: `≤ 24h` · Mức 2: `≤ 48h` · Mức 3: `≤ 3–5 ngày` |
| **Cảnh báo rủi ro cao (`risk:high`) / Sự cố Git** | Người phát hiện | `PM` + cả nhóm | Zalo (khẩn) + GitHub Issue nhãn `risk:high` | Ngay khi phát hiện | Mô tả tác động, commit SHA/ảnh lỗi, phương án khắc phục | **`≤ 2 giờ`** *(khẩn)* |
| **Báo cáo tiến độ & nộp bài học phần** | `PM` *(đại diện)* | GVHD Đỗ Oanh Cường | GitHub PR về `oanhcuongdo/project-qldacnttt` + email/buổi học | Theo mốc Task / cuối kỳ | Tài liệu Markdown, `board_final.png`, `roadmap_final.png`, Slide PDF | Trước hạn nộp **≥ `24 giờ`** |
| **Thu thập mẫu sinh trắc học & Pilot Test** | `BA` + `QA` | `~20 SV` tình nguyện / GV mẫu | Gặp trực tiếp tại lớp + phiếu giấy/biểu mẫu nội bộ | `01 đợt` thu mẫu + `01 buổi` Pilot | Phiếu đồng thuận (`DC-03`), biên bản Pilot Test (`1.4.5`) | Trong buổi thực hiện |

### 4.4. Quy tắc truyền thông, luồng leo thang (Escalation) & bảo mật thông tin
- **Luồng leo thang 04 cấp khi vướng mắc:**
  1. **Cấp 1 (`DEV`/`BA`/`QA` tự xử lý, `≤ 24 giờ`):** Gỡ lỗi kỹ thuật, làm rõ câu chữ tài liệu qua `C5`–`C10` và bình luận trực tiếp trên Issue.
  2. **Cấp 2 (`PM` điều phối, `≤ 48 giờ`):** Quá `24 giờ` chưa giải quyết hoặc ảnh hưởng đường găng/tải thành viên → báo `PM` kích hoạt cặp dự phòng (`DEV1 ↔ DEV2`, `PM ↔ BA`, `QA ↔ BA`) hoặc họp nhanh.
  3. **Cấp 3 (`CCB` 5 thành viên biểu quyết):** Vấn đề đụng `Scope Baseline`, `CR Mức 2`, hoặc sự cố ảnh hưởng `BAC` / tiến độ `84 ngày`.
  4. **Cấp 4 (`GVHD` Đỗ Oanh Cường):** Thay đổi `Mức 3` (Out-of-Scope, hạ chuẩn `MT1`/`MT2`, thiếu thiết bị vân tay thật đến Tuần 9–10, hoặc nguy cơ trễ hạn bảo vệ).
- **Quy tắc bảo mật truyền thông:** **Tuyệt đối không gửi** mật khẩu, token GitHub, tệp `.env`, ảnh khuôn mặt thô hoặc mẫu vân tay thật của sinh viên qua nhóm chat mở, Drive công khai hay kho GitHub.
- **Nguyên tắc "Một nguồn sự thật" (Single Source of Truth):** Chat Zalo chỉ dùng trao đổi nhanh; mọi quyết định chốt cuối cùng về **phạm vi, số liệu, phân công, CR, trạng thái `Done`** **bắt buộc ghi lại trên GitHub Issues / Project `#18` / tài liệu Markdown** trong nhánh `nhom4-66httt1`.

---

## PHẦN 5. HAI BIÊN BẢN HỌP THỰC TẾ CỦA NHÓM

> **Tính xác thực hồ sơ:** Hai biên bản dưới đây được lập dựa trên đúng **02 phiên làm việc trọng điểm thực tế** ghi nhận qua lịch sử Git nhánh `nhom4-66httt1` ngày **`21/12/2026`** và **`28/12/2026`** (cùng các commit SHA và Issue tương ứng). *(Nếu cần bổ sung giờ bắt đầu/kết thúc chính xác hoặc ảnh chụp màn hình cuộc họp online khi thuyết trình, nhóm đính kèm thêm vào thư mục minh chứng.)*

---

### BIÊN BẢN HỌP SỐ 01 (`BBH-01`)

- **Tên cuộc họp:** Họp chốt đề xuất Scope Baseline `v1.3` (`400.00 h`) & rà soát đầu vào Task 04 (PDM / CPM / Gantt)
- **Ngày họp:** `21/12/2026` *(cuối giai đoạn đồng bộ Task 01–03 & khởi chạy Task 04)*
- **Hình thức / Địa điểm:** Họp trực tuyến nhóm `nhom4-66httt1` *(Zalo Call / Google Meet + làm việc trực tiếp trên GitHub Project `#18`)*
- **Chủ tọa:** Nguyễn Huy Hoàng (`PM`, MSV `2451160780`)
- **Thư ký ghi biên bản:** Nguyễn Thùy Dương (`QA`, MSV `2451160764`)
- **Thành phần tham dự (`5/5` — `100%`):**

| STT | Họ và tên | MSV | Vai trò | Tham dự |
| :-: | :--- | :-: | :-: | :-: |
| 1 | Nguyễn Huy Hoàng | `2451160780` | `PM` *(Chủ tọa)* | Có mặt |
| 2 | Nguyễn Thị Ngọc Khánh | `2451160797` | `BA` | Có mặt |
| 3 | Nguyễn Đăng Quyền | `2451160818` | `DEV1` | Có mặt |
| 4 | Nguyễn Duy Kiên | `2451160799` | `DEV2` | Có mặt |
| 5 | Nguyễn Thùy Dương | `2451160764` | `QA` *(Thư ký)* | Có mặt |

#### 1. Nội dung thảo luận chính
1. **Rà soát và chốt đề xuất Scope Baseline `v1.3` (`Task 01`):** Đối chiếu `02_tuyen_bo_pham_vi.md` (`37b3399`, `da9add5`) và `03_wbs_phan_ra_cong_viec.md` (`63fba59`): thống nhất `09` phân hệ `F1`–`F9`, `28` gói WBS Cấp 3 (`1.1.1`–`1.5.4`), stack kỹ thuật **Python/FastAPI + React + PostgreSQL** (`GĐ-01`, `GĐ-06`) và lớp dự phòng **`FingerprintProvider` Simulator** (`GĐ-02`).
2. **Kiểm tra tổng hợp nỗ lực PERT (`Task 03`):** Rà soát lỗi định dạng tiếng Việt và khóa tổng **`E = 400.00 h`** trên bảng ước lượng PERT (`61875b5`, `da89cfd`), đồng thời ghi nhận việc cập nhật lịch sử phiên bản `03_phan_cong_va_can_bang_tai.md` (`f5a5a55`).
3. **Triển khai `Task 04` (PDM, Duration, CPM, Gantt):** Thảo luận kết quả quy đổi `Effort → Duration` có xét tuần thi Tuần 6 & Tuần 12 (`94e95df`, `9cbfae8`), dựng mạng công việc và đường găng CPM (`08e91a4`), và sơ đồ Gantt baseline (`443e415`, `b49b16d`).
4. **Phát hiện vấn đề kỹ thuật nghiêm trọng cần xử lý:**
   - Kết quả CPM trước nén kéo dài **`D_CP = 256 ngày lịch`** (`Z = -16.62`), vượt xa khung mục tiêu **`84 ngày`** (`07/12/2026` – `28/02/2027`).
   - *(Cập nhật `01/01/2027`: số trên là tại thời điểm họp. Baseline hiện hành kết thúc `21/02/2027`.)*
   - Phát hiện `02` commit Task 04 (`443e415`, `b49b16d`) bị gắn nhầm nhãn `[task03]` trong commit message.

#### 2. Quyết định đã thống nhất
- **QĐ-01:** Khóa nội bộ **Scope Baseline đề xuất `v1.3`** (`28` gói WBS, `400.00 h`, giữ `MT1 ≥ 90%`, `MT2 ≥ 95%` kèm giới hạn Simulator); mọi đề xuất ngoài phạm vi (như `#31 [CR-01]`) tiếp tục bị chặn.
- **QĐ-02:** Không chỉnh sửa lại lịch sử Git đối với các commit gắn nhầm tag `[task03]`, nhưng yêu cầu kiểm tra kỹ message commit và đúng thư mục trước khi push.
- **QĐ-03:** `QA` lập Checklist tự kiểm tra 20 tiêu chí Task 04 (`S01`–`S20`) trung thực, ghi rõ trạng thái `256 ngày` chưa đạt `84 ngày` để nhóm nén tiến độ ở bước kế tiếp.

#### 3. Bảng phân công hành động (Action Items)

| STT | Đầu việc cần thực hiện | Người phụ trách | Hạn hoàn thành | Trạng thái theo dõi |
| :-: | :--- | :-: | :-: | :-: |
| 1 | Lập `04_checklist_kiem_tra_lich_bieu.md` (`S01`–`S20`) phản ánh trung thực kết quả `256 ngày` | `QA` *(Dương)* | `22/12/2026` | **Đã xong** (`a3cb723`) |
| 2 | Bổ sung ảnh minh chứng Roadmap trên GitHub Project `#18` | `DEV1` *(Quyền)* | `22/12/2026` | **Đã xong** (`5c03a74`) |
| 3 | Đồng bộ số liệu `400.00 h` và gắn nhãn `critical-path` (`18` Issues tại mốc `26/12/2026`) lên GitHub Project `#18` | `DEV2` *(Kiên)* | `26/12/2026` | **Đã xong** (`553669b`) |
| 4 | Theo dõi quỹ giờ đã xác nhận và lập phương án nén tiến độ CPM về `≤ 84 ngày` nếu phát sinh trễ | `PM` *(Hoàng)* + `DEV1` *(Quyền)* | Chuyển sang `[FINAL-03]` | **Đang theo dõi** |

---

### BIÊN BẢN HỌP SỐ 02 (`BBH-02`)

- **Tên cuộc họp:** Họp xử lý sự cố ghi đè kho Git (`3d2651d`), khóa đồng bộ Baseline Task 01–04 & phân công Đồ án Cuối kỳ `CSE392` (`FINAL-01`–`FINAL-06`)
- **Ngày họp:** `28/12/2026` *(ngày mở đầu giai đoạn Đồ án Cuối kỳ theo `01_tong_hop_du_an_va_baseline.md`)*
- **Hình thức / Địa điểm:** Họp trực tuyến khẩn của nhóm `nhom4-66httt1` *(Zalo Call / Google Meet + theo dõi trực tiếp lịch sử Git & GitHub Project `#18`)*
- **Chủ tọa:** Nguyễn Huy Hoàng (`PM`, MSV `2451160780`)
- **Thư ký ghi biên bản:** Nguyễn Thùy Dương (`QA`, MSV `2451160764`)
- **Thành phần tham dự (`5/5` — `100%`):**

| STT | Họ và tên | MSV | Vai trò | Tham dự |
| :-: | :--- | :-: | :-: | :-: |
| 1 | Nguyễn Huy Hoàng | `2451160780` | `PM` *(Chủ tọa)* | Có mặt |
| 2 | Nguyễn Thị Ngọc Khánh | `2451160797` | `BA` | Có mặt |
| 3 | Nguyễn Đăng Quyền | `2451160818` | `DEV1` | Có mặt |
| 4 | Nguyễn Duy Kiên | `2451160799` | `DEV2` | Có mặt |
| 5 | Nguyễn Thùy Dương | `2451160764` | `QA` *(Thư ký)* | Có mặt |

#### 1. Nội dung thảo luận chính
1. **Xử lý sự cố mất tệp gốc nhóm tại commit `3d2651d`:**
   - Trong đợt đẩy cập nhật ngày `28/12/2026` (`06f8ce2`, `3d2651d`, `9a660b4`), commit `3d2651d` vô tình **xóa `.gitignore`, `README.md`, `danhsachnhom.md`** trong thư mục nhóm và **ghi đè ngược `02_bang_uoc_luong_pert_wbs.md`** làm sai lệch dữ liệu chuẩn `400.00 h`.
   - Nhóm rà soát ngay các commit phục hồi: `0e14175` (khôi phục 03 tệp gốc nhóm & cập nhật Task 04), `252d9c0` (cập nhật ảnh `roadmap_baseline.png`) và `c2fea2b` (khôi phục `02_bang_uoc_luong_pert_wbs.md` chuẩn `400.00 h`, đồng bộ tệp `05` Cost Baseline nội bộ `C = 23.429.350 VNĐ` + dự phòng `15%`, cập nhật Task 04 checklist lên `v1.2 – 15/20`).
2. **Chốt trạng thái Task 01–04 trước khi bước sang Đồ án Cuối kỳ:**
   - Cập nhật `04_raci_va_kiem_soat_pham_vi.md` `v1.2` (`218a966`) bổ sung Change Log (`CR-01`, `CR-000`).
   - Cập nhật `04_checklist_kiem_tra_uoc_luong.md` lên checklist cuối: đạt **`15/15`** sau khi xác nhận giờ rảnh, lịch thi, Skill Matrix và cấu hình laptop của 05 thành viên.
   - Task 04 đạt **`15/20`** (giữ `[ ]` `S16`–`S20` chờ tính lại CPM sau nén về `≤ 84 ngày`).
3. **Lập kế hoạch và chia việc Đồ án Cuối kỳ `CSE392` (`M_FINAL`):**
   - Thống nhất thiết lập **Milestone `M_FINAL - Đồ án Cuối kỳ CSE392`** (Due Date trước buổi bảo vệ `24 giờ`), **03 nhãn mới**: `final-project` (`#1D76DB`), `risk:high` (`#B60205`), `quality-gate` (`#0E8A16`), và **06 Issues `[FINAL-01]`–`[FINAL-06]`** + tối thiểu **03 Issues `risk:high`** (`#38`, `#39`, `#40`).
   - Thống nhất **đơn giá dự toán `BAC` ở Tệp `02`** theo mặt bằng Junior/Fresher IT Việt Nam (`160.000–250.000 VNĐ/h`) + dự phòng `10%` (tách biệt rõ với đơn giá học thuật Task 03 tệp `05`), làm căn cứ xây dựng **giá gói thầu** ở Tệp `04`.

#### 2. Quyết định đã thống nhất
- **QĐ-01 (Quy trình Git bắt buộc):** Trước mỗi lần chỉnh sửa và push, 100% thành viên phải chạy `git pull --rebase origin nhom4-66httt1`, kiểm tra `git status` và **chỉ `git add nhom4-66httt1/`**.
- **QĐ-02 (Đóng góp thực chất `[final]`):** Mỗi thành viên chịu trách nhiệm hoàn chỉnh ít nhất **01 phần việc nội dung thực chất** kèm commit `[final]` từ tài khoản GitHub cá nhân có `Refs #id` hoặc `Closes #id` (không commit sửa hình thức 1–2 dòng chữ ký).
- **QĐ-03 (Chính sách kiểm soát chất lượng cuối kỳ):** Áp dụng bộ DoD-1 → DoD-4 và Review Log của Tệp `03` (`[FINAL-04]`) làm cổng `quality-gate` trước khi khóa kho nộp bài và chụp mới `board_final.png`, `roadmap_final.png`.

#### 3. Bảng phân công Đồ án Cuối kỳ (Action Items)

| STT | Thành viên | Vai trò | Issue | Phần việc bàn giao chính (commit `[final]`) | Trạng thái tại `30/12/2026` |
| :-: | :--- | :-: | :-: | :--- | :--- |
| 1 | Nguyễn Huy Hoàng | `PM` | `FINAL-01`, `FINAL-06` | `01_tong_hop_du_an_va_baseline.md` (Charter, 3 Baseline, nhật ký sửa lỗi); tổng hợp tệp `05`, slide PDF, ảnh `board_final.png` & `roadmap_final.png` | **đã commit** |
| 2 | Nguyễn Duy Kiên | `DEV2` | `FINAL-02` | `02_chi_phi_evm_va_rui_ro.md` Phần 1 & 2 (`BAC 91.280.200 VNĐ`, phân bổ `PV`, 6 chỉ số EVM mốc `50%`) | **Đã commit** |
| 3 | Nguyễn Đăng Quyền | `DEV1` | `FINAL-03` | `02_chi_phi_evm_va_rui_ro.md` Phần 3 (Risk Register `8–10` rủi ro), 3 Issues `risk:high` (`#38`–`#40`), sửa lỗi kỹ thuật Task 03/04 | **Đã commit** |
| 4 | Nguyễn Thùy Dương | `QA` | `FINAL-04` | `03_chat_luong_va_truyen_thong.md` (ISO/IEC 25010, DoD, Review Log, kênh `K = n(n-1)/2`, 2 biên bản họp thật) | **Đã commit** |
| 5 | Nguyễn Thị Ngọc Khánh | `BA` | `FINAL-05` | `04_ho_so_goi_thau_rut_gon.md` (HSMT rút gọn & chấm thầu 3 nhà thầu `NT-A/B/C`) | **Đã commit** |

---

## PHẦN 6. XÁC NHẬN RÀ SOÁT VÀ NHẬT KÝ PHIÊN BẢN

### 6.1. Nhật ký phiên bản tài liệu

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | `30/12/2026` | Nguyễn Thùy Dương (`QA` – MSV `2451160764`) | Khởi tạo hoàn chỉnh tệp `03_chat_luong_va_truyen_thong.md` cho `[FINAL-04]`: áp dụng ISO/IEC 25010 (8 đặc tính gắn `MT1`–`MT5`, `F1`–`F9`), bộ DoD-1 → DoD-4 & cổng `quality-gate`, Review Log 13 mục thực tế từ lịch sử Git, kế hoạch truyền thông $K = n(n-1)/2$ và 02 biên bản họp thực tế (`21/12/2026`, `28/12/2026`). | **Hoàn thiện bản thảo — chờ review chéo `PM`/`DEV`/`BA`** |

### 6.2. Bảng xác nhận rà soát nội bộ nhóm `nhom4-66httt1`

| STT | Họ và tên | MSV | Vai trò | Trạng thái rà soát | Ngày xác nhận | Nội dung rà soát chính |
| :-: | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Thùy Dương | `2451160764` | `QA` | **Đã hoàn thiện bản thảo** | `30/12/2026` | Người phụ trách chính tệp `03` (`[FINAL-04]`) |
| 2 | Nguyễn Huy Hoàng | `2451160780` | `PM` | **Đã hoàn thiện bản thảo** | `30/12/2026` | Đối chiếu 02 biên bản họp, ma trận truyền thông & `quality-gate` khi tổng hợp `FINAL-06` |
| 3 | Nguyễn Duy Kiên | `2451160799` | `DEV2` | **Đã hoàn thiện bản thảo** | `30/12/2026` | Đối chiếu Review Log (`REV-08`, `REV-09`, `REV-10`, `REV-11`) và số liệu `BAC` |
| 4 | Nguyễn Đăng Quyền | `2451160818` | `DEV1` | **Đã hoàn thiện bản thảo** | `30/12/2026`| Đối chiếu điều kiện DoD-2, tách `Simulator` vs thiết bị thật & liên kết `[FINAL-03]` |
| 5 | Nguyễn Thị Ngọc Khánh | `2451160797` | `BA` | **Đã hoàn thiện bản thảo** | `30/12/2026` | Đối chiếu sự cố `3d2651d` (`REV-09`), quy ước commit & kênh phối hợp Pilot Test |