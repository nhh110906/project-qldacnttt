# 03. ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN (DEMAND VS. CAPACITY, UTILIZATION, SKILL GAP & SPOF)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 03 – Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
- **Người phụ trách tệp:** Nguyễn Huy Hoàng (PM – MSV `2451160780`, Đợt 3)
- **Tài liệu đầu vào & tham chiếu:**
  - `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (Skill Matrix `K1`–`K10`, Capacity lịch Tết `592.50 h`, hạ tầng và dữ liệu)
  - `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (PERT 28 gói WBS, `ΣE = 400.00 h`, Bảng 2.6 phân bổ theo 05 vai trò, Bảng 5.2 Demand vs. Capacity trước cân bằng, dự phòng `15%`)
  - `03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md` (hạ tầng, thiết bị, dữ liệu, chi phí trực tiếp và kịch bản `KB1`/`KB2`)
  - `01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md` và `05_kiem_soat_thay_doi_pham_vi.md` (RACI gốc và quy trình `Change Request`)
- **Phiên bản tài liệu:** `v1.0 – Hoàn thiện Đợt 3` *(Chờ: (1) các thành viên xác nhận chuyển giao ở Mục 3.2, (2) DEV1 xác nhận điểm Skill Matrix, (3) chốt tuần thi thật, (4) cấu hình laptop)*
- **Ngày lập:** 12/12/2026

> **Nguyên tắc trung thực số liệu:** Mọi con số trong tài liệu này được tính trực tiếp từ `Available Hours` (tệp `01`) và `E` theo vai trò (tệp `02`, Bảng 2.6). Cân bằng tải **không thay đổi `E` của bất kỳ gói WBS nào** và không thêm hạng mục mới; chỉ thay đổi **ai làm** (điều chuyển RACI, Mục 3.2) và **làm vào lúc nào** (dời tiến độ nội bộ, Mục 3.3). Các điểm còn chờ xác nhận được gắn cờ ở Mục 8, tuyệt đối không coi là đã chốt.

---

## MỤC LỤC

- 1. Dữ liệu đầu vào và công thức
- 2. Trục 1 – Demand vs. Capacity trước cân bằng
- 3. Phương án cân bằng nguồn lực
- 4. Kết quả sau cân bằng
- 5. Trục 2 – Skill Gap và Single Point of Failure
- 6. Trục 3 – Khả thi hạ tầng, dữ liệu và ngân sách
- 7. Trục 4 – Đồng bộ `Estimate` và `Start/Target Date` lên GitHub Projects
- 8. Rủi ro còn lại và việc cần xác nhận
- 9. Kết luận và đối chiếu Checklist
- 10. Nhật ký phiên bản

---

## 1. Dữ liệu đầu vào và công thức

### 1.1. Công thức áp dụng (theo Task 03)

```text
Available Hours = (Số tuần thực hiện) × (Số giờ rảnh/tuần) × Focus_Factor (0.75)
Utilization %  = (Tổng giờ E được giao / Available Hours) × 100%
Chênh lệch tải = Utilization cao nhất − Utilization thấp nhất giữa 05 thành viên (khuyến nghị ≤ 20 điểm %)
```

| Ngưỡng `Utilization` | Trạng thái | Hành động bắt buộc |
| :---: | :--- | :--- |
| `< 60%` | Dư tải (`Under-utilized`) | Xem xét phân bổ thêm việc hỗ trợ |
| `60% – 85%` | Tối ưu (`Optimal`) | Giữ nguyên phân công |
| `86% – 100%` | Cận biên (`High Risk`) | Theo dõi sát, không giao thêm việc phát sinh |
| `> 100%` | **Quá tải (`Over-allocated`)** | **Bắt buộc** cân bằng bằng `Resource Leveling` / `Resource Smoothing` / điều chuyển RACI |

### 1.2. Số liệu gốc từ tệp 01 và 02

| Thành viên | Vai trò | Available Hours (12 tuần) | Demand `E` (Bảng 2.6, tệp 02) |
| :--- | :---: | ---: | ---: |
| Nguyễn Huy Hoàng | **PM** | 118.50 h | 55.98 h |
| Nguyễn Thị Ngọc Khánh | **BA** | 118.50 h | 83.33 h |
| Nguyễn Đăng Quyền | **DEV1** | 118.50 h | 93.94 h |
| Nguyễn Duy Kiên | **DEV2** | 118.50 h | 103.52 h |
| Nguyễn Thùy Dương | **QA** | 118.50 h | 63.23 h |
| **Tổng nhóm** | | **592.50 h** | **400.00 h** |

**Hai mức quỹ giờ:**

- `12 h/tuần` tại W1–W5, W7–W8, W10–W11.
- `5.25 h/tuần` tại W6 và W12.
- `0 h` tại W9 (`01–07/02/2027`, nghỉ Tết).
- Capacity toàn nhóm `592.50 h`; Utilization `400.00 / 592.50 = 67.5%`.

Quỹ dự phòng `Contingency Reserve = 15%` baseline = **60.00 h** (tách riêng, không nằm trong `E`); `Baseline P50 = 400.00 h`, `P90 = 412.45 h`.

---

## 2. Trục 1 – Demand vs. Capacity trước cân bằng

### 2.1. Utilization toàn dự án theo thành viên (trước cân bằng)

| Thành viên | Vai trò | `E` giao (h) | Available (h) | Utilization | Còn dư / Vượt (h) | Trạng thái |
| :--- | :---: | ---: | ---: | ---: | ---: | :--- |
| Nguyễn Huy Hoàng | **PM** | 55.98 | 118.50 | **47.2%** | +62.52 | Dư tải (`Under-utilized`) |
| Nguyễn Thị Ngọc Khánh | **BA** | 83.33 | 118.50 | **70.3%** | +35.17 | Tối ưu (`Optimal`) |
| Nguyễn Đăng Quyền | **DEV1** | 93.94 | 118.50 | **79.3%** | +24.56 | Tối ưu |
| Nguyễn Duy Kiên | **DEV2** | 103.52 | 118.50 | **87.4%** | +14.98 | Tối ưu |
| Nguyễn Thùy Dương | **QA** | 63.23 | 118.50 | **53.4%** | +55.27 | Dư tải (`Under-utilized`) |
| **Tổng nhóm** | | **400.00** | **592.50** | **67.5%** | **+192.50** | Chênh lệch tải lớn nhất – nhỏ nhất: **40.2 điểm %** |

**Nhận xét:** trước cân bằng không ai vượt quỹ toàn dự án (cao nhất `DEV2` `87.4%`, thấp nhất `PM` `47.2%`), nhưng tải dồn cục bộ theo giai đoạn (xem Mục 2.2).

### 2.2. Ma trận Utilization lịch sử `v1.1` theo 05 giai đoạn × 05 vai trò (trước cân bằng)

Mỗi ô: `Demand (h)` *(Available h – Utilization %)*. Ô in đậm là ô `> 100%`.

| Giai đoạn | PM | BA | DEV1 | DEV2 | QA |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `1.1` Khởi tạo & Phạm vi *(W1–2)* | 33.41 *(24.00 – 139.2%)* | 16.99 *(24.00 – 70.8%)* | 15.38 *(24.00 – 64.1%)* | 6.77 *(24.00 – 28.2%)* | 2.81 *(24.00 – 11.7%)* |
| `1.2` Khảo sát & Thiết kế *(W3–4)* | 3.13 *(24.00 – 13.0%)* | 37.39 *(24.00 – 155.8%)* | 11.78 *(24.00 – 49.1%)* | 22.47 *(24.00 – 93.6%)* | 0.00 *(24.00 – 0.0%)* |
| `1.3` Dữ liệu & Xây dựng *(W5–8)* | 1.10 *(41.25 – 2.7%)* | 4.95 *(41.25 – 12.0%)* | 54.87 *(41.25 – 133.0%)* | 62.39 *(41.25 – 151.3%)* | 4.95 *(41.25 – 12.0%)* |
| `1.4` Kiểm thử & Pilot *(W9–10)* | 4.38 *(12.00 – 36.5%)* | 2.56 *(12.00 – 21.3%)* | 7.37 *(12.00 – 61.4%)* | 7.37 *(12.00 – 61.4%)* | 49.97 *(12.00 – 416.4%)* |
| `1.5` Tài liệu & Bàn giao *(W11–12)* | 14.00 *(17.25 – 81.2%)* | 21.44 *(17.25 – 124.3%)* | 4.56 *(17.25 – 26.4%)* | 4.56 *(17.25 – 26.4%)* | 5.55 *(17.25 – 32.2%)* |
| **Toàn dự án** | **55.98** *(47.2%)* | **83.33** *(70.3%)* | **93.94** *(79.3%)* | **103.52** *(87.4%)* | **63.23** *(53.4%)* |

**Kết luận Trục 1:** có **6/25 ô** (giai đoạn × vai trò) vượt 100%; nặng nhất là `QA` ở `1.4` (`416.4%`), `BA` ở `1.2` (`155.8%`) và `DEV2` ở `1.3` (`151.2%`).

---

## 3. Phương án cân bằng nguồn lực

> Bảng A và B là bước cân bằng đầu (`v1.2`). Sau đó có thêm lần chia lại (Bảng C). Mục 3.4 là số hiện hành.

**Bảng C – Chia lại giờ ở gói nghẽn**

| Gói | Chuyển | Giờ |
| :-: | :--- | --: |
| `1.1.4` | DEV1 → QA | 3.00 |
| `1.2.2` | BA → QA / BA → PM | 4.50 / 2.00 |
| `1.3.3` | DEV1 → QA / DEV1 → BA | 5.00 / 2.00 |
| `1.5.1` | BA → QA | 2.00 |
| `1.5.3` | PM → QA / PM → DEV2 | 2.00 / 1.50 |

### 3.1. Nguyên tắc áp dụng

1. **Giữ nguyên `E` của từng gói** (tổng `400.00 h`) và phạm vi (`F1`–`F9`), không cắt tính năng, không đụng Out-of-Scope.
2. **Resource Leveling theo vai trò (điều chuyển RACI):** chuyển một phần giờ của người quá tải sang người còn dư, ưu tiên người có điểm kỹ năng liên quan `≥ 3.0` trong Skill Matrix (tệp `01`, Mục 3.2). Người chịu trách nhiệm chính (`R`) của gói giữ phần lõi.
3. **Resource Smoothing theo thời gian (dời tiến độ nội bộ):** dời một phần việc sang giai đoạn kề bên có quỹ giờ dư, đồng thời cập nhật `Start/Target Date` ở Mục 7.
4. **Mỗi chuyển giao cần người nhận đồng ý** và được ghi nhận vào RACI theo quy trình `Change Request` ở tệp `05_kiem_soat_thay_doi_pham_vi.md` (Task 01). Không tự ý sửa RACI gốc.
5. **Không dùng dự phòng 15% để cân bằng tải.** Dự phòng chỉ dùng cho rủi ro (Mục 4.4).

### 3.2. Bảng A – Điều chuyển trách nhiệm giữa các vai trò (`Resource Leveling`)

| Mã | Gói WBS | Từ → Đến | Tỷ lệ `E` | Giờ chuyển (h) | Phần việc chuyển và căn cứ kỹ năng |
| :-: | :-: | :---: | :---: | ---: | :--- |
| **A01** | `1.1.1` | PM → DEV2 | 30% | 2.78 | Hỗ trợ cấu hình kho Fork, quy ước Git cho nhóm (`K1` DEV2 = 3.0) |
| **A02** | `1.1.1` | PM → QA | 20% | 1.85 | Kiểm tra quyền Collaborator, quy ước commit (`K1` QA = 3.5) |
| **A03** | `1.1.2` | PM → QA | 25% | 2.74 | Rà soát bối cảnh, mục tiêu SMART (`K10` QA = 4.0, `K2` = 3.5) |
| **A04** | `1.1.6` | PM → QA | 30% | 3.31 | Lập Sổ đăng ký rủi ro (`K1` QA = 3.5) |
| **A05** | `1.2.1` | BA → QA | 25% | 2.81 | Tham gia khảo sát, ghi nhận quy trình điểm danh (`K2` QA = 3.5) |
| **A06** | `1.2.2` | BA → QA | 20% | 4.34 | Viết Use Case chi tiết và tiêu chí chấp nhận làm nền cho Test Cases (`K2` QA = 3.5) |
| **A07** | `1.2.5` | DEV2 → PM | 20% | 2.24 | Rà soát ERD và từ điển dữ liệu (`K5` PM = 3.5) |
| **A08** | `1.2.5` | DEV2 → QA | 15% | 1.67 | Kiểm tra chuẩn hóa lược đồ, dữ liệu mẫu (`K5` QA = 3.5) |
| **A09** | `1.2.6` | DEV2 → PM | 15% | 1.42 | Dựng một số Wireframe (`K7` PM = 3.0) |
| **A10** | `1.3.2` | DEV2 → PM | 45% | 4.13 | Thiết lập môi trường, tạo dữ liệu danh mục mẫu (Seed Data) (`K5` = 3.5, `K6` = 3.5 của PM) |
| **A11** | `1.3.3` | DEV1 → QA | 15% | 3.81 | Xây tập dữ liệu đánh giá và script đo độ chính xác (`K3` QA = 4.0, cao nhất nhóm) |
| **A12** | `1.3.3` | DEV1 → BA | 10% | 2.56 | Chuẩn hóa và gán nhãn ảnh mẫu (`K8` BA = 3.0) |
| **A13** | `1.3.4` | DEV1 → PM | 20% | 4.02 | Đọc tài liệu SDK, đồng hành viết Simulator (`K4` PM = 3.0, cao nhất nhóm; DEV1 chỉ 2.0) |
| **A14** | `1.3.5` | DEV2 → PM | 35% | 8.94 | API báo cáo, xuất file và rà soát code (`K6` PM = 3.5) |
| **A15** | `1.3.6` | DEV2 → PM | 25% | 5.06 | Dựng một số màn hình báo cáo (`K7` PM = 3.0) |
| **A16** | `1.3.6` | DEV2 → BA | 10% | 2.03 | Đối chiếu Wireframe và nội dung hiển thị, **không lập trình** (`K2` BA = 4.0; `K7` BA chỉ 2.5) |
| **A17** | `1.3.7` | DEV1 → QA | 10% | 1.67 | Chạy smoke test tích hợp (`K9` QA = 3.0) |
| **A18** | `1.3.7` | DEV2 → PM | 10% | 1.67 | Lập checklist Code Review (`K6` PM = 3.5) |
| **A19** | `1.4.2` | QA → BA | 25% | 3.70 | Kiểm thử luồng nghiệp vụ theo Use Case (`K2` BA = 4.0, `K9` = 3.0) |
| **A20** | `1.4.2` | QA → PM | 10% | 1.50 | Thực thi một phần Test Cases (`K9` PM = 3.0) |
| **A21** | `1.4.3` | QA → BA | 15% | 2.24 | Ghi nhận và nhập số liệu thử nghiệm (`K9` BA = 3.0) |
| **A22** | `1.4.3` | QA → PM | 25% | 3.70 | Tổng hợp số liệu độ chính xác (`K9` PM = 3.0, `K1` = 4.0) |
| **A23** | `1.4.4` | QA → PM | 10% | 1.82 | Phân loại lỗi và theo dõi tiến độ sửa (`K9` PM = 3.0) |
| **A24** | `1.4.4` | QA → DEV2 | 5% | 0.89 | Hỗ trợ sửa lỗi hồi quy (DEV2 là `R` của Backend/UI, `K6` = 4.0) |
| **A25** | `1.4.5` | QA → PM | 15% | 1.92 | Điều phối và ghi biên bản Pilot (`K1` PM = 4.0) |
| **A26** | `1.5.1` | BA → QA | 15% | 2.24 | Chụp ảnh minh họa, kiểm tra HDSD từng bước (`K2` QA = 3.5) |

**Tổng hợp chuyển giao theo vai trò (đã cộng tất cả dòng A01–A26):**

| Vai trò | Nhận thêm (h) | Giao bớt (h) | Ròng (h) |
| :---: | ---: | ---: | ---: |
| **PM** (Hoàng) | 36.43 | 10.68 | **+25.74** |
| **BA** (Khánh) | 10.54 | 9.40 | **+1.14** |
| **DEV1** (Quyền) | 0.00 | 12.07 | **−12.07** |
| **DEV2** (Kiên) | 3.67 | 27.17 | **−23.50** |
| **QA** (Dương) | 24.46 | 15.77 | **+8.69** |

### 3.3. Bảng B – Dời tiến độ nội bộ giữa các giai đoạn (`Resource Smoothing`)

| Mã | Gói WBS | Vai trò | Từ GĐ → Đến GĐ | Giờ dời (h) | Thời điểm thực hiện phần được dời | Lý do |
| :-: | :-: | :---: | :---: | ---: | :--- | :--- |
| **B01** | `1.1.2` | PM | `1.1` → `1.2` | 4.27 | Tuần 3 | Hoàn thiện phần còn lại của Tổng quan sau khi tài liệu phạm vi ổn định; `PM` ở GĐ `1.2` còn dư |
| **B02** | `1.1.6` | PM | `1.1` → `1.2` | 2.85 | Tuần 3 | Chốt Gantt và Sổ rủi ro sau cuộc họp đầu GĐ `1.2`; `PM` ở GĐ `1.1` đang quá tải |
| **B03** | `1.2.2` | BA | `1.2` → `1.3` | 10.68 | Tuần 5 | Hoàn thiện Use Case chi tiết khi `BA` còn dư ở GĐ `1.3`; SRS bản đầu vẫn chốt ở Tuần 4 |
| **B04** | `1.2.6` | BA | `1.2` → `1.3` | 1.78 | Tuần 5 | Hoàn thiện Wireframe các màn hình phụ khi `BA` còn dư |
| **B05** | `1.3.4` | DEV1 | `1.3` → `1.2` | 3.56 | Tuần 4 | Nghiên cứu SDK vân tay sớm, ngay sau khi chốt công nghệ ở `1.2.3` (xử lý `Skill Gap K4`) |
| **B06** | `1.3.3` | DEV1 | `1.3` → `1.4` | 4.27 | Tuần 9 | Tinh chỉnh ngưỡng so khớp, hoàn thiện sau khi tính năng đã chạy |
| **B07** | `1.3.7` | DEV1 | `1.3` → `1.4` | 5.34 | Tuần 9 | Code Review và tối ưu sau khi tích hợp xong ở Tuần 8 |
| **B08** | `1.3.5` | DEV2 | `1.3` → `1.4` | 5.34 | Tuần 9 | Hoàn thiện, tối ưu Backend/API sau khi đóng tính năng |
| **B09** | `1.3.6` | DEV2 | `1.3` → `1.4` | 6.41 | Tuần 9 | Hoàn thiện giao diện sau khi đóng tính năng |
| **B10** | `1.4.1` | QA | `1.4` → `1.3` | 10.97 | Tuần 7–8 | Viết Test Plan và Test Cases song song giai đoạn xây dựng, khi `QA` còn dư |
| **B11** | `1.4.2` | QA | `1.4` → `1.3` | 4.99 | Tuần 8 | Kiểm thử tăng dần các phân hệ Backend đã hoàn thành |
| **B12** | `1.4.3` | QA | `1.4` → `1.5` | 2.85 | Tuần 11 | Tổng hợp số liệu độ chính xác sau khi chạy đo xong ở Tuần 9–10 |
| **B13** | `1.4.4` | DEV1 | `1.4` → `1.5` | 1.78 | Tuần 11 | Sửa lỗi tồn đọng trước khi chốt bản demo; `DEV1` ở GĐ `1.5` còn dư |
| **B14** | `1.4.4` | DEV2 | `1.4` → `1.5` | 2.85 | Tuần 11 | Sửa lỗi tồn đọng trước khi chốt bản demo; `DEV2` ở GĐ `1.5` còn dư |
| **B15** | `1.5.1` | BA | `1.5` → `1.4` | 6.05 | Tuần 9–10 | Soạn khung và chương đầu HDSD song song kiểm thử; `BA` ở GĐ `1.4` còn dư |
| **B16** | `1.5.1` | BA | `1.5` → `1.3` | 2.85 | Tuần 8 | Soạn mục lục và chương giới thiệu HDSD khi `BA` còn dư ở GĐ `1.3` |
| **B17** | `1.5.2` | BA | `1.5` → `1.4` | 2.49 | Tuần 9–10 | Soạn khung Báo cáo tổng kết và Slide song song kiểm thử |
| **B18** | `1.5.2` | PM | `1.5` → `1.4` | 2.14 | Tuần 9–10 | Soạn khung Báo cáo tổng kết và Slide song song kiểm thử |

**Điều chỉnh so với khuyến nghị ở tệp 02 (Mục 5.4):** tệp `02` đề xuất giữ `Code Freeze` cuối Tuần 8. Với quỹ giờ khả dụng **`12.00 h/tuần thường` (`5.25 h/tuần thi`, Tuần 6 và Tuần 12)**, nhóm chuyển thành **`Feature Freeze` cuối Tuần 8** (không nhận thêm tính năng mới, mọi tính năng `F1`–`F9` đã chạy được) và **`Code Freeze` cuối Tuần 9** (Tuần 9 chỉ dành cho hoàn thiện, tối ưu và sửa lỗi theo các dòng B06–B09). Không phát sinh tính năng nào ngoài phạm vi.

### 3.4. Phân bổ giờ sau điều chuyển RACI theo từng gói (đầu vào cập nhật RACI)

Giờ theo vai trò sau cân bằng (đã gồm các lần chia lại ở Bảng B, C). Tổng mỗi dòng bằng đúng `E` của PERT (`02_bang_uoc_luong_pert_wbs.md`, Mục 2.3) và tổng 5 cột đúng bằng `400.00 h`. *(Đã phân bổ sai số làm tròn tối đa `0.02 h`/ô — chỉ chỉnh vai trò đã có giờ trong gói; đã kiểm chứng tự động tổng dòng và tổng cột.)*

| Mã WBS | Giai đoạn | `E` (h) | PM | BA | DEV1 | DEV2 | QA |
| :-: | :-: | ---: | ---: | ---: | ---: | ---: | ---: |
| `1.1.1` | `1.1` | 9.20 | 4.58 | 0.00 | 0.00 | 2.77 | 1.85 |
| `1.1.2` | `1.1` | 10.98 | 8.23 | 0.00 | 0.00 | 0.00 | 2.75 |
| `1.1.3` | `1.1` | 14.84 | 2.23 | 12.61 | 0.00 | 0.00 | 0.00 |
| `1.1.4` | `1.1` | 18.10 | 2.72 | 0.00 | 12.38 | 0.00 | 3.00 |
| `1.1.5` | `1.1` | 11.28 | 1.68 | 0.00 | 0.00 | 6.78 | 2.82 |
| `1.1.6` | `1.1` | 10.98 | 3.30 | 4.37 | 0.00 | 0.00 | 3.31 |
| `1.2.1` | `1.2` | 11.28 | 1.68 | 6.78 | 0.00 | 0.00 | 2.82 |
| `1.2.2` | `1.2` | 21.66 | 2.00 | 10.83 | 0.00 | 0.00 | 8.83 |
| `1.2.3` | `1.2` | 9.50 | 1.42 | 0.00 | 4.27 | 3.81 | 0.00 |
| `1.2.4` | `1.2` | 11.57 | 0.00 | 0.00 | 7.51 | 4.06 | 0.00 |
| `1.2.5` | `1.2` | 11.28 | 2.25 | 0.00 | 0.00 | 7.35 | 1.68 |
| `1.2.6` | `1.2` | 9.50 | 1.43 | 6.17 | 0.00 | 1.90 | 0.00 |
| `1.3.1` | `1.3` | 10.98 | 1.10 | 4.94 | 0.00 | 0.00 | 4.94 |
| `1.3.2` | `1.3` | 9.20 | 4.14 | 0.00 | 0.00 | 5.06 | 0.00 |
| `1.3.3` | `1.3` | 25.52 | 0.00 | 4.55 | 12.16 | 0.00 | 8.81 |
| `1.3.4` | `1.3` | 20.18 | 4.03 | 0.00 | 16.15 | 0.00 | 0.00 |
| `1.3.5` | `1.3` | 25.52 | 8.94 | 0.00 | 0.00 | 16.58 | 0.00 |
| `1.3.6` | `1.3` | 20.18 | 5.06 | 2.03 | 0.00 | 13.09 | 0.00 |
| `1.3.7` | `1.3` | 16.62 | 1.67 | 0.00 | 7.48 | 5.80 | 1.67 |
| `1.4.1` | `1.4` | 10.98 | 0.00 | 0.00 | 0.00 | 0.00 | 10.98 |
| `1.4.2` | `1.4` | 14.84 | 1.50 | 3.69 | 0.00 | 0.00 | 9.65 |
| `1.4.3` | `1.4` | 14.84 | 3.70 | 2.24 | 0.00 | 0.00 | 8.90 |
| `1.4.4` | `1.4` | 18.10 | 3.63 | 0.00 | 5.42 | 6.34 | 2.71 |
| `1.4.5` | `1.4` | 12.76 | 4.45 | 2.55 | 1.92 | 1.92 | 1.92 |
| `1.5.1` | `1.5` | 14.84 | 0.00 | 10.60 | 0.00 | 0.00 | 4.24 |
| `1.5.2` | `1.5` | 20.18 | 5.06 | 5.05 | 3.03 | 3.02 | 4.02 |
| `1.5.3` | `1.5` | 7.42 | 3.92 | 0.00 | 0.00 | 1.50 | 2.00 |
| `1.5.4` | `1.5` | 7.67 | 1.53 | 1.54 | 1.54 | 1.53 | 1.53 |
| **Tổng** | | **400.00** | **80.25** | **77.95** | **71.86** | **81.51** | **88.43** |

#### Bảng phân bổ giờ theo gói x vai trò x tuần (nguồn đính kèm)

| WBS | Vai tro | W1 | W2 | W3 | W4 | W5 | W6 | W7 | W8 | W9 | W10 | W11 | W12 | Tong |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1.1.1 | PM | 1.71 | 2.87 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.58 |
| 1.1.1 | DEV2 | 2.77 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.77 |
| 1.1.1 | QA | 1.85 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.85 |
| 1.1.2 | PM | 5.34 | 2.89 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 8.23 |
| 1.1.2 | QA | 2.75 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.75 |
| 1.1.3 | PM | 2.23 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.23 |
| 1.1.3 | BA | 6.86 | 5.75 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 12.61 |
| 1.1.4 | PM | 2.72 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.72 |
| 1.1.4 | DEV1 | 3.43 | 8.95 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 12.38 |
| 1.1.4 | QA | 3.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.00 |
| 1.1.5 | PM | 0.00 | 1.68 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.68 |
| 1.1.5 | DEV2 | 0.00 | 6.78 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 6.78 |
| 1.1.5 | QA | 0.00 | 2.82 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.82 |
| 1.1.6 | PM | 0.00 | 3.30 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.30 |
| 1.1.6 | BA | 0.00 | 4.37 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.37 |
| 1.1.6 | QA | 0.00 | 3.31 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.31 |
| 1.2.1 | PM | 0.00 | 1.26 | 0.42 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.68 |
| 1.2.1 | BA | 0.00 | 0.77 | 1.71 | 4.29 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 6.78 |
| 1.2.1 | QA | 0.00 | 1.71 | 1.11 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.82 |
| 1.2.2 | PM | 0.00 | 0.00 | 2.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.00 |
| 1.2.2 | BA | 0.00 | 0.00 | 10.29 | 0.54 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 10.83 |
| 1.2.2 | QA | 0.00 | 0.00 | 8.83 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 8.83 |
| 1.2.3 | PM | 0.00 | 0.00 | 1.42 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.42 |
| 1.2.3 | DEV1 | 0.00 | 0.00 | 4.27 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.27 |
| 1.2.3 | DEV2 | 0.00 | 0.00 | 3.81 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.81 |
| 1.2.4 | DEV1 | 0.00 | 0.00 | 3.43 | 4.08 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 7.51 |
| 1.2.4 | DEV2 | 0.00 | 0.00 | 3.43 | 0.63 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.06 |
| 1.2.5 | PM | 0.00 | 0.00 | 0.00 | 2.25 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.25 |
| 1.2.5 | DEV2 | 0.00 | 0.00 | 0.00 | 7.35 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 7.35 |
| 1.2.5 | QA | 0.00 | 0.00 | 0.00 | 1.68 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.68 |
| 1.2.6 | PM | 0.00 | 0.00 | 0.00 | 1.43 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.43 |
| 1.2.6 | BA | 0.00 | 0.00 | 0.00 | 2.22 | 3.95 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 6.17 |
| 1.2.6 | DEV2 | 0.00 | 0.00 | 0.00 | 1.90 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.90 |
| 1.3.1 | PM | 0.00 | 0.00 | 0.00 | 1.10 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.10 |
| 1.3.1 | BA | 0.00 | 0.00 | 0.00 | 4.94 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.94 |
| 1.3.1 | QA | 0.00 | 0.00 | 0.00 | 4.94 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.94 |
| 1.3.2 | PM | 0.00 | 0.00 | 0.00 | 4.14 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.14 |
| 1.3.2 | DEV2 | 0.00 | 0.00 | 0.00 | 2.12 | 2.94 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 5.06 |
| 1.3.3 | BA | 0.00 | 0.00 | 0.00 | 0.00 | 4.55 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.55 |
| 1.3.3 | DEV1 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 8.77 | 0.00 | 3.39 | 0.00 | 0.00 | 12.16 |
| 1.3.3 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 2.73 | 3.75 | 1.54 | 0.78 | 0.00 | 0.00 | 0.00 | 0.00 | 8.81 |
| 1.3.4 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 4.03 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.03 |
| 1.3.4 | DEV1 | 0.00 | 0.00 | 0.00 | 0.00 | 8.57 | 3.75 | 3.83 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 16.15 |
| 1.3.5 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 2.83 | 0.40 | 3.20 | 2.51 | 0.00 | 0.00 | 0.00 | 0.00 | 8.94 |
| 1.3.5 | DEV2 | 0.00 | 0.00 | 0.00 | 0.00 | 6.86 | 0.00 | 0.00 | 5.73 | 0.00 | 3.99 | 0.00 | 0.00 | 16.58 |
| 1.3.6 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 1.71 | 3.35 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 5.06 |
| 1.3.6 | BA | 0.00 | 0.00 | 0.00 | 0.00 | 1.71 | 0.32 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.03 |
| 1.3.6 | DEV2 | 0.00 | 0.00 | 0.00 | 0.00 | 1.71 | 3.75 | 7.63 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 13.09 |
| 1.3.7 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.50 | 0.17 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.67 |
| 1.3.7 | DEV1 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.50 | 5.98 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 7.48 |
| 1.3.7 | DEV2 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.50 | 4.30 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 5.80 |
| 1.3.7 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.50 | 0.17 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.67 |
| 1.4.1 | QA | 0.00 | 0.00 | 0.00 | 1.71 | 9.27 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 10.98 |
| 1.4.2 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.50 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.50 |
| 1.4.2 | BA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.69 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.69 |
| 1.4.2 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.39 | 8.26 | 0.00 | 0.00 | 0.00 | 0.00 | 9.65 |
| 1.4.3 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.70 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.70 |
| 1.4.3 | BA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.24 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.24 |
| 1.4.3 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 8.90 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 8.90 |
| 1.4.4 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.43 | 0.20 | 0.00 | 0.00 | 0.00 | 0.00 | 3.63 |
| 1.4.4 | DEV1 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.19 | 3.23 | 0.00 | 0.00 | 0.00 | 0.00 | 5.42 |
| 1.4.4 | DEV2 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.07 | 6.27 | 0.00 | 0.00 | 0.00 | 0.00 | 6.34 |
| 1.4.4 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.71 | 0.00 | 0.00 | 0.00 | 0.00 | 2.71 |
| 1.4.5 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.45 | 0.00 | 0.00 | 4.45 |
| 1.4.5 | BA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.55 | 0.00 | 0.00 | 2.55 |
| 1.4.5 | DEV1 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.92 | 0.00 | 0.00 | 1.92 |
| 1.4.5 | DEV2 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.92 | 0.00 | 0.00 | 1.92 |
| 1.4.5 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.92 | 0.00 | 0.00 | 1.92 |
| 1.5.1 | BA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 6.02 | 4.58 | 0.00 | 10.60 |
| 1.5.1 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 4.24 | 0.00 | 0.00 | 4.24 |
| 1.5.2 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.43 | 1.63 | 0.00 | 5.06 |
| 1.5.2 | BA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 5.05 | 0.00 | 5.05 |
| 1.5.2 | DEV1 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.03 | 0.00 | 0.00 | 3.03 |
| 1.5.2 | DEV2 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.02 | 0.00 | 0.00 | 3.02 |
| 1.5.2 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.41 | 1.61 | 0.00 | 4.02 |
| 1.5.3 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 3.92 | 0.00 | 3.92 |
| 1.5.3 | DEV2 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.50 | 0.00 | 1.50 |
| 1.5.3 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 2.00 | 0.00 | 2.00 |
| 1.5.4 | PM | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.53 | 0.00 | 1.53 |
| 1.5.4 | BA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.54 | 0.00 | 1.54 |
| 1.5.4 | DEV1 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.54 | 0.00 | 1.54 |
| 1.5.4 | DEV2 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.53 | 0.00 | 1.53 |
| 1.5.4 | QA | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1.53 | 0.00 | 1.53 |

---

## 4. Kết quả sau cân bằng

### 4.1. So sánh trước và sau cân bằng theo thành viên

| Thành viên | Vai trò | `E` trước (h) | Utilization trước | `E` sau (h) | Utilization sau | Còn dư (h) |
| :--- | :-: | --: | --: | --: | --: | --: |
| Nguyễn Huy Hoàng | **PM** | 55.98 | 47.2% | 80.25 | **67.7%** | 38.25 |
| Nguyễn Thị Ngọc Khánh | **BA** | 83.33 | 70.3% | 77.95 | **65.8%** | 40.55 |
| Nguyễn Đăng Quyền | **DEV1** | 93.94 | 79.3% | 71.86 | **60.6%** | 46.64 |
| Nguyễn Duy Kiên | **DEV2** | 103.52 | 87.4% | 81.51 | **68.8%** | 36.99 |
| Nguyễn Thùy Dương | **QA** | 63.23 | 53.4% | 88.43 | **74.6%** | 30.07 |
| **Tổng nhóm** | | 400.00 | 67.5% | 400.00 | **67.5%** | 192.50 |
| **Chênh lệch Max – Min** | | | 40.1 điểm % | | **14.0 điểm %** | |

### 4.2. Ma trận tải tuần × vai trò (`5 × 12`)

Ma trận tính lại từ start/target của 28 gói, phân bổ giờ theo vai trò; ngày `01–07/02/2027` (W9) là `0 h`. Ô in đậm là quá tải so với trần:

| Vai trò | W1 | W2 | W3 | W4 | W5 | W6 | W7 | W8 | W9 | W10 | W11 | W12 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **PM** | 12.00 | 12.00 | 3.84 | 8.92 | 8.57 | 5.25 | 12.00 | 2.71 | 0.00 | 7.88 | 7.08 | 0.00 |
| **BA** | 6.86 | 10.90 | 12.00 | 11.99 | 10.21 | 0.32 | 5.93 | 0.00 | 0.00 | 8.57 | 11.17 | 0.00 |
| **DEV1** | 3.43 | 8.95 | 7.70 | 4.08 | 8.57 | 5.25 | 12.00 | 12.00 | 0.00 | 8.34 | 1.54 | 0.00 |
| **DEV2** | 2.77 | 6.78 | 7.24 | 12.00 | 11.51 | 5.25 | 12.00 | 12.00 | 0.00 | 8.93 | 3.03 | 0.00 |
| **QA** | 7.60 | 7.84 | 9.94 | 8.33 | 12.00 | 5.25 | 12.00 | 11.75 | 0.00 | 8.57 | 5.14 | 0.00 |
| **Capacity** | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 5.25 | 12.00 | 12.00 | 0.00 | 12.00 | 12.00 | 5.25 |

Tổng tải theo vai trò: **PM 80.25 h | BA 77.95 h | DEV1 71.86 h | DEV2 81.51 h | QA 88.43 h = 400.00 h**. Ma trận có **0 ô quá tải**.

### 4.3. Kiểm tra kết quả

| Kiểm tra | Kết quả |
| :--- | :--- |
| Tổng `E` sau cân bằng | **400.00 h** – khớp tuyệt đối `400.00 h` của tệp `02` (tổng Mục 4.2 = **`400.00 h`**) |
| Số thành viên `Utilization > 100%` (toàn dự án) | **0 / 5** |
| Số ô tuần × vai trò `> Capacity` | **0 / 60** |
| Chênh lệch tải vai trò toàn dự án | **QA 88.43 h** cao nhất; **DEV1 71.86 h** thấp nhất |

### 4.4. Capacity và quá tải theo lịch cố định

| Mức Capacity | Toàn nhóm | Mỗi thành viên | Utilization |
| :--- | ---: | ---: | ---: |
| **Lịch Tết** | `592.50 h` | `118.50 h` | **`400.00 / 592.50 = 67.5%`** |

Ma trận phân bổ đính kèm có **0 ô quá tải** trong 60 ô tuần × vai trò.

### 4.5. Kiểm tra sức chịu tải với dự phòng 15% (Stress Test)

Nếu dùng hết dự phòng `60.00 h`, tổng nỗ lực là `460.00 / 592.50 h = 77.6%`.

| Vai trò | `E` sau cân bằng (h) | Phần dự phòng theo tỷ lệ `E` (h) | Utilization khi dùng hết |
| :-: | --: | --: | --: |
| PM | 80.25 | 12.04 | 77.9% |
| BA | 77.95 | 11.69 | 75.6% |
| DEV1 | 71.86 | 10.78 | 69.7% |
| DEV2 | 81.51 | 12.23 | 79.1% |
| QA | 88.43 | 13.26 | 85.8% |
| **Tổng** | 400.00 | 60.00 | 77.6% |

`PM` phê duyệt việc dùng dự phòng và ghi rõ gói bị ảnh hưởng. Quỹ còn dư tính trên cả dự án; trong từng tuần cao điểm có thể không còn chỗ trống (Mục 8.2).

---

## 5. Trục 2 – Skill Gap và Single Point of Failure

### 5.1. Skill Matrix (tóm tắt từ tệp 01, Mục 3.2) và số người đạt mức tối thiểu

Mức tối thiểu cho vai trò `R` là `≥ 3.0` (thang 1–5). Điểm của `DEV1` đang gắn cờ `[chờ xác nhận]` trong tệp `01`.

| Kỹ năng | PM | BA | DEV1 | DEV2 | QA | Điểm TB | Số người đạt `≥ 3.0` | Nhận định |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| K1 Quản lý dự án | 4.0 | 3.0 | 3.0 | 3.0 | 3.5 | 3.30 | 5/5 | Đủ |
| K2 Phân tích nghiệp vụ | 3.0 | 4.0 | 4.0 | 3.5 | 3.5 | 3.60 | 5/5 | Đủ |
| K3 Thị giác máy tính & nhận dạng khuôn mặt | 3.0 | 3.5 | 3.5 | 3.5 | 4.0 | 3.50 | 5/5 | Đủ, `QA` mạnh nhất |
| K4 Tích hợp phần cứng & SDK vân tay | 3.0 | 2.0 | 2.0 | 2.0 | 2.5 | 2.30 | 1/5 | **Skill Gap và SPOF** |
| K5 Cơ sở dữ liệu | 3.5 | 3.0 | 3.0 | 3.0 | 3.5 | 3.20 | 5/5 | Đủ |
| K6 Backend/API | 3.5 | 2.0 | 4.0 | 4.0 | 2.0 | 3.10 | 3/5 | Đủ nhưng chỉ 3 người |
| K7 Giao diện | 3.0 | 2.5 | 4.0 | 3.0 | 2.5 | 3.00 | 3/5 | Đủ nhưng chỉ 3 người |
| K8 Dữ liệu mẫu sinh trắc học | 3.0 | 3.0 | 3.0 | 3.0 | 3.0 | 3.00 | 5/5 | Đủ, sát mức tối thiểu |
| K9 Kiểm thử & đánh giá độ chính xác | 3.0 | 3.0 | 3.0 | 3.0 | 3.0 | 3.00 | 5/5 | Đủ, sát mức tối thiểu |
| K10 Báo cáo & thuyết trình | 3.0 | 4.5 | 4.0 | 3.5 | 4.0 | 3.80 | 5/5 | Đủ |

### 5.2. Skill Gap theo gói WBS

| Mã | Gói WBS | Kỹ năng | Người `R` | Điểm | Yêu cầu | Khoảng trống | Mức độ |
| :-: | :-: | :--- | :---: | :---: | :---: | :---: | :---: |
| **G1** | `1.2.3` Chốt công nghệ và thiết bị/SDK vân tay | `K4` | DEV1, DEV2 | 2.0 / 2.0 | 3.0 | **1.0** | 🔴 Cao |
| **G2** | `1.3.4` Module xác thực vân tay và Simulator | `K4` | DEV1 | 2.0 | 3.0 | **1.0** | 🔴 Cao |
| **G3** | `1.3.7` Tích hợp toàn hệ thống (có thành phần vân tay) | `K4` | DEV1, DEV2 | 2.0 / 2.0 | 3.0 | **1.0** | 🔴 Cao |
| **G4** | `1.4.3` Đo tỷ lệ xác thực vân tay (`MT2 ≥ 95%`) | `K4` | QA | 2.5 | 3.0 | **0.5** | 🟡 Trung bình |

### 5.3. Single Point of Failure (SPOF)

| Mã | Phát hiện | Căn cứ | Mức độ | Phương án khắc phục |
| :-: | :--- | :--- | :---: | :--- |
| **S1** | Kỹ năng `K4` chỉ **01** thành viên đạt `≥ 3.0` (`PM` = 3.0) | Bảng 5.1: `K4` đạt 1/5 người | 🔴 Cao | `PM` đồng hành `DEV1` ở `1.3.4` (dòng A13, `1.13 h`); `Simulator` dự phòng (`GĐ-02`) đã có trong phạm vi gói `1.3.4`; chốt SDK ở `1.2.3` trước khi mua thiết bị (tệp `05`, Mục 2.2) |
| **S2** | Gói `1.3.4` có `R` duy nhất là `DEV1`, người dự phòng duy nhất là `PM` | `K4` DEV2 = 2.0 nên `DEV2` không thay thế được | 🔴 Cao | `Pair Work` `DEV1` ↔ `PM` ở Tuần 4–8; `DEV2` tham gia từ phần tích hợp `1.3.7` để làm quen SDK |
| **S3** | Gói `1.3.3` (nhận diện khuôn mặt) có `R` duy nhất là `DEV1` | `K3`: `QA` 4.0, `DEV2` 3.5 có thể thay thế | 🟡 Trung bình | `QA` giữ vai trò `Backup` (dòng A11: xây tập đánh giá, hiểu sâu mô hình); `DEV2` review code ở `1.3.7` |
| **S4** | Gói `1.3.5` (Backend) và `1.3.6` (UI) có `R` duy nhất là `DEV2` | `K6`: `DEV1` 4.0, `PM` 3.5; `K7`: `DEV1` 4.0, `PM` 3.0 | 🟡 Trung bình | `PM` đã nhận một phần việc (dòng A14, A15) nên có thể tiếp quản; `DEV1` là `Backup` khi `DEV2` vắng (ghép cặp `DEV1` ↔ `DEV2` theo tệp `04` Task 01) |
| **S5** | `K6`, `K7` chỉ có **03** người đạt `≥ 3.0` (`PM`, `DEV1`, `DEV2`) | Bảng 5.1 | 🟡 Trung bình | Nếu `DEV1` hoặc `DEV2` vắng quá 1 tuần ở GĐ `1.3`, kích hoạt dự phòng theo Mục 4.4 và rà soát lại phạm vi qua `Change Request` |

### 5.4. Biện pháp khắc phục và quỹ giờ học trước

| Biện pháp | Áp dụng cho | Nội dung | Giờ dự kiến | Nguồn giờ |
| :--- | :--- | :--- | ---: | :--- |
| **Nghiên cứu trước** | G1, G2, S1 | `DEV1` đọc tài liệu SDK, chạy mẫu thiết bị vào Tuần 4 (dòng B05) | 1.00 h | Nằm trong `E` của gói `1.3.4` (dời sớm), **không cộng thêm** |
| **Pair Work** | G2, S1, S2 | `DEV1` ↔ `PM` ở `1.3.4` (viết Simulator, đọc SDK) | 1.13 h | Dòng A13, nằm trong `E` của gói `1.3.4` |
| **Pair Work** | G3 | `DEV1` ↔ `DEV2` tích hợp, `PM` rà soát code | 0.47 h + giờ của `DEV1`/`DEV2` | Dòng A18, nằm trong `E` của gói `1.3.7` |
| **Backup** | S3, S4 | `QA` hiểu mô hình khuôn mặt, `PM` hiểu Backend/UI | 1.08 h + 3.07 h | Dòng A11, A14, A15 |
| **Hỗ trợ kiểm thử vân tay** | G4 | `DEV1` bàn giao script/hướng dẫn đọc kết quả vân tay cho `QA` trước Tuần 9; `PM` và `BA` nhận một phần việc ghi nhận số liệu | 1.25 h + 0.63 h | Dòng A21, A22 |

Việc học trước **không cộng thêm giờ** vào baseline vì đã nằm trong việc ẩn (`15%–25%` nhúng vào `M` của gói theo tệp `02`). Nếu giờ nghiên cứu vượt dự kiến, `PM` xem xét dùng quỹ dự phòng theo quy tắc ở Mục 4.4.

---

## 6. Trục 3 – Khả thi hạ tầng, dữ liệu và ngân sách

Nguồn: tệp `01` (Mục 5), tệp `05` (Mục 2 và 4), tệp `02` (Mục 7.1).

| Hạng mục | Hiện trạng và yêu cầu | Đánh giá | Phương án dự phòng miễn phí/khả thi | Trạng thái |
| :--- | :--- | :---: | :--- | :---: |
| **Máy tính cá nhân** | Dùng 05 laptop sẵn có; yêu cầu tối thiểu `RAM 8 GB`, SSD trống `≥ 20 GB` cho `DEV1`, `DEV2`, `QA` (tệp `05`, Mục 2.1). **Chưa ai khai cấu hình thật** (tệp `01`, Mục 5.1) | ⚠️ Chưa kiểm chứng | Chạy thử mô hình trên `Colab`/`Kaggle` bản miễn phí nếu laptop `DEV1` không đủ | **Chờ bổ sung cấu hình** |
| **GPU / Cloud** | Nhận dạng khuôn mặt chạy cục bộ; `Colab`/`Kaggle` chỉ là dự phòng (`12–16 GB RAM`, GPU T4 theo phiên) | ✅ Khả thi | Không lưu dữ liệu sinh trắc học thật trên Cloud | Đạt |
| **Camera** | Cần 01 webcam `≥ 720p`, `≥ 30 fps`; dùng webcam laptop (0 VNĐ) | ✅ Khả thi | Mua webcam USB khoảng `250.000 – 450.000 VNĐ` nếu webcam máy mờ | Chốt ở `1.2.3` |
| **Đầu đọc vân tay** | Cần 01 thiết bị có SDK; 3 phương án: mượn (0 VNĐ), mua (khoảng `150.000 – 1.800.000 VNĐ`), `Simulator` (0 VNĐ) (tệp `05`, Mục 2.2) | ⚠️ Rủi ro `K4` và giao hàng | `Simulator` đã nằm trong phạm vi gói `1.3.4`; kiểm tra SDK trước khi mua | Chốt ở `1.2.3` |
| **Phần mềm, thư viện, CSDL** | 100% mã nguồn mở, chạy cục bộ/LAN, CSDL `< 500 MB` | ✅ Khả thi | Không cần Cloud trả phí | Đạt |
| **Dữ liệu sinh trắc học** | Giả định `GĐ-04`: `20–30` tình nguyện viên, có phiếu đồng thuận, dung lượng `< 1 GB`, lưu nội bộ, không đưa lên GitHub. Gói `1.3.1` có `E = 3.08 h` | ⚠️ Chặt chẽ | Với 20–30 người, mỗi người khoảng **6–9 phút** (gồm phiếu đồng thuận); nên thu theo một buổi tập trung do `BA` và `QA` thực hiện. Nếu chỉ có ít hơn 20 người, giảm số mẫu theo điều kiện ánh sáng và ghi rõ trong biên bản `Pilot`, không kéo dài `1.3.1` | Chốt số mẫu ở `1.3.1` |
| **Chi phí trực tiếp** | `KB1` (mượn thiết bị): khoảng `92.000 – 287.500 VNĐ` tổng, `~18k – 58k` VNĐ/người; `KB2` (mua thiết bị): khoảng `379.500 – 2.012.500 VNĐ` tổng, `~76k – 403k` VNĐ/người (tệp `05`, Mục 4.3) | ✅ Trong khả năng sinh viên | Ưu tiên `KB1`; chỉ mua thiết bị khi `1.2.3` xác nhận SDK mở | Chờ `1.2.3` |
| **Chi phí nhân công quy đổi** | Baseline `23.429.350 VNĐ`, có dự phòng 15% là `26.943.753 VNĐ` (tệp `02`, Mục 6.2–6.3 & 7.1); chi phí này **không chi tiền mặt** | ✅ Chỉ phục vụ dự toán học phần | Không áp dụng | Đạt |

**Kết luận Trục 3:** Dự án khả thi về hạ tầng và chi phí vì 100% dùng máy cá nhân và phần mềm mã nguồn mở. Hai điểm cần theo dõi là **dữ liệu mẫu** (thời gian thu thập ngắn) và **thiết bị vân tay/SDK** (liên quan trực tiếp `Skill Gap K4`). Cấu hình laptop thật chưa có nên đánh giá phần cứng chỉ ở mức chấp nhận có điều kiện.

---

## 7. Trục 4 – Đồng bộ `Estimate` và `Start/Target Date` lên GitHub Projects

### 7.1. Quy ước cập nhật

- **`Estimate`** = `E` của PERT (đơn vị: giờ), giữ nguyên sau cân bằng tải.
- **`Start Date` / `Target Date`**: quy đổi từ tuần theo công thức `Ngày = Ngày thứ Hai của Tuần 1 + (Số tuần − 1) × 7` (Start lấy thứ Hai của tuần bắt đầu, Target lấy Chủ nhật của tuần kết thúc). Ngày thứ Hai của Tuần 1 do nhóm chốt theo lịch học thật.
- **Assignees**: gồm `R` chính và các vai trò hỗ trợ ở Bảng 3.4 có `≥ 0.3 h`.
- Cột `GitHub #` ở tệp `02` (Mục 2.2) đã được cập nhật số Issue thật (`#2`–`#30`) và đồng bộ `400.00 h` lên Project `#18`.

### 7.2. Bảng dữ liệu để nhập lên 28 Issues

| Gói WBS | `Estimate` (h) | Assignees (giờ sau cân bằng) | Start date | Target date |
| :-: | --: | :--- | :-: | :-: |
| `1.1.1` | 9.20 | Hoàng (4.58), Kiên (2.77), Dương (1.85) | `2026-12-07` | `2026-12-20` |
| `1.1.2` | 10.98 | Hoàng (8.23), Dương (2.75) | `2026-12-08` | `2026-12-16` |
| `1.1.3` | 14.84 | Hoàng (2.23), Khánh (12.61) | `2026-12-10` | `2026-12-17` |
| `1.1.4` | 18.10 | Hoàng (2.72), Quyền (12.38), Dương (3.00) | `2026-12-12` | `2026-12-19` |
| `1.1.5` | 11.28 | Hoàng (1.68), Kiên (6.78), Dương (2.82) | `2026-12-14` | `2026-12-17` |
| `1.1.6` | 10.98 | Hoàng (3.30), Khánh (4.37), Dương (3.31) | `2026-12-18` | `2026-12-20` |
| `1.2.1` | 11.28 | Hoàng (1.68), Khánh (6.78), Dương (2.82) | `2026-12-20` | `2026-12-30` |
| `1.2.2` | 21.66 | Hoàng (2.00), Khánh (10.83), Dương (8.83) | `2026-12-22` | `2026-12-28` |
| `1.2.3` | 9.50 | Hoàng (1.42), Quyền (4.27), Kiên (3.81) | `2026-12-21` | `2026-12-23` |
| `1.2.4` | 11.57 | Quyền (7.51), Kiên (4.06) | `2026-12-26` | `2026-12-30` |
| `1.2.5` | 11.28 | Hoàng (2.25), Kiên (7.35), Dương (1.68) | `2026-12-28` | `2027-01-01` |
| `1.2.6` | 9.50 | Hoàng (1.43), Khánh (6.17), Kiên (1.90) | `2026-12-29` | `2027-01-08` |
| `1.3.1` | 10.98 | Hoàng (1.10), Khánh (4.94), Dương (4.94) | `2026-12-31` | `2027-01-02` |
| `1.3.2` | 9.20 | Hoàng (4.14), Kiên (5.06) | `2027-01-01` | `2027-01-05` |
| `1.3.3` | 25.52 | Khánh (4.55), Quyền (12.16), Dương (8.81) | `2027-01-06` | `2027-02-09` |
| `1.3.4` | 20.18 | Hoàng (4.03), Quyền (16.15) | `2027-01-06` | `2027-01-23` |
| `1.3.5` | 25.52 | Hoàng (8.94), Kiên (16.58) | `2027-01-06` | `2027-02-10` |
| `1.3.6` | 20.18 | Hoàng (5.06), Khánh (2.03), Kiên (13.09) | `2027-01-10` | `2027-01-24` |
| `1.3.7` | 16.62 | Hoàng (1.67), Quyền (7.48), Kiên (5.80), Dương (1.67) | `2027-01-16` | `2027-02-10` |
| `1.4.1` | 10.98 | Dương (10.98) | `2027-01-03` | `2027-01-09` |
| `1.4.2` | 14.84 | Hoàng (1.50), Khánh (3.69), Dương (9.65) | `2027-01-20` | `2027-02-10` |
| `1.4.3` | 14.84 | Hoàng (3.70), Khánh (2.24), Dương (8.90) | `2027-01-19` | `2027-02-10` |
| `1.4.4` | 18.10 | Hoàng (3.63), Quyền (5.42), Kiên (6.34), Dương (2.71) | `2027-01-23` | `2027-02-10` |
| `1.4.5` | 12.76 | Hoàng (4.45), Khánh (2.55), Quyền (1.92), Kiên (1.92), Dương (1.92) | `2027-02-10` | `2027-02-12` |
| `1.5.1` | 14.84 | Khánh (10.60), Dương (4.24) | `2027-02-11` | `2027-02-17` |
| `1.5.2` | 20.18 | Hoàng (5.06), Khánh (5.05), Quyền (3.03), Kiên (3.02), Dương (4.02) | `2027-02-13` | `2027-02-20` |
| `1.5.3` | 7.42 | Hoàng (3.92), Kiên (1.50), Dương (2.00) | `2027-02-17` | `2027-02-20` |
| `1.5.4` | 7.67 | Hoàng (1.53), Khánh (1.54), Quyền (1.54), Kiên (1.53), Dương (1.53) | `2027-02-21` | `2027-02-21` |

---

## 8. Rủi ro còn lại và việc cần xác nhận

### 8.1. Việc cần xác nhận trước khi chốt `Baseline`

| STT | Việc cần xác nhận | Người xác nhận | Ảnh hưởng nếu chưa chốt |
| :-: | :--- | :---: | :--- |
| 1 | Đồng ý nhận phần việc chuyển giao ở Bảng A, B, C. `QA` tăng nhiều nhất (`63.23 h` → `88.43 h`) | Cả 05 thành viên | Nếu không đồng ý thì phải lập lại lịch |
| 2 | Xác nhận điểm Skill Matrix cột `DEV1` (đang `[chờ xác nhận]`) | Nguyễn Đăng Quyền | Gap `K4` và SPOF có thể thay đổi |
| 3 | Chốt tuần thi thật của từng thành viên | Cả nhóm | Bảng `Available Hours` và toàn bộ Utilization phải tính lại |
| 4 | Bổ sung cấu hình laptop (CPU/RAM/GPU) | Cả nhóm | Đánh giá hạ tầng ở Mục 6 chưa kiểm chứng |
| 5 | Ghi nhận thay đổi RACI theo Bảng 3.4 qua `Change Request` | `PM` + `DEV2` | RACI gốc không khớp phân bổ giờ thực tế |

### 8.2. Danh sách tuần cần theo dõi sát (tải từ `90%` công suất)

| Tuần | Vai trò | Tải / Công suất (h) |
| :-: | :-: | --: |
| W1 | PM | 12.00 / 12.00 |
| W2 | PM | 12.00 / 12.00 |
| W2 | BA | 10.90 / 12.00 |
| W3 | BA | 12.00 / 12.00 |
| W4 | BA | 12.00 / 12.00 |
| W4 | DEV2 | 12.00 / 12.00 |
| W5 | DEV2 | 11.51 / 12.00 |
| W5 | QA | 12.00 / 12.00 |
| W6 | PM | 5.25 / 5.25 |
| W6 | DEV1 | 5.25 / 5.25 |
| W6 | DEV2 | 5.25 / 5.25 |
| W6 | QA | 5.25 / 5.25 |
| W7 | PM | 12.00 / 12.00 |
| W7 | DEV1 | 12.00 / 12.00 |
| W7 | DEV2 | 12.00 / 12.00 |
| W7 | QA | 12.00 / 12.00 |
| W8 | DEV1 | 12.00 / 12.00 |
| W8 | DEV2 | 12.00 / 12.00 |
| W8 | QA | 11.76 / 12.00 |
| W11 | BA | 11.17 / 12.00 |

`PM` so giờ thực tế với kế hoạch mỗi tuần cho các ô trên.

---

## 9. Kết luận và đối chiếu Checklist

1. **Trước cân bằng:** không ai vượt quỹ toàn dự án nhưng có **6/25** ô giai đoạn × vai trò vượt 100%.
2. **Sau cân bằng:** cao nhất `QA` `74.6%`, thấp nhất `DEV1` `60.6%`; **0/60** ô tuần × vai trò vượt công suất; tổng `E` giữ `400.00 h`.
3. **Skill Gap:** `K4` là khoảng trống lớn nhất (G1–G4) và là SPOF (S1–S2); đã có biện pháp `Pair Work`, `Backup`, học trước và `Simulator` dự phòng.
4. **Hạ tầng, dữ liệu, ngân sách:** khả thi với máy cá nhân và mã nguồn mở; cần theo dõi dữ liệu mẫu và thiết bị vân tay.
5. **Đồng bộ GitHub Projects:** đã lập đủ 28 dòng `Estimate` và `Start/Target` (Mục 7.2); việc nhập lên GitHub Projects thực hiện trên giao diện web (sẽ cập nhật lại ngày cụ thể ở Bước 3–4 từ kết quả CPM).

| Checklist | Nội dung | Minh chứng tại tệp này | Trạng thái |
| :-: | :--- | :--- | :---: |
| `C10` | Không ai quá tải; chênh lệch `≤ 20%` | Mục 4.1, 4.2 (cao nhất `74.6%`, chênh lệch `14.0` điểm %) | Đạt về tính toán, chờ xác nhận chuyển giao |
| `C11` | Skill Matrix, Skill Gap, SPOF kèm phương án | Mục 5.1 – 5.4 | Chờ `DEV1` xác nhận điểm |
| `C12` | Khả thi dữ liệu, phần cứng/Cloud, chi phí, có phương án dự phòng | Mục 6 | Chờ cấu hình laptop |
| `C13` | `Estimate` và `Start/Target Date` khớp kết quả sau cân bằng | Mục 7.2 | Chờ nhập lên GitHub Projects |

---

## 10. Nhật ký phiên bản

| Phiên bản | Ngày | Người thực hiện | Nội dung |
| :-: | :-: | :--- | :--- |
| `v1.0` | 12/12/2026 | Nguyễn Huy Hoàng (PM) | Lập tệp `03`: Utilization trước/sau cân bằng, Skill Gap/SPOF, khả thi hạ tầng, bảng đồng bộ GitHub Projects |
| `v1.1` | 30/12/2026 | Nhóm `nhom4-66httt1` | Hoàn thiện Utilization và danh sách ô theo dõi theo Capacity ban đầu. |
| `v1.2` | 30/12/2026 | Nhóm `nhom4-66httt1` | **Đã phân bổ sai số làm tròn** trong Mục 3.4 (tối đa `0.02 h`/ô, chỉ chỉnh vai trò đã có giờ) để 28 dòng khớp đúng `E` PERT và 5 cột khớp đúng `81.75 | 84.45 | 81.86 | 80.01 | 71.93 = 400.00 h`. Tính lại Mục 4.2 từ Mục 3.4 + Bảng B; giữ nguyên dòng tổng và không sửa Bảng B *(đã kiểm chứng tự động bằng script)*. |
| `v1.3` | 31/12/2026 | Nhóm `nhom4-66httt1` | **Baseline Tết:** cập nhật Capacity `592.50 h`, ma trận `5 × 12` đúng phân bổ đính kèm, kết thúc `21/02/2027`, buffer `7 ngày`, `0` ô quá tải. |