# NHIỆM VỤ 03 (TASK 03): ƯỚC LƯỢNG NGUỒN LỰC VÀ ĐÁNH GIÁ NGUỒN LỰC DỰ ÁN NCKH

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Đầu vào bắt buộc:**
  - Hồ sơ Phạm vi dự án từ Nhiệm vụ 01 (`<ten-nhom>-<ten-lop>/projects/01-nckh/01-pham-vi-du-an/`): cây WBS 3 cấp, từ điển WBS và ma trận RACI.
  - Danh sách GitHub Issues, Milestones, `Assignees`, `Start Date`, `Target Date` và `Estimate` sơ bộ từ Nhiệm vụ 02 (`<ten-nhom>-<ten-lop>/projects/01-nckh/02-github-projects/`).
- **Môi trường thực hiện:** Tiếp tục làm việc trên **kho Fork và nhánh riêng hiện có của nhóm** (`<ten-nhom>-<ten-lop>`), không tạo kho Fork mới, không commit vào nhánh `main`.
- **Yêu cầu cốt lõi:** Thực hiện ước lượng định lượng đầy đủ nguồn lực (nhân lực và phi nhân lực) cho 100% gói công việc WBS Cấp 3 bằng phương pháp chuẩn (Bottom-Up + PERT), tiến hành đánh giá tính khả thi/cân bằng tải nguồn lực, tự rà soát theo Checklist 15 tiêu chí và cập nhật đồng bộ lại `Estimate`/`Target Date` lên GitHub Projects; 100% thành viên phải có ít nhất 01 commit mang mã `[task03]` bằng tài khoản GitHub cá nhân.

---

## Phần 1. Quy Chuẩn Ước Lượng Nguồn Lực (Resource Estimation)

### 1.1. Phân loại nguồn lực theo Cấu trúc phân rã nguồn lực (RBS)
Nhóm phải nhận diện và ước lượng đầy đủ cả **4 nhóm nguồn lực** phục vụ đề tài NCKH:

| Nhóm nguồn lực (RBS) | Thành phần cần liệt kê và định lượng | Đơn vị đo khuyến nghị |
| :--- | :--- | :--- |
| **1. Nhân lực (Human Resources)** | Vai trò dự án (PM, BA, Researcher/AI, Backend, Frontend, QA), mức thành thạo kỹ năng (thang 1–5), quỹ thời gian khả dụng theo tuần (đã trừ lịch học/thi) và hệ số hiệu suất thực tế (`Focus Factor`: 0.70–0.80). | Giờ công (`person-hours`) |
| **2. Hạ tầng tính toán & Thiết bị (Hardware / Compute)** | Cấu hình máy tính cá nhân (CPU, RAM, GPU), tài nguyên Cloud/GPU (Google Colab, Kaggle, VPS, Database hosting), thiết bị đo/thu thập dữ liệu (nếu có). | Giờ GPU / GB RAM / Tháng thuê |
| **3. Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)** | IDE, công cụ quản lý dự án, thư viện mã nguồn mở, API bên thứ ba (LLM API, bản đồ, lưu trữ...), nguồn bộ dữ liệu NCKH (Dataset công khai hay tự thu thập/gán nhãn). | Số lượng tài khoản / Token / Dung lượng (GB) |
| **4. Ngân sách & Dự phòng (Budget & Contingency)** | Chi phí trực tiếp (Cloud, API, tên miền, khảo sát/in ấn), chi phí nhân công quy đổi giả định theo vai trò (để thực hành lập dự toán CNTT) và khoản dự phòng rủi ro ước lượng (**Contingency Reserve**: 10%–20%). | VNĐ (hoặc USD quy đổi VNĐ) |

### 1.2. Phương pháp ước lượng bắt buộc (Bottom-Up + PERT 3 điểm)
Mỗi gói công việc ở **WBS Cấp 3** (khớp 1-1 với `#Issue` trên GitHub Projects) bắt buộc được ước lượng theo **3 điểm (Three-Point Estimation / PERT)**:

- `O` *(Optimistic)*: Nỗ lực ước lượng trong điều kiện thuận lợi nhất (giờ công).
- `M` *(Most Likely)*: Nỗ lực ước lượng khả dĩ nhất trong điều kiện thực tế (giờ công).
- `P` *(Pessimistic)*: Nỗ lực ước lượng khi gặp rủi ro kỹ thuật/trở ngại (giờ công).
- **Ràng buộc hợp lệ:** `O <= M <= P` và ghi rõ **Cơ sở ước lượng (Basis of Estimates)** (ví dụ: số lượng API, số trang tài liệu, kích thước tập dữ liệu, kinh nghiệm từ bài tập trước).
- **Công thức tính giá trị kỳ vọng (`E`) và độ lệch chuẩn (`sigma`):**
  ```text
  E     = (O + 4*M + P) / 6       (Giờ công kỳ vọng)
  sigma = (P - O) / 6             (Mức độ bất định; sigma càng lớn thì rủi ro trễ hạn càng cao)
  ```
- **Tổng hợp từ dưới lên (Bottom-Up):** Cộng dồn `E` từ từng gói công việc WBS Cấp 3 lên WBS Cấp 2 (Milestone) và toàn dự án, sau đó tách riêng dòng **Quỹ dự phòng rủi ro (10%–20% tổng `E`)** để ra tổng nỗ lực dự kiến.

---

## Phần 2. Quy Chuẩn Đánh Giá Nguồn Lực (Resource Assessment)

Sau khi hoàn tất ước lượng nhu cầu (**Demand**), nhóm tiến hành đối chiếu với năng lực cung ứng thực tế (**Capacity**) trên **4 trục đánh giá bắt buộc**:

### 2.1. Đánh giá cân bằng tải và mức độ sử dụng nhân lực (Capacity vs. Demand)
Tính toán cho từng thành viên theo từng giai đoạn (Milestone) và toàn dự án:

```text
Quỹ giờ khả dụng thực tế (Available Hours) = (Số tuần thực hiện) x (Số giờ rảnh/tuần) x Focus_Factor (0.7 - 0.8)
Hệ số sử dụng nguồn lực (Utilization %)    = (Tổng giờ ước lượng E được giao / Available Hours) x 100%
```

| Ngưỡng `Utilization (%)` | Phân loại trạng thái | Hành động kỹ thuật bắt buộc |
| :---: | :--- | :--- |
| `< 60%` | Dư tải (`Under-utilized`) | Xem xét phân bổ thêm công việc hỗ trợ thành viên đang quá tải. |
| `60% – 85%` | Tối ưu / An toàn (`Optimal`) | Giữ nguyên kế hoạch phân công. |
| `86% – 100%` | Cận biên (`High Risk`) | Theo dõi sát tiến độ; không giao thêm việc phát sinh. |
| `> 100%` | **Quá tải (`Over-allocated`)** | **Bắt buộc điều chỉnh** bằng kỹ thuật cân bằng nguồn lực (**Resource Leveling** — giãn tiến độ, hoặc **Resource Smoothing** / điều chuyển RACI giữa các thành viên). |

### 2.2. Đánh giá khoảng trống kỹ năng (Skill Gap Analysis)
- Lập ma trận kỹ năng (`Skill Matrix`): liệt kê các kỹ năng cốt lõi của đề tài NCKH (ví dụ: Python/ML, thu thập & xử lý dữ liệu, thiết kế hệ thống, Backend/Frontend, viết báo cáo khoa học) và tự chấm điểm năng lực từng thành viên (thang 1–5).
- Xác định rõ:
  1. **Skill Gap:** Các gói WBS có độ khó cao hơn năng lực hiện tại của người phụ trách.
  2. **Single Point of Failure (Điểm nghẽn đơn điểm):** Các gói WBS trọng yếu chỉ có duy nhất 01 thành viên làm được (nếu thành viên đó bận/nghỉ sẽ làm tắc toàn bộ dự án).
- Đề xuất biện pháp khắc phục cụ thể (ghép cặp `Pair Work`, bố trí người dự phòng `Backup`, dành quỹ giờ học/nghiên cứu trước trong WBS).

### 2.3. Đánh giá tính khả thi hạ tầng, dữ liệu và ngân sách
- Kiểm tra các ràng buộc phi nhân lực:
  - Dữ liệu NCKH đã có nguồn tải hợp pháp hay chưa; khối lượng gán nhãn có khả thi với số thành viên và quỹ thời gian hay không?
  - Phần cứng/Cloud (VRAM GPU trên máy cá nhân hoặc Colab/Kaggle miễn phí) có đủ để huấn luyện/chạy thử nghiệm hay không?
  - Chi phí API/Hosting (nếu có) có nằm trong khả năng chi trả của sinh viên không; phương án thay thế miễn phí/mã nguồn mở là gì?

### 2.4. Phương án tối ưu nguồn lực và đồng bộ lại GitHub Projects
- Lập bảng so sánh **Trước điều chỉnh** và **Sau điều chỉnh** (`Utilization %` từng thành viên, chênh lệch tải lớn nhất – nhỏ nhất giữa các thành viên).
- Cập nhật ngược giá trị `Estimate` (theo `E` của PERT) và `Start Date`/`Target Date` (sau khi cân bằng tải) lên các Issues tương ứng trên **GitHub Projects** của Task 02 để dữ liệu kế hoạch nhất quán giữa tài liệu và công cụ quản trị.

---

## Phần 3. Checklist Kiểm Tra Ước Lượng Nguồn Lực Cho Đúng (15 Tiêu Chí)

Nhóm trưởng và các thành viên bắt buộc sử dụng bảng Checklist 15 tiêu chí dưới đây để tự kiểm tra (Self-Audit) trước khi nộp bài; sao chép vào tệp `04_checklist_kiem_tra_uoc_luong.md`, đánh dấu `[x]` và ghi rõ **Minh chứng / Vị trí đối chiếu** cho từng mục:

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng
- [ ] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
- [ ] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
- [ ] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
- [ ] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu
- [ ] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
- [ ] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
- [ ] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
- [ ] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực
- [ ] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
- [ ] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
- [ ] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
- [ ] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git
- [ ] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
- [ ] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
- [ ] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).

---

## Phần 4. Cấu Trúc Thư Mục Nộp Bài, Quy Trình Git Và Tiêu Chí Nghiệm Thu

### 4.1. Cấu trúc thư mục nộp bài trên kho Fork hiện có
Tạo thư mục `03-uoc-luong-nguon-luc/` ngang hàng với `01-pham-vi-du-an/` và `02-github-projects/` trên nhánh `<ten-nhom>-<ten-lop>`:

```text
<ten-nhom>-<ten-lop>/
├── danhsachnhom.md
└── projects/
    └── 01-nckh/
        ├── 01-pham-vi-du-an/                        # (Task 01)
        ├── 02-github-projects/                      # (Task 02)
        └── 03-uoc-luong-nguon-luc/                  # <--- Thư mục nộp Nhiệm vụ 03
            ├── 01_co_cau_va_nang_luc_nguon_luc.md   # RBS, Skill Matrix, Available Hours, hạ tầng & công cụ hiện có
            ├── 02_bang_uoc_luong_pert_wbs.md        # Ước lượng PERT (O, M, P, E, sigma) 100% WBS Cấp 3 + tài nguyên phi nhân sự + dự toán
            ├── 03_danh_gia_va_can_bang_nguon_luc.md # Đối chiếu Demand vs Capacity (Utilization %), Skill Gap, SPOF & kế hoạch cân bằng tải
            └── 04_checklist_kiem_tra_uoc_luong.md   # Bản tự kiểm tra 15 tiêu chí Checklist (C01–C15) kèm minh chứng đối chiếu
```

*(Nhóm có 5 thành viên có thể tách riêng phần ước lượng hạ tầng, dữ liệu và dự toán chi phí thành tệp `05_du_toan_chi_phi_va_ha_tang.md` để phân công độc lập, tránh xung đột khi commit.)*

### 4.2. Quy trình thực hiện Git Commit và Push

```bash
# 1. Chuyển sang nhánh nhóm và kéo bản mới nhất từ kho Fork
git checkout <ten-nhom>-<ten-lop>
git pull origin <ten-nhom>-<ten-lop>

# 2. Tạo / cập nhật tệp được phân công trong:
#    <ten-nhom>-<ten-lop>/projects/01-nckh/03-uoc-luong-nguon-luc/

# 3. Kiểm tra phạm vi tệp thay đổi
git status

# 4. Đưa đúng thư mục nhóm vào staging (không dùng git add . ở thư mục gốc)
git add <ten-nhom>-<ten-lop>/

# 5. Commit theo đúng cú pháp gắn mã [task03]
git commit -m "docs(<ten-nhom>-<ten-lop>): [task03] <mo-ta-phan-viec-da-lam>"

# 6. Đẩy lên nhánh nhóm trên kho Fork
git push origin <ten-nhom>-<ten-lop>
```

*Ví dụ thông điệp commit chuẩn:*
- `docs(nhom07-66httt1): [task03] xay dung RBS, skill matrix va quy gio kha dung`
- `docs(nhom07-66httt1): [task03] lap bang uoc luong PERT 3 diem cho WBS cap 3`
- `docs(nhom07-66httt1): [task03] danh gia Utilization, skill gap va can bang tai nguon luc`
- `docs(nhom07-66httt1): [task03] hoan thien checklist 15 tieu chi kiem tra uoc luong`

*(Nếu bị từ chối push do thành viên khác vừa đẩy trước, chạy `git pull --rebase origin <ten-nhom>-<ten-lop>` rồi `git push` lại; tuyệt đối không dùng `git push --force`.)*

### 4.3. Tiêu chí nghiệm thu và thang điểm đánh giá (Thang 10 Điểm)

| STT | Tiêu chí đánh giá | Yêu cầu nghiệm thu cụ thể | Điểm tối đa |
| :-: | :--- | :--- | :-: |
| 1 | Cơ cấu RBS & Năng lực thực tế | Đủ 4 nhóm nguồn lực RBS, bảng Skill Matrix (thang 1–5) và bảng quỹ giờ khả dụng (`Available Hours`) đã trừ lịch học/thi + áp dụng `Focus Factor`. | 2.0 |
| 2 | Bảng ước lượng PERT & Dự toán | Bao phủ 100% WBS Cấp 3 (gồm cả công việc ẩn), tính đúng `E`, `sigma`, có cơ sở ước lượng (Basis of Estimates), dự toán tài nguyên phi nhân sự và dòng dự phòng 10%–20%. | 3.0 |
| 3 | Đánh giá nguồn lực & Cân bằng tải | Tính đúng `Utilization %`, phát hiện và xử lý hết các điểm quá tải (`> 100%`), chỉ rõ Skill Gap, Single Point of Failure, tính khả thi hạ tầng/dữ liệu và có bảng so sánh trước – sau cân bằng. | 2.5 |
| 4 | Checklist tự kiểm tra & Đồng bộ | Hoàn thành đầy đủ 15 tiêu chí (`C01–C15`) kèm minh chứng thực tế (không đánh dấu hình thức) và cập nhật đồng bộ `Estimate`/`Dates` lên GitHub Projects. | 1.0 |
| 5 | Tỷ lệ tham gia & Kỷ luật Git | 100% thành viên có ít nhất **01 commit `[task03]`** từ tài khoản GitHub cá nhân; đúng đường dẫn thư mục, đúng cú pháp commit, sạch nhánh `main`. | 1.5 |
| | **TỔNG ĐIỂM** | | **10.0** |
