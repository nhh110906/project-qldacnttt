# 01. TỔNG HỢP DỰ ÁN, PROJECT CHARTER & KHÓA 3 BASELINE (TASK 01–04)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Đề tài:** *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay* (`01-nckh`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Kho Fork:** `https://github.com/nhh110906/project-qldacnttt` *(nhánh `nhom4-66httt1`)*
- **GitHub Project:** `https://github.com/users/nhh110906/projects/18` *(Milestone `M_FINAL - Đồ án Cuối kỳ CSE392`)*
- **Người phụ trách tệp:** Nguyễn Huy Hoàng (`PM`, MSV `2451160780`, `@nhh110906`) – `[FINAL-01]`
- **Ngày bắt đầu giai đoạn cuối kỳ:** `28/12/2026`

---

## 1. Project Charter rút gọn (01 trang)

### 1.1. Bối cảnh và bài toán thực tiễn

Hoạt động điểm danh thủ công bằng gọi tên hoặc ký giấy tại lớp học gây mất thời lượng giảng dạy, dễ phát sinh điểm danh hộ, dữ liệu rời rạc và khó thống kê chuyên cần theo lớp/thời gian. Dự án `01-nckh` xây dựng hệ thống điểm danh sinh viên tự động kết hợp **hai yếu tố sinh trắc học** là **nhận diện khuôn mặt** (camera – nhanh, không chạm) và **xác thực vân tay** (đầu đọc USB – phương án thay thế tin cậy khi điều kiện ánh sáng yếu, đeo khẩu trang hoặc góc quay bất lợi), lưu trữ tập trung trên cơ sở dữ liệu quan hệ kèm giao diện quản lý và xuất báo cáo.

### 1.2. Ba mục tiêu cốt lõi theo tiêu chí SMART

| Mã | Mục tiêu | S – Cụ thể | M – Đo lường được | A – Khả thi | R – Phù hợp | T – Thời hạn |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **MT1** | Nhận diện khuôn mặt (`F5`) | Xây dựng module đăng ký mẫu, trích xuất đặc trưng và điểm danh từ camera | Độ chính xác nhận diện đạt **≥ 90%** trên tập dữ liệu kiểm thử của nhóm | Dùng thư viện AI/CV mã nguồn mở chạy cục bộ | Giải quyết trực tiếp điểm danh nhanh & chống điểm danh hộ | Hoàn thành trước Giai đoạn 4 (`01/02/2027`) |
| **MT2** | Xác thực vân tay (`F6`) | Tích hợp đầu đọc vân tay USB kèm lớp `FingerprintProvider` Simulator dự phòng | Tỷ lệ xác thực thành công **≥ 95%** với mẫu vân tay đã đăng ký | Dùng đầu đọc USB phổ thông có SDK hỗ trợ | Bổ sung phương thức xác thực thay thế tin cậy cho `MT1` | Hoàn thành song song hoặc ngay sau `MT1` (`01/02/2027`) |
| **MT5** | Kiểm thử & chạy thử nghiệm | Thực hiện kiểm thử chức năng, đo độ chính xác sinh trắc học và Pilot Test | Có bộ kịch bản kiểm thử (~40 test cases), báo cáo độ chính xác & biên bản chạy thử với tối thiểu **01 lớp/nhóm sinh viên mẫu (~20 SV)** | Có thành viên chuyên trách `QA` và kế hoạch thu mẫu đồng thuận | Bảo đảm chất lượng sản phẩm trước khi bàn giao | Hoàn thành trước khi khóa kho nộp bài (`14/02/2027`) |

*(Ghi chú: Hai mục tiêu bổ trợ `MT3` – Quản lý dữ liệu điểm danh và `MT4` – Giao diện cho Giảng viên/Quản trị viên được kế thừa đầy đủ trong `F1`–`F4`, `F7`–`F9` tại Task 01.)*

### 1.3. Thành viên và phân công vai trò

| STT | Họ và tên | MSV | GitHub | Vai trò | Trọng tâm trách nhiệm trong Đồ án Cuối kỳ | Tỷ lệ |
| :-: | :--- | :-: | :--- | :-: | :--- | :-: |
| 1 | Nguyễn Huy Hoàng | `2451160780` | `@nhh110906` | **PM** | Tệp `01` (Charter, 3 Baseline, nhật ký sửa lỗi), tệp `05`, slide PDF, ảnh `board_final.png` & `roadmap_final.png` (`[FINAL-01]`, `[FINAL-06]`) | 20% |
| 2 | Nguyễn Thị Ngọc Khánh | `2451160797` | `@ngockyanh206` | **BA** | Tệp `04` (HSMT rút gọn & chấm thầu 3 nhà thầu NT-A/B/C) (`[FINAL-05]`) | 20% |
| 3 | Nguyễn Đăng Quyền | `2451160818` | `@dquyen14` | **DEV1** | Tệp `02` Phần 3 (Risk Register 8–10 rủi ro), 3 Issues `risk:high`, rà soát lỗi kỹ thuật Task 03/04 (`[FINAL-03]`) | 20% |
| 4 | Nguyễn Duy Kiên | `2451160799` | `@Duy-Kien1706` | **DEV2** | Tệp `02` Phần 1 & 2 (dự toán `BAC`, phân bổ `PV`, 6 chỉ số EVM mốc 50%) (`[FINAL-02]`) | 20% |
| 5 | Nguyễn Thùy Dương | `2451160764` | `@ThuyDuong856` | **QA** | Tệp `03` (ISO/IEC 25010, DoD, log review, kênh giao tiếp `K`, 2 biên bản họp) (`[FINAL-04]`) | 20% |

### 1.4. Các ràng buộc chính

- **Phạm vi (`Scope`):** Triển khai đúng 09 phân hệ `F1`–`F9`, 28 gói WBS Cấp 3 (`1.1.1`–`1.5.4`); **không** làm Mobile App, cổng sinh viên, CCTV toàn phòng, 3D Liveness, tích hợp LMS/SSO/cửa từ hay Cloud dài hạn.
- **Thời gian (`Schedule`):** Khung học phần **12 tuần** (`07/12/2026` – `28/02/2027`, **84 ngày lịch**); khóa kho Đồ án Cuối kỳ trước buổi bảo vệ chính thức **24 giờ**.
- **Nguồn lực (`Resource`):** 05 thành viên bán thời gian, quỹ giờ khả dụng `500.00 h` (`100.00 h/người`, `Focus Factor = 0.75`), không tăng ca đột biến.
- **Công nghệ & Hạ tầng:** Chạy cục bộ/LAN (`GĐ-01`) với 01 webcam và 01 đầu đọc vân tay USB (có Simulator dự phòng theo `GĐ-02`), ưu tiên mã nguồn mở (`0 VNĐ` bản quyền).
- **Bảo mật dữ liệu:** Dữ liệu sinh trắc học thử nghiệm chỉ thu thập khi có đồng thuận (`GĐ-04`), lưu cục bộ dạng vector đặc trưng/mã hóa, **tuyệt đối không đẩy lên GitHub**.

---

## 2. Tóm tắt 3 Baseline kế thừa từ Task 01–04

Số liệu dưới đây được khóa đồng bộ từ `01-pham-vi-du-an/`, `02-github-projects/`, `03-uoc-luong-nguon-luc/`, `04-lich-bieu-va-duong-gang/` và GitHub Project `#18`.

### 2.1. Scope Baseline (Task 01 & Task 02)

| Hạng mục | Giá trị khóa Baseline | Nguồn đối chiếu |
| :--- | :--- | :--- |
| Số giai đoạn / Milestone Cấp 2 | **05 Milestone** (`1.1`–`1.5`) | `03_wbs_phan_ra_cong_viec.md`, Project `#18` |
| Số gói công việc WBS Cấp 3 (In-Scope) | **28 gói** (`1.1.1`–`1.5.4`) | `03_wbs_phan_ra_cong_viec.md` |
| Số GitHub Issues ánh xạ In-Scope | **29 Issues** (`#2`–`#30`, gói `1.1.5` tách `#5` & `#6`) | `02_bang_anh_xa_wbs_issues.md` |
| Số gói Out-of-Scope trong WBS | **0 gói** *(mọi yêu cầu ngoài phạm vi bị chặn qua CR)* | `02_tuyen_bo_pham_vi.md` Mục 5 |
| Yêu cầu thay đổi đã xử lý (Out-of-Scope) | **`1` CR bị từ chối:** `#31 [CR-01]` Check-out `GĐ-05` (*Closed as not planned*) | `05_kiem_soat_thay_doi_pham_vi.md`, `04_raci...` (`v1.2`) |
| Phân hệ / Giả định / Nhóm bàn giao | `F1`–`F9` (`9` phân hệ) / `GĐ-01`–`GĐ-07` (`7` giả định) / `7` nhóm deliverables | `02_tuyen_bo_pham_vi.md` |

### 2.2. Resource Baseline (Task 03)

| Chỉ tiêu | Giá trị khóa Baseline | Chi tiết phân rã |
| :--- | :--- | :--- |
| Tổng nỗ lực kỳ vọng PERT ($\sum E$) | **`400.00 h`** *(Baseline P50)* | `1.1: 75.38 h` · `1.2: 74.79 h` · `1.3: 128.20 h` · `1.4: 71.52 h` · `1.5: 50.11 h` |
| Phương sai / Độ lệch chuẩn / `P90` | $\sum\sigma^2 = 94.2944$ · $\sigma = 9.71\text{ h}$ · **`P90 = 412.45 h`** | `02_bang_uoc_luong_pert_wbs.md` Mục `3.1`–`3.2` |
| Quỹ giờ khả dụng (`Focus Factor = 0.75`) | **`500.00 h`** (`100.00 h/thành viên`) | Dự phòng Task 03 (`15%`): `60.00 h` → tổng có dự phòng `460.00 h` (`92.0%` quỹ) |
| **Utilization trước cân bằng** | TB `80.0%` · Max–Min **`47.5 điểm %`** · `7/25` ô > 100% | `PM 56.0%` · `BA 83.3%` · `DEV1 93.9%` · **`DEV2 103.5%` (quá tải)** · `QA 63.2%` |
| **Utilization sau cân bằng tải** | TB `80.0%` · Max–Min **`12.5 điểm %`** · **`0/25` ô > 100%** | `PM 81.8%` (`81.75 h`) · `BA 84.5%` (`84.45 h`) · `DEV1 81.9%` (`81.86 h`) · `DEV2 80.0%` (`80.01 h`) · `QA 71.9%` (`71.93 h`) |
| Rủi ro kỹ năng & việc ẩn chính | `Skill Gap K4` (SDK vân tay) · `8` nhóm việc ẩn `HW-1`–`HW-8` (`83.67 h`, đã nhúng trong `400.00 h`) | `02` Mục `4.2`, `03` Mục `5` |

### 2.3. Schedule Baseline (Task 04)

| Chỉ tiêu | Giá trị ghi nhận | Ghi chú kiểm soát |
| :--- | :--- | :--- |
| Ngày bắt đầu – Hạn chót mục tiêu | **`2026-12-07` → `2027-02-28`** (**`84` ngày lịch**) | `01_quan_he_phu_thuoc_va_thoi_luong.md`, Project `#18` |
| Thời lượng Đường găng trước nén ($D_{CP}$) | **`256 ngày lịch`** | Quy đổi theo công suất bán thời gian ban đầu |
| Độ lệch chuẩn Đường găng ($\sigma_{CP}$) | **`10.35 ngày`** ($\sum\sigma^2_D = 107.1322\text{ ngày}^2$) | `02_mang_cong_viec_va_duong_gang_cpm.md` Mục `4.1` |
| Chỉ số chuẩn hóa $Z$ & Xác suất đúng hạn | **`Z = -16.62`** ($P(X \le 84) \approx \mathbf{0.00\%}$) | Cần tái tính CPM sau nén (`Fast-tracking` + `Crashing`) |
| Cấu trúc Đường găng (`TF = 0`) | **02 nhánh song song** (`CP1` qua `1.4.2`, `CP2` qua `1.4.3`), **18 Issues** gắn nhãn `critical-path` (`#B60205`) | `#2, #3, #4, #7, #8, #9, #10, #13, #16, #19, #21, #23, #24, #25, #26, #27, #29, #30` |
| Điểm nghẽn chính & nhánh cận găng | **`1.3.5` Backend/API (`#19`)**: $D=52\text{ d}$, chiếm **33.1%** phương sai Đường găng | Cận găng: `1.3.4` (`TF=13d`), `1.1.5` (`14d`), `1.3.3` (`17d`), `1.2.3→1.2.4` (`19d`), `1.3.6` (`20d`) |

> **Liên kết chi phí sang Tệp `02`:** Dự toán `BAC` trong Đồ án Cuối kỳ (`02_chi_phi_evm_va_rui_ro.md`) kế thừa trực tiếp tổng nỗ lực **`400.00 h`** sau cân bằng tải và áp dụng **đơn giá Junior/Fresher IT VN (`150.000–250.000 VNĐ/h`) + dự phòng `10%`** theo đúng yêu cầu đề cương `CSE392` *(phân biệt với dự toán quy đổi học thuật `50.000–65.000 VNĐ/h` + dự phòng `15%` tại Task 03 tệp `05` – `23.429.350 VNĐ` nhân công)*.

---

## 3. Nhật ký sửa lỗi tồn đọng Task 01–04 (kèm Commit SHA)

### 3.1. Các lỗi đã khắc phục

| STT | Giai đoạn | Vấn đề tồn đọng / sai lệch phát hiện | Cách khắc phục đã thực hiện | Commit SHA | Người xử lý | Ngày |
| :-: | :-: | :--- | :--- | :---: | :--- | :-: |
| 1 | Task 01–04 | Số liệu giờ công chưa thống nhất giữa tài liệu Markdown và `Estimate` trên GitHub Project `#18` | Đồng bộ chuẩn **`400.00 h`** trên toàn bộ tài liệu Task 01–04 và 29 Issues (`#2`–`#30`), cập nhật `#5` (`8.46 h`) / `#6` (`2.82 h`), `#9` (`Done`) và `#31 [CR-01]` (`500.00 h` / `460.00 h = 92.0%` / `40.00 h`), gắn nhãn `critical-path` (`#B60205`) cho đủ 18 Issues | `553669b` | Nguyễn Duy Kiên | 26/12/2026 |
| 2 | Task 01 | Tệp `04_raci_va_kiem_soat_pham_vi.md` còn thiếu Change Log đồng bộ `CR-01` và các mục chờ xác nhận | Cập nhật phiên bản `v1.2`, hoàn thiện ma trận RACI và Change Log (`CR-000`, `CR-01`) | `218a966` | Nguyễn Duy Kiên | 28/12/2026 |
| 3 | Task 03 | Tệp `04_checklist_kiem_tra_uoc_luong.md` dừng ở bản khởi tạo `10/15`, chưa phản ánh kết quả tệp `03` và đồng bộ GitHub | Nâng lên `v1.1` (**`13/15` tiêu chí đạt**), ghi nhận `C10`, `C13`, `C14` đạt trên cơ sở commit thật | `1273c82` | Nguyễn Duy Kiên | 28/12/2026 |
| 4 | Repo / Git | Commit `3d2651d` vô tình xóa `.gitignore`, `README.md`, `danhsachnhom.md` và ghi đè ngược `02_bang_uoc_luong_pert_wbs.md` | Khôi phục `.gitignore`, `README.md`, `danhsachnhom.md` trong commit `0e14175`; khôi phục `02_bang_uoc_luong_pert_wbs.md` chuẩn `400.00 h` trong commit `c2fea2b` | `0e14175`, `c2fea2b` | Nguyễn Thị Ngọc Khánh, Nguyễn Duy Kiên | 28/12/2026 |
| 5 | Task 03 | Tệp `05_du_toan_chi_phi_va_ha_tang.md` còn để trống dòng tổng nhân công `C`, dự phòng `D` và `BAC` | Đồng bộ số liệu từ tệp `02` Mục `6.2`–`6.3`: `C = 23.429.350 VNĐ`, dự phòng `15% = 3.514.403 VNĐ`, khóa Cost Baseline nội bộ (`v1.1`) | `c2fea2b` | Nguyễn Duy Kiên | 28/12/2026 |
| 6 | Task 04 | Tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` và `04_checklist_kiem_tra_lich_bieu.md` thiếu cập nhật ảnh Roadmap và trạng thái `15/20` | Cập nhật liên kết ảnh `roadmap_baseline.png`, `roadmap_critical_path.png` và nâng checklist `v1.2` (`15/20` đạt) | `252d9c0`, `c2fea2b` | Nguyễn Đăng Quyền, Nguyễn Duy Kiên | 28/12/2026 |

### 3.2. Các điểm kỹ thuật còn mở cần hoàn tất ở `[FINAL-03]` và trước khóa kho

| STT | Hạng mục tồn đọng | Tệp liên quan | Tác động | Người phụ trách |
| :-: | :--- | :--- | :--- | :---: |
| 1 | `01_co_cau_va_nang_luc_nguon_luc.md` Mục `4.2` ghi `3.0–3.5 h/tuần` chưa khớp với quỹ `100.00 h/thành viên` ở Mục `4.3` | Task 03 tệp `01`, Task 04 tệp `01`–`02` | Làm quy đổi Duration kéo dài tới **`D_CP = 256 ngày` (`Z = -16.62`)** | `BA` + `DEV1` (`[FINAL-03]`) |
| 2 | Chưa xác nhận lại điểm Skill Matrix của `DEV1`, cấu hình laptop thật của 05 thành viên và tuần thi chính thức | Task 03 tệp `01` Mục `3.2`, `4.2`, `5.1` | 02 tiêu chí `C11`, `C12` đang giữ `[ ]` (`13/15`) | `DEV1` + Cả nhóm (`[FINAL-03]`) |
| 3 | Chưa hoàn tất bảng tính lại CPM sau nén (`Fast-tracking` + `Crashing`) về `≤ 84 ngày` | Task 04 tệp `03`, `04` | 05 tiêu chí `S16`–`S20` đang giữ `[ ]` (`15/20`) | `PM` + `DEV1` (`[FINAL-03]`) |
| 4 | Một số commit Task 04 gắn nhầm tag `[task03]` (`443e415`, `b49b16d`, `5c03a74`) và `roadmap_baseline.png` cần rà soát khớp bộ 29 Issues In-Scope | Lịch sử Git & Task 04 `images/` | Không ảnh hưởng mã nguồn; lưu ý rút kinh nghiệm quy ước commit ở Đồ án Cuối kỳ | Cả nhóm |
