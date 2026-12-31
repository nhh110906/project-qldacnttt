# 04. CHECKLIST TỰ KIỂM TRA LỊCH BIỂU DỰ ÁN (TASK 04)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Bài thực hành 04 (Task 04) – Lập lịch biểu dự án, mạng PDM và đường găng CPM
- **Người phụ trách tệp:** Nguyễn Thùy Dương (QA / Tester) – MSV `2451160764`
- **Tài liệu được kiểm tra (Audit Scope):**
  - `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` – WBS 28 gói công việc.
  - `02-github-projects/02_bang_anh_xa_wbs_issues.md` – ánh xạ WBS sang GitHub Issues.
  - `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` – Available Hours và lịch tuần thi.
  - `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` – Effort PERT và độ lệch chuẩn.
  - `03-uoc-luong-nguon_luc/03_danh_gia_va_can_bang_nguon_luc.md` – phân công sau cân bằng tải.
  - `04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md` – quy đổi Effort → Duration và quan hệ PDM.
  - `04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md` – tính CPM, đường găng và PERT–CPM.
- **Phiên bản tài liệu:** `v1.4 – Baseline Tết 21/02/2027 + buffer 7 ngày`
- **Ngày kiểm tra:** `30/12/2026`

> **Nguyên tắc tự kiểm tra:** Chỉ đánh dấu `[x]` khi có nội dung hoặc phép tính làm bằng chứng trong các tài liệu hiện có. Các tiêu chí liên quan đến biểu đồ Gantt, nén tiến độ, cập nhật Baseline và đồng bộ GitHub chưa có tài liệu/bằng chứng hoàn chỉnh thì giữ `[ ]`. Checklist này đánh giá tình trạng hồ sơ tại thời điểm lập, không mặc định rằng lịch biểu đã khả thi chỉ vì đã hoàn thành phép tính CPM.

---

## MỤC LỤC

1. Tổng quan kết quả tự kiểm tra
2. Checklist 20 tiêu chí kiểm tra lịch biểu (S01–S20)
   - Nhóm A — Đầu vào và độ bao phủ công việc
   - Nhóm B — Lịch làm việc và quy đổi thời lượng
   - Nhóm C — Quan hệ phụ thuộc PDM và tính toán CPM
   - Nhóm D — Đường găng, rủi ro và tính khả thi tiến độ
   - Nhóm E — Gantt, Baseline và đồng bộ quản lý
3. Bảng tổng hợp minh chứng và số liệu kiểm tra chéo
4. Các vấn đề cần khắc phục trước khi chốt lịch biểu
5. Xác nhận rà soát và nhật ký phiên bản

---

## 1. Tổng quan kết quả tự kiểm tra (Self-Audit Summary)

| Nhóm tiêu chí | Mã tiêu chí | Đã đạt `[x]` | Chưa hoàn tất `[ ]` | Trạng thái |
| :--- | :---: | ---: | ---: | :--- |
| A — Đầu vào và độ bao phủ công việc | `S01`–`S04` | 4/4 | 0 | Đạt |
| B — Lịch làm việc và quy đổi thời lượng | `S05`–`S08` | 4/4 | 0 | Đạt theo dữ liệu/giả định hiện có |
| C — PDM và tính toán CPM | `S09`–`S13` | 5/5 | 0 | Đạt về cấu trúc và phép tính đã ghi trong tệp 02 |
| D — Đường găng và tính khả thi | `S14`–`S16` | 3/3 | 0 | Baseline kết thúc `21/02/2027`, buffer `7 ngày`; tải `0` ô vượt trần |
| E — Gantt, Baseline và đồng bộ quản lý | `S17`–`S20` | 2/4 | 2 | `S17`–`S18` đạt; `S19`–`S20` chờ GitHub và ký xác nhận |
| **TỔNG CỘNG** | **`S01`–`S20`** | **18/20** | **2/20** | **Baseline Tết đạt tải; chờ GitHub và ký xác nhận** |

**Kết luận cập nhật:** Baseline bắt đầu `07/12/2026`, kết thúc `21/02/2027`, có buffer `7 ngày` đến `28/02/2027`. Capacity là `12 h/tuần`, W6/W12 `5.25 h`, W9 nghỉ Tết `0 h`. Ma trận phân bổ đính kèm 5 × 12 có `0` ô quá tải.

---

## 2. Checklist 20 tiêu chí kiểm tra lịch biểu (S01–S20)

### Nhóm A — Đầu vào và độ bao phủ công việc

- [x] **S01.** Lịch biểu được xây dựng trên WBS đã xác lập, không tự ý thêm hoặc bỏ gói công việc.
  - **Minh chứng:** `03_wbs_phan_ra_cong_viec.md` và `01_quan_he_phu_thuoc_va_thoi_luong.md` cùng xác định 05 giai đoạn (`1.1`–`1.5`) và 28 gói WBS Cấp 3 (`1.1.1`–`1.5.4`).
  - **Kết quả:** Bảng Duration và PDM có đủ 28 mã WBS; chưa ghi nhận gói ngoài phạm vi.

- [x] **S02.** Mã WBS và GitHub Issue được ánh xạ nhất quán để truy vết công việc.
  - **Minh chứng:** `02_bang_anh_xa_wbs_issues.md` và bảng quy đổi tại Mục 3 của `01_quan_he_phu_thuoc_va_thoi_luong.md`.
  - **Kết quả:** Các gói WBS được ánh xạ với Issues `#2`–`#30`; riêng gói `1.1.5` được thể hiện qua hai Issue `#5` và `#6` (phần RACI/CR và QA Gate).

- [x] **S03.** Effort dùng để tính Duration được kế thừa từ bảng PERT, không tự ước lượng lại trong tài liệu lịch biểu.
  - **Minh chứng:** `02_bang_uoc_luong_pert_wbs.md`, Mục 2.3 và `01_quan_he_phu_thuoc_va_thoi_luong.md`, Mục 3.
  - **Kết quả:** Tổng Effort của 28 gói là `400.00 h`; bảng Duration nêu rõ lấy `E` từ PERT.

- [x] **S04.** Người thực hiện trực tiếp của từng gói được lấy theo phương án cân bằng nguồn lực Task 03.
  - **Minh chứng:** `03_danh_gia_va_can_bang_nguon_luc.md`, Mục 3.4 và 7.2; đối chiếu cột “Phụ trách trực tiếp sau cân bằng” tại Mục 3 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`.
  - **Ghi chú:** Các điểm cần xác nhận còn treo trong Task 03 (nếu có) vẫn phải được xử lý trước khi coi lịch biểu là Baseline chính thức.

### Nhóm B — Lịch làm việc và quy đổi thời lượng

- [x] **S05.** Có mốc bắt đầu, hạn mục tiêu và tổng khung thời gian dự án rõ ràng.
  - **Minh chứng:** Mục đầu tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`.
  - **Kết quả:** Ngày bắt đầu `07/12/2026`; Baseline kết thúc `21/02/2027`; hạn mục tiêu `28/02/2027`; buffer `7 ngày`.

- [x] **S06.** Lịch làm việc có xét tuần bình thường và tuần thi/bận, không giả định năng lực thành viên không đổi trong toàn dự án.
  - **Minh chứng:** Mục 2.1–2.2 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`, kế thừa `Focus Factor = 0.75` và lịch tuần thi từ Task 03.
  - **Kết quả:** Tuần 6 (`11/01–17/01/2027`) và Tuần 12 (`22/02–28/02/2027`) được đánh dấu là tuần thi/bảo vệ; công suất tuần thi thấp hơn tuần bình thường.
  - **Lưu ý:** Vị trí tuần thi đang là giả định kế thừa từ Task 03; cần xác nhận lại khi có lịch thi chính thức.

- [x] **S07.** Công thức quy đổi Effort sang Duration được nêu rõ và áp dụng thống nhất.
  - **Minh chứng:** Mục 2.3 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`.
  - **Công thức:** `D_tuần = E_gói / Tổng giờ khả dụng mỗi tuần của các thành viên trực tiếp`; `D_ngày = ceil(D_tuần × 7)`.
  - **Kết quả:** Dùng ngày lịch và làm tròn lên; không lấy `E / 8 giờ/ngày`.

- [x] **S08.** Duration của 28 gói WBS có bảng tổng hợp và thể hiện các gói bị ảnh hưởng bởi tuần thi.
  - **Minh chứng:** Mục 3 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`.
  - **Kết quả:** Có đủ 28 dòng; tổng Effort `400.00 h`. Các gói được đánh dấu giao thoa tuần thi gồm `1.3.3`–`1.3.6` (Tuần 6) và `1.5.2`–`1.5.4` (Tuần 12).

### Nhóm C — Quan hệ phụ thuộc PDM và tính toán CPM

- [x] **S09.** Mỗi gói công việc có quan hệ tiền nhiệm phù hợp; có giải thích cho các quan hệ đặc biệt.
  - **Minh chứng:** Mục 4 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`.
  - **Kết quả:** Bảng PDM thể hiện Predecessor, loại quan hệ FS/SS/FF và Lead/Lag cùng lý do kỹ thuật.

- [x] **S10.** Mạng công việc không có chu trình và không có nút trung gian bị cô lập.
  - **Minh chứng:** Mục 5.1 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`.
  - **Kết quả được tài liệu ghi nhận:** 0 vòng lặp; `1.1.1` là gói đầu duy nhất không có tiền nhiệm; `1.5.4` là gói cuối duy nhất không có kế tiếp; các gói trung gian đều có tiền nhiệm và kế tiếp.

- [x] **S11.** Phép tính CPM được áp dụng đúng quy tắc duyệt xuôi và duyệt ngược, có xét các quan hệ PDM.
  - **Minh chứng:** Mục 1 và 2 tệp `02_mang_cong_viec_va_duong_gang_cpm.md`.
  - **Kết quả:** Tài liệu nêu công thức Forward Pass, Backward Pass, `ES`, `EF`, `LS`, `LF`, `TF` và `FF`; bảng CPM có đủ 28 gói.

- [x] **S12.** Các giá trị CPM thỏa mãn điều kiện kiểm tra số học.
  - **Minh chứng:** Mục 2.3 tệp `02_mang_cong_viec_va_duong_gang_cpm.md`.
  - **Kết quả được tài liệu ghi nhận:** `EF = ES + D`, `LS = LF − D`, `TF = LS − ES = LF − EF ≥ 0` và `0 ≤ FF ≤ TF` đều đạt trên 28/28 gói.
  - **Lưu ý:** Khi thay đổi Duration hoặc quan hệ phụ thuộc trong bước nén tiến độ, phải tính lại toàn bộ các chỉ số; không sử dụng lại kết quả CPM cũ.

- [x] **S13.** Các nút hội tụ/phân nhánh quan trọng được kiểm tra bằng phép MAX/MIN.
  - **Minh chứng:** Mục 2.3 tệp `02_mang_cong_viec_va_duong_gang_cpm.md`.
  - **Kết quả:** Tài liệu có giải trình các nút `1.1.6`, `1.2.3`, `1.2.4`, `1.2.5`, `1.3.7`, `1.5.2` và `1.5.3`.

### Nhóm D — Đường găng, rủi ro và tính khả thi tiến độ

- [x] **S14.** Đường găng và các nhánh cận găng được xác định, có chỉ ra các gói có nguy cơ ảnh hưởng tiến độ.
  - **Minh chứng:** Mục 3.2 tệp `02_mang_cong_viec_va_duong_gang_cpm.md`.
  - **Kết quả:** Đường găng được tính lại sau quan hệ FF cố định; chuỗi chính là `1.1.1 → 1.1.2 → 1.1.3 → 1.1.6 → 1.2.1 → 1.2.2 → 1.2.4 → 1.2.5 → 1.3.2 → 1.3.5 → 1.3.6 → 1.3.7 → 1.4.2 → 1.4.4 → 1.4.5 → 1.5.1 → 1.5.3 → 1.5.4`.

- [x] **S15.** Có phân tích bất định PERT–CPM tham khảo trên đường găng CPM thuần.
  - **Minh chứng:** Mục 4 tệp `02_mang_cong_viec_va_duong_gang_cpm.md`.
  - **Kết quả:** `σ_CP ≈ 5.24 ngày` trên đường găng CPM thuần; chỉ tham khảo, chưa phản ánh giới hạn nguồn lực.

- [x] **S16.** Lịch biểu đạt yêu cầu Capacity trong toàn bộ ma trận 5 × 12.
  - **Trạng thái:** Đạt – ma trận phân bổ đính kèm có **0 ô quá tải**.
  - **Minh chứng:** Tệp `03` Mục 4.2; trần W6/W12 `5.25 h`, W9 `0 h`, các tuần còn lại `12 h`.

### Nhóm E — Gantt, Baseline và đồng bộ quản lý

- [x] **S17.** Có biểu đồ Gantt thể hiện lịch bắt đầu/kết thúc của 28 gói.
  - **Trạng thái:** **Đạt.** Mermaid Gantt tại tệp `03` dùng start/target cố định; Tết W9 `0 h`.

- [x] **S18.** Lịch biểu đã được đối chiếu với Capacity và tải công việc.
  - **Trạng thái:** Đạt – ma trận phân bổ đính kèm có **0 ô vượt trần**.

- [ ] **S19.** Schedule Baseline, mốc kiểm soát và các trường tiến độ trên GitHub Projects đã được chốt/đồng bộ.
  - **Trạng thái:** Chưa đạt – chỉ có ảnh baseline/nhóm issue, chưa chứng minh lịch sau nén đã được đồng bộ.
  - **Điều kiện đóng:** Cập nhật các Issue tương ứng trên GitHub Project `#18`; kiểm tra ngày bắt đầu/kết thúc, Milestone, Estimate và phụ thuộc; lưu ảnh/bằng chứng Board hoặc Roadmap sau cập nhật.

- [ ] **S20.** Có biên bản rà soát, xác nhận của người phụ trách và nhật ký phiên bản cho lịch biểu cuối cùng.
  - **Trạng thái:** Chưa đạt – chưa có xác nhận cuối của PM/BA/DEV/QA sau nén.
  - **Điều kiện đóng:** PM và các thành viên liên quan rà soát lịch sau nén; ghi rõ người kiểm tra, ngày kiểm tra, phiên bản, các vấn đề còn tồn tại và trạng thái phê duyệt. Các giả định về tuần thi và năng lực phải được xác nhận hoặc tiếp tục gắn nhãn giả định.

---

## 3. Bảng tổng hợp minh chứng và kiểm tra chéo số liệu

| Hạng mục đối chiếu | Tài liệu nguồn | Giá trị ghi nhận | Kết quả kiểm tra |
| :--- | :--- | :---: | :--- |
| Số giai đoạn WBS | `03_wbs_phan_ra_cong_viec.md` | 05 giai đoạn | Khớp |
| Số gói WBS Cấp 3 | WBS và Task 04 tệp `01`, `02` | 28 gói | Khớp |
| Tổng Effort PERT | `02_bang_uoc_luong_pert_wbs.md` | `400.00 h` | Được kế thừa |
| Focus Factor | Task 03 tệp `01` | `0.75` | Được kế thừa |
| Khung thời gian Baseline | Task 04 tệp `01` | `07/12/2026–21/02/2027`, buffer đến `28/02/2027` | Có mốc rõ ràng |
| Tuần thi/bận | Task 03 và Task 04 tệp `01` | Tuần 6 và Tuần 12 | Đang là giả định cần xác nhận |
| Số gói có Duration | Task 04 tệp `01`, Mục 3 | 28/28 | Đạt |
| Số gói có quan hệ PDM | Task 04 tệp `01`, Mục 4 | 28/28 | Đạt |
| Kiểm tra DAG | Task 04 tệp `01`, Mục 5.1 | 0 vòng lặp theo tài liệu | Đạt theo kết quả đã ghi |
| Kiểm tra CPM | Task 04 tệp `02`, Mục 2.2 | 28/28 dòng đạt các điều kiện số học | Đạt theo kết quả đã ghi |
| Số đường găng | Task 04 tệp `02`, Mục 3.2 | Chuỗi `1.1.1 → 1.1.2 → 1.1.3 → 1.1.6 → 1.2.1 → 1.2.2 → 1.2.4 → 1.2.5 → 1.3.2 → 1.3.5 → 1.3.6 → 1.3.7 → 1.4.2 → 1.4.4 → 1.4.5 → 1.5.1 → 1.5.3 → 1.5.4` | Đã xác định |
| Đường găng mới | Task 04 tệp `02` | `1.1.1 → 1.1.2 → 1.1.3 → 1.1.6 → 1.2.1 → 1.2.2 → 1.2.4 → 1.2.5 → 1.3.2 → 1.3.5 → 1.3.6 → 1.3.7 → 1.4.2 → 1.4.4 → 1.4.5 → 1.5.1 → 1.5.3 → 1.5.4` | Đã tính lại |
| Schedule Baseline hiện hành | Tệp `03` | `2026-12-07 → 2027-02-21`, buffer `7 ngày` | Ma trận `0` ô quá tải |
| Gantt sau tối ưu | Tệp Task 04 `03` | Đã có Mermaid Gantt 28 gói + 2 ảnh Roadmap (`roadmap_baseline.png`, `roadmap_critical_path.png`) | Đạt biểu đồ; ảnh Roadmap chờ chụp lại |
| Schedule Baseline cuối cùng | Tệp Task 04 `03` và GitHub Project `#18` | Chờ cập nhật ngày và nhãn `critical-path` | Chưa đồng bộ |

---

## 4. Các vấn đề cần khắc phục trước khi chốt lịch biểu

| STT | Vấn đề | Mức độ | Công việc cần thực hiện | Người/nhóm phối hợp |
| :-: | :--- | :---: | :--- | :--- |
| 1 | Ma trận tải đính kèm đạt `0` ô vượt trần | **Đã đạt** | Giữ nguyên phân bổ snapshot và kiểm tra lại khi đổi lịch | PM, DEV, QA |
| 2 | Nghỉ Tết W9 làm trống `0 h` | Cao | Xác nhận không dồn công việc vào W9 và điều chỉnh trước/sau Tết | Cả nhóm |
| 3 | Ảnh Roadmap còn theo lịch cũ | Cao | Cập nhật ngày trên GitHub rồi chụp lại | PM |
| 4 | Nguy cơ lịch sau nén vượt năng lực thành viên | Cao | Đối chiếu tải theo tuần/giai đoạn với Task 03; không để `Utilization > 100%` | PM, BA, QA |
| 5 | Tuần thi đang dựa trên giả định | Trung bình | Xác nhận lịch thi thực tế; nếu khác Tuần 6/Tuần 12 thì cập nhật Duration và CPM | Cả nhóm |
| 6 | GitHub Projects chưa có minh chứng đồng bộ lịch sau tối ưu | Trung bình | Cập nhật Start Date, Target Date, Estimate, Milestone và kiểm tra lại Issue | PM, người phụ trách Issue |

**Thứ tự ưu tiên:** (1) giữ ma trận phân bổ snapshot; (2) xác nhận CPM và buffer; (3) đồng bộ GitHub Projects; (4) ký xác nhận Baseline.

---

## 5. Xác nhận rà soát và nhật ký phiên bản

### 5.1. Xác nhận rà soát

| Vai trò | Người rà soát | Nội dung xác nhận | Trạng thái |
| :--- | :--- | :--- | :--- |
| PM | Nguyễn Huy Hoàng | Xác nhận mạng PDM, phương án nén, Gantt và Schedule Baseline | `[ ] hoàn thành` |
| BA | Nguyễn Thị Ngọc Khánh | Rà soát tính đầy đủ của công việc, mốc bàn giao và phụ thuộc nghiệp vụ | `[ ] hoàn thành` |
| DEV1 | Nguyễn Đăng Quyền | Rà soát phụ thuộc kỹ thuật, Duration và phương án Fast Tracking/Crashing | `[ ] hoàn thành` |
| DEV2 | Nguyễn Duy Kiên | Rà soát khả năng triển khai song song và giới hạn nguồn lực kỹ thuật | `[ ] hoàn thành` |
| QA | Nguyễn Thùy Dương | Kiểm tra tính nhất quán, minh chứng CPM và điều kiện nghiệm thu lịch biểu | `[ ] hoàn thành` |

### 5.2. Nhật ký phiên bản

| Phiên bản | Ngày | Người thực hiện | Nội dung cập nhật | Trạng thái |
| :---: | :---: | :--- | :--- | :--- |
| `v1.0` | `22/12/2026` | Nguyễn Thùy Dương (QA) | Lập checklist 20 tiêu chí kiểm tra lịch biểu; đối chiếu WBS, Duration, PDM, CPM, đường găng và các nội dung còn thiếu để chốt Schedule Baseline. | Dự thảo – chờ nhóm rà soát |
| `v1.4` | `31/12/2026` | Nhóm `nhom4-66httt1` | **Baseline Tết:** kết thúc `21/02/2027`, buffer `7 ngày`, 12 h/tuần, W6/W12 `5.25 h`, W9 `0 h`; ma trận đính kèm có `0` ô quá tải. | **18/20 đạt** |

---

**Kết luận:** Baseline hiện hành kết thúc `21/02/2027`, có buffer `7 ngày` đến `28/02/2027`. Capacity là `12 h/tuần`, W6/W12 `5.25 h`, W9 `0 h`. Ma trận phân bổ đính kèm `5 × 12` có `0` ô quá tải; S16/S18 đạt. `σ_CP ≈ 5.24 ngày` (CPM thuần) chỉ để tham khảo, chưa phản ánh giới hạn nguồn lực.