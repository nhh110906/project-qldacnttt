# 02. BẢNG ƯỚC LƯỢNG PERT CHO 100% GÓI WBS CẤP 3

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 03 – Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
- **Người phụ trách tệp:** Nguyễn Đăng Quyền (Thành viên, DEV1) – MSV `2451160818`
- **Tài liệu đầu vào & tham chiếu:**
  - `nhom4-66httt1/danhsachnhom.md` (05 thành viên, vai trò và tỷ lệ đóng góp 20%/người)
  - `01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md` (bối cảnh, 05 mục tiêu SMART `MT1`–`MT5`, lộ trình 12 tuần, 04 rủi ro ban đầu)
  - `01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (09 phân hệ `F1`–`F9`, Out-of-Scope, 07 nhóm deliverables, giả định `GĐ-01`–`GĐ-07`, tiêu chí nghiệm thu)
  - `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` (28 gói công việc `1.1.1`–`1.5.4`, Từ điển WBS)
  - `01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI và quy trình CR)
  - `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (RBS, Skill Matrix, quỹ giờ khả dụng `130.95 h`, `Focus Factor 0.75`, `RBS-4.3` – quỹ dự phòng rủi ro `10%–20%`)
- **Phiên bản tài liệu:** `v1.0 – Dự thảo (Draft)`
- **Ngày lập:** 11/12/2026

> **Nguyên tắc trung thực số liệu:** Toàn bộ 28 gói WBS Cấp 3 đều được ước lượng ba điểm `O`, `M`, `P` dựa trên khối lượng deliverables thực tế trong Từ điển WBS, năng lực trong Skill Matrix và ràng buộc quỹ giờ tại tệp `01`. Tài liệu **không bịa số liệu thực tế**, không dùng số liệu của dự án khác; các giả định và mức độ bất định được ghi rõ để nhóm rà soát và cập nhật sau khi chốt công nghệ, thiết bị và dữ liệu mẫu.

---

## MỤC LỤC

1. [Mục đích, phạm vi và nguyên tắc ước lượng](#1-mục-đích-phạm-vi-và-nguyên-tắc-ước-lượng)
   - [1.1. Mục đích](#11-mục-đích)
   - [1.2. Phạm vi và quy tắc 100%](#12-phạm-vi-và-quy-tắc-100)
   - [1.3. Đơn vị đo và quy ước làm tròn](#13-đơn-vị-đo-và-quy-ước-làm-tròn)
   - [1.4. Công thức PERT và ý nghĩa thống kê](#14-công-thức-pert-và-ý-nghĩa-thống-kê)
   - [1.5. Quy trình ước lượng 06 bước](#15-quy-trình-ước-lượng-06-bước)
   - [1.6. Phân biệt Baseline – Hidden Work – Contingency Reserve](#16-phân-biệt-baseline--hidden-work--contingency-reserve)
   - [1.7. Giả định và ràng buộc của ước lượng](#17-giả-định-và-ràng-buộc-của-ước-lượng)
2. [Issue Register và bảng ước lượng PERT 28 gói WBS](#2-issue-register-và-bảng-ước-lượng-pert-28-gói-wbs)
   - [2.1. Quy ước mã Issue](#21-quy-ước-mã-issue)
   - [2.2. Issue Register 28 gói](#22-issue-register-28-gói)
   - [2.3. Bảng PERT chi tiết 28 gói](#23-bảng-pert-chi-tiết-28-gói)
   - [2.4. Basis of Estimates 28 gói](#24-basis-of-estimates-28-gói)
   - [2.5. Kiểm tra ràng buộc O ≤ M ≤ P và độ phủ 100%](#25-kiểm-tra-ràng-buộc-o--m--p-và-độ-phủ-100)
3. [Cộng dồn từ dưới lên: WP → Milestone → Dự án](#3-cộng-dồn-từ-dưới-lên-wp--milestone--dự-án)
   - [3.1. Cộng dồn theo Milestone](#31-cộng-dồn-theo-milestone)
   - [3.2. Cộng dồn toàn dự án](#32-cộng-dồn-toàn-dự-án)
   - [3.3. Sơ đồ cộng dồn](#33-sơ-đồ-cộng-dồn)
   - [3.4. Dòng dự phòng tách riêng](#34-dòng-dự-phòng-tách-riêng)
   - [3.5. Đối chiếu P50/P90 và quỹ giờ](#35-đối-chiếu-p50p90-và-quỹ-giờ)
4. [Ước lượng việc ẩn](#4-ước-lượng-việc-ẩn)
   - [4.1. Định nghĩa và nguyên tắc](#41-định-nghĩa-và-nguyên-tắc)
   - [4.2. Bảng 08 nhóm việc ẩn](#42-bảng-08-nhóm-việc-ẩn)
   - [4.3. Đối chiếu việc ẩn vào từng gói WBS](#43-đối-chiếu-việc-ẩn-vào-từng-gói-wbs)
   - [4.4. Cơ chế tránh cộng trùng](#44-cơ-chế-tránh-cộng-trùng)
5. [Kiểm tra chéo năng lực và độ bất định](#5-kiểm-tra-chéo-năng-lực-và-độ-bất-định)
   - [5.1. Kiểm tra theo giai đoạn](#51-kiểm-tra-theo-giai-đoạn)
   - [5.2. Kiểm tra theo vai trò](#52-kiểm-tra-theo-vai-trò)
   - [5.3. Phân tích độ bất định và top gói rủi ro](#53-phân-tích-độ-bất-định-và-top-gói-rủi-ro)
   - [5.4. Khuyến nghị điều chỉnh](#54-khuyến-nghị-điều-chỉnh)
6. [Kết luận và khuyến nghị](#6-kết-luận-và-khuyến-nghị)
7. [Phụ lục](#7-phụ-lục)
   - [7.1. Mẫu GitHub Issue](#71-mẫu-github-issue)
   - [7.2. Ví dụ tính PERT](#72-ví-dụ-tính-pert)
   - [7.3. Nhật ký phiên bản](#73-nhật-ký-phiên-bản)
   - [7.4. Xác nhận rà soát](#74-xác-nhận-rà-soát)
   - [7.5. Bảng đối chiếu yêu cầu nhiệm vụ](#75-bảng-đối-chiếu-yêu-cầu-nhiệm-vụ)

---

## 1. MỤC ĐÍCH, PHẠM VI VÀ NGUYÊN TẮC ƯỚC LƯỢNG

### 1.1. Mục đích

Tài liệu này cung cấp **ước lượng ba điểm PERT cho 100% gói công việc WBS Cấp 3** của dự án `01-nckh`, nhằm:

1. **Lượng hóa khối lượng công việc** của 28 gói `1.1.1`–`1.5.4` bằng đơn vị giờ công, phục vụ lập kế hoạch tiến độ Gantt, dự toán chi phí nhân công và cân bằng nguồn lực.
2. **Làm rõ độ bất định** của từng gói thông qua `E`, `σ` và `P90`, giúp `PM` nhận diện sớm gói rủi ro cao để bố trí dự phòng và cặp backup.
3. **Minh bạch hóa việc ẩn** (họp nhóm, làm sạch dữ liệu, tích hợp, kiểm thử, sửa lỗi, viết báo cáo, làm slide) để tránh đánh giá thấp nỗ lực thực tế.
4. **Tách bạch Baseline và dự phòng**, làm cơ sở kiểm soát chi phí và tiến độ ở các tệp `03_danh_gia_va_can_bang_nguon_luc.md`, `04_checklist_kiem_tra_uoc_luong.md` và `05_du_toan_chi_phi_va_ha_tang.md`.
5. **Bảo đảm truy xuất 1–1 giữa gói WBS và Issue**, phục vụ quản lý công việc trên GitHub Projects.

### 1.2. Phạm vi và quy tắc 100%

- **Cấp 1 (`1.0`):** Toàn bộ dự án *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*.
- **Cấp 2 (`1.1`–`1.5`):** 05 milestone/giai đoạn theo lộ trình 12 tuần.
- **Cấp 3 (`1.1.1`–`1.5.4`):** **28 gói công việc** – đây là đối tượng ước lượng của tài liệu này.

**Quy tắc 100% được kiểm chứng bằng các phép đối chiếu:**

| Hạng mục | Tổng số | Đã ước lượng | Tỷ lệ | Căn cứ |
| :--- | ---: | ---: | ---: | :--- |
| Gói công việc WBS Cấp 3 | 28 | 28 | 100% | `03_wbs_phan_ra_cong_viec.md` |
| Milestone Cấp 2 | 05 | 05 | 100% | `1.1`–`1.5` |
| Phân hệ chức năng | 09 | 09 | 100% | `F1`–`F9` ánh xạ qua 28 gói |
| Mục tiêu SMART | 05 | 05 | 100% | `MT1`–`MT5` |
| Nhóm sản phẩm bàn giao | 07 | 07 | 100% | Mục 6 tệp `02` |
| Issue tương ứng | 28 | 28 | 100% | Mỗi gói = 01 Issue |

> **Loại trừ Out-of-Scope:** Không ước lượng cho Mobile App, cổng sinh viên, CCTV toàn phòng, 3D Liveness, tích hợp LMS/SSO/cửa từ, SMS/Zalo OA hoặc triển khai Cloud dài hạn – đúng ranh giới tại Mục 5 tệp `02_tuyen_bo_pham_vi.md`.

### 1.3. Đơn vị đo và quy ước làm tròn

- **Đơn vị đo:** **giờ công (person-hours)** – thống nhất với `01_co_cau_va_nang_luc_nguon_luc.md` (tệp `05` kế thừa lại cùng đơn vị khi tính chi phí).
- **Bước nhập `O`, `M`, `P`:** `0.25 h` (15 phút) để phản ánh độ chi tiết thực tế của sinh viên làm bán thời gian.
- **Hiển thị:** `E` và `σ` làm tròn **02 chữ số thập phân**; `σ²` hiển thị **04 chữ số thập phân**; `P/O` hiển thị **02 chữ số thập phân**.
- **Tính toán:** các bảng cộng dồn tính trên **giá trị chưa làm tròn**, sau đó mới làm tròn để hiển thị. Vì vậy tổng các ô hiển thị có thể lệch `0.01 h` so với dòng tổng – đây là sai số làm tròn, không phải sai số số liệu.
- **Quy đổi tham khảo:** `1 ngày công = 8 h`; tuy nhiên do sinh viên làm bán thời gian, tài liệu chỉ dùng giờ công và không quy đổi cứng sang ngày công.

### 1.4. Công thức PERT và ý nghĩa thống kê

Với mỗi gói công việc `i`, nhóm xác định ba điểm:

- `O_i` – **Optimistic**: thời lượng/nỗ lực nếu mọi việc thuận lợi (đã có mẫu, thư viện chạy tốt, không phải sửa).
- `M_i` – **Most Likely**: thời lượng/nỗ lực khả năng xảy ra cao nhất theo kinh nghiệm và khối lượng thực tế.
- `P_i` – **Pessimistic**: thời lượng/nỗ lực nếu gặp sự cố (SDK lỗi, dữ liệu kém, phải làm lại, phụ thuộc bị trễ).

Các công thức áp dụng:

```text
E_i   = (O_i + 4 × M_i + P_i) / 6          (Expected effort – kỳ vọng)
σ_i   = (P_i − O_i) / 6                    (Standard deviation – độ lệch chuẩn)
σ²_i  = ((P_i − O_i) / 6)²                 (Variance – phương sai)
P90_i = E_i + 1.2816 × σ_i                 (Mức nỗ lực ở độ tin cậy 90%)
```

**Cộng dồn từ dưới lên:**

```text
E_milestone = Σ E_i
σ²_milestone = Σ σ²_i
σ_milestone = sqrt(Σ σ²_i)
P90_milestone = E_milestone + 1.2816 × σ_milestone
```

**Giả định:** các gói được xem là **độc lập tương đối** khi cộng phương sai. Nếu có phụ thuộc mạnh (ví dụ `1.3.7` phụ thuộc `1.3.3`–`1.3.6`), `σ` thực tế có thể cao hơn; dự phòng `15%` ở cấp dự án giúp bù phần này.

**Cách đọc kết quả:**

- `E` là con số dùng để lập Baseline (P50).
- `σ` càng lớn thì gói càng bất định; cần theo dõi sát hoặc bố trí backup.
- `P90` là mức nỗ lực mà xác suất hoàn thành không vượt quá là khoảng 90%; dùng để kiểm tra độ an toàn của dự phòng, không dùng để thay thế Baseline.

### 1.5. Quy trình ước lượng 06 bước

| Bước | Nội dung | Đầu ra |
| :-: | :--- | :--- |
| **1** | Xác định gói WBS, mã Issue, owner `A/R` từ `03_wbs...` và `04_raci...` | 28 dòng định danh |
| **2** | Xác định `O`, `M`, `P` dựa trên Từ điển WBS, khối lượng deliverables, Skill Matrix và kinh nghiệm tương tự | Ba điểm cho từng gói |
| **3** | Tính `E`, `σ`, `σ²`, `P/O` | Bảng định lượng |
| **4** | Viết **Basis of Estimates** giải thích vì sao ra số đó | Bảng 2.4 |
| **5** | Kiểm tra ràng buộc `O ≤ M ≤ P`, `O > 0`, `P/O` bất thường | Bảng 2.5 |
| **6** | Cộng dồn WP → Milestone → Dự án; so sánh với Available Hours; tách dự phòng | Mục 3 và Mục 5 |

### 1.6. Phân biệt Baseline – Hidden Work – Contingency Reserve

| Thành phần | Định nghĩa | Có nằm trong `112.33 h` Baseline? | Cách xử lý |
| :--- | :--- | :-: | :--- |
| **Baseline P50** | Tổng `E` của 28 gói WBS Cấp 3 | **Có** | Dùng làm đường cơ sở tiến độ/chi phí |
| **Hidden Work** | Công việc cần thiết nhưng không phải gói WBS độc lập (họp, làm sạch dữ liệu, tích hợp, test, sửa lỗi, báo cáo, slide) | **Có** – đã nhúng vào `O/M/P` của các gói liên quan | Bảng 4.2 là bảng phân rã/đối chiếu, **không cộng thêm** |
| **Contingency Reserve** | Quỹ dự phòng cho rủi ro đã biết và bất định thống kê | **Không** – tách riêng | Cộng `15%` ở cấp dự án (Mục 3.4) |
| **Management Reserve** | Quỹ dự phòng cho thay đổi phạm vi chưa biết | **Không** | Không đưa vào Baseline; nếu dùng phải có CR |

> **Nguyên tắc bất di bất dịch:** Không cộng Hidden Work hai lần; không cộng Contingency vào từng gói; không dùng Management Reserve để che các tính năng Out-of-Scope/Gold Plating.

### 1.7. Giả định và ràng buộc của ước lượng

1. **Phạm vi ổn định:** Ước lượng dựa trên WBS `v1.1` và 28 gói `1.1.1`–`1.5.4`. Nếu phạm vi thay đổi, phải lập `CR` và tái ước lượng – không tự ý điều chỉnh số liệu.
2. **Năng lực nhân sự:** Điểm kỹ năng `K1`–`K10` lấy từ `01_co_cau_va_nang_luc_nguon_luc.md`. Skill gap `K4` (tích hợp SDK vân tay) làm tăng bất định cho `1.2.3`, `1.3.4`, `1.3.7`.
3. **Thiết bị và SDK:** Giả định `GĐ-02` – có đầu đọc vân tay hoặc Simulator dự phòng trong Giai đoạn 3. Nếu thiết bị giao trễ, dùng Simulator và ghi rõ trong biên bản.
4. **Dữ liệu mẫu:** Giả định `GĐ-04` – thu thập được 20–30 tình nguyện viên có đồng thuận; dữ liệu lưu nội bộ, không đưa lên GitHub.
5. **Quỹ giờ:** Available Hours `130.95 h` đã áp dụng `Focus Factor 0.75` theo tệp `01`. Đây là trần thận trọng; nếu tách riêng thời gian họp khỏi Focus Factor, quỹ giờ gộp tham chiếu là `130.95 / 0.75 = 174.60 h`.
6. **Không tăng ca:** Baseline giả định 05 thành viên làm trong quỹ giờ đã khai báo, không có tuần tăng ca đột biến.
7. **Độc lập tương đối:** Dùng để cộng phương sai; các phụ thuộc mạnh được bù bằng dự phòng và theo dõi thực tế.
8. **Việc ẩn:** Đã nhúng allowance `15%–25%` vào `M` của các gói; bảng 4.2 giải thích cấu phần, không phải khoản cộng thêm.
9. **Dự phòng:** `15%` theo `RBS-4.3` (dải `10%–20%`) trong `01_co_cau_va_nang_luc_nguon_luc.md`; không bao gồm Management Reserve.
10. **Không Gold Plating:** Các tính năng *Đề xuất* (Audit Log, nhập CSV, cảnh báo nâng cao) chỉ được ước lượng ở mức tối thiểu trong phạm vi; nếu mở rộng phải có CR.

---

## 2. ISSUE REGISTER VÀ BẢNG ƯỚC LƯỢNG PERT 28 GÓI WBS

### 2.1. Quy ước mã Issue

- **Mã ổn định:** `ISSUE-WP-<mã WBS>`, ví dụ `ISSUE-WP-1.3.3`.
- **Tiêu đề GitHub Issue:** `[WP-<mã WBS>] <tên gói công việc>`.
- **Labels:** `work-package`, `phase:<1..5>`, `owner:<PM/BA/DEV1/DEV2/QA>`, `estimate:pert`.
- **Trạng thái:** `Backlog` → `In Progress` → `Review` → `Done`; nếu bị chặn thì `Blocked`.
- **Cột `GitHub Issue #`:** tạm để `#TBD`; sau khi tạo Issue thật trên GitHub, cập nhật số thực tế vào cột này. Mã `ISSUE-WP-...` vẫn giữ nguyên để tham chiếu trong tài liệu.
- **Quy tắc 1–1:** Mỗi gói WBS Cấp 3 có đúng **01 Issue**; không có Issue nào bao phủ 02 gói và không có gói nào thiếu Issue.

### 2.2. Issue Register 28 gói

| Mã Issue | WBS | Tiêu đề Issue | Milestone | Owner | Labels | GitHub # | Trạng thái |
|---|---|---|---|---|---|---|---|
| ISSUE-WP-1.1.1 | 1.1.1 | [WP-1.1.1] Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh | 1.1 | PM | work-package, phase:1, owner:PM | #TBD | Backlog |
| ISSUE-WP-1.1.2 | 1.1.2 | [WP-1.1.2] Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | 1.1 | PM | work-package, phase:1, owner:PM | #TBD | Backlog |
| ISSUE-WP-1.1.3 | 1.1.3 | [WP-1.1.3] Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | 1.1 | BA | work-package, phase:1, owner:BA | #TBD | Backlog |
| ISSUE-WP-1.1.4 | 1.1.4 | [WP-1.1.4] Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | 1.1 | DEV1 | work-package, phase:1, owner:DEV1 | #TBD | Backlog |
| ISSUE-WP-1.1.5 | 1.1.5 | [WP-1.1.5] Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | 1.1 | DEV2 | work-package, phase:1, owner:DEV2 | #TBD | Backlog |
| ISSUE-WP-1.1.6 | 1.1.6 | [WP-1.1.6] Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | 1.1 | PM | work-package, phase:1, owner:PM | #TBD | Backlog |
| ISSUE-WP-1.2.1 | 1.2.1 | [WP-1.2.1] Khảo sát quy trình điểm danh thực tế & xác nhận giả định GĐ-01–GĐ-07 | 1.2 | BA | work-package, phase:2, owner:BA | #TBD | Backlog |
| ISSUE-WP-1.2.2 | 1.2.2 | [WP-1.2.2] Soạn thảo SRS, Use Case & luồng nghiệp vụ F1–F9 | 1.2 | BA | work-package, phase:2, owner:BA | #TBD | Backlog |
| ISSUE-WP-1.2.3 | 1.2.3 | [WP-1.2.3] Đánh giá & chốt công nghệ (AI/CV, Backend, Frontend, CSDL) và thiết bị/SDK vân tay | 1.2 | DEV1 | work-package, phase:2, owner:DEV1 | #TBD | Backlog |
| ISSUE-WP-1.2.4 | 1.2.4 | [WP-1.2.4] Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | 1.2 | DEV1 | work-package, phase:2, owner:DEV1 | #TBD | Backlog |
| ISSUE-WP-1.2.5 | 1.2.5 | [WP-1.2.5] Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | 1.2 | DEV2 | work-package, phase:2, owner:DEV2 | #TBD | Backlog |
| ISSUE-WP-1.2.6 | 1.2.6 | [WP-1.2.6] Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | 1.2 | BA | work-package, phase:2, owner:BA | #TBD | Backlog |
| ISSUE-WP-1.3.1 | 1.3.1 | [WP-1.3.1] Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | 1.3 | BA/QA | work-package, phase:3, owner:BA/QA | #TBD | Backlog |
| ISSUE-WP-1.3.2 | 1.3.2 | [WP-1.3.2] Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | 1.3 | DEV2 | work-package, phase:3, owner:DEV2 | #TBD | Backlog |
| ISSUE-WP-1.3.3 | 1.3.3 | [WP-1.3.3] Phát triển Module nhận diện khuôn mặt (F5: đăng ký mẫu, trích xuất đặc trưng, check-in) | 1.3 | DEV1 | work-package, phase:3, owner:DEV1 | #TBD | Backlog |
| ISSUE-WP-1.3.4 | 1.3.4 | [WP-1.3.4] Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (F6: tích hợp SDK) | 1.3 | DEV1 | work-package, phase:3, owner:DEV1 | #TBD | Backlog |
| ISSUE-WP-1.3.5 | 1.3.5 | [WP-1.3.5] Phát triển Backend/API nghiệp vụ (F1–F4, F7–F9: sinh viên, lớp, RBAC, buổi học, báo cáo) | 1.3 | DEV2 | work-package, phase:3, owner:DEV2 | #TBD | Backlog |
| ISSUE-WP-1.3.6 | 1.3.6 | [WP-1.3.6] Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (F1–F9) | 1.3 | DEV2 | work-package, phase:3, owner:DEV2 | #TBD | Backlog |
| ISSUE-WP-1.3.7 | 1.3.7 | [WP-1.3.7] Tích hợp toàn hệ thống (Camera + Vân tay + Backend + Frontend + CSDL), Code Review & tối ưu | 1.3 | DEV1/DEV2 | work-package, phase:3, owner:DEV1/DEV2 | #TBD | Backlog |
| ISSUE-WP-1.4.1 | 1.4.1 | [WP-1.4.1] Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | 1.4 | QA | work-package, phase:4, owner:QA | #TBD | Backlog |
| ISSUE-WP-1.4.2 | 1.4.2 | [WP-1.4.2] Kiểm thử chức năng các phân hệ nghiệp vụ (F1–F4, F7–F9) & phân quyền RBAC | 1.4 | QA | work-package, phase:4, owner:QA | #TBD | Backlog |
| ISSUE-WP-1.4.3 | 1.4.3 | [WP-1.4.3] Kiểm thử đo độ chính xác khuôn mặt (F5, MT1 ≥ 90%) & tỷ lệ xác thực vân tay (F6, MT2 ≥ 95%) | 1.4 | QA | work-package, phase:4, owner:QA | #TBD | Backlog |
| ISSUE-WP-1.4.4 | 1.4.4 | [WP-1.4.4] Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | 1.4 | DEV1/DEV2/QA | work-package, phase:4, owner:DEV1/DEV2/QA | #TBD | Backlog |
| ISSUE-WP-1.4.5 | 1.4.5 | [WP-1.4.5] Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | 1.4 | PM/BA/DEV/QA | work-package, phase:4, owner:PM/BA/DEV/QA | #TBD | Backlog |
| ISSUE-WP-1.5.1 | 1.5.1 | [WP-1.5.1] Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | 1.5 | BA | work-package, phase:5, owner:BA | #TBD | Backlog |
| ISSUE-WP-1.5.2 | 1.5.2 | [WP-1.5.2] Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | 1.5 | PM/BA/DEV/QA | work-package, phase:5, owner:PM/BA/DEV/QA | #TBD | Backlog |
| ISSUE-WP-1.5.3 | 1.5.3 | [WP-1.5.3] Kiểm tra quy chuẩn kho GitHub (.gitignore, bảo mật dữ liệu) & mở Pull Request nộp bài | 1.5 | PM | work-package, phase:5, owner:PM | #TBD | Backlog |
| ISSUE-WP-1.5.4 | 1.5.4 | [WP-1.5.4] Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | 1.5 | PM/BA/DEV/QA | work-package, phase:5, owner:PM/BA/DEV/QA | #TBD | Backlog |

### 2.3. Bảng PERT chi tiết 28 gói

> **Cách đọc:** `O`, `M`, `P`, `E`, `σ` tính bằng giờ công; `σ²` dùng để cộng dồn phương sai; `P/O` là chỉ báo độ bất định tương đối. Mọi dòng đều thỏa `O ≤ M ≤ P` (kiểm tra tại Mục 2.5).

| Mã WBS | Mã Issue | Gói công việc | Milestone | Owner | O (h) | M (h) | P (h) | E (h) | σ (h) | σ² | P/O |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1.1.1 | ISSUE-WP-1.1.1 | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh | 1.1 | PM | 1.5 | 2.5 | 4 | 2.58 | 0.42 | 0.1736 | 2.67 |
| 1.1.2 | ISSUE-WP-1.1.2 | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | 1.1 | PM | 2 | 3 | 4.5 | 3.08 | 0.42 | 0.1736 | 2.25 |
| 1.1.3 | ISSUE-WP-1.1.3 | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | 1.1 | BA | 3 | 4 | 6 | 4.17 | 0.50 | 0.2500 | 2.00 |
| 1.1.4 | ISSUE-WP-1.1.4 | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | 1.1 | DEV1 | 3.5 | 5 | 7 | 5.08 | 0.58 | 0.3403 | 2.00 |
| 1.1.5 | ISSUE-WP-1.1.5 | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | 1.1 | DEV2 | 2 | 3 | 5 | 3.17 | 0.50 | 0.2500 | 2.50 |
| 1.1.6 | ISSUE-WP-1.1.6 | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | 1.1 | PM | 2 | 3 | 4.5 | 3.08 | 0.42 | 0.1736 | 2.25 |
| 1.2.1 | ISSUE-WP-1.2.1 | Khảo sát quy trình điểm danh thực tế & xác nhận giả định GĐ-01–GĐ-07 | 1.2 | BA | 2.5 | 3 | 4.5 | 3.17 | 0.33 | 0.1111 | 1.80 |
| 1.2.2 | ISSUE-WP-1.2.2 | Soạn thảo SRS, Use Case & luồng nghiệp vụ F1–F9 | 1.2 | BA | 4.5 | 6 | 8 | 6.08 | 0.58 | 0.3403 | 1.78 |
| 1.2.3 | ISSUE-WP-1.2.3 | Đánh giá & chốt công nghệ (AI/CV, Backend, Frontend, CSDL) và thiết bị/SDK vân tay | 1.2 | DEV1 | 2 | 2.5 | 4 | 2.67 | 0.33 | 0.1111 | 2.00 |
| 1.2.4 | ISSUE-WP-1.2.4 | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | 1.2 | DEV1 | 2.5 | 3 | 5 | 3.25 | 0.42 | 0.1736 | 2.00 |
| 1.2.5 | ISSUE-WP-1.2.5 | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | 1.2 | DEV2 | 2.5 | 3 | 4.5 | 3.17 | 0.33 | 0.1111 | 1.80 |
| 1.2.6 | ISSUE-WP-1.2.6 | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | 1.2 | BA | 2 | 2.5 | 4 | 2.67 | 0.33 | 0.1111 | 2.00 |
| 1.3.1 | ISSUE-WP-1.3.1 | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | 1.3 | BA/QA | 2 | 3 | 4.5 | 3.08 | 0.42 | 0.1736 | 2.25 |
| 1.3.2 | ISSUE-WP-1.3.2 | Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | 1.3 | DEV2 | 1.5 | 2.5 | 4 | 2.58 | 0.42 | 0.1736 | 2.67 |
| 1.3.3 | ISSUE-WP-1.3.3 | Phát triển Module nhận diện khuôn mặt (F5: đăng ký mẫu, trích xuất đặc trưng, check-in) | 1.3 | DEV1 | 5 | 7 | 10 | 7.17 | 0.83 | 0.6944 | 2.00 |
| 1.3.4 | ISSUE-WP-1.3.4 | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (F6: tích hợp SDK) | 1.3 | DEV1 | 4 | 5.5 | 8 | 5.67 | 0.67 | 0.4444 | 2.00 |
| 1.3.5 | ISSUE-WP-1.3.5 | Phát triển Backend/API nghiệp vụ (F1–F4, F7–F9: sinh viên, lớp, RBAC, buổi học, báo cáo) | 1.3 | DEV2 | 5 | 7 | 10 | 7.17 | 0.83 | 0.6944 | 2.00 |
| 1.3.6 | ISSUE-WP-1.3.6 | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (F1–F9) | 1.3 | DEV2 | 4 | 5.5 | 8 | 5.67 | 0.67 | 0.4444 | 2.00 |
| 1.3.7 | ISSUE-WP-1.3.7 | Tích hợp toàn hệ thống (Camera + Vân tay + Backend + Frontend + CSDL), Code Review & tối ưu | 1.3 | DEV1/DEV2 | 3 | 4.5 | 7 | 4.67 | 0.67 | 0.4444 | 2.33 |
| 1.4.1 | ISSUE-WP-1.4.1 | Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | 1.4 | QA | 2 | 3 | 4.5 | 3.08 | 0.42 | 0.1736 | 2.25 |
| 1.4.2 | ISSUE-WP-1.4.2 | Kiểm thử chức năng các phân hệ nghiệp vụ (F1–F4, F7–F9) & phân quyền RBAC | 1.4 | QA | 3 | 4 | 6 | 4.17 | 0.50 | 0.2500 | 2.00 |
| 1.4.3 | ISSUE-WP-1.4.3 | Kiểm thử đo độ chính xác khuôn mặt (F5, MT1 ≥ 90%) & tỷ lệ xác thực vân tay (F6, MT2 ≥ 95%) | 1.4 | QA | 3 | 4 | 6 | 4.17 | 0.50 | 0.2500 | 2.00 |
| 1.4.4 | ISSUE-WP-1.4.4 | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | 1.4 | DEV1/DEV2/QA | 3.5 | 5 | 7 | 5.08 | 0.58 | 0.3403 | 2.00 |
| 1.4.5 | ISSUE-WP-1.4.5 | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | 1.4 | PM/BA/DEV/QA | 2.5 | 3.5 | 5 | 3.58 | 0.42 | 0.1736 | 2.00 |
| 1.5.1 | ISSUE-WP-1.5.1 | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | 1.5 | BA | 3 | 4 | 6 | 4.17 | 0.50 | 0.2500 | 2.00 |
| 1.5.2 | ISSUE-WP-1.5.2 | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | 1.5 | PM/BA/DEV/QA | 4 | 5.5 | 8 | 5.67 | 0.67 | 0.4444 | 2.00 |
| 1.5.3 | ISSUE-WP-1.5.3 | Kiểm tra quy chuẩn kho GitHub (.gitignore, bảo mật dữ liệu) & mở Pull Request nộp bài | 1.5 | PM | 1.5 | 2 | 3 | 2.08 | 0.25 | 0.0625 | 2.00 |
| 1.5.4 | ISSUE-WP-1.5.4 | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | 1.5 | PM/BA/DEV/QA | 1.5 | 2 | 3.5 | 2.17 | 0.33 | 0.1111 | 2.33 |

### 2.4. Basis of Estimates 28 gói

Bảng dưới đây giải thích **vì sao ra `O/M/P`** cho từng gói. Cột **Việc ẩn** tham chiếu mã `HW-1`–`HW-8` tại Mục 4.2; các giờ này **đã nằm trong `M/E`** của gói, không cộng thêm.

| Mã WBS | Phương pháp | Cơ sở ước lượng (Basis of Estimates) | Việc ẩn | Độ tin cậy |
|---|---|---|---|---|
| 1.1.1 | Tương tự + chuyên gia | 05 thành viên, 01 kho Fork, 01 nhánh; chủ yếu họp phân vai, mời Collaborator và cấu hình Git. Ước lượng theo tương tự đồ án trước và chuyên gia PM; 02 vòng hỗ trợ Git. | HW-1, HW-8 | Cao |
| 1.1.2 | Tham số + tương tự | 05 mục tiêu SMART, 04 rủi ro ban đầu, 06 bên liên quan; 02 vòng review PM/BA. Ước lượng theo số mục và số vòng review. | HW-1 | Cao |
| 1.1.3 | Tham số + tương tự | 09 phân hệ F1–F9, 07 nhóm deliverables, 07 giả định GĐ-01–GĐ-07, 05 nhóm Out-of-Scope; 03 vòng review. Khối lượng lớn, dễ phát sinh mâu thuẫn phạm vi. | HW-1, HW-6 | Trung bình |
| 1.1.4 | Tham số + chuyên gia | 28 gói WBS, 28 dòng từ điển, 01 sơ đồ cây, 01 ma trận truy xuất; 02 vòng review với RACI. Cần đồng bộ mã WBS với tệp 02 và 04. | HW-1 | Trung bình |
| 1.1.5 | Tham số + chuyên gia | 28 dòng RACI, 06 bước CR, 03 mức CCB, 01 Change Log; 02 vòng review. Phải kiểm tra quy tắc 1A và ≥1R cho từng gói. | HW-1 | Cao |
| 1.1.6 | Tương tự + chuyên gia | Gantt 12 tuần, 04 rủi ro ban đầu, 01 buổi họp chốt Baseline; phụ thuộc 1.1.1–1.1.5. Nếu các tệp đã đồng bộ thì nhanh, nếu phải sửa tiến độ thì tăng. | HW-1 | Cao |
| 1.2.1 | Tương tự + chuyên gia | 06 nhóm câu hỏi khảo sát, 07 giả định, 02 buổi họp (khảo sát + chốt). Phụ thuộc lịch người được khảo sát. | HW-1 | Cao |
| 1.2.2 | Tham số + tương tự | 09 phân hệ, 02 vai trò, 04 activity diagram, bộ Use Case; 03 vòng review. Đây là gói tài liệu lớn nhất giai đoạn 2. | HW-1, HW-6 | Trung bình |
| 1.2.3 | Chuyên gia + ba điểm | 04 nhóm công nghệ, 03 phương án thiết bị/SDK vân tay; phải kiểm tra tài liệu SDK. Skill gap K4 (DEV1/DEV2 tự chấm 2.0/5) làm tăng bất định. | HW-1 | Thấp |
| 1.2.4 | Tương tự + chuyên gia | 05 lớp kiến trúc (UI, API, AI, adapter vân tay, CSDL), 01 interface FingerprintProvider, 04 giải pháp bảo mật; 02 vòng review. | HW-1 | Trung bình |
| 1.2.5 | Tham số + tương tự | 10 thực thể, 01 ERD, 01 lược đồ quan hệ, 01 từ điển dữ liệu; 02 vòng review với backend. Nếu bổ sung Audit Log thì tăng. | HW-1 | Cao |
| 1.2.6 | Tham số + tương tự | 09 phân hệ, 02 vai trò, ~12 màn hình, 01 UI Flow; 02 vòng review với BA/DEV2. Nếu bổ sung trạng thái ngoại lệ thì tăng. | HW-1 | Cao |
| 1.3.1 | Tương tự + ba điểm | 20–30 tình nguyện viên, 03 điều kiện ánh sáng/góc, phiếu đồng thuận, lưu nội bộ. Phụ thuộc lịch tình nguyện viên và rủi ro thiếu mẫu. | HW-2 | Trung bình |
| 1.3.2 | Tương tự + chuyên gia | 03 thư mục src (backend/frontend/database), 01 script DDL theo 1.2.5, seed data; 01 vòng kiểm tra. Nếu phải sửa DDL thì tăng. | HW-3 | Trung bình |
| 1.3.3 | Tương tự + chuyên gia + ba điểm | 02 luồng (đăng ký mẫu, check-in), 01 ngưỡng tin cậy, tích hợp thư viện nhận diện mã nguồn mở; 02 vòng test đơn vị. Phụ thuộc chất lượng ảnh/ánh sáng. | HW-3, HW-5 | Thấp |
| 1.3.4 | Chuyên gia + ba điểm (K4 gap) | 02 chế độ (thiết bị thật + Simulator), tích hợp SDK chưa quen; skill gap K4 = 2.0/5. Rủi ro driver/SDK là nguyên nhân chính của biên P−O rộng. | HW-3, HW-5 | Thấp |
| 1.3.5 | Tương tự + tham số + ba điểm | 09 phân hệ backend, RBAC, chống trùng, 03 định dạng export; 02 vòng code review. Khối lượng API lớn nhất dự án. | HW-3, HW-5 | Trung bình |
| 1.3.6 | Tương tự + tham số | ~12 màn hình cho GV/QTV, kết nối API 1.3.5, 02 vòng review; phụ thuộc wireframe 1.2.6. | HW-3, HW-5 | Trung bình |
| 1.3.7 | Chuyên gia + ba điểm | Tích hợp 05 thành phần, 01 code review chéo, 01 bản build; phụ thuộc 1.3.3–1.3.6. Lỗi tích hợp khó lường nên P/O = 2.33. | HW-3, HW-5 | Thấp |
| 1.4.1 | Tham số + tương tự | 09 phân hệ, ~40 test cases, 01 bộ dữ liệu test, 01 Test Plan; 01 vòng review. Nếu bổ sung ca biên thì tăng. | HW-4 | Cao |
| 1.4.2 | Tham số + tương tự | ~25 test cases nghiệp vụ + RBAC, 01 vòng retest; phụ thuộc bản build 1.3.7. Nếu phát hiện nhiều lỗi thì tăng. | HW-4, HW-5 | Trung bình |
| 1.4.3 | Tham số + ba điểm | 02 ngưỡng MT1/MT2, ~30 mẫu/người, 01 vòng đo lại; phụ thuộc dữ liệu 1.3.1. Kết quả đo có thể dao động theo ánh sáng/thiết bị. | HW-2, HW-4 | Thấp |
| 1.4.4 | Tương tự + ba điểm | Dự kiến 10–15 lỗi từ 1.4.2/1.4.3, 02 vòng regression; phụ thuộc DEV1/DEV2/QA. Nếu có lỗi Blocker/Critical thì tăng. | HW-5 | Trung bình |
| 1.4.5 | Tương tự + chuyên gia | 01 lớp/nhóm ~20 SV, 01 buổi pilot, 01 biên bản; phụ thuộc thiết bị và bản build. Rủi ro vận hành thực tế nằm ở khâu chuẩn bị. | HW-1, HW-4 | Trung bình |
| 1.5.1 | Tham số + tương tự | 03 vai trò sử dụng, ~10 bước cài đặt, 01 bộ ảnh minh họa; 01 vòng review. Nếu phải bổ sung troubleshooting thì tăng. | HW-6 | Trung bình |
| 1.5.2 | Tham số + tương tự | Báo cáo ~40–50 trang tổng hợp 07 nhóm deliverables + ~15 slide; 03 vòng review. Phụ thuộc số liệu kiểm thử/Pilot. | HW-6, HW-7 | Trung bình |
| 1.5.3 | Tương tự + chuyên gia | 07 tiêu chí checklist README, 01 PR, kiểm tra .gitignore/dữ liệu sinh trắc; 01 vòng kiểm tra. Nếu phải dọn lịch sử commit thì tăng. | HW-8 | Cao |
| 1.5.4 | Tương tự + chuyên gia | 01 buổi demo, 01 kịch bản trình diễn, 01 buổi tổng duyệt, phân công Q&A; phụ thuộc 1.5.2/1.5.3. Nếu thiết bị demo lỗi thì tăng. | HW-1, HW-7 | Trung bình |

### 2.5. Kiểm tra ràng buộc O ≤ M ≤ P và độ phủ 100%

**Kết quả kiểm tra định lượng:**

| Kiểm tra | Kết quả | Ghi chú |
| :--- | :--- | :--- |
| Số gói có `O ≤ M ≤ P` | **28/28** | Không có dòng nào vi phạm |
| Số gói có `O > 0` và `P > 0` | **28/28** | Không có gói 0 giờ |
| `P/O` nhỏ nhất | **1.78** | Gói `1.2.2` – SRS/Use Case |
| `P/O` lớn nhất | **2.67** | Gói `1.1.1` và `1.3.2` – đều là gói nhỏ, ảnh hưởng tuyệt đối thấp |
| Số gói có `P/O > 2.5` | **02** | `1.1.1`, `1.3.2` |
| Số gói có `σ ≥ 0.67 h` | **06** | `1.3.3`, `1.3.4`, `1.3.5`, `1.3.6`, `1.3.7`, `1.5.2` |
| Tổng `E` 28 gói | **112.33 h** | Khớp bảng cộng dồn Mục 3 |
| Tổng `σ²` 28 gói | **7.4444** | Dùng để tính `σ` dự án |
| `σ` dự án | **2.73 h** | `sqrt(7.4444)` |
| `P90` dự án | **115.83 h** | `112.33 + 1.2816 × 2.73` |

**Độ phủ 100%:**

- 28/28 gói WBS Cấp 3 có đủ `O`, `M`, `P`, `E`, `σ`, `σ²`, `P/O`.
- 28/28 gói có **Basis of Estimates** tại Mục 2.4.
- 28/28 gói có **01 Issue** tại Mục 2.2.
- 05/05 milestone có cộng dồn tại Mục 3.1.
- 09/09 phân hệ `F1`–`F9`, 05/05 mục tiêu `MT1`–`MT5`, 07/07 nhóm deliverables đều được ánh xạ qua 28 gói (theo ma trận truy xuất tại `03_wbs_phan_ra_cong_viec.md`).
- Không có gói nào thuộc Out-of-Scope.

---

## 3. CỘNG DỒN TỪ DƯỚI LÊN: WP → MILESTONE → DỰ ÁN

### 3.1. Cộng dồn theo Milestone

Công thức áp dụng cho từng milestone: `ΣE`, `Σσ²`, `σ = sqrt(Σσ²)`, `P90 = ΣE + 1.2816σ`.

| Milestone | Tên giai đoạn | Gói WBS | ΣE (h) | Σσ² | σ (h) | P50 (h) | P90 (h) | % tổng E |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `1.1` | Khởi tạo & Xác định phạm vi | `1.1.1`–`1.1.6` | 21.17 | 1.3611 | 1.17 | 21.17 | 22.66 | 18.8% |
| `1.2` | Khảo sát, Phân tích & Thiết kế | `1.2.1`–`1.2.6` | 21.00 | 0.9583 | 0.98 | 21.00 | 22.25 | 18.7% |
| `1.3` | Dữ liệu mẫu, Xây dựng & Tích hợp | `1.3.1`–`1.3.7` | 36.00 | 3.0694 | 1.75 | 36.00 | 38.25 | 32.0% |
| `1.4` | Kiểm thử & Chạy thử nghiệm | `1.4.1`–`1.4.5` | 20.08 | 1.1875 | 1.09 | 20.08 | 21.48 | 17.9% |
| `1.5` | Hoàn thiện tài liệu & Bàn giao | `1.5.1`–`1.5.4` | 14.08 | 0.8681 | 0.93 | 14.08 | 15.28 | 12.5% |
| **Tổng** | **Toàn dự án** | **28 gói** | **112.33** | **7.4444** | **2.73** | **112.33** | **115.83** | **100%** |

> *Tổng % hiển thị có thể là 99.9% do làm tròn; giá trị chính xác là 100%.*

**Nhận xét:**

- Giai đoạn `1.3` chiếm tỷ trọng lớn nhất (**32.0%** tổng nỗ lực) – phù hợp với đặc thù xây dựng và tích hợp hệ thống.
- Giai đoạn `1.1` và `1.2` mỗi giai đoạn khoảng **18.7–18.8%**, chủ yếu là tài liệu và thiết kế.
- Giai đoạn `1.5` chiếm **12.5%**, nhưng chứa nhiều việc ẩn (báo cáo, slide, tổng duyệt) nên cần theo dõi sát tiến độ.
- `P90` của từng milestone chỉ cao hơn `P50` từ **1.19–2.25 h**, cho thấy baseline khá sát; dự phòng 15% ở cấp dự án sẽ bao phủ phần vượt này.

### 3.2. Cộng dồn toàn dự án

| Cấp | Hạng mục | Số lượng | ΣE / P50 (h) | Σσ² | σ (h) | P90 (h) | Ghi chú |
| :-: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| **Cấp 3** | 28 gói công việc | 28 | 112.33 | 7.4444 | 2.73 | 115.83 | Nguồn số liệu gốc tại Mục 2.3 |
| **Cấp 2** | 05 milestone | 05 | 112.33 | 7.4444 | 2.73 | 115.83 | Tổng của 05 milestone tại Mục 3.1 |
| **Cấp 1** | Toàn dự án | 01 | 112.33 | 7.4444 | 2.73 | 115.83 | Baseline P50 trước dự phòng |
| **Dự phòng** | Contingency Reserve 15% | 01 | 16.85 | — | — | — | Tách riêng tại Mục 3.4 |
| **Tổng** | **Baseline + Dự phòng** |  | **129.18** | — | — | — | Bằng **98.7%** quỹ `130.95 h` |

**Phép cộng kiểm tra:**

```text
28 gói WBS:                 112.33 h
  ├── 1.1:  21.17 h
  ├── 1.2:  21.00 h
  ├── 1.3:  36.00 h
  ├── 1.4:  20.08 h
  └── 1.5:  14.08 h
Tổng 05 milestone:          112.33 h  (khớp)
Contingency Reserve 15%:   + 16.85 h
Tổng có dự phòng:           129.18 h
Quỹ giờ khả dụng:           130.95 h
Còn lại:                      1.77 h
```

### 3.3. Sơ đồ cộng dồn

```mermaid
flowchart BT
    WP["28 gói WBS Cấp 3<br/>ΣE = 112.33 h"] --> M1["1.1 Khởi tạo & Phạm vi<br/>21.17 h"]
    WP --> M2["1.2 Khảo sát & Thiết kế<br/>21.00 h"]
    WP --> M3["1.3 Dữ liệu & Xây dựng<br/>36.00 h"]
    WP --> M4["1.4 Kiểm thử & Pilot<br/>20.08 h"]
    WP --> M5["1.5 Tài liệu & Bàn giao<br/>14.08 h"]
    M1 --> P["Dự án P50<br/>112.33 h"]
    M2 --> P
    M3 --> P
    M4 --> P
    M5 --> P
    P --> R["Contingency Reserve 15%<br/>+16.85 h"]
    R --> T["Tổng có dự phòng<br/>129.18 h"]
```

### 3.4. Dòng dự phòng tách riêng

Theo `RBS-4.3` trong `01_co_cau_va_nang_luc_nguon_luc.md` (dải `10%–20%`, nhóm chọn mức `15%`), nhóm tách **Contingency Reserve** ở cấp dự án thay vì cộng ngầm vào từng gói:

| Thành phần | Giá trị | Công thức / Căn cứ | Ghi chú |
| :--- | ---: | :--- | :--- |
| **Baseline P50** | **112.33 h** | `ΣE` của 28 gói | Đường cơ sở tiến độ/nỗ lực |
| **Contingency Reserve 15%** | **16.85 h** | `15% × 112.33 h` | Theo `RBS-4.3` (dải `10%–20%`); tệp `05` kế thừa giá trị này |
| **Tổng có dự phòng** | **129.18 h** | `112.33 + 16.85` | Bằng **98.7%** quỹ `130.95 h` |
| **P90 tham chiếu** | **115.83 h** | `112.33 + 1.2816 × 2.73` | Dự phòng 15% lớn hơn `P90 − P50 = 3.50 h` |
| **Quỹ giờ khả dụng** | **130.95 h** | Tệp `01`, Mục 4.3 | Đã áp dụng `Focus Factor 0.75` |
| **Còn lại** | **1.77 h** | `130.95 − 129.18` | Biên an toàn rất mỏng |

**Ý nghĩa của dự phòng 15%:**

- Bao phủ **bất định thống kê** (`P90 − P50 = 3.50 h`) với biên dư lớn.
- Phần còn lại dùng cho **rủi ro đã biết**: thiết bị vân tay giao trễ, SDK không tương thích, dữ liệu mẫu không đạt, phải sửa lỗi hồi quy, hoặc CR mức 1–2 được duyệt.
- **Không dùng** cho tính năng Out-of-Scope/Gold Plating.
- Nếu dùng hết 16.85 h, tổng nỗ lực chạm **98.7%** quỹ; khi đó không còn dư để tăng ca, phải cắt giảm phạm vi hoặc xin tăng giờ.

### 3.5. Đối chiếu P50/P90 và quỹ giờ

| Chỉ số | Giá trị (h) | So với quỹ `130.95 h` | Diễn giải |
| :--- | ---: | ---: | :--- |
| **P50 – Baseline** | 112.33 | **85.8%** | Nếu mọi việc diễn ra theo kỳ vọng |
| **P90 – Cận trên 90%** | 115.83 | **88.5%** | Vẫn còn dư `15.12 h` so với quỹ |
| **P50 + Dự phòng 15%** | 129.18 | **98.7%** | Sát trần; biên an toàn `1.77 h` |
| **Dự phòng 15% − (P90 − P50)** | 13.35 | — | Phần dự phòng dành cho rủi ro đã biết |

> **Kết luận kiểm tra:** Baseline và P90 đều nằm trong quỹ giờ. Tuy nhiên, khi cộng dự phòng 15%, tổng nỗ lực gần như chạm trần. Đây là **điểm cảnh báo quan trọng** để tệp `03_danh_gia_va_can_bang_nguon_luc.md` cân bằng tải hoặc đề xuất tăng giờ.

---

## 4. ƯỚC LƯỢNG VIỆC ẨN

### 4.1. Định nghĩa và nguyên tắc

**Việc ẩn (hidden work)** là công việc cần thiết để hoàn thành gói WBS nhưng không được liệt kê như một gói Cấp 3 độc lập, gồm:

1. Họp nhóm, trao đổi, điều phối.
2. Làm sạch, chuẩn hóa dữ liệu mẫu.
3. Tích hợp, keo nối, cấu hình môi trường.
4. Chuẩn bị dữ liệu kiểm thử, chạy test, retest.
5. Sửa lỗi, rework, regression.
6. Viết báo cáo, tổng hợp minh chứng.
7. Làm slide, tổng duyệt bảo vệ.
8. Quản trị Git/PR và kiểm tra quy chuẩn.

**Nguyên tắc:**

- Việc ẩn được **nhúng vào `M`** của gói liên quan với allowance `15%–25%` tùy độ phức tạp.
- Bảng 4.2 là **bảng phân rã/đối chiếu** để giải thích cấu phần, **không phải khoản cộng thêm** vào Baseline.
- Tổng việc ẩn `23.5 h` là **tập con** của `112.33 h` Baseline, không phải `112.33 + 23.5`.
- Nếu một việc ẩn phát sinh vượt allowance, xử lý bằng **Contingency Reserve** hoặc **CR**, không tự ý thêm dòng mới.

### 4.2. Bảng 08 nhóm việc ẩn

| Mã | Nhóm việc ẩn | Giờ (h) | % baseline | WBS liên quan | Cách tính / Basis |
|---|---|---:|---:|---|---|
| HW-1 | Họp nhóm & điều phối | 8.0 | 7.1% | Hầu hết các gói; tập trung `1.1.6`, `1.2.1`, `1.3.7`, `1.4.5`, `1.5.2`, `1.5.4` | 0.5–1.0 h/buổi, 8–10 buổi; PM + thành viên liên quan |
| HW-2 | Làm sạch dữ liệu | 2.5 | 2.2% | `1.3.1`, `1.4.3` | Loại ảnh mờ, gán nhãn, kiểm tra trùng, chuẩn hóa mẫu |
| HW-3 | Tích hợp & glue code | 3.0 | 2.7% | `1.3.2`–`1.3.7` | Cấu hình camera/SDK, xử lý lỗi môi trường, nối module |
| HW-4 | Kiểm thử & test data | 3.0 | 2.7% | `1.4.1`–`1.4.5` | Chuẩn bị dữ liệu test, môi trường test, retest |
| HW-5 | Sửa lỗi & rework | 2.5 | 2.2% | `1.3.3`–`1.3.7`, `1.4.2`, `1.4.4` | Bug triage, hotfix, regression |
| HW-6 | Viết báo cáo & minh chứng | 2.0 | 1.8% | `1.1.3`, `1.1.4`, `1.2.2`, `1.5.1`, `1.5.2` | Hợp nhất, format, kiểm tra chéo số liệu |
| HW-7 | Slide & tổng duyệt bảo vệ | 1.5 | 1.3% | `1.5.2`, `1.5.4` | Thiết kế slide, tập thuyết trình, Q&A |
| HW-8 | Git/PR & quy chuẩn | 1.0 | 0.9% | `1.1.1`, `1.5.3` | Checklist 07 tiêu chí, `.gitignore`, PR |
| **Tổng** |  | **23.5** | **20.9%** |  |  |

### 4.3. Đối chiếu việc ẩn vào từng gói WBS

| Nhóm việc ẩn | Các gói WBS có nhúng | Cách nhúng vào `O/M/P` |
| :--- | :--- | :--- |
| **HW-1 – Họp nhóm & điều phối** | `1.1.1`–`1.1.6`, `1.2.1`, `1.2.2`, `1.2.3`, `1.2.4`, `1.2.5`, `1.2.6`, `1.3.1`, `1.3.2`, `1.3.7`, `1.4.1`, `1.4.5`, `1.5.2`, `1.5.4` | Cộng vào `M` theo số buổi họp dự kiến; `P` tăng nếu phải họp thêm để chốt |
| **HW-2 – Làm sạch dữ liệu** | `1.3.1`, `1.4.3` | Cộng vào `M` của khâu thu thập và đo độ chính xác; `P` tăng nếu ảnh mờ/trùng nhiều |
| **HW-3 – Tích hợp & glue code** | `1.3.2`–`1.3.7` | Cộng vào `M` của các gói dev; `P` tăng nếu SDK/môi trường lỗi |
| **HW-4 – Kiểm thử & test data** | `1.4.1`–`1.4.5` | Cộng vào `M` của gói test; `P` tăng nếu phải tạo lại dữ liệu |
| **HW-5 – Sửa lỗi & rework** | `1.3.3`–`1.3.7`, `1.4.2`, `1.4.4` | Cộng vào `M` của gói dev/test; `P` tăng nếu có Blocker/Critical |
| **HW-6 – Viết báo cáo & minh chứng** | `1.1.3`, `1.1.4`, `1.2.2`, `1.5.1`, `1.5.2` | Cộng vào `M` của gói tài liệu; `P` tăng nếu thiếu số liệu |
| **HW-7 – Slide & tổng duyệt** | `1.5.2`, `1.5.4` | Cộng vào `M` của gói báo cáo/demo; `P` tăng nếu phải làm lại slide |
| **HW-8 – Git/PR & quy chuẩn** | `1.1.1`, `1.5.3` | Cộng vào `M` của gói thiết lập/nộp bài; `P` tăng nếu phải dọn lịch sử commit |

### 4.4. Cơ chế tránh cộng trùng

1. **Một nguồn số liệu duy nhất:** Bảng 2.3 là nguồn `E` gốc; bảng 4.2 chỉ phân rã phần việc ẩn đã nằm trong `E`.
2. **Kiểm tra tổng:** `23.5 h` việc ẩn < `112.33 h` Baseline; không có dòng nào được cộng thêm vào bảng 3.1.
3. **Kiểm tra chéo:** Nếu tổng việc ẩn theo bảng 4.2 vượt quá `25%` Baseline, `PM` phải rà soát lại allowance và cập nhật bảng 2.3 – không tự động tăng tổng.
4. **Dự phòng tách biệt:** Contingency `16.85 h` nằm ngoài Baseline và ngoài bảng việc ẩn; chỉ dùng khi có rủi ro thực tế.
5. **CR cho thay đổi:** Nếu phát sinh việc ẩn mới chưa từng ước lượng, lập `CR` để bổ sung vào Baseline hoặc dùng dự phòng – không thêm âm thầm.

---

## 5. KIỂM TRA CHÉO NĂNG LỰC VÀ ĐỘ BẤT ĐỊNH

### 5.1. Kiểm tra theo giai đoạn

| Giai đoạn | E (h) | Available (h) | Utilization | P90 (h) | P90/Available | Trạng thái |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| `1.1` Khởi tạo & Phạm vi | 21.17 | 24.00 | 88.2% | 22.66 | 94.4% | An toàn, P90 gần trần |
| `1.2` Khảo sát & Thiết kế | 21.00 | 24.00 | 87.5% | 22.25 | 92.7% | An toàn |
| `1.3` Dữ liệu & Xây dựng | 36.00 | 41.48 | 86.8% | 38.25 | 92.2% | An toàn, theo dõi DEV2 |
| `1.4` Kiểm thử & Pilot | 20.08 | 24.00 | 83.7% | 21.48 | 89.5% | An toàn |
| `1.5` Tài liệu & Bàn giao | 14.08 | 17.48 | 80.6% | 15.28 | 87.4% | An toàn |
| **Tổng** | **112.33** | **130.95** | **85.8%** | **115.83** | **88.5%** | **An toàn ở baseline; sát trần khi dùng dự phòng** |

> **Ghi chú về Focus Factor:** Quỹ `130.95 h` đã áp dụng `Focus Factor 0.75`, tức đã trừ hao họp nhanh/context switch. PERT ở đây là nỗ lực công việc bao gồm cả việc ẩn, nên đây là phép kiểm tra **thận trọng**. Nếu tách riêng thời gian họp khỏi Focus Factor, quỹ gộp tham chiếu là `130.95 / 0.75 = 174.60 h`; khi đó:
> - Baseline `112.33 h` = **64.3%** quỹ gộp.
> - Tổng có dự phòng `129.18 h` = **74.0%** quỹ gộp.
>
> Tài liệu dùng `130.95 h` làm trần chính thức để đồng bộ với tệp `01` và `05`.

### 5.2. Kiểm tra theo vai trò

> **Cơ sở phân bổ:** Tỷ lệ effort theo vai trò được suy ra từ Ma trận RACI (`04_raci...`) và nguyên tắc phối hợp thực tế; **không thay đổi vai trò `A/R`** đã chốt. Đây là giả định phục vụ kiểm tra tải, có thể điều chỉnh khi có CR.

| Vai trò | E (h) | Available (h) | Utilization | Còn dư (h) | Nhận xét |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **PM** – Nguyễn Huy Hoàng | 15.73 | 25.05 | 62.8% | 9.32 | Còn dư nhiều, hỗ trợ điều phối/review |
| **BA** – Nguyễn Thị Ngọc Khánh | 25.29 | 27.75 | 91.1% | 2.46 | Gần kín, cần theo dõi |
| **DEV1** – Nguyễn Đăng Quyền | 25.25 | 26.70 | 94.6% | 1.45 | Gần kín, ưu tiên AI/vân tay |
| **DEV2** – Nguyễn Duy Kiên | 26.21 | 26.70 | 98.2% | 0.49 | **Điểm nghẽn chính**, sát trần |
| **QA** – Nguyễn Thùy Dương | 19.85 | 24.75 | 80.2% | 4.90 | Còn dư, hỗ trợ test data/retest |
| **Tổng** | **112.33** | **130.95** | **85.8%** | **18.62** |  |

**Nhận xét:**

- `DEV2` là **điểm nghẽn** với `98.2%` tải; chỉ còn `0.49 h` dư. Bất kỳ phát sinh nào ở `1.3.2`, `1.3.5`, `1.3.6` đều có nguy cơ đẩy `DEV2` vượt trần.
- `PM` và `QA` còn dư lần lượt `9.32 h` và `4.90 h`; có thể hỗ trợ code review, test data, kiểm tra tài liệu và điều phối.
- `BA` và `DEV1` gần kín; cần tránh giao thêm việc ngoài phạm vi.
- Tổng thể `85.8%` là mức hợp lý, nhưng **không còn nhiều dư địa** khi cộng dự phòng 15%.

### 5.3. Phân tích độ bất định và top gói rủi ro

**Top 07 gói có `σ` cao nhất:**

| Hạng | WBS | Gói công việc | E (h) | σ (h) | P/O | Độ tin cậy | Lý do chính |
| :-: | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| 1 | `1.3.3` | Module nhận diện khuôn mặt F5 | 7.17 | 0.83 | 2.00 | Thấp | Phụ thuộc chất lượng ảnh/ánh sáng và thư viện AI |
| 2 | `1.3.5` | Backend/API F1–F4, F7–F9 | 7.17 | 0.83 | 2.00 | Trung bình | Khối lượng API lớn nhất, nhiều phân hệ |
| 3 | `1.3.4` | Module vân tay & Simulator F6 | 5.67 | 0.67 | 2.00 | Thấp | SDK chưa quen, skill gap `K4 = 2.0/5` |
| 4 | `1.3.6` | Giao diện người dùng GV & QTV | 5.67 | 0.67 | 2.00 | Trung bình | ~12 màn hình, phụ thuộc API |
| 5 | `1.3.7` | Tích hợp toàn hệ thống & Code Review | 4.67 | 0.67 | 2.33 | Thấp | Tích hợp 05 thành phần, lỗi khó lường |
| 6 | `1.5.2` | Báo cáo tổng kết & Slide | 5.67 | 0.67 | 2.00 | Trung bình | Phụ thuộc số liệu kiểm thử/Pilot |
| 7 | `1.1.4` | WBS 3 cấp & Từ điển WBS | 5.08 | 0.58 | 2.00 | Trung bình | 28 gói, cần đồng bộ nhiều tệp |

**Các yếu tố làm tăng bất định:**

1. **Skill gap `K4`:** Cả `DEV1` và `DEV2` tự chấm `2.0/5` cho tích hợp SDK vân tay, thấp hơn mức tối thiểu `≥ 3.0` cho vai trò `R`. Điều này trực tiếp làm `P` của `1.2.3`, `1.3.4`, `1.3.7` cao hơn.
2. **Phụ thuộc phần cứng (`GĐ-02`):** Nếu đầu đọc vân tay giao trễ hoặc driver lỗi, `1.3.4` và `1.3.7` có thể chạm `P`.
3. **Chất lượng dữ liệu (`GĐ-04`):** Nếu ảnh mẫu không đa dạng hoặc thiếu tình nguyện viên, `1.3.1` và `1.4.3` tăng.
4. **Phụ thuộc chuỗi:** `1.3.7` phụ thuộc `1.3.3`–`1.3.6`; `1.4.2`–`1.4.4` phụ thuộc `1.3.7`; `1.5.2` phụ thuộc kết quả `1.4`.
5. **Thiếu số liệu thực nghiệm:** `MT1 ≥ 90%`, `MT2 ≥ 95%` là ngưỡng đề xuất; kết quả thực tế có thể dao động.

### 5.4. Khuyến nghị điều chỉnh

1. **Theo dõi hàng tuần:** `PM` so sánh giờ thực tế với `E` của từng gói. Nếu một gói vượt `> 20%` `E`, kích hoạt rà soát và cân nhắc dùng dự phòng hoặc CR.
2. **Ưu tiên `DEV2`:** Giảm tải cho `DEV2` bằng cách để `PM`/`QA` hỗ trợ code review, test data và kiểm tra tài liệu; áp dụng cặp backup `DEV1 ↔ DEV2`.
3. **Tái ước lượng `1.3.x` sau Giai đoạn 2:** Khi đã chốt công nghệ/SDK (`1.2.3`), cập nhật lại `O/M/P` cho `1.3.3`–`1.3.7` nếu có thông tin mới.
4. **Giữ Code Freeze cuối Tuần 8:** Không nhận thêm tính năng sau `1.3.7` để bảo vệ `1.4` và `1.5`.
5. **Quản lý dự phòng tập trung:** Chỉ `PM` được duyệt sử dụng `Contingency Reserve`; ghi rõ lý do, số giờ và gói WBS bị ảnh hưởng.
6. **Cắt giảm phương án nếu cần:** Nếu `P90` hoặc dự phòng bị vượt, ưu tiên cắt các tính năng *Đề xuất* (Audit Log, nhập CSV, cảnh báo nâng cao) qua CR – không cắt các luồng lõi `F1`–`F9`.
7. **Cập nhật tệp `05`:** Dùng tổng `E` theo vai trò/giai đoạn trong tài liệu này để điền bảng chi phí nhân công và tính `BAC`.

---

## 6. KẾT LUẬN VÀ KHUYẾN NGHỊ

### 6.1. Kết quả chính

- **28/28 gói WBS Cấp 3** đã được ước lượng PERT đầy đủ, mỗi gói gắn với **01 Issue**.
- **Baseline P50** = **112.33 h**; **σ** = **2.73 h**; **P90** = **115.83 h**.
- **Contingency Reserve 15%** = **16.85 h**, tách riêng; **tổng có dự phòng** = **129.18 h**.
- Tổng nỗ lực bằng **98.7%** quỹ giờ khả dụng `130.95 h`; biên an toàn còn **1.77 h**.
- **Việc ẩn** chiếm **23.5 h** (20.9% baseline), đã nhúng vào các gói và không cộng trùng.
- Tất cả giai đoạn đều có `P90/Available < 100%`; giai đoạn `1.1` sát trần nhất với **94.4%**.

### 6.2. Đánh giá tính khả thi

- **Khả thi về nỗ lực** nếu giữ đúng phạm vi `F1`–`F9` và không phát sinh thêm tính năng ngoài kế hoạch.
- **Rủi ro chính** nằm ở `1.3.3`–`1.3.7` (AI, SDK vân tay, tích hợp) và `1.4.3` (đo độ chính xác). Đây là các gói có `σ` cao nhất và gắn với skill gap `K4`.
- **`DEV2` là điểm nghẽn**; cần san tải ngay từ Giai đoạn 2–3, không để dồn sang Giai đoạn 4.
- **Biên an toàn mỏng:** Nếu dùng hết dự phòng, nhóm chạm trần quỹ giờ. Cần theo dõi hàng tuần và chuẩn bị phương án cắt giảm tính năng *Đề xuất*.

### 6.3. Khuyến nghị

1. **Chốt Baseline này** làm cơ sở lập Gantt và dự toán chi phí, với điều kiện nhóm xác nhận các giả định tại Mục 1.7.
2. **Tạo 28 GitHub Issues** theo mẫu tại Mục 7.1 và cập nhật cột `GitHub Issue #`.
3. **Theo dõi thực tế** theo tuần; cập nhật `E` thực tế và ghi nhận chênh lệch.
4. **Tái ước lượng** `1.3.x` sau khi chốt công nghệ/SDK ở `1.2.3`.
5. **Cập nhật tệp `05`** với tổng giờ công theo vai trò và giai đoạn để hoàn thiện Cost Baseline.
6. **Rà soát Checklist Task 03** tại `04_checklist_kiem_tra_uoc_luong.md` (khi có tệp) và đồng bộ với `03_danh_gia_va_can_bang_nguon_luc.md`.

---

## 7. PHỤ LỤC

### 7.1. Mẫu GitHub Issue

```markdown
---
title: "[WP-1.3.3] Phát triển Module nhận diện khuôn mặt (F5)"
labels: ["work-package", "phase:3", "owner:DEV1", "estimate:pert"]
assignees: ["<github-username>"]
---

## 1. WBS & Milestone
- **Mã WBS:** 1.3.3
- **Milestone:** 1.3 – Dữ liệu mẫu, Xây dựng & Tích hợp
- **Owner (A/R):** DEV1 – Nguyễn Đăng Quyền
- **Issue ID:** ISSUE-WP-1.3.3

## 2. PERT
| O (h) | M (h) | P (h) | E (h) | σ (h) | σ² | P/O |
|---:|---:|---:|---:|---:|---:|---:|
| 5 | 7 | 10 | 7.17 | 0.83 | 0.6944 | 2.00 |

## 3. Basis of Estimates
- 02 luồng: đăng ký mẫu và check-in.
- 01 ngưỡng tin cậy cấu hình.
- Tích hợp thư viện nhận diện mã nguồn mở; 02 vòng test đơn vị.
- Phụ thuộc chất lượng ảnh/ánh sáng; đã bao gồm HW-3, HW-5.

## 4. Hidden work checklist
- [ ] HW-1 – Họp nhóm & điều phối
- [ ] HW-3 – Tích hợp & glue code
- [ ] HW-5 – Sửa lỗi & rework

## 5. Acceptance criteria
- Đăng ký được mẫu khuôn mặt và trích xuất vector đặc trưng.
- Check-in được trong buổi học đang mở; không ghi trùng.
- Trả kết quả/gợi ý chuyển vân tay khi không nhận diện được.

## 6. Dependencies
- Phụ thuộc: 1.3.1 (dữ liệu mẫu), 1.3.2 (môi trường).
- Được phụ thuộc bởi: 1.3.7 (tích hợp), 1.4.3 (đo độ chính xác).

## 7. Definition of Done
- [ ] Code chạy được trên môi trường nhóm.
- [ ] Có test đơn vị cho luồng chính.
- [ ] Được REVIEW bởi ít nhất 01 thành viên khác.
- [ ] Không có dữ liệu sinh trắc thật trong repo.
```

### 7.2. Ví dụ tính PERT

**Ví dụ 1 – Gói `1.3.3` (Module nhận diện khuôn mặt):**

```text
O = 5 h, M = 7 h, P = 10 h
E = (5 + 4×7 + 10) / 6 = 43 / 6 = 7.1667 ≈ 7.17 h
σ = (10 − 5) / 6 = 5 / 6 = 0.8333 ≈ 0.83 h
σ² = 0.8333² = 0.6944
P90 = 7.1667 + 1.2816 × 0.8333 = 8.2347 ≈ 8.23 h
```

**Ví dụ 2 – Cộng dồn Milestone `1.3`:**

```text
ΣE = 3.08 + 2.58 + 7.17 + 5.67 + 7.17 + 5.67 + 4.67 = 36.00 h
Σσ² = 0.1736 + 0.1736 + 0.6944 + 0.4444 + 0.6944 + 0.4444 + 0.4444 = 3.0694
σ = sqrt(3.0694) = 1.752 ≈ 1.75 h
P90 = 36.00 + 1.2816 × 1.752 = 38.245 ≈ 38.25 h
```

**Ví dụ 3 – Dự án:**

```text
ΣE = 21.17 + 21.00 + 36.00 + 20.08 + 14.08 = 112.33 h
Σσ² = 1.3611 + 0.9583 + 3.0694 + 1.1875 + 0.8681 = 7.4444
σ = sqrt(7.4444) = 2.728 ≈ 2.73 h
P90 = 112.33 + 1.2816 × 2.73 = 115.83 h
Contingency 15% = 112.33 × 0.15 = 16.85 h
Tổng có dự phòng = 112.33 + 16.85 = 129.18 h
```

### 7.3. Nhật ký phiên bản

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 11/12/2026 | Nhóm `nhom4-66httt1` *(PM chủ trì)* | Khởi tạo bảng ước lượng PERT cho 28 gói WBS Cấp 3; bổ sung Issue Register, Basis of Estimates, cộng dồn WP → Milestone → Dự án, bảng việc ẩn và kiểm tra capacity. | **Dự thảo (Draft)** – *Chờ nhóm rà soát & xác nhận* |

### 7.4. Xác nhận rà soát

| STT | Họ và tên | Vai trò | Trạng thái rà soát | Ngày xác nhận | Nội dung rà soát chính |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | PM | *[Chờ xác nhận]* | — | Kiểm tra tổng E, dự phòng 15% và tính khả thi tiến độ |
| 2 | Nguyễn Thị Ngọc Khánh | BA | *[Chờ xác nhận]* | — | Đối chiếu Basis of Estimates với khối lượng tài liệu `F1`–`F9` |
| 3 | Nguyễn Đăng Quyền | DEV1 | *[Chờ xác nhận]* | — | Kiểm tra `1.3.3`, `1.3.4`, `1.3.7` và skill gap `K4` |
| 4 | Nguyễn Duy Kiên | DEV2 | *[Chờ xác nhận]* | — | Kiểm tra `1.3.2`, `1.3.5`, `1.3.6` và tải của DEV2 |
| 5 | Nguyễn Thùy Dương | QA | *[Chờ xác nhận]* | — | Kiểm tra `1.4.1`–`1.4.5`, ngưỡng `MT1`/`MT2` và việc ẩn kiểm thử |
| 6 | Đỗ Oanh Cường | GVHD | *[Chờ góp ý/duyệt]* | — | Góp ý phương pháp ước lượng và mức dự phòng |

### 7.5. Bảng đối chiếu yêu cầu nhiệm vụ

| Yêu cầu | Vị trí đáp ứng | Trạng thái |
| :--- | :--- | :-: |
| Ước lượng PERT cho 100% gói WBS Cấp 3 | Mục 2.3 – đủ 28 gói `1.1.1`–`1.5.4` | Đạt |
| Mỗi gói khớp với 01 Issue | Mục 2.1, 2.2 – 28 Issue, quy tắc 1–1 | Đạt |
| Ba số `O`, `M`, `P` với `O ≤ M ≤ P` | Mục 2.3, 2.5 – 28/28 đạt | Đạt |
| `E = (O + 4M + P) / 6` và `σ = (P − O) / 6` | Mục 1.4, 2.3, 7.2 | Đạt |
| Cơ sở ước lượng (Basis of Estimates) | Mục 2.4 – 28 dòng giải thích | Đạt |
| Cộng dồn gói → Milestone → Dự án | Mục 3.1, 3.2, 3.3 | Đạt |
| Tách riêng dòng dự phòng | Mục 3.4 – Contingency Reserve 15% | Đạt |
| Tính cả việc ẩn: họp, làm sạch dữ liệu, tích hợp, test, sửa lỗi, báo cáo, slide | Mục 4.1–4.4 – HW-1…HW-8 | Đạt |
| Kiểm tra năng lực & cân bằng tải | Mục 5.1, 5.2 | Đạt |
