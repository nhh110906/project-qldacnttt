# 02. BẢNG ƯỚC LƯỢNG PERT CHO 100% GÓI WBS CẤP 3

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 03 – Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
- **Người phụ trách tệp:** Nguyễn Đăng Quyền (DEV1 – MSV `2451160818`, Đợt 1) & Nguyễn Duy Kiên (DEV2 – MSV `2451160799`, Đợt 2)
- **Tài liệu đầu vào & tham chiếu:**
  - `nhom4-66httt1/danhsachnhom.md` (05 thành viên, vai trò và tỷ lệ đóng góp 20%/người)
  - `01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md` (bối cảnh, 05 mục tiêu SMART `MT1`–`MT5`, lộ trình 12 tuần, 04 rủi ro ban đầu)
  - `01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (09 phân hệ `F1`–`F9`, Out-of-Scope, 07 nhóm deliverables, giả định `GĐ-01`–`GĐ-07`, tiêu chí nghiệm thu)
  - `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` (28 gói công việc `1.1.1`–`1.5.4`, Từ điển WBS)
  - `01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI và quy trình CR)
  - `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (RBS, Skill Matrix, quỹ giờ khả dụng `592.50 h`, `Focus Factor 0.75`, `RBS-4.3` – quỹ dự phòng rủi ro `10%–20%`)
  - `03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md` (Hạ tầng, đơn giá giờ công quy đổi theo vai trò, chi phí trực tiếp KB1/KB2)
- **Phiên bản tài liệu:** `v1.1 – Hoàn thiện Đợt 2 (Chờ Đợt 3 cân bằng tải & chốt Baseline)`
- **Ngày lập:** 11/12/2026 *(Cập nhật Đợt 2: 12/12/2026)*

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
   - [2.6. Phân bổ nỗ lực PERT chi tiết theo 05 vai trò (RACI)](#26-phân-bổ-nỗ-lực-pert-chi-tiết-theo-05-vai-trò-raci)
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
   - [5.2. Kiểm tra theo vai trò và Ma trận 05 Giai đoạn × 05 Vai trò](#52-kiểm-tra-theo-vai-trò-và-ma-trận-05-giai-đoạn--05-vai-trò)
   - [5.3. Phân tích độ bất định và top gói rủi ro](#53-phân-tích-độ-bất-định-và-top-gói-rủi-ro)
   - [5.4. Khuyến nghị điều chỉnh](#54-khuyến-nghị-điều-chỉnh)
6. [Tài nguyên phi nhân sự và Dự toán quy đổi từ PERT (Liên kết tệp 05)](#6-tài-nguyên-phi-nhân-sự-và-dự-toán-quy-đổi-từ-pert-liên-kết-tệp-05)
   - [6.1. Tổng hợp tài nguyên phi nhân sự theo RBS-2 và RBS-3](#61-tổng-hợp-tài-nguyên-phi-nhân-sự-theo-rbs-2-và-rbs-3)
   - [6.2. Quy đổi chi phí nhân công PERT theo 05 giai đoạn × 05 vai trò](#62-quy-đổi-chi-phí-nhân-công-pert-theo-05-giai-đoạn--05-vai-trò)
   - [6.3. Tổng hợp dự toán ngân sách dự án (BAC)](#63-tổng-hợp-dự-toán-ngân-sách-dự-án-bac)
7. [Kết luận và khuyến nghị](#7-kết-luận-và-khuyến-nghị)
8. [Phụ lục](#8-phụ-lục)
   - [8.1. Mẫu GitHub Issue](#81-mẫu-github-issue)
   - [8.2. Ví dụ tính PERT](#82-ví-dụ-tính-pert)
   - [8.3. Nhật ký phiên bản](#83-nhật-ký-phiên-bản)
   - [8.4. Xác nhận rà soát](#84-xác-nhận-rà-soát)
   - [8.5. Bảng đối chiếu yêu cầu nhiệm vụ](#85-bảng-đối-chiếu-yêu-cầu-nhiệm-vụ)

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

| Thành phần | Định nghĩa | Có nằm trong `400.00 h` Baseline? | Cách xử lý |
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
5. **Quỹ giờ:** Available Hours `592.50 h` đã áp dụng `Focus Factor 0.75` theo tệp `01`. Đây là trần thận trọng; nếu tách riêng thời gian họp khỏi Focus Factor, quỹ giờ gộp tham chiếu là `592.50 / 0.75 = 790.00 h`.
6. **Không tăng ca:** Baseline giả định 05 thành viên làm trong quỹ giờ đã khai báo, không có tuần tăng ca đột biến.
7. **Độc lập tương đối:** Dùng để cộng phương sai; các phụ thuộc mạnh được bù bằng dự phòng và theo dõi thực tế.
8. **Việc ẩn:** Đã nhúng allowance `15%–25%` vào `M` của các gói; bảng 4.2 giải thích cấu phần, không phải khoản cộng thêm.
9. **Dự phòng:** `15%` theo `RBS-4.3` (dải `10%–20%`) trong `01_co_cau_va_nang_luc_nguon_luc.md`; không bao gồm Management Reserve.
10. **Không Gold Plating:** Các tính năng *Đề xuất* (Audit Log, nhập CSV, cảnh báo nâng cao) chỉ được ước lượng ở mức tối thiểu trong phạm vi; nếu mở rộng phải có CR.

---

## 2. ISSUE REGISTER VÀ BẢNG ƯỚC LƯỢNG PERT 28 GÓI WBS

### 2.1. Quy ước mã Issue

- **Mã ổn định:** `ISSUE-WP-<mã WBS>`, ví dụ `ISSUE-WP-1.3.3`.
- **Tiêu đề GitHub Issue:** `[WBS-<mã WBS>] <tên gói công việc>`.
- **Labels:** `work-package`, `phase:<1..5>`, `owner:<PM/BA/DEV1/DEV2/QA>`, `estimate:pert`.
- **Trạng thái:** `Backlog` → `In Progress` → `Review` → `Done`; nếu bị chặn thì `Blocked`.
- **Cột `GitHub Issue #`:** ánh xạ trực tiếp tới số Issue `#2`–`#30` trên GitHub Project `#18`. Mã `ISSUE-WP-...` giữ nguyên để tham chiếu trong tài liệu.
- **Quy tắc 1–1:** Mỗi gói WBS Cấp 3 có đúng **01 Issue**; không có Issue nào bao phủ 02 gói và không có gói nào thiếu Issue.

### 2.2. Issue Register 28 gói

| Mã Issue | WBS | Tiêu đề Issue | Milestone | Owner | Labels | GitHub # | Trạng thái |
|---|---|---|---|---|---|---|---|
| ISSUE-WP-1.1.1 | 1.1.1 | [WBS-1.1.1] Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh | 1.1 | PM | work-package, phase:1, owner:PM | #7 | Done |
| ISSUE-WP-1.1.2 | 1.1.2 | [WBS-1.1.2] Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | 1.1 | PM | work-package, phase:1, owner:PM | #2 | Done |
| ISSUE-WP-1.1.3 | 1.1.3 | [WBS-1.1.3] Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | 1.1 | BA | work-package, phase:1, owner:BA | #3 | Done |
| ISSUE-WP-1.1.4 | 1.1.4 | [WBS-1.1.4] Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | 1.1 | DEV1 | work-package, phase:1, owner:DEV1 | #4 | Done |
| ISSUE-WP-1.1.5 | 1.1.5 | [WBS-1.1.5] Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | 1.1 | DEV2/QA | work-package, phase:1, owner:DEV2/QA | #5, #6 | Done |
| ISSUE-WP-1.1.6 | 1.1.6 | [WBS-1.1.6] Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | 1.1 | PM/BA | work-package, phase:1, owner:PM/BA | #8 | In Review |
| ISSUE-WP-1.2.1 | 1.2.1 | [WBS-1.2.1] Khảo sát quy trình điểm danh thực tế & xác nhận giả định GĐ-01–GĐ-07 | 1.2 | BA | work-package, phase:2, owner:BA | #9 | Done |
| ISSUE-WP-1.2.2 | 1.2.2 | [WBS-1.2.2] Soạn thảo SRS, Use Case & luồng nghiệp vụ F1–F9 | 1.2 | BA | work-package, phase:2, owner:BA | #10 | Todo |
| ISSUE-WP-1.2.3 | 1.2.3 | [WBS-1.2.3] Đánh giá & chốt công nghệ (AI/CV, Backend, Frontend, CSDL) và thiết bị/SDK vân tay | 1.2 | DEV1/DEV2 | work-package, phase:2, owner:DEV1/DEV2 | #11 | Todo |
| ISSUE-WP-1.2.4 | 1.2.4 | [WBS-1.2.4] Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | 1.2 | DEV1/DEV2 | work-package, phase:2, owner:DEV1/DEV2 | #12 | Todo |
| ISSUE-WP-1.2.5 | 1.2.5 | [WBS-1.2.5] Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | 1.2 | DEV2 | work-package, phase:2, owner:DEV2 | #13 | Todo |
| ISSUE-WP-1.2.6 | 1.2.6 | [WBS-1.2.6] Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | 1.2 | BA/DEV2 | work-package, phase:2, owner:BA/DEV2 | #14 | Todo |
| ISSUE-WP-1.3.1 | 1.3.1 | [WBS-1.3.1] Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | 1.3 | BA/QA | work-package, phase:3, owner:BA/QA | #15 | Todo |
| ISSUE-WP-1.3.2 | 1.3.2 | [WBS-1.3.2] Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | 1.3 | DEV2 | work-package, phase:3, owner:DEV2 | #16 | Todo |
| ISSUE-WP-1.3.3 | 1.3.3 | [WBS-1.3.3] Phát triển Module nhận diện khuôn mặt (F5: đăng ký mẫu, trích xuất đặc trưng, check-in) | 1.3 | DEV1 | work-package, phase:3, owner:DEV1 | #17 | Todo |
| ISSUE-WP-1.3.4 | 1.3.4 | [WBS-1.3.4] Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (F6: tích hợp SDK) | 1.3 | DEV1 | work-package, phase:3, owner:DEV1 | #18 | Todo |
| ISSUE-WP-1.3.5 | 1.3.5 | [WBS-1.3.5] Phát triển Backend/API nghiệp vụ (F1–F4, F7–F9: sinh viên, lớp, RBAC, buổi học, báo cáo) | 1.3 | DEV2 | work-package, phase:3, owner:DEV2 | #19 | Todo |
| ISSUE-WP-1.3.6 | 1.3.6 | [WBS-1.3.6] Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (F1–F9) | 1.3 | DEV2 | work-package, phase:3, owner:DEV2 | #20 | Todo |
| ISSUE-WP-1.3.7 | 1.3.7 | [WBS-1.3.7] Tích hợp toàn hệ thống (Camera + Vân tay + Backend + Frontend + CSDL), Code Review & tối ưu | 1.3 | DEV1/DEV2 | work-package, phase:3, owner:DEV1/DEV2 | #21 | Todo |
| ISSUE-WP-1.4.1 | 1.4.1 | [WBS-1.4.1] Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | 1.4 | QA | work-package, phase:4, owner:QA | #22 | Todo |
| ISSUE-WP-1.4.2 | 1.4.2 | [WBS-1.4.2] Kiểm thử chức năng các phân hệ nghiệp vụ (F1–F4, F7–F9) & phân quyền RBAC | 1.4 | QA | work-package, phase:4, owner:QA | #23 | Todo |
| ISSUE-WP-1.4.3 | 1.4.3 | [WBS-1.4.3] Kiểm thử đo độ chính xác khuôn mặt (F5, MT1 ≥ 90%) & tỷ lệ xác thực vân tay (F6, MT2 ≥ 95%) | 1.4 | QA | work-package, phase:4, owner:QA | #24 | Todo |
| ISSUE-WP-1.4.4 | 1.4.4 | [WBS-1.4.4] Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | 1.4 | DEV1/DEV2/QA | work-package, phase:4, owner:DEV1/DEV2/QA | #25 | Todo |
| ISSUE-WP-1.4.5 | 1.4.5 | [WBS-1.4.5] Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | 1.4 | PM/BA/DEV/QA | work-package, phase:4, owner:PM/BA/DEV/QA | #26 | Todo |
| ISSUE-WP-1.5.1 | 1.5.1 | [WBS-1.5.1] Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | 1.5 | BA | work-package, phase:5, owner:BA | #27 | Todo |
| ISSUE-WP-1.5.2 | 1.5.2 | [WBS-1.5.2] Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | 1.5 | PM/BA/DEV/QA | work-package, phase:5, owner:PM/BA/DEV/QA | #28 | Todo |
| ISSUE-WP-1.5.3 | 1.5.3 | [WBS-1.5.3] Kiểm tra quy chuẩn kho GitHub (.gitignore, bảo mật dữ liệu) & mở Pull Request nộp bài | 1.5 | PM | work-package, phase:5, owner:PM | #29 | Todo |
| ISSUE-WP-1.5.4 | 1.5.4 | [WBS-1.5.4] Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | 1.5 | PM/BA/DEV/QA | work-package, phase:5, owner:PM/BA/DEV/QA | #30 | Todo |

### 2.3. Bảng PERT chi tiết 28 gói

> **Cách đọc:** `O`, `M`, `P`, `E`, `σ`, `P−O` tính bằng giờ công; `σ²` dùng để cộng dồn phương sai; `P/O` là chỉ báo độ bất định tương đối. Cột **Cảnh báo rủi ro (`C06`)** gắn cờ theo ngưỡng: **`🔴 Cao`** (`σ ≥ 2.37 h` hoặc `P−O ≥ 14.24 h`), **`🟡 Trung bình`** (`1.78 ≤ σ < 2.37 h` hoặc `10.68 ≤ P−O < 14.24 h`), **`🟢 Thấp`** (`σ < 1.78 h`). Mọi dòng đều thỏa `O ≤ M ≤ P` (kiểm tra tại Mục 2.5).

| Mã WBS | Mã Issue | Gói công việc | Milestone | Owner (`R` RACI) | O (h) | M (h) | P (h) | E (h) | P−O (h) | σ (h) | σ² | P/O | Cảnh báo rủi ro |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 1.1.1 | ISSUE-WP-1.1.1 | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh | 1.1 | PM | 5.34 | 8.90 | 14.24 | 9.20 | 8.90 | 1.48 | 2.2014 | 2.67 | 🟢 Thấp |
| 1.1.2 | ISSUE-WP-1.1.2 | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | 1.1 | PM | 7.12 | 10.68 | 16.02 | 10.98 | 8.90 | 1.48 | 2.2014 | 2.25 | 🟢 Thấp |
| 1.1.3 | ISSUE-WP-1.1.3 | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | 1.1 | BA | 10.68 | 14.24 | 21.37 | 14.84 | 10.68 | 1.78 | 3.1701 | 2.00 | 🟡 Trung bình |
| 1.1.4 | ISSUE-WP-1.1.4 | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | 1.1 | DEV1 | 12.46 | 17.80 | 24.93 | 18.10 | 12.46 | 2.08 | 4.3148 | 2.00 | 🟡 Trung bình |
| 1.1.5 | ISSUE-WP-1.1.5 | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | 1.1 | DEV2/QA | 7.12 | 10.68 | 17.80 | 11.28 | 10.68 | 1.78 | 3.1701 | 2.50 | 🟡 Trung bình |
| 1.1.6 | ISSUE-WP-1.1.6 | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | 1.1 | PM/BA | 7.12 | 10.68 | 16.02 | 10.98 | 8.90 | 1.48 | 2.2014 | 2.25 | 🟢 Thấp |
| 1.2.1 | ISSUE-WP-1.2.1 | Khảo sát quy trình điểm danh thực tế & xác nhận giả định GĐ-01–GĐ-07 | 1.2 | BA | 8.90 | 10.68 | 16.02 | 11.28 | 7.12 | 1.19 | 1.4089 | 1.80 | 🟢 Thấp |
| 1.2.2 | ISSUE-WP-1.2.2 | Soạn thảo SRS, Use Case & luồng nghiệp vụ F1–F9 | 1.2 | BA | 16.02 | 21.37 | 28.49 | 21.66 | 12.46 | 2.08 | 4.3148 | 1.78 | 🟡 Trung bình |
| 1.2.3 | ISSUE-WP-1.2.3 | Đánh giá & chốt công nghệ (AI/CV, Backend, Frontend, CSDL) và thiết bị/SDK vân tay | 1.2 | DEV1/DEV2 | 7.12 | 8.90 | 14.24 | 9.50 | 7.12 | 1.19 | 1.4089 | 2.00 | 🟢 Thấp *(K4 gap)* |
| 1.2.4 | ISSUE-WP-1.2.4 | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | 1.2 | DEV1/DEV2 | 8.90 | 10.68 | 17.80 | 11.57 | 8.90 | 1.48 | 2.2014 | 2.00 | 🟢 Thấp |
| 1.2.5 | ISSUE-WP-1.2.5 | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | 1.2 | DEV2 | 8.90 | 10.68 | 16.02 | 11.28 | 7.12 | 1.19 | 1.4089 | 1.80 | 🟢 Thấp |
| 1.2.6 | ISSUE-WP-1.2.6 | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | 1.2 | BA/DEV2 | 7.12 | 8.90 | 14.24 | 9.50 | 7.12 | 1.19 | 1.4089 | 2.00 | 🟢 Thấp |
| 1.3.1 | ISSUE-WP-1.3.1 | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | 1.3 | BA/QA | 7.12 | 10.68 | 16.02 | 10.98 | 8.90 | 1.48 | 2.2014 | 2.25 | 🟢 Thấp |
| 1.3.2 | ISSUE-WP-1.3.2 | Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | 1.3 | DEV2 | 5.34 | 8.90 | 14.24 | 9.20 | 8.90 | 1.48 | 2.2014 | 2.67 | 🟢 Thấp |
| 1.3.3 | ISSUE-WP-1.3.3 | Phát triển Module nhận diện khuôn mặt (F5: đăng ký mẫu, trích xuất đặc trưng, check-in) | 1.3 | DEV1 | 17.80 | 24.93 | 35.61 | 25.52 | 17.80 | 2.97 | 8.8057 | 2.00 | **🔴 Cao** |
| 1.3.4 | ISSUE-WP-1.3.4 | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (F6: tích hợp SDK) | 1.3 | DEV1 | 14.24 | 19.59 | 28.49 | 20.18 | 14.24 | 2.37 | 5.6357 | 2.00 | **🔴 Cao** |
| 1.3.5 | ISSUE-WP-1.3.5 | Phát triển Backend/API nghiệp vụ (F1–F4, F7–F9: sinh viên, lớp, RBAC, buổi học, báo cáo) | 1.3 | DEV2 | 17.80 | 24.93 | 35.61 | 25.52 | 17.80 | 2.97 | 8.8057 | 2.00 | **🔴 Cao** |
| 1.3.6 | ISSUE-WP-1.3.6 | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (F1–F9) | 1.3 | DEV2 | 14.24 | 19.59 | 28.49 | 20.18 | 14.24 | 2.37 | 5.6357 | 2.00 | **🔴 Cao** |
| 1.3.7 | ISSUE-WP-1.3.7 | Tích hợp toàn hệ thống (Camera + Vân tay + Backend + Frontend + CSDL), Code Review & tối ưu | 1.3 | DEV1/DEV2 | 10.68 | 16.02 | 24.93 | 16.62 | 14.24 | 2.37 | 5.6357 | 2.33 | **🔴 Cao** |
| 1.4.1 | ISSUE-WP-1.4.1 | Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | 1.4 | QA | 7.12 | 10.68 | 16.02 | 10.98 | 8.90 | 1.48 | 2.2014 | 2.25 | 🟢 Thấp |
| 1.4.2 | ISSUE-WP-1.4.2 | Kiểm thử chức năng các phân hệ nghiệp vụ (F1–F4, F7–F9) & phân quyền RBAC | 1.4 | QA | 10.68 | 14.24 | 21.37 | 14.84 | 10.68 | 1.78 | 3.1701 | 2.00 | 🟡 Trung bình |
| 1.4.3 | ISSUE-WP-1.4.3 | Kiểm thử đo độ chính xác khuôn mặt (F5, MT1 ≥ 90%) & tỷ lệ xác thực vân tay (F6, MT2 ≥ 95%) | 1.4 | QA | 10.68 | 14.24 | 21.37 | 14.84 | 10.68 | 1.78 | 3.1701 | 2.00 | 🟡 Trung bình |
| 1.4.4 | ISSUE-WP-1.4.4 | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | 1.4 | DEV1/DEV2/QA | 12.46 | 17.80 | 24.93 | 18.10 | 12.46 | 2.08 | 4.3148 | 2.00 | 🟡 Trung bình |
| 1.4.5 | ISSUE-WP-1.4.5 | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | 1.4 | PM/BA/DEV/QA | 8.90 | 12.46 | 17.80 | 12.76 | 8.90 | 1.48 | 2.2014 | 2.00 | 🟢 Thấp |
| 1.5.1 | ISSUE-WP-1.5.1 | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | 1.5 | BA | 10.68 | 14.24 | 21.37 | 14.84 | 10.68 | 1.78 | 3.1701 | 2.00 | 🟡 Trung bình |
| 1.5.2 | ISSUE-WP-1.5.2 | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | 1.5 | PM/BA/DEV/QA | 14.24 | 19.59 | 28.49 | 20.18 | 14.24 | 2.37 | 5.6357 | 2.00 | **🔴 Cao** |
| 1.5.3 | ISSUE-WP-1.5.3 | Kiểm tra quy chuẩn kho GitHub (.gitignore, bảo mật dữ liệu) & mở Pull Request nộp bài | 1.5 | PM | 5.34 | 7.12 | 10.68 | 7.42 | 5.34 | 0.89 | 0.7925 | 2.00 | 🟢 Thấp |
| 1.5.4 | ISSUE-WP-1.5.4 | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | 1.5 | PM/BA/DEV/QA | 5.34 | 7.12 | 12.20 | 7.67 | 6.86 | 1.14 | 1.3060 | 2.28 | 🟢 Thấp |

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
| Số gói có `σ ≥ 2.37 h` | **06** | `1.3.3`, `1.3.4`, `1.3.5`, `1.3.6`, `1.3.7`, `1.5.2` |
| Tổng `E` 28 gói | **400.00 h** | Khớp bảng cộng dồn Mục 3 |
| Tổng `σ²` 28 gói | **94.2944** | Cộng từ 28 giá trị `σ²` hiển thị tại Mục 2.3 |
| `σ` dự án | **9.71 h** | `sqrt(94.2944)` |
| `P90` dự án | **412.45 h** | `400.00 + 1.2816 × 9.71` |

**Độ phủ 100%:**

- 28/28 gói WBS Cấp 3 có đủ `O`, `M`, `P`, `E`, `σ`, `σ²`, `P/O`.
- 28/28 gói có **Basis of Estimates** tại Mục 2.4.
- 28/28 gói có **01 Issue** tại Mục 2.2.
- 05/05 milestone có cộng dồn tại Mục 3.1.
- 09/09 phân hệ `F1`–`F9`, 05/05 mục tiêu `MT1`–`MT5`, 07/07 nhóm deliverables đều được ánh xạ qua 28 gói (theo ma trận truy xuất tại `03_wbs_phan_ra_cong_viec.md`).
- Không có gói nào thuộc Out-of-Scope.

### 2.6. Phân bổ nỗ lực PERT chi tiết theo 05 vai trò (RACI)

Để làm đầu vào minh bạch cho **đánh giá tải (`Utilization %`) theo từng giai đoạn** tại `03_danh_gia_va_can_bang_nguon_luc.md` và **tính chi phí nhân công quy đổi** tại `05_du_toan_chi_phi_va_ha_tang.md`, toàn bộ `400.00 h` Baseline của 28 gói WBS được phân rã tường minh sang 05 vai trò theo nguyên tắc bám sát Ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`):

- **Gói 01 vai trò `A/R` duy nhất:** phân bổ **100%** giờ công `E` cho vai trò đó.
- **Gói `A` khác `R` (01 `A` + 01 `R`):** phân bổ **85%** cho người thực hiện (`R`) và **15%** cho người chịu trách nhiệm rà soát/phê duyệt (`A`).
- **Gói đa `R` phối hợp:** phân bổ theo tỷ trọng phần việc thực tế trong Từ điển WBS (`03_wbs_phan_ra_cong_viec.md`), bảo đảm tổng tỷ lệ mỗi gói đúng bằng **100%**.

| Mã WBS | Giai đoạn | E (h) | Tỷ lệ phân bổ theo RACI (`A`/`R`) | PM (h) | BA (h) | DEV1 (h) | DEV2 (h) | QA (h) |
| :-: | :-: | ---: | :--- | ---: | ---: | ---: | ---: | ---: |
| `1.1.1` | `1.1` | 9.19 | PM 100% | 9.19 | 0.00 | 0.00 | 0.00 | 0.00 |
| `1.1.2` | `1.1` | 10.97 | PM 100% | 10.97 | 0.00 | 0.00 | 0.00 | 0.00 |
| `1.1.3` | `1.1` | 14.85 | BA 85%, PM 15% | 2.24 | 12.61 | 0.00 | 0.00 | 0.00 |
| `1.1.4` | `1.1` | 18.09 | DEV1 85%, PM 15% | 2.71 | 0.00 | 15.38 | 0.00 | 0.00 |
| `1.1.5` | `1.1` | 11.29 | DEV2 60%, QA 25% *(tệp 05)*, PM 15% | 1.71 | 0.00 | 0.00 | 6.77 | 2.81 |
| `1.1.6` | `1.1` | 10.97 | PM 60%, BA 40% | 6.59 | 4.38 | 0.00 | 0.00 | 0.00 |
| `1.2.1` | `1.2` | 11.29 | BA 85%, PM 15% | 1.71 | 9.58 | 0.00 | 0.00 | 0.00 |
| `1.2.2` | `1.2` | 21.65 | BA 100% | 0.00 | 21.65 | 0.00 | 0.00 | 0.00 |
| `1.2.3` | `1.2` | 9.51 | DEV1 45%, DEV2 40%, PM 15% | 1.42 | 0.00 | 4.27 | 3.81 | 0.00 |
| `1.2.4` | `1.2` | 11.57 | DEV1 65%, DEV2 35% | 0.00 | 0.00 | 7.51 | 4.06 | 0.00 |
| `1.2.5` | `1.2` | 11.29 | DEV2 100% | 0.00 | 0.00 | 0.00 | 11.29 | 0.00 |
| `1.2.6` | `1.2` | 9.51 | BA 65%, DEV2 35% | 0.00 | 6.16 | 0.00 | 3.31 | 0.00 |
| `1.3.1` | `1.3` | 10.97 | BA 45%, QA 45%, PM 10% | 1.10 | 4.95 | 0.00 | 0.00 | 4.95 |
| `1.3.2` | `1.3` | 9.19 | DEV2 100% | 0.00 | 0.00 | 0.00 | 9.19 | 0.00 |
| `1.3.3` | `1.3` | 25.53 | DEV1 100% | 0.00 | 0.00 | 25.53 | 0.00 | 0.00 |
| `1.3.4` | `1.3` | 20.19 | DEV1 100% | 0.00 | 0.00 | 20.19 | 0.00 | 0.00 |
| `1.3.5` | `1.3` | 25.53 | DEV2 100% | 0.00 | 0.00 | 0.00 | 25.53 | 0.00 |
| `1.3.6` | `1.3` | 20.19 | DEV2 100% | 0.00 | 0.00 | 0.00 | 20.19 | 0.00 |
| `1.3.7` | `1.3` | 16.63 | DEV1 55%, DEV2 45% | 0.00 | 0.00 | 9.15 | 7.48 | 0.00 |
| `1.4.1` | `1.4` | 10.97 | QA 100% | 0.00 | 0.00 | 0.00 | 0.00 | 10.97 |
| `1.4.2` | `1.4` | 14.85 | QA 100% | 0.00 | 0.00 | 0.00 | 0.00 | 14.85 |
| `1.4.3` | `1.4` | 14.85 | QA 100% | 0.00 | 0.00 | 0.00 | 0.00 | 14.85 |
| `1.4.4` | `1.4` | 18.09 | DEV1 30%, DEV2 30%, QA 30%, PM 10% | 1.82 | 0.00 | 5.45 | 5.45 | 5.45 |
| `1.4.5` | `1.4` | 12.75 | QA 30%, PM 20%, BA 20%, DEV1 15%, DEV2 15% | 2.56 | 2.56 | 1.92 | 1.92 | 3.85 |
| `1.5.1` | `1.5` | 14.85 | BA 100% | 0.00 | 14.85 | 0.00 | 0.00 | 0.00 |
| `1.5.2` | `1.5` | 20.19 | PM 25%, BA 25%, QA 20%, DEV1 15%, DEV2 15% | 5.06 | 5.06 | 3.03 | 3.03 | 4.02 |
| `1.5.3` | `1.5` | 7.41 | PM 100% | 7.41 | 0.00 | 0.00 | 0.00 | 0.00 |
| `1.5.4` | `1.5` | 7.73 | Cả 05 thành viên chia đều (20%/người) | 1.53 | 1.53 | 1.53 | 1.53 | 1.53 |
| **Tổng** | **12 tuần** | **400.00** | **Khớp 100% Baseline P50** | **56.02** | **83.33** | **93.96** | **103.56** | **63.28** |

*(Ghi chú: Sai số làm tròn `+0.15 h` khi cộng các ô hiển thị 2 chữ số thập phân; giá trị tổng Baseline chính xác là `400.00 h`.)*

---

## 3. CỘNG DỒN TỪ DƯỚI LÊN: WP → MILESTONE → DỰ ÁN

### 3.1. Cộng dồn theo Milestone

Công thức áp dụng cho từng milestone: `ΣE`, `Σσ²`, `σ = sqrt(Σσ²)`, `P90 = ΣE + 1.2816σ`.

| Milestone | Tên giai đoạn | Gói WBS | ΣE (h) | Σσ² | σ (h) | P50 (h) | P90 (h) | % tổng E |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `1.1` | Khởi tạo & Xác định phạm vi | `1.1.1`–`1.1.6` | 75.38 | 17.2592 | 4.15 | 75.38 | 80.70 | 18.8% |
| `1.2` | Khảo sát, Phân tích & Thiết kế | `1.2.1`–`1.2.6` | 74.79 | 12.1518 | 3.49 | 74.79 | 79.26 | 18.7% |
| `1.3` | Dữ liệu mẫu, Xây dựng & Tích hợp | `1.3.1`–`1.3.7` | 128.20 | 38.9213 | 6.24 | 128.20 | 136.20 | 32.1% |
| `1.4` | Kiểm thử & Chạy thử nghiệm | `1.4.1`–`1.4.5` | 71.52 | 15.0578 | 3.88 | 71.52 | 76.49 | 17.9% |
| `1.5` | Hoàn thiện tài liệu & Bàn giao | `1.5.1`–`1.5.4` | 50.11 | 10.9043 | 3.30 | 50.11 | 54.34 | 12.5% |
| **Tổng** | **Toàn dự án** | **28 gói** | **400.00** | **94.2944** | **9.71** | **400.00** | **412.45** | **100%** |

> *Tổng % hiển thị là 100.0%.*
**Nhận xét:**
- Giai đoạn `1.3` chiếm tỷ trọng lớn nhất (**32.1%** tổng nỗ lực) – phù hợp với đặc thù xây dựng và tích hợp hệ thống.
- Giai đoạn `1.1` và `1.2` mỗi giai đoạn khoảng **18.7–18.8%**, chủ yếu là tài liệu và thiết kế.
- Giai đoạn `1.5` chiếm **12.5%**, nhưng chứa nhiều việc ẩn (báo cáo, slide, tổng duyệt) nên cần theo dõi sát tiến độ.
- `P90` của từng milestone cao hơn `P50` từ **4.23–8.00 h**; dự phòng 15% (`60.00 h`) ở cấp dự án bao phủ rộng phần vượt này.

### 3.2. Cộng dồn toàn dự án

| Cấp | Hạng mục | Số lượng | ΣE / P50 (h) | Σσ² | σ (h) | P90 (h) | Ghi chú |
| :-: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| **Cấp 3** | 28 gói công việc | 28 | 400.00 | 94.2944 | 9.71 | 412.45 | Nguồn số liệu gốc tại Mục 2.3 |
| **Cấp 2** | 05 milestone | 05 | 400.00 | 94.2944 | 9.71 | 412.45 | Tổng của 05 milestone tại Mục 3.1 |
| **Cấp 1** | Toàn dự án | 01 | 400.00 | 94.2944 | 9.71 | 412.45 | Baseline P50 trước dự phòng |
| **Dự phòng** | Contingency Reserve 15% | 01 | 60.00 | — | — | — | Tách riêng tại Mục 3.4 |
| **Tổng** | **Baseline + Dự phòng** |  | **460.00** | — | — | — | Bằng **77.6%** quỹ `592.50 h` |

**Phép cộng kiểm tra:**

```text
28 gói WBS:                 400.00 h
  ├── 1.1:  75.38 h
  ├── 1.2:  74.79 h
  ├── 1.3: 128.20 h
  ├── 1.4:  71.52 h
  └── 1.5:  50.11 h
Tổng 05 milestone:          400.00 h  (khớp)
Contingency Reserve 15%:   + 60.00 h
Tổng có dự phòng:           460.00 h
Quỹ giờ khả dụng:           592.50 h
Còn lại:                     132.50 h
```

### 3.3. Sơ đồ cộng dồn

```mermaid
flowchart BT
    WP["28 gói WBS Cấp 3<br/>ΣE = 400.00 h"] --> M1["1.1 Khởi tạo & Phạm vi<br/>75.38 h"]
    WP --> M2["1.2 Khảo sát & Thiết kế<br/>74.79 h"]
    WP --> M3["1.3 Dữ liệu & Xây dựng<br/>128.20 h"]
    WP --> M4["1.4 Kiểm thử & Pilot<br/>71.52 h"]
    WP --> M5["1.5 Tài liệu & Bàn giao<br/>50.11 h"]
    M1 --> P["Dự án P50<br/>400.00 h"]
    M2 --> P
    M3 --> P
    M4 --> P
    M5 --> P
    P --> R["Contingency Reserve 15%<br/>+60.00 h"]
    R --> T["Tổng có dự phòng<br/>460.00 h"]
```

### 3.4. Dòng dự phòng tách riêng

Theo `RBS-4.3` trong `01_co_cau_va_nang_luc_nguon_luc.md` (dải `10%–20%`, nhóm chọn mức `15%`), nhóm tách **Contingency Reserve** ở cấp dự án thay vì cộng ngầm vào từng gói:

| Thành phần | Giá trị | Công thức / Căn cứ | Ghi chú |
| :--- | ---: | :--- | :--- |
| **Baseline P50** | **400.00 h** | `ΣE` của 28 gói | Đường cơ sở tiến độ/nỗ lực |
| **Contingency Reserve 15%** | **60.00 h** | `15% × 400.00 h` | Theo `RBS-4.3` (dải `10%–20%`); tệp `05` kế thừa giá trị này |
| **Tổng có dự phòng** | **460.00 h** | `400.00 + 60.00` | Bằng **77.6%** quỹ `592.50 h` |
| **P90 tham chiếu** | **412.45 h** | `400.00 + 1.2816 × 9.71` | Dự phòng 15% lớn hơn `P90 − P50 = 12.45 h` |
| **Quỹ giờ khả dụng** | **592.50 h** | Tệp `01`, Mục 4.3 | Đã áp dụng `Focus Factor 0.75` |
| **Còn lại** | **132.50 h** | `592.50 − 460.00` | Biên an toàn 22.4% quỹ giờ |

**Ý nghĩa của dự phòng 15%:**

- Bao phủ **bất định thống kê** (`P90 − P50 = 12.45 h`) với biên dư lớn (`140.05 h`).
- Phần còn lại dùng cho **rủi ro đã biết**: thiết bị vân tay giao trễ, SDK không tương thích, dữ liệu mẫu không đạt, phải sửa lỗi hồi quy, hoặc CR mức 1–2 được duyệt.
- **Không dùng** cho tính năng Out-of-Scope/Gold Plating.
- Nếu dùng hết 60.00 h, tổng nỗ lực chạm **77.6%** quỹ; phần biên còn lại là `132.50 h`.

### 3.5. Đối chiếu P50/P90 và quỹ giờ

| Chỉ số | Giá trị (h) | So với quỹ `592.50 h` | Diễn giải |
| :--- | ---: | ---: | :--- |
| **P50 – Baseline** | 400.00 | **67.5%** | Nếu mọi việc diễn ra theo kỳ vọng |
| **P90 – Cận trên 90%** | 412.45 | **69.6%** | Còn dư `180.05 h` so với quỹ |
| **P50 + Dự phòng 15%** | 460.00 | **77.6%** | Còn biên an toàn `132.50 h` |
| **Dự phòng 15% − (P90 − P50)** | 47.55 | — | Phần dự phòng dành cho rủi ro đã biết |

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
- Tổng việc ẩn `83.67 h` là **tập con** của `400.00 h` Baseline, không phải `400.00 + 83.67`.
- Nếu một việc ẩn phát sinh vượt allowance, xử lý bằng **Contingency Reserve** hoặc **CR**, không tự ý thêm dòng mới.

### 4.2. Bảng 08 nhóm việc ẩn

| Mã | Nhóm việc ẩn | Giờ (h) | % baseline | WBS liên quan | Cách tính / Basis |
|---|---|---:|---:|---|---|
| HW-1 | Họp nhóm & điều phối | 28.49 | 7.1% | Hầu hết các gói; tập trung `1.1.6`, `1.2.1`, `1.3.7`, `1.4.5`, `1.5.2`, `1.5.4` | 8–10 buổi họp định kỳ và họp rà soát rủi ro |
| HW-2 | Làm sạch dữ liệu | 8.90 | 2.2% | `1.3.1`, `1.4.3` | Loại ảnh mờ, gán nhãn, kiểm tra trùng, chuẩn hóa mẫu |
| HW-3 | Tích hợp & glue code | 10.68 | 2.7% | `1.3.2`–`1.3.7` | Cấu hình camera/SDK, xử lý lỗi môi trường, nối module |
| HW-4 | Kiểm thử & test data | 10.68 | 2.7% | `1.4.1`–`1.4.5` | Chuẩn bị dữ liệu test, môi trường test, retest |
| HW-5 | Sửa lỗi & rework | 8.90 | 2.2% | `1.3.3`–`1.3.7`, `1.4.2`, `1.4.4` | Bug triage, hotfix, regression |
| HW-6 | Viết báo cáo & minh chứng | 7.12 | 1.8% | `1.1.3`, `1.1.4`, `1.2.2`, `1.5.1`, `1.5.2` | Hợp nhất, format, kiểm tra chéo số liệu |
| HW-7 | Slide & tổng duyệt bảo vệ | 5.34 | 1.3% | `1.5.2`, `1.5.4` | Thiết kế slide, tập thuyết trình, Q&A |
| HW-8 | Git/PR & quy chuẩn | 3.56 | 0.9% | `1.1.1`, `1.5.3` | Checklist 07 tiêu chí, `.gitignore`, PR |
| **Tổng** |  | **83.67** | **20.9%** |  |  |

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
2. **Kiểm tra tổng:** `83.67 h` việc ẩn < `400.00 h` Baseline; không có dòng nào được cộng thêm vào bảng 3.1.
3. **Kiểm tra chéo:** Nếu tổng việc ẩn theo bảng 4.2 vượt quá `25%` Baseline, `PM` phải rà soát lại allowance và cập nhật bảng 2.3 – không tự động tăng tổng.
4. **Dự phòng tách biệt:** Contingency `60.00 h` nằm ngoài Baseline và ngoài bảng việc ẩn; chỉ dùng khi có rủi ro thực tế.
5. **CR cho thay đổi:** Nếu phát sinh việc ẩn mới chưa từng ước lượng, lập `CR` để bổ sung vào Baseline hoặc dùng dự phòng – không thêm âm thầm.

---

## 5. KIỂM TRA CHÉO NĂNG LỰC VÀ ĐỘ BẤT ĐỊNH

### 5.1. Kiểm tra theo giai đoạn

| Giai đoạn | E (h) | Available (h) | Utilization | P90 (h) | P90/Available | Trạng thái |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| `1.1` Khởi tạo & Phạm vi | 75.38 | 120.00 | 62.8% | 80.70 | 67.2% | Trong quỹ |
| `1.2` Khảo sát & Thiết kế | 74.79 | 120.00 | 62.3% | 79.26 | 66.1% | Trong quỹ |
| `1.3` Dữ liệu & Xây dựng | 128.20 | 206.25 | 62.2% | 136.20 | 66.0% | Trong quỹ |
| `1.4` Kiểm thử & Pilot | 71.52 | 60.00 | 119.2% | 76.49 | 127.5% | Vượt quỹ 2 tuần lịch do có tuần Tết; xem phân bổ theo tuần ở tệp `03` |
| `1.5` Tài liệu & Bàn giao | 50.11 | 86.25 | 58.1% | 54.34 | 63.0% | Trong quỹ |
| **Tổng** | **400.00** | **592.50** | **67.5%** | **412.45** | **69.6%** | **Còn biên 132.50 h khi dùng hết dự phòng** |

> **Ghi chú về Focus Factor:** Quỹ `592.50 h` đã áp dụng `Focus Factor 0.75`, tức đã trừ hao họp nhanh/context switch. PERT ở đây là nỗ lực công việc bao gồm cả việc ẩn, nên đây là phép kiểm tra **thận trọng**. Nếu tách riêng thời gian họp khỏi Focus Factor, quỹ gộp tham chiếu là `592.50 / 0.75 = 790.00 h`; khi đó:
> - Baseline `400.00 h` = **50.6%** quỹ gộp.
> - Tổng có dự phòng `460.00 h` = **58.2%** quỹ gộp.
>
> Tài liệu dùng `592.50 h` làm trần chính thức để đồng bộ với tệp `01` và `05`.

### 5.2. Kiểm tra theo vai trò và Ma trận 05 Giai đoạn × 05 Vai trò

> **Cơ sở phân bổ:** Toàn bộ số liệu dưới đây được cộng dồn trực tiếp từ **Bảng 2.6** (trước cân bằng tải – *Before Resource Leveling*) và đối chiếu với `Available Hours` trong `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.3). Đây là bảng đầu vào chính thức cho bước **Đánh giá & Cân bằng nguồn lực** tại tệp `03_danh_gia_va_can_bang_nguon_luc.md`.

**a) Tổng hợp Demand vs. Capacity theo vai trò (toàn dự án 12 tuần – Trước cân bằng):**

| Vai trò | E (h) | Available (h) | Utilization | Còn dư / Vượt (h) | Phân loại trạng thái | Nhận xét |
| :--- | ---: | ---: | ---: | ---: | :---: | :--- |
| **PM** – Nguyễn Huy Hoàng | 56.02 | 118.50 | 47.3% | +62.48 | Trong công suất | Cân bằng theo giai đoạn ở tệp `03` |
| **BA** – Nguyễn Thị Ngọc Khánh | 83.33 | 118.50 | 70.3% | +35.17 | Trong công suất | Cân bằng theo giai đoạn ở tệp `03` |
| **DEV1** – Nguyễn Đăng Quyền | 93.96 | 118.50 | 79.3% | +24.54 | Trong công suất | Cân bằng theo giai đoạn ở tệp `03` |
| **DEV2** – Nguyễn Duy Kiên | 103.56 | 118.50 | 87.4% | +14.94 | Trong công suất | Cân bằng theo giai đoạn ở tệp `03` |
| **QA** – Nguyễn Thùy Dương | 63.28 | 118.50 | 53.4% | +55.22 | Trong công suất | Cân bằng theo giai đoạn ở tệp `03` |
| **Tổng toàn nhóm** | **400.00** | **592.50** | **67.5%** | **+192.50** | **Chênh lệch Max–Min: `40.1` điểm %** | Tải dồn theo giai đoạn, xem tệp `03` |

> Quỹ `592.50 h` dựa trên giả định `16 h` rảnh/tuần (tệp `01`). Ma trận 5 giai đoạn bên dưới là phân tích `v1.x` với quỹ `100 h/người`, giữ để truy vết; số hiện hành ở tệp `03_danh_gia_va_can_bang_nguon_luc.md`.

**b) Ma trận phân bổ Demand (h) & Utilization (%) theo 05 Giai đoạn × 05 Vai trò (Trước cân bằng):**

| Giai đoạn | PM *(Avail)* | BA *(Avail)* | DEV1 *(Avail)* | DEV2 *(Avail)* | QA *(Avail)* | Tổng E (h) |
| :--- | :---: | :---: | :---: | :---: | :---: | ---: |
| **`1.1` Khởi tạo & Phạm vi** *(W1–2)* | **33.41** *(20.00 – 167.1%)* | 16.99 *(20.00 – 85.0%)* | 15.38 *(20.00 – 76.9%)* | 6.77 *(20.00 – 33.9%)* | 2.81 *(20.00 – 14.1%)* | **75.36** |
| **`1.2` Khảo sát & Thiết kế** *(W3–4)* | 3.13 *(20.00 – 15.7%)* | **37.39** *(20.00 – 187.0%)* | 11.78 *(20.00 – 58.9%)* | **22.47** *(20.00 – 112.4%)* | 0.00 *(20.00 – 0.0%)* | **74.82** |
| **`1.3` Dữ liệu & Xây dựng** *(W5–8)* | 1.10 *(40.00 – 2.8%)* | 4.95 *(40.00 – 12.4%)* | **54.87** *(40.00 – 137.2%)* | **62.39** *(40.00 – 156.0%)* | 4.95 *(40.00 – 12.4%)* | **128.23** |
| **`1.4` Kiểm thử & Pilot** *(W9–10)* | 4.38 *(20.00 – 21.9%)* | 2.56 *(20.00 – 12.8%)* | 7.37 *(20.00 – 36.9%)* | 7.37 *(20.00 – 36.9%)* | **49.97** *(20.00 – 249.9%)* | **71.51** |
| **`1.5` Tài liệu & Bàn giao** *(W11–12)* | 14.00 *(20.00 – 70.0%)* | **21.44** *(20.00 – 107.2%)* | 4.56 *(20.00 – 22.8%)* | 4.56 *(20.00 – 22.8%)* | 5.55 *(20.00 – 27.8%)* | **50.18** |
| **Tổng cộng (12 tuần)** | **56.02** *(56.0%)* | **83.33** *(83.3%)* | **93.96** *(94.0%)* | **103.56** *(103.6%)* | **63.28** *(63.3%)* | **400.00** |

**Nhận xét quan trọng (đầu vào trực tiếp cho `03_danh_gia_va_can_bang_nguon_luc.md`):**

- **Quá tải toàn cục:** `DEV2` chạm **`103.6%`** (vượt trần `3.56 h`) và `DEV1` sát trần **`94.0%`**, trong khi `PM` (`56.0%`) và `QA` (`63.3%`) còn dư tổng cộng `80.70 h`.
- **Quá tải cục bộ theo giai đoạn (Peak Load):**
  - GĐ `1.3` (Tuần 5–8): `DEV2` (`156.0%`) và `DEV1` (`137.2%`) gánh gần như toàn bộ khối lượng lập trình trong khi `PM`, `BA`, `QA` chỉ dùng `< 13%` quỹ giờ của giai đoạn này.
  - GĐ `1.4` (Tuần 9–10): `QA` dồn tải tới **`249.9%`** nếu để toàn bộ `1.4.1`–`1.4.3` sang Tuần 9 mới bắt đầu.
  - GĐ `1.1`, `1.2`, `1.5`: Xuất hiện đỉnh tải cục bộ ở `PM` (`167.1%` GĐ `1.1`) và `BA` (`187.0%` GĐ `1.2`, `107.2%` GĐ `1.5`).
- **Hướng cân bằng bắt buộc ở tệp `03`:** Áp dụng đồng thời **Resource Smoothing** (khởi động sớm `1.3.2` từ cuối Tuần 4, viết Test Plan/Test Cases `1.4.1` ngay ở Tuần 7–8, soạn khung HDSD/báo cáo `1.5.1`–`1.5.2` song song Tuần 9–10) và **điều chuyển hỗ trợ chéo RACI** (`PM` có điểm `K5=3.5`, `K6=3.5` và `QA` có `K3=4.0`, `K5=3.5` tham gia hỗ trợ `1.3.2`, `1.3.5`/`1.3.6`, dữ liệu mẫu và kiểm thử đơn vị) để đưa toàn bộ 05 thành viên về mức **`≤ 100%`** và thu hẹp chênh lệch Max–Min về **`≤ 20%`**.

### 5.3. Phân tích độ bất định và top gói rủi ro

**Top 07 gói có `σ` cao nhất:**

| Hạng | WBS | Gói công việc | E (h) | σ (h) | P/O | Độ tin cậy | Lý do chính |
| :-: | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| 1 | `1.3.3` | Module nhận diện khuôn mặt F5 | 25.52 | 2.97 | 2.00 | Thấp | Phụ thuộc chất lượng ảnh/ánh sáng và thư viện AI |
| 2 | `1.3.5` | Backend/API F1–F4, F7–F9 | 25.52 | 2.97 | 2.00 | Trung bình | Khối lượng API lớn nhất, nhiều phân hệ |
| 3 | `1.3.4` | Module vân tay & Simulator F6 | 20.18 | 2.37 | 2.00 | Thấp | SDK chưa quen, skill gap `K4 = 2.0/5` |
| 4 | `1.3.6` | Giao diện người dùng GV & QTV | 20.18 | 2.37 | 2.00 | Trung bình | ~12 màn hình, phụ thuộc API |
| 5 | `1.3.7` | Tích hợp toàn hệ thống & Code Review | 16.62 | 2.37 | 2.33 | Thấp | Tích hợp 05 thành phần, lỗi khó lường |
| 6 | `1.5.2` | Báo cáo tổng kết & Slide | 20.18 | 2.37 | 2.00 | Trung bình | Phụ thuộc số liệu kiểm thử/Pilot |
| 7 | `1.1.4` | WBS 3 cấp & Từ điển WBS | 18.10 | 2.08 | 2.00 | Trung bình | 28 gói, cần đồng bộ nhiều tệp |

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
4. **Giữ mốc đóng băng:** `Feature Freeze` `31/01/2027` (cuối Tuần 8), `Code Freeze` `10/02/2027` (sau tích hợp `1.3.7`). Không nhận thêm tính năng sau `1.3.7` để bảo vệ `1.4` và `1.5`.
5. **Quản lý dự phòng tập trung:** Chỉ `PM` được duyệt sử dụng `Contingency Reserve`; ghi rõ lý do, số giờ và gói WBS bị ảnh hưởng.
6. **Cắt giảm phương án nếu cần:** Nếu `P90` hoặc dự phòng bị vượt, ưu tiên cắt các tính năng *Đề xuất* (Audit Log, nhập CSV, cảnh báo nâng cao) qua CR – không cắt các luồng lõi `F1`–`F9`.
7. **Cập nhật tệp `05`:** Dùng tổng `E` theo vai trò/giai đoạn trong tài liệu này để điền bảng chi phí nhân công và tính `BAC`.

---

## 6. TÀI NGUYÊN PHI NHÂN SỰ VÀ DỰ TOÁN QUY ĐỔI TỪ PERT (LIÊN KẾT TỆP 05)

Để đáp ứng đầy đủ tiêu chí tách bạch **nguồn lực nhân sự** và **tài nguyên phi nhân sự + dự toán** (`C04` trong Checklist Task 03) và cung cấp trực tiếp số liệu hoàn thiện cho `05_du_toan_chi_phi_va_ha_tang.md`, mục này tổng hợp tài nguyên phi nhân sự và quy đổi chi phí từ Bảng 2.6/5.2.

### 6.1. Tổng hợp tài nguyên phi nhân sự theo RBS-2 và RBS-3

| Nhóm RBS | Hạng mục tài nguyên phi nhân sự | Gói WBS sử dụng | Định lượng & Đơn vị | Chi phí tiền mặt dự kiến *(theo tệp `05`)* |
| :-: | :--- | :--- | :--- | :---: |
| **RBS-2.1** | Laptop cá nhân của 05 thành viên *(máy trạm DEV1, DEV2, QA, PM, BA)* | Toàn bộ `1.1.1`–`1.5.4` | `05` máy *(tối thiểu 8 GB RAM; khuyến nghị 16 GB cho DEV/QA)* | `0 VNĐ` *(tận dụng máy cá nhân)* |
| **RBS-2.2** | Tài nguyên Cloud GPU dự phòng *(Google Colab / Kaggle Free Tier)* | `1.2.3`, `1.3.3`, `1.4.3` *(nếu cần)* | `0–15` giờ GPU miễn phí *(chỉ dùng nếu máy cá nhân không đủ tải)* | `0 VNĐ` |
| **RBS-2.3** | Thiết bị sinh trắc học: `01` Camera/Webcam `≥720p` + `01` Đầu đọc vân tay USB có SDK | `1.2.3`, `1.3.1`, `1.3.3`, `1.3.4`, `1.4.3`, `1.4.5`, `1.5.4` | `01` Camera + `01` Đầu đọc vân tay *(kèm Simulator dự phòng `GĐ-02`)* | **KB1 (mượn):** `0 VNĐ`<br>**KB2 (tự mua):** `~250.000 – 1.592.500 VNĐ` |
| **RBS-3.1–3.3** | Phần mềm QLDA (Git/GitHub Projects), IDE, Thư viện AI mã nguồn mở, SDK vân tay, Backend/Frontend/CSDL | `1.1.1`–`1.5.4` | `05` tài khoản GitHub + stack mã nguồn mở chạy local/LAN (`< 500 MB` CSDL) | `0 VNĐ` *(100% mã nguồn mở/miễn phí)* |
| **RBS-3.4** | Bộ dữ liệu ảnh khuôn mặt & mẫu vân tay thử nghiệm có đồng thuận + Seed Data | `1.3.1`, `1.3.2`, `1.4.1`, `1.4.3`, `1.4.5` | `20–30` tình nguyện viên, `< 1 GB` lưu nội bộ *(tuyệt đối không lên GitHub)* | `~30.000 – 50.000 VNĐ` *(in phiếu đồng thuận nếu bản giấy)* |
| **RBS-4.1** | In ấn báo cáo (`baocao_doan.pdf`) & hậu cần chạy Pilot Test | `1.4.5`, `1.5.2`, `1.5.4` | `01` bộ báo cáo + `01` buổi Pilot lớp mẫu | `~50.000 – 200.000 VNĐ` |

### 6.2. Quy đổi chi phí nhân công PERT theo 05 giai đoạn × 05 vai trò

Áp dụng đúng bảng đơn giá giờ công quy đổi giả định tại Mục 3.1 của `05_du_toan_chi_phi_va_ha_tang.md`: **`PM = 60.000`**, **`BA = 55.000`**, **`DEV1 = 65.000`**, **`DEV2 = 60.000`**, **`QA = 50.000`** VNĐ/giờ công *(phục vụ thực hành lập dự toán CNTT, không chi tiền mặt)*:

| Giai đoạn WBS | Tuần | PM *(60k/h)* | BA *(55k/h)* | DEV1 *(65k/h)* | DEV2 *(60k/h)* | QA *(50k/h)* | Tổng giờ PERT (h) | Thành tiền quy đổi (VNĐ) |
| :--- | :-: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **1.1 Khởi tạo & Phạm vi** | 1–2 | 33.41 h | 16.99 h | 15.38 h | 6.77 h | 2.81 h | **75.36** | **4.485.450** |
| **1.2 Khảo sát & Thiết kế** | 3–4 | 3.13 h | 37.39 h | 11.78 h | 22.47 h | 0.00 h | **74.82** | **4.358.150** |
| **1.3 Dữ liệu & Xây dựng** | 5–8 | 1.10 h | 4.95 h | 54.87 h | 62.39 h | 4.95 h | **128.23** | **7.895.700** |
| **1.4 Kiểm thử & Pilot** | 9–10 | 4.38 h | 2.56 h | 7.37 h | 7.37 h | 49.97 h | **71.51** | **3.823.350** |
| **1.5 Tài liệu & Bàn giao** | 11–12 | 14.00 h | 21.44 h | 4.56 h | 4.56 h | 5.55 h | **50.18** | **2.866.700** |
| **Tổng cộng Baseline (C)** | **1–12** | **56.02 h**<br>*(3.361.200 đ)* | **83.33 h**<br>*(4.583.150 đ)* | **93.96 h**<br>*(6.107.400 đ)* | **103.56 h**<br>*(6.213.600 đ)* | **63.28 h**<br>*(3.164.000 đ)* | **400.00** | **23.429.350** |

### 6.3. Tổng hợp dự toán ngân sách dự án (BAC)

| Thành phần ngân sách *(khớp Mục 4.3 tệp `05`)* | Phân loại | Giá trị / Công thức | Ghi chú |
| :--- | :---: | :--- | :--- |
| **A. Chi phí trực tiếp cơ sở** *(Thiết bị, in ấn, Pilot)* | Tiền mặt | **KB1:** `80.000 – 250.000 VNĐ`<br>**KB2:** `330.000 – 1.750.000 VNĐ` | Chốt theo kết quả chọn thiết bị ở `1.2.3` |
| **B. Hạ tầng phần mềm, Cloud & dữ liệu** | Tiền mặt | **`0 VNĐ`** | 100% mã nguồn mở, máy cá nhân, lưu nội bộ |
| **C. Chi phí nhân công quy đổi (28 gói WBS)** | Quy đổi học phần | **`23.429.350 VNĐ`** *(400.00 h)* | Tính từ Bảng 6.2 |
| **D. Quỹ dự phòng rủi ro (`Contingency Reserve – 15%`)** | Tách riêng | - Dự phòng tiền mặt (`15% × A`): `12.000–37.500 đ` (KB1) \| `49.500–262.500 đ` (KB2)<br>- Dự phòng nhân công (`15% × C`): **`3.514.403 VNĐ`** *(60.00 h)* | Theo `RBS-4.3` (dải `10%–20%`) |
| **E1. Tổng thực chi tiền mặt dự kiến (`A + B + 15%×A`)** | **Tiền mặt** | **KB1:** `92.000 – 287.500 VNĐ` *(~18k–58k/người)*<br>**KB2:** `379.500 – 2.012.500 VNĐ` *(~76k–403k/người)* | Chia đều `20%/thành viên` theo `danhsachnhom.md` |
| **E2. Tổng ngân sách quy đổi hoàn thành (`BAC = E1 + 1.15×C`)** | **Tổng BAC** | **KB1:** **`~27.035.753 – 27.231.253 VNĐ`**<br>**KB2:** **`~27.323.253 – 28.956.253 VNĐ`** | Đã bao gồm `26.943.753 VNĐ` nhân công có dự phòng (`460.00 h`) |

---

## 7. KẾT LUẬN VÀ KHUYẾN NGHỊ

### 7.1. Kết quả chính

- **28/28 gói WBS Cấp 3** đã được ước lượng PERT đầy đủ, mỗi gói gắn với **01 Issue**, kèm phân rã tường minh sang **05 vai trò × 05 giai đoạn** (Bảng 2.6 & 5.2) và **cảnh báo rủi ro tiến độ** (`06` gói mức `🔴 Cao`, `08` gói `🟡 Trung bình`, `14` gói `🟢 Thấp`).
- **Baseline P50** = **400.00 h**; **σ** = **9.71 h**; **P90** = **412.45 h**.
- **Contingency Reserve 15%** = **60.00 h**, tách riêng; **tổng có dự phòng** = **460.00 h**.
- Tổng nỗ lực bằng **77.6%** quỹ giờ khả dụng `592.50 h`; biên an toàn còn **132.50 h**.
- **Việc ẩn** chiếm **83.67 h** (20.9% baseline), đã nhúng vào các gói và không cộng trùng.
- **Dự toán quy đổi:** Chi phí nhân công Baseline `C = 23.429.350 VNĐ` (`26.943.753 VNĐ` có dự phòng 15%); tổng thực chi tiền mặt dự kiến `92k–287.5k VNĐ` (KB1) hoặc `379.5k–2.012.5k VNĐ` (KB2).

### 7.2. Đánh giá tính khả thi

- **Khả thi về tổng quỹ giờ nhóm** (`80.0%` Baseline) nếu giữ đúng phạm vi `F1`–`F9` và không phát sinh tính năng ngoài kế hoạch.
- **Rủi ro chính** nằm ở `1.3.3`–`1.3.7` (AI, SDK vân tay, Backend, UI, tích hợp) và `1.5.2` (báo cáo/slide) — là 06 gói có `σ ≥ 2.37 h` và gắn trực tiếp với skill gap `K4`.
- **Quá tải cần xử lý ngay tại tệp `03`:** Trước cân bằng, **`DEV2` quá tải toàn dự án (`103.6%`)**, `DEV1` sát trần (`94.0%`) và có đỉnh tải cục bộ lớn ở GĐ `1.3` (`DEV1`/`DEV2`) và GĐ `1.4` (`QA`). Cần san tải và giãn tiến độ nội bộ trong `03_danh_gia_va_can_bang_nguon_luc.md`.
- **Biên an toàn vừa phải:** Nếu dùng hết dự phòng, nhóm chạm `77.6%` quỹ giờ (còn `132.50 h`). Cần theo dõi hàng tuần và chuẩn bị phương án cắt giảm tính năng *Đề xuất* qua CR.

### 7.3. Khuyến nghị

1. **Chuyển số liệu Bảng 2.6 & 5.2 sang Đợt 3 (`03_danh_gia_va_can_bang_nguon_luc.md`)** để PM thực hiện cân bằng tải (`Resource Leveling` / `Resource Smoothing`), xử lý triệt để điểm quá tải `DEV2 = 103.6%` và các đỉnh tải cục bộ theo giai đoạn.
2. **Cập nhật ngược `Estimate` (theo `E` PERT) và `Start/Target Date` sau cân bằng lên 28 GitHub Issues** theo mẫu tại Mục 8.1 và điền số `#Issue` thực tế vào cột `GitHub #`.
3. **Đã đồng bộ Bảng 6.2 & 6.3 sang `05_du_toan_chi_phi_va_ha_tang.md`** để hoàn thiện Cost Baseline (`C = 23.429.350 VNĐ`).
4. **Tái ước lượng** nhóm gói `1.3.x` sau khi chốt công nghệ/SDK ở `1.2.3`.
5. **Tự kiểm tra 15 tiêu chí Checklist Task 03** tại Đợt 4 (`04_checklist_kiem_tra_uoc_luong.md`) sau khi các tệp `01`, `02`, `03`, `05` hoàn tất.

---

## 8. PHỤ LỤC

### 8.1. Mẫu GitHub Issue

```markdown
---
title: "[WBS-1.3.3] Phát triển Module nhận diện khuôn mặt (F5)"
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

### 8.2. Ví dụ tính PERT

**Ví dụ 1 – Gói `1.3.3` (Module nhận diện khuôn mặt):**

```text
O = 17.80 h, M = 24.93 h, P = 35.61 h
E = (17.80 + 4×24.93 + 35.61) / 6 = 153.13 / 6 = 25.52 h
σ = (35.61 − 17.80) / 6 = 17.81 / 6 = 2.97 h
σ² = 2.9683² ≈ 8.8057
P90 = 25.52 + 1.2816 × 2.97 = 29.33 h
```

**Ví dụ 2 – Cộng dồn Milestone `1.3`:**

```text
ΣE = 10.98 + 9.20 + 25.52 + 20.18 + 25.52 + 20.18 + 16.62 = 128.20 h
Σσ² = 2.2014 + 2.2014 + 8.8057 + 5.6357 + 8.8057 + 5.6357 + 5.6357 = 38.9213
σ = sqrt(38.9213) = 6.2387 ≈ 6.24 h
P90 = 128.20 + 1.2816 × 6.2387 = 136.20 h
```

**Ví dụ 3 – Dự án:**

```text
ΣE = 75.38 + 74.79 + 128.20 + 71.52 + 50.11 = 400.00 h
Σσ² = 17.2592 + 12.1518 + 38.9213 + 15.0578 + 10.9043 = 94.2944
σ = sqrt(94.2944) = 9.7105 ≈ 9.71 h
P90 = 400.00 + 1.2816 × 9.7105 = 412.45 h
Contingency 15% = 400.00 × 0.15 = 60.00 h
Tổng có dự phòng = 400.00 + 60.00 = 460.00 h
```

### 8.3. Nhật ký phiên bản

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 11/12/2026 | Nguyễn Đăng Quyền (DEV1 – MSV `2451160818`) | Đợt 1: Khởi tạo khung tài liệu, ước lượng PERT 3 điểm cho 28 gói WBS Cấp 3 (`1.1.1`–`1.5.4`), Issue Register, Basis of Estimates, cộng dồn WP → Milestone → Dự án, bảng 08 nhóm việc ẩn và kiểm tra tổng tải. | Đã cập nhật lên `v1.1` |
| `v1.1` | 12/12/2026 | Nguyễn Duy Kiên (DEV2 – MSV `2451160799`) | Đợt 2: Hoàn thiện phần PERT còn lại — đồng bộ `Owner` theo RACI (`1.1.5`, `1.1.6`, `1.2.3`, `1.2.4`, `1.2.6`), bổ sung cột `P−O` & cờ cảnh báo rủi ro tiến độ (`C06`) trong Bảng 2.3, bổ sung Bảng 2.6 phân bổ 28 gói sang 05 vai trò, xây dựng Ma trận `05 Giai đoạn × 05 Vai trò` (`Mục 5.2`) làm đầu vào cân bằng tải cho tệp `03`, và bổ sung `Mục 6` tổng hợp tài nguyên phi nhân sự + quy đổi dự toán nhân công/BAC (`C04`) liên kết tệp `05`. | **Hoàn thiện Đợt 2** – *Chờ Đợt 3 cân bằng tải & nhóm rà soát* |

### 8.4. Xác nhận rà soát

| STT | Họ và tên | Vai trò | Trạng thái rà soát | Ngày xác nhận | Nội dung rà soát chính |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | PM | *[Chờ xác nhận]* | — | Nhận số liệu Mục 2.6 & 5.2 để cân bằng tải ở tệp `03`, kiểm tra tổng E & dự phòng 15% |
| 2 | Nguyễn Thị Ngọc Khánh | BA | *[Chờ xác nhận]* | — | Đối chiếu Basis of Estimates với khối lượng tài liệu `F1`–`F9` và quỹ giờ tệp `01` |
| 3 | Nguyễn Đăng Quyền | DEV1 | **Đã hoàn thiện Đợt 1** | 11/12/2026 | Lập bản thảo PERT 28 gói, kiểm tra `1.3.3`, `1.3.4`, `1.3.7` và skill gap `K4` |
| 4 | Nguyễn Duy Kiên | DEV2 | **Đã hoàn thiện Đợt 2 & xác nhận** | 12/12/2026 | Rà soát `1.1.5`, `1.2.5`, `1.3.2`, `1.3.5`, `1.3.6`, hoàn thiện phân bổ 5×5 vai trò×giai đoạn, cờ rủi ro `C06` và dự toán quy đổi liên kết tệp `05` |
| 5 | Nguyễn Thùy Dương | QA | *[Chờ xác nhận]* | — | Kiểm tra `1.4.1`–`1.4.5`, ngưỡng `MT1`/`MT2` và đồng bộ bảng chi phí sang tệp `05` |
| 6 | Đỗ Oanh Cường | GVHD | *[Chờ góp ý/duyệt]* | — | Góp ý phương pháp ước lượng và mức dự phòng |

### 8.5. Bảng đối chiếu yêu cầu nhiệm vụ

| Yêu cầu | Vị trí đáp ứng | Trạng thái |
| :--- | :--- | :-: |
| Ước lượng PERT cho 100% gói WBS Cấp 3 (`C01`) | Mục 2.3 – đủ 28 gói `1.1.1`–`1.5.4` | Đạt |
| Tính đủ việc ẩn: họp, làm sạch dữ liệu, tích hợp, test, sửa lỗi, báo cáo, slide (`C02`) | Mục 4.1–4.4 – HW-1…HW-8 (`83.67 h` nhúng trong Baseline) | Đạt |
| Loại trừ hoàn toàn Out-of-Scope (`C03`) | Mục 1.2, 2.5 – 0 gói ngoài phạm vi | Đạt |
| Tách bạch nguồn lực nhân sự & phi nhân sự + dự toán (`C04`) | Mục 2.3, 2.6, 6.1–6.3 – đồng bộ `01` & `05`, đơn vị thống nhất | Đạt |
| Ba số `O`, `M`, `P` thỏa `O ≤ M ≤ P`, đúng `E` và `σ` (`C05`) | Mục 1.4, 2.3, 2.5, 8.2 – 28/28 đạt | Đạt |
| Đánh dấu cảnh báo rủi ro tiến độ với gói bất định cao (`C06`) | Mục 2.3 (cột `P−O` & `Cảnh báo rủi ro`), Mục 5.3 – gắn cờ 06 gói `🔴 Cao` | Đạt |
| Cơ sở ước lượng rõ ràng (`C07`) | Mục 2.4 – 28 dòng Basis of Estimates | Đạt |
| Tách riêng dòng dự phòng `10%–20%` (`C08`) | Mục 3.4 – Contingency Reserve `15%` (`60.00 h` / `3.514.403 đ`) | Đạt |
| Mỗi gói khớp 1–1 với 01 Issue & cộng dồn WP → Milestone → Dự án | Mục 2.1, 2.2, 3.1–3.3, 8.1 | Đạt |
| Phân bổ 05 vai trò × 05 giai đoạn làm đầu vào đánh giá/cân bằng tải (`03`) | Mục 2.6, 5.1, 5.2 | Đạt |