# 01. CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC DỰ ÁN (RBS, SKILL MATRIX & AVAILABLE HOURS)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 03 – Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
- **Người phụ trách tệp:** Nguyễn Thị Ngọc Khánh (Thành viên, BA) – MSV `2451160797`
- **Tài liệu đầu vào & tham chiếu:**
  - `nhom4-66httt1/danhsachnhom.md` (Danh sách 05 thành viên, vai trò và tỷ lệ đóng góp 20%/người)
  - `01_tong_quan_va_muc_tieu.md` (Mục tiêu SMART `MT1`–`MT5`, lộ trình dự kiến 12 tuần)
  - `02_tuyen_bo_pham_vi.md` (Phân hệ `F1`–`F9`, Out-of-Scope, Giả định `GĐ-01`–`GĐ-07`)
  - `03_wbs_phan_ra_cong_viec.md` (Cấu trúc WBS 3 cấp gồm 05 giai đoạn `1.1`–`1.5` và 28 gói công việc `1.1.1`–`1.5.4`)
  - `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI cho 28 gói công việc)
  - `02_bang_uoc_luong_pert_wbs.md` (PERT, phân bổ giờ công theo vai trò, Demand và đơn giá quy đổi)
  - `04_checklist_kiem_tra_uoc_luong.md` (trạng thái tự kiểm tra C01–C15 và các nội dung còn chờ)
  - `05_du_toan_chi_phi_va_ha_tang.md` (ngưỡng cấu hình, hạ tầng, dữ liệu và dự toán)
- **Phiên bản tài liệu:** `v1.2 – Đã đối chiếu PERT, Checklist và dự toán hạ tầng` *(Số liệu thực tế còn chờ xác nhận: điểm kỹ năng DEV1, lịch thi, cấu hình thiết bị, lựa chọn phần cứng và số lượng mẫu dữ liệu.)*

> **Lưu ý về tính trung thực dữ liệu:** Điểm kỹ năng (`K1`–`K10`) và quỹ giờ rảnh/tuần được cập nhật từ số liệu khảo sát nội bộ nhóm (Đợt 0). Các điểm còn thiếu hoặc cần rà soát lại gồm:
> 1. Trong phiếu khảo sát gửi về, mục thành viên DEV thứ hai bị ghi nhầm tên thành `Nguyễn Thị Ngọc Khánh _DEV` — tạm ánh xạ vào **Nguyễn Đăng Quyền (`DEV1`)** theo `danhsachnhom.md` và gắn cờ `[Cần DEV1 xác nhận lại]`.
> 2. **Giả định mới về quỹ giờ (cập nhật `v1.3`):** Áp dụng thống nhất cho cả 05 thành viên: tuần bình thường rảnh **`12.0 h/tuần`**, tuần bận/thi rảnh **`7.0 h/tuần`** (tạm giả định 02 tuần thi: giữa kỳ tại GĐ 3 – **Tuần 6** và cuối kỳ tại GĐ 5 – **Tuần 12**), với `Focus Factor = 0.75` → khả dụng **`9.00 h/tuần thường`** và **`5.25 h/tuần thi`**. *(Thay thế giả định cũ `3.0–3.5 h/tuần` không khớp bảng `100.00 h/thành viên`.)*
> 3. Thông số cấu hình laptop cá nhân (CPU, RAM, GPU) chưa được các thành viên điền trong Đợt 0.

---

## MỤC LỤC

1. [Mục đích và phạm vi áp dụng](#1-mục-đích-và-phạm-vi-áp-dụng)
2. [Cấu trúc phân rã nguồn lực (RBS – Resource Breakdown Structure)](#2-cấu-trúc-phân-rã-nguồn-lực-rbs--resource-breakdown-structure)
   - [2.1. Sơ đồ phân cấp RBS (4 nhóm nguồn lực)](#21-sơ-đồ-phân-cấp-rbs-4-nhóm-nguồn-lực)
   - [2.2. Bảng chi tiết 4 nhóm nguồn lực của dự án](#22-bảng-chi-tiết-4-nhóm-nguồn-lực-của-dự-án)
3. [Ma trận kỹ năng của nhóm dự án (Skill Matrix)](#3-ma-trận-kỹ-năng-của-nhóm-dự-án-skill-matrix)
   - [3.1. Quy ước thang điểm đánh giá năng lực (1–5)](#31-quy-ước-thang-điểm-đánh-giá-năng-lực-15)
   - [3.2. Bảng Skill Matrix theo kỹ năng cốt lõi của đề tài](#32-bảng-skill-matrix-theo-kỹ-năng-cốt-lõi-của-đề-tài)
   - [3.3. Nhận diện sớm khoảng trống kỹ năng (Skill Gap) và điểm nghẽn (SPOF)](#33-nhận-diện-sớm-khoảng-trống-kỹ-năng-skill-gap-và-điểm-nghẽn-spof)
4. [Quỹ giờ khả dụng thực tế (Available Hours)](#4-quỹ-giờ-khả-dụng-thực-tế-available-hours)
   - [4.1. Công thức và nguyên tắc xác định](#41-công-thức-và-nguyên-tắc-xác-định)
   - [4.2. Bảng khai báo giờ rảnh thực tế và Focus Factor theo thành viên](#42-bảng-khai-báo-giờ-rảnh-thực-tế-và-focus-factor-theo-thành-viên)
   - [4.3. Bảng tổng hợp Available Hours theo 5 giai đoạn (12 tuần)](#43-bảng-tổng-hợp-available-hours-theo-5-giai-đoạn-12-tuần)
   - [4.4. Đối chiếu Demand PERT với Capacity theo vai trò](#44-đối-chiếu-demand-pert-với-capacity-theo-vai-trò)
5. [Hiện trạng hạ tầng tính toán, thiết bị, phần mềm và dữ liệu](#5-hiện-trạng-hạ-tầng-tính-toán-thiết-bị-phần-mềm-và-dữ-liệu)
   - [5.1. Cấu hình máy tính cá nhân và thiết bị ngoại vi](#51-cấu-hình-máy-tính-cá-nhân-và-thiết-bị-ngoại-vi)
   - [5.2. Phần mềm, thư viện, công cụ và nguồn dữ liệu NCKH](#52-phần-mềm-thư-viện-công-cụ-và-nguồn-dữ-liệu-nckh)
   - [5.3. Đánh giá khả thi và phương án dự phòng](#53-đánh-giá-khả-thi-và-phương-án-dự-phòng)
6. [Xác nhận số liệu đầu vào của các thành viên](#6-xác-nhận-số-liệu-đầu-vào-của-các-thành-viên)

---

## 1. Mục đích và phạm vi áp dụng

Tài liệu này thiết lập **cơ sở năng lực cung ứng nguồn lực (Resource Capacity & RBS)** cho toàn bộ 28 gói công việc WBS Cấp 3 (`1.1.1`–`1.5.4`) của dự án `01-nckh`, phục vụ trực tiếp cho các tệp tiếp theo trong Task 03:
- Là đầu vào quy đổi đơn vị đo và ràng buộc năng lực cho **`02_bang_uoc_luong_pert_wbs.md`** và **`05_du_toan_chi_phi_va_ha_tang.md`**.
- Là dữ liệu `Capacity`, `Skill Matrix` và hiện trạng phần cứng/dữ liệu để đối chiếu `Demand vs. Capacity` (`Utilization %`), phát hiện `Skill Gap` / `SPOF` và cân bằng tải trong **`03_danh_gia_va_can_bang_nguon_luc.md`**.
- Làm minh chứng đối chiếu cho các tiêu chí Checklist `C04`, `C08`, `C09`, `C11`, `C12` trong **`04_checklist_kiem_tra_uoc_luong.md`**.

---

## 2. Cấu trúc phân rã nguồn lực (RBS – Resource Breakdown Structure)

### 2.1. Sơ đồ phân cấp RBS (4 nhóm nguồn lực)

```text
0.0 [RBS] Nguồn lực Dự án: Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay
├── 1.0 Nhân lực (Human Resources) — [Đơn vị: person-hours]
│   ├── 1.1 Quản lý dự án (PM) — Nguyễn Huy Hoàng
│   ├── 1.2 Phân tích nghiệp vụ & Tài liệu (BA) — Nguyễn Thị Ngọc Khánh
│   ├── 1.3 Phát triển giải pháp kỹ thuật, AI & Sinh trắc học (DEV1) — Nguyễn Đăng Quyền
│   ├── 1.4 Phát triển Backend, CSDL & Giao diện (DEV2) — Nguyễn Duy Kiên
│   └── 1.5 Đảm bảo chất lượng & Kiểm thử (QA) — Nguyễn Thùy Dương
├── 2.0 Hạ tầng tính toán & Thiết bị (Hardware / Compute) — [Đơn vị: GB RAM / Giờ GPU / Số thiết bị]
│   ├── 2.1 Máy tính cá nhân của thành viên (Laptop/PC phát triển & chạy demo)
│   ├── 2.2 Tài nguyên Cloud / GPU bổ sung (Google Colab / Kaggle miễn phí — dự phòng nếu cần)
│   └── 2.3 Thiết bị thu thập sinh trắc học (Camera / Webcam & Đầu đọc vân tay USB)
├── 3.0 Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data) — [Đơn vị: Tài khoản / GB / Bộ mẫu]
│   ├── 3.1 Công cụ quản lý dự án & mã nguồn (Git, GitHub, GitHub Projects, Draw.io/Mermaid)
│   ├── 3.2 Môi trường lập trình, thư viện AI/CV mã nguồn mở & SDK vân tay
│   ├── 3.3 Hệ quản trị CSDL quan hệ (CSDL chạy cục bộ/LAN thử nghiệm)
│   └── 3.4 Bộ dữ liệu NCKH (Ảnh khuôn mặt & mẫu vân tay tự thu thập có đồng thuận + Seed Data)
└── 4.0 Ngân sách & Dự phòng (Budget & Contingency) — [Đơn vị: VNĐ]
    ├── 4.1 Chi phí trực tiếp (Thiết bị đọc vân tay nếu mua/mượn, in ấn tài liệu/biểu mẫu)
    ├── 4.2 Chi phí nhân công quy đổi giả định theo vai trò (phục vụ lập dự toán CNTT)
    └── 4.3 Quỹ dự phòng rủi ro ước lượng (Contingency Reserve: 10%–20%)
```

### 2.2. Bảng chi tiết 4 nhóm nguồn lực của dự án

| Mã RBS | Nhóm nguồn lực | Thành phần cụ thể phục vụ dự án `01-nckh` | Đơn vị đo thống nhất | Trạng thái / Ghi chú |
| :-: | :--- | :--- | :---: | :--- |
| **RBS-1** | **Nhân lực (Human Resources)** | 05 thành viên lớp `66HTTT1` theo đúng phân vai tại `danhsachnhom.md` và `04_raci_va_kiem_soat_pham_vi.md`: `PM` (Hoàng), `BA` (Khánh), `DEV1` (Quyền), `DEV2` (Kiên), `QA` (Dương). | Giờ công (`person-hours`) | Lịch Tết: tổng Capacity **`592.50 giờ`** trong 12 tuần (`118.50 giờ/thành viên`; chi tiết Mục 4). |
| **RBS-2** | **Hạ tầng tính toán & Thiết bị (Hardware / Compute)** | - 05 máy tính cá nhân của thành viên (trọng tâm `DEV1`, `DEV2` chạy nhận dạng khuôn mặt, backend, CSDL, UI).<br>- `01` Camera (Webcam laptop hoặc USB Camera phổ thông).<br>- `01` Đầu đọc vân tay USB có SDK hỗ trợ *(kèm phương án Simulator dự phòng theo `GĐ-02`)*.<br>- Tài nguyên GPU Cloud miễn phí (Colab/Kaggle) *(chỉ dùng nếu cần thử nghiệm/đánh giá mô hình nặng)*. | `GB RAM` / `Giờ GPU` / `Số thiết bị` | Cấu hình chi tiết laptop và model đầu đọc vân tay đang ở trạng thái `[Chờ bổ sung]` tại Mục 5.1. |
| **RBS-3** | **Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)** | - **QLDA & Giao tiếp:** Git, GitHub, GitHub Projects, công cụ vẽ sơ đồ (Draw.io/Mermaid), trình soạn thảo Markdown/Office.<br>- **Phát triển:** IDE (VS Code...), thư viện nhận dạng khuôn mặt mã nguồn mở, SDK thiết bị vân tay, framework Backend/Frontend, Hệ quản trị CSDL quan hệ.<br>- **Dữ liệu:** Tập ảnh khuôn mặt & mẫu vân tay thử nghiệm tự thu thập có đồng thuận (lưu nội bộ, không đẩy lên GitHub) + bộ dữ liệu danh mục giả lập (Seed Data). | `Số tài khoản` / `Số bộ mẫu` / `Dung lượng (GB)` | Dùng phần mềm miễn phí / mã nguồn mở (0đ bản quyền); Tech Stack cụ thể chốt ở gói `1.2.3` (`GĐ-06`). |
| **RBS-4** | **Ngân sách & Dự phòng (Budget & Contingency)** | - **Chi phí trực tiếp:** Thiết bị nếu phải mua, in ấn và Pilot; kịch bản cơ sở mượn/dùng sẵn (KB1) khoảng `80.000–250.000 VNĐ`, kịch bản tự mua (KB2) khoảng `330.000–1.750.000 VNĐ`.<br>- **Nhân công quy đổi giả định:** `400.00 giờ` Baseline PERT, tương đương `23.420.750 VNĐ` theo đơn giá vai trò.<br>- **Dự phòng:** Tách riêng `15%` theo tệp `02`/`05`: `60.00 giờ` (`3.513.113 VNĐ`) cho nhân công; chi phí trực tiếp dự phòng tính riêng bằng `15% × A` trong tệp `05`. | `VNĐ` / `person-hours` | Chi phí nhân công là giá trị quy đổi học phần, không phải khoản lương phải chi. Tổng giờ có dự phòng là `460.00 h`; xem Mục 4.4. |

---

## 3. Ma trận kỹ năng của nhóm dự án (Skill Matrix)

### 3.1. Quy ước thang điểm đánh giá năng lực (1–5)

| Điểm | Mức độ thành thạo | Diễn giải cụ thể |
| :-: | :--- | :--- |
| **1** | Mới biết / Chưa có kinh nghiệm | Chưa từng làm thực tế, mới đọc khái niệm; cần người hướng dẫn và thời gian tự học nhiều. |
| **2** | Cơ bản | Đã từng làm bài tập nhỏ/lab có hướng dẫn; triển khai được phần đơn giản nhưng chậm khi gặp lỗi. |
| **3** | Trung bình / Đáp ứng yêu cầu | Làm độc lập được các tác vụ chuẩn trong môn học/đề tài; tự tra cứu tài liệu xử lý lỗi cơ bản. |
| **4** | Khá / Vững | Có kinh nghiệm làm dự án thực tế hoặc đồ án tương tự; thiết kế tốt và hỗ trợ được thành viên khác. |
| **5** | Thành thạo | Làm chủ hoàn toàn công nghệ/nghiệp vụ; tối ưu được hiệu năng, xử lý sự cố phức tạp và review cho cả nhóm. |

### 3.2. Bảng Skill Matrix theo kỹ năng cốt lõi của đề tài

Các kỹ năng dưới đây được trích xuất trực tiếp từ phạm vi `F1`–`F9` (`02_tuyen_bo_pham_vi.md`) và 28 gói công việc WBS (`03_wbs_phan_ra_cong_viec.md`), tổng hợp từ kết quả tự đánh giá của các thành viên:

| STT | Nhóm kỹ năng cốt lõi của dự án `01-nckh` | Gói WBS liên quan | PM *(Hoàng)* | BA *(Khánh)* | DEV1 *(Quyền – chờ xác nhận)* | DEV2 *(Kiên)* | QA *(Dương)* | Mức tối thiểu cần cho `R` | Điểm TB nhóm |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **K1** | Quản lý dự án (Lập kế hoạch, WBS, Gantt, Rủi ro, Điều phối, Git/GitHub) | `1.1.1`–`1.1.6`, `1.5.3` | **4.0** | 3.0 | 3.0 | 3.0 | 3.5 | ≥ 3.0 | 3.30 |
| **K2** | Phân tích nghiệp vụ (Khảo sát, SRS, Use Case, Activity, UI Flow, HDSD) | `1.1.3`, `1.2.1`, `1.2.2`, `1.2.6`, `1.5.1` | 3.0 | **4.0** | **4.0** | 3.5 | 3.5 | ≥ 3.0 | 3.60 |
| **K3** | Thị giác máy tính & Nhận dạng khuôn mặt (Python/OpenCV, Face Embedding, so khớp ngưỡng) | `1.2.3`, `1.2.4`, `1.3.3`, `1.3.7` | 3.0 | 3.5 | **3.5** | 3.5 | **4.0** | ≥ 3.0 | 3.50 |
| **K4** | Tích hợp phần cứng & SDK Vân tay (Driver/SDK USB, mô hình Adapter/Simulator) | `1.2.3`, `1.2.4`, `1.3.4`, `1.3.7` | **3.0** | 2.0 | **2.0** | 2.0 | 2.5 | ≥ 3.0 | **2.30** |
| **K5** | Thiết kế & Lập trình Cơ sở dữ liệu (ERD, SQL, bảo mật lưu trữ vector/template) | `1.2.5`, `1.3.2` | **3.5** | 3.0 | 3.0 | **3.0** | 3.5 | ≥ 3.0 | 3.20 |
| **K6** | Phát triển Backend/API & Xử lý nghiệp vụ (RBAC, buổi học, chống trùng, xuất báo cáo) | `1.3.5`, `1.3.7`, `1.4.4` | 3.5 | 2.0 | **4.0** | **4.0** | 2.0 | ≥ 3.0 | 3.10 |
| **K7** | Phát triển Giao diện người dùng (Frontend Web/Desktop theo Wireframe `F1`–`F9`) | `1.3.6`, `1.3.7`, `1.4.4` | 3.0 | 2.5 | **4.0** | **3.0** | 2.5 | ≥ 3.0 | 3.00 |
| **K8** | Thu thập & Quản lý dữ liệu mẫu sinh trắc học (có đồng thuận, đa điều kiện ánh sáng/góc) | `1.3.1`, `1.4.5` | 3.0 | **3.0** | 3.0 | 3.0 | **3.0** | ≥ 3.0 | 3.00 |
| **K9** | Kiểm thử phần mềm & Đánh giá độ chính xác AI/Sinh trắc học (Test Plan, Test Cases, Accuracy, Pilot) | `1.1.5`, `1.4.1`–`1.4.5` | 3.0 | 3.0 | 3.0 | 3.0 | **3.0** | ≥ 3.0 | 3.00 |
| **K10** | Tổng hợp báo cáo khoa học & Thuyết trình đồ án | `1.5.2`, `1.5.4` | 3.0 | **4.5** | 4.0 | 3.5 | 4.0 | ≥ 3.0 | 3.80 |
| **TB** | **Điểm trung bình theo thành viên** | | **3.20** | **3.05** | **3.35** | **3.15** | **3.15** | — | **3.18** |

*(Ghi chú: Cột `DEV1` đang tạm ghi số liệu của mục thứ 5 trong bảng khảo sát Đợt 0 — cần Nguyễn Đăng Quyền xác nhận lại cho khớp danh tính).*

### 3.3. Nhận diện sớm khoảng trống kỹ năng (Skill Gap) và điểm nghẽn (SPOF)

Từ số liệu thực tế ở Bảng 3.2 đối chiếu với Ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`), nhóm ghi nhận các phát hiện quan trọng sau để xử lý chi tiết tại `03_danh_gia_va_can_bang_nguon_luc.md`:

1. **Skill Gap nghiêm trọng nhất nằm ở `K4` (Tích hợp phần cứng & SDK Vân tay – điểm TB `2.30`):**
   - Cả hai thành viên phát triển trực tiếp (`DEV1` và `DEV2`) đều tự chấm **`2.0/5`** (thấp hơn mức tối thiểu `≥ 3.0` cho vai trò `R` ở gói `1.2.3`, `1.3.4`), trong khi `BA` cũng ở mức `2.0/5` và `QA` là `2.5/5`. Chỉ có `PM` (Hoàng) đạt mức `3.0/5`.
   - **Hệ quả khi triển khai:** Theo dõi riêng thời gian nghiên cứu SDK ở gói `1.2.3`/`1.3.4`, giữ phương án Simulator dự phòng (`GĐ-02`) và bố trí hỗ trợ ghép cặp. Nhu cầu đã được ước lượng trong Baseline PERT ở tệp `02`; nếu phát sinh vượt giả định, báo PM để dùng quỹ dự phòng theo quy trình.
2. **Đánh giá rủi ro SPOF ở `K3` (Nhận diện khuôn mặt – `1.3.3`) và `K6` (Backend/API – `1.3.5`):**
   - Về mặt kỹ năng, cả nhóm đều đạt `≥ 3.0` ở `K3` (nổi bật `QA` `4.0/5`, `BA`/`DEV1`/`DEV2` `3.5/5`), và có cả `DEV1` (`4.0/5`) lẫn `DEV2` (`4.0/5`) vững ở `K6`. Do đó **không bị thiếu người có thể hỗ trợ chéo (Backup)** nếu thực hiện ghép cặp `DEV1` ↔ `DEV2` đúng quy tắc tại Mục 4.3 tệp `04`.
3. **Điểm mạnh nổi bật của nhóm:** Kỹ năng phân tích tài liệu (`K2` = `3.60`), viết báo cáo/thuyết trình (`K10` = `3.80`) và AI/CV nền tảng (`K3` = `3.50`) khá đồng đều, thuận lợi cho các gói tài liệu, khảo sát và chạy thử nghiệm.

---

## 4. Quỹ giờ khả dụng thực tế (Available Hours)

### 4.1. Công thức và nguyên tắc xác định

Áp dụng đúng quy chuẩn của Nhiệm vụ 03:

```text
Quỹ giờ khả dụng thực tế (Available Hours) = (Số tuần thực hiện) × (Số giờ rảnh/tuần) × Focus_Factor
```

Trong đó:
- **Số giờ rảnh/tuần (giả định mới `v1.3`):** Áp dụng thống nhất cho cả 05 thành viên: **`12.0 h/tuần thường`**, **`7.0 h/tuần thi`** *(dự án giả lập; thay thế số khai báo cũ `3.0–3.5 h/tuần` vốn chỉ cho ra ~`131 h` cả nhóm trong 12 tuần và không khớp quỹ `500 h`).*
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Áp dụng thống nhất **`0.75`** *(đề xuất nằm chính giữa khoảng chuẩn `0.70–0.80`)* → khả dụng **`9.00 h/tuần thường`** và **`5.25 h/tuần thi`**.
- **Giả định phân bổ tuần thi/bận *(chờ chốt lịch thi thật)*:** Tạm giả định mỗi thành viên có **02 tuần bận/thi** trong lộ trình 12 tuần: **01 tuần giữa kỳ tại Giai đoạn 3 (Tuần 6)** và **01 tuần cuối kỳ tại Giai đoạn 5 (Tuần 12)**. *(Nếu nhóm chốt số lượng hoặc vị trí tuần thi khác, sẽ cập nhật lại trực tiếp theo công thức bên dưới).*

### 4.2. Bảng khai báo giờ rảnh thực tế và Focus Factor theo thành viên

| STT | Thành viên | Vai trò | Giờ rảnh tuần bình thường *(giờ/tuần)* | Giờ rảnh tuần bận / thi *(giờ/tuần)* | Tuần thi / bận *(Giả định tạm chờ chốt)* | `Focus Factor` *(Đề xuất)* | Khả dụng tuần bình thường *(giờ/tuần)* | Khả dụng tuần thi *(giờ/tuần)* |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Nguyễn Huy Hoàng | **PM** | 12.0 | 7.0 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(giả định)* | 0.75 | 9.00 | 5.25 |
| 2 | Nguyễn Thị Ngọc Khánh | **BA** | 12.0 | 7.0 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(giả định)* | 0.75 | 9.00 | 5.25 |
| 3 | Nguyễn Đăng Quyền *(chờ xác nhận)* | **DEV1** | 12.0 | 7.0 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(giả định)* | 0.75 | 9.00 | 5.25 |
| 4 | Nguyễn Duy Kiên | **DEV2** | 12.0 | 7.0 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(giả định)* | 0.75 | 9.00 | 5.25 |
| 5 | Nguyễn Thùy Dương | **QA** | 12.0 | 7.0 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(giả định)* | 0.75 | 9.00 | 5.25 |

### 4.3. Bảng tổng hợp Available Hours theo 5 giai đoạn (12 tuần)

Cách tính chi tiết cho từng giai đoạn:
- **GĐ 1 (`1.1`, Tuần 1–2):** `2 × 12.00 = 24.00 h`
- **GĐ 2 (`1.2`, Tuần 3–4):** `2 × 12.00 = 24.00 h`
- **GĐ 3 (`1.3`, Tuần 5–8):** `12.00 + 5.25 + 12.00 + 12.00 = 41.25 h`
- **GĐ 4 (`1.4`, Tuần 9–10):** `0.00 + 12.00 = 12.00 h` *(W9 nghỉ Tết)*
- **GĐ 5 (`1.5`, Tuần 11–12):** `12.00 + 5.25 = 17.25 h`

| Thành viên | Vai trò | GĐ 1 (`1.1`)<br>Tuần 1–2 *(2w)* | GĐ 2 (`1.2`)<br>Tuần 3–4 *(2w)* | GĐ 3 (`1.3`)<br>Tuần 5–8 *(3w bt + 1w thi)* | GĐ 4 (`1.4`)<br>Tuần 9–10 *(2w)* | GĐ 5 (`1.5`)<br>Tuần 11–12 *(1w bt + 1w thi)* | **Tổng Available Hours (12 tuần)** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Nguyễn Huy Hoàng | **PM** | 24.00 | 24.00 | 41.25 | 12.00 | 17.25 | **118.50 giờ** |
| Nguyễn Thị Ngọc Khánh | **BA** | 24.00 | 24.00 | 41.25 | 12.00 | 17.25 | **118.50 giờ** |
| Nguyễn Đăng Quyền *(chờ xác nhận)* | **DEV1** | 24.00 | 24.00 | 41.25 | 12.00 | 17.25 | **118.50 giờ** |
| Nguyễn Duy Kiên | **DEV2** | 24.00 | 24.00 | 41.25 | 12.00 | 17.25 | **118.50 giờ** |
| Nguyễn Thùy Dương | **QA** | 24.00 | 24.00 | 41.25 | 12.00 | 17.25 | **118.50 giờ** |
| **Tổng quỹ giờ cả nhóm** | | **120.00 giờ** | **120.00 giờ** | **206.25 giờ** | **60.00 giờ** | **86.25 giờ** | **592.50 giờ** |

> **Capacity Baseline:** `12 h/tuần`; W6 và W12 là `5.25 h/tuần`; W9 (`01–07/02/2027`) là `0 h`. Capacity toàn nhóm là `592.50 h` (`118.50 h/người`) và Utilization là `400.00 / 592.50 = 67.5%`.

### 4.4. Đối chiếu Demand PERT với Capacity theo vai trò

Bảng dưới đây đối chiếu Baseline PERT trước cân bằng tải từ Mục `5.2` tệp `02` với quỹ giờ tại Mục `4.3`. Đây là ảnh chụp **trước Resource Leveling**, không phải kết quả sau điều chỉnh; trạng thái quá tải và chênh lệch được xử lý trong tệp `03`.

| Thành viên | Vai trò | Demand PERT `E` (h) | Capacity (h) | Utilization | Còn dư / (vượt) (h) | Chi phí quy đổi (VNĐ) | Đánh giá trước cân bằng |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | :--- |
| Nguyễn Huy Hoàng | PM | 55.98 | 118.50 | 47.2% | +62.52 | 3.358.800 | Dư tải |
| Nguyễn Thị Ngọc Khánh | BA | 83.33 | 118.50 | 70.3% | +35.17 | 4.583.150 | Tối ưu |
| Nguyễn Đăng Quyền | DEV1 | 93.94 | 118.50 | 79.3% | +24.56 | 6.106.100 | Tối ưu |
| Nguyễn Duy Kiên | DEV2 | 103.52 | 118.50 | 87.4% | +14.98 | 6.211.200 | Tối ưu |
| Nguyễn Thùy Dương | QA | 63.23 | 118.50 | 53.4% | +55.27 | 3.161.500 | Dư tải |
| **Tổng** | **05 vai trò** | **400.00** | **592.50** | **67.5%** | **+192.50** | **23.420.750** | |

### 4.5. Giờ thực sự vượt 9 h/tuần theo lịch san tải

Số liệu tải thực tế được lấy từ lịch WBS cố định; W9 là `0 h` vì nghỉ Tết.

| Vai trò | W1 | W2 | W3 | W4 | W5 | W6 | W7 | W8 | W9 | W10 | W11 | W12 | Tổng vượt |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **PM** | `4.01` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.40` | **`4.41 h`** |
| **BA** | `0.00` | `0.00` | `5.79` | `3.47` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `4.85` | `0.00` | **`14.11 h`** |
| **DEV1** | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.69` | `4.56` | `0.61` | `0.21` | `0.00` | `0.00` | `0.00` | **`6.07 h`** |
| **DEV2** | `0.00` | `0.00` | `0.00` | `0.00` | `3.46` | `0.00` | `2.58` | `0.66` | `0.74` | `0.00` | `0.00` | `0.00` | **`7.44 h`** |
| **QA** | `0.00` | `1.45` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `0.00` | `8.69` | `0.00` | `0.00` | `0.00` | **`10.14 h`** |
| **Tổng** | `4.01` | `1.45` | `5.79` | `3.47` | `3.46` | `0.69` | `7.14` | `1.27` | `9.64` | `0.00` | `4.85` | `0.40` | **`42.17 h`** |

`Contingency Reserve` được giữ riêng ở cấp dự án, không cộng vào Demand từng cá nhân. Capacity lịch Tết là `592.50 h`.

---

## 5. Hiện trạng hạ tầng tính toán, thiết bị, phần mềm và dữ liệu

### 5.1. Cấu hình máy tính cá nhân và thiết bị ngoại vi

| Hạng mục thiết bị | Chủ sở hữu / Phụ trách | Cấu hình thực tế / giả định và ngưỡng đối chiếu theo tệp `05` | Đáp ứng cho công việc WBS | Trạng thái |
| :--- | :---: | :--- | :--- | :---: |
| Laptop cá nhân #1 (`PM`) | Hoàng | **Giả định:** Intel Core i5-1135G7, 4 nhân / 8 luồng; RAM `8 GB`; Intel Iris Xe Graphics; SSD `512 GB`; Windows 11. | Soạn thảo tài liệu QLDA, quản lý Git/GitHub, theo dõi tiến độ, chạy demo và kiểm tra sản phẩm. | Giả định đạt mức cơ bản; chờ xác nhận |
| Laptop cá nhân #2 (`BA`) | Khánh | Intel Core i7-13620H (Gen 13), 10 nhân / 16 luồng; RAM `16 GB` LPDDR5 `4800 MT/s`; Intel UHD Graphics tích hợp (Shared GPU Memory tối đa `7.8 GB`); SSD NVMe; Windows (phiên bản chưa xác nhận). | Soạn thảo SRS, phân tích nghiệp vụ, vẽ UML/Wireframe, quản lý tài liệu Git và hỗ trợ kiểm thử dữ liệu. | Đã kiểm tra CPU, RAM, GPU; chờ xác nhận Windows và model máy |
| Laptop cá nhân #3 (`DEV1`) | Quyền | **Giả định:** Intel Core i5-12500H, 12 nhân / 16 luồng; RAM `16 GB` DDR4/DDR5; NVIDIA GeForce RTX 3050 `4 GB VRAM`; SSD `512 GB`; Windows 11. | Phát triển AI khuôn mặt (`1.3.3`), SDK vân tay (`1.3.4`), tích hợp các module (`1.3.7`). | Giả định đáp ứng mức khuyến nghị; chờ xác nhận |
| Laptop cá nhân #4 (`DEV2`) | Kiên | RAM `20 GB` (Windows nhận `19.7 GB`); GPU tích hợp Intel UHD Graphics và GPU rời NVIDIA GeForce RTX (chưa xác định model/VRAM); SSD NVMe; CPU chưa xác định. | Phát triển Backend, CSDL và giao diện người dùng (`1.3.2`, `1.3.5`, `1.3.6`). | Đã xác nhận một phần RAM/GPU/SSD; chờ bổ sung CPU và model GPU |
| Laptop cá nhân #5 (`QA`) | Dương | **Giả định:** AMD Ryzen 5 5500U, 6 nhân / 12 luồng; RAM `16 GB`; AMD Radeon Graphics tích hợp; SSD `512 GB`; Windows 11. | Chạy bản dựng tích hợp để thực thi Test Cases, kiểm thử chức năng và đo độ chính xác (`1.4.2`–`1.4.5`). | Giả định đáp ứng mức khuyến nghị; chờ xác nhận |
| Camera / Webcam | Nhóm `nhom4-66httt1` | Chưa chốt thiết bị; yêu cầu tối thiểu `720p`, `30 fps`, lấy nét ở khoảng cách `0.4–1.0 m`; ưu tiên webcam laptop, mượn/mua USB Webcam nếu không đạt. | Thu ảnh mẫu (`1.3.1`), nhận dạng khuôn mặt (`1.3.3`, `1.4.3`, `1.4.5`). | Chốt tại gói `1.2.3` |
| Đầu đọc vân tay USB | Nhóm `nhom4-66httt1` | Chưa chốt model; cần SDK/API tương thích Windows và ngôn ngữ triển khai, kết nối USB ổn định; Simulator là phương án dự phòng. | Xác thực vân tay (`1.3.4`, `1.4.3`, `1.4.5`). | Chốt sau khi thử SDK tại gói `1.2.3` |
| Tài nguyên Cloud GPU (nếu cần) | `DEV1` | Colab/Kaggle Free Tier dự phòng; GPU T4 theo phiên; không sử dụng làm nơi lưu dữ liệu sinh trắc học. | Chỉ sử dụng khi laptop cá nhân không đủ năng lực thử nghiệm mô hình. | Miễn phí; chỉ kích hoạt khi cần |

### 5.2. Phần mềm, thư viện, công cụ và nguồn dữ liệu NCKH

| Nhóm công cụ / dữ liệu | Tên công cụ / nguồn dự kiến | Quy mô / Hạn mức / Dung lượng | Chi phí dự kiến | Trạng thái xác nhận |
| :--- | :--- | :--- | :---: | :---: |
| **Quản lý mã nguồn & Tiến độ** | Git, GitHub (kho Fork `nhom4-66httt1`), GitHub Projects (Task 02) | 05 tài khoản GitHub cá nhân miễn phí | 0 VNĐ | **Đã có** |
| **Soạn thảo & Sơ đồ** | VS Code / Trình soạn Markdown, Draw.io / Mermaid, Excel / Google Sheets | Miễn phí cho 05 thành viên | 0 VNĐ | **Đã có** |
| **Thư viện AI/CV khuôn mặt** | OpenCV + InsightFace/face_recognition *(một trong hai thư viện mã nguồn mở phải được chốt ở gói `1.2.3`)* | Chạy cục bộ, không tốn phí API | 0 VNĐ | **Đề xuất stack nội bộ** |
| **SDK Thiết bị vân tay** | **Fingerprint Simulator** làm fallback; thiết bị thật chưa chốt model/SDK | Theo phần cứng chốt ở `1.2.3` | 0 VNĐ nếu mô phỏng; chi phí thiết bị nếu mua | **Đã chốt phương án dự phòng, chờ thiết bị thật** |
| **Backend, Frontend & CSDL** | Python/FastAPI, React, PostgreSQL; VS Code, Git/GitHub, Postman, Figma, Tailwind CSS | Chạy local/LAN thử nghiệm | 0 VNĐ | **Đề xuất Scope Baseline - chờ xác nhận DEV/PM** |
| **Bộ dữ liệu ảnh khuôn mặt & vân tay mẫu** | Tự thu thập từ thành viên nhóm & sinh viên tình nguyện *(tối thiểu 01 nhóm/lớp mẫu theo `MT5`, có xác nhận đồng thuận, lưu nội bộ không đưa lên GitHub)* | Dự kiến `[Chốt số lượng mẫu ở 1.3.1]` (~ `< 1 GB` nội bộ) | 0 VNĐ | `[Thu thập ở 1.3.1]` |

### 5.3. Đánh giá khả thi và phương án dự phòng

| Hạng mục | Đánh giá theo phạm vi và dự toán | Điều kiện / phương án dự phòng |
| :--- | :--- | :--- |
| Năng lực máy tính | Mức cấu hình tối thiểu trong tệp `05` phù hợp với phát triển cục bộ; tính đáp ứng thực tế chưa thể kết luận do chưa có cấu hình 05 máy. Máy DEV1 là rủi ro chính cho thử nghiệm AI và SDK. | Các thành viên xác nhận CPU/RAM/ổ đĩa/HĐH; nếu GPU cục bộ không đủ, chỉ dùng Colab/Kaggle miễn phí cho thử nghiệm phù hợp, không tải dữ liệu sinh trắc học thật lên dịch vụ ngoài. |
| Camera và vân tay | Một webcam và một đầu đọc đáp ứng phạm vi nguyên mẫu; phần cứng vân tay có rủi ro tương thích SDK/driver. | Ưu tiên webcam sẵn có và mượn thiết bị; kiểm tra SDK/driver trước khi mua. Nếu không có thiết bị hoặc SDK không chạy, dùng Fingerprint Simulator theo `GĐ-02` và ghi rõ giới hạn kiểm thử. |
| Phần mềm và lưu trữ | Công cụ và thư viện dự kiến là miễn phí/mã nguồn mở; CSDL thử nghiệm dự kiến `< 500 MB`, dữ liệu sinh trắc học `< 1 GB`. Không dự kiến API trả phí, VPS hoặc lưu trữ cloud dài hạn. | Chốt Tech Stack ở `1.2.3`; dữ liệu thu thập có đồng thuận, giới hạn quyền truy cập, lưu cục bộ và không đưa lên GitHub. Số lượng mẫu cần chốt ở `1.3.1`. |
| Ngân sách | Chi tiền mặt cơ sở ước tính KB1 `80.000–250.000 VNĐ` nếu mượn/dùng thiết bị sẵn có; KB2 `330.000–1.750.000 VNĐ` nếu phải mua. Dự phòng trực tiếp 15% được tính riêng trong tệp `05`; nhân công `23.420.750 VNĐ` là giá trị quy đổi, không phải tiền mặt. | Chưa có hạn mức chi trả được nhóm xác nhận; PM cần chốt phương án mượn/mua và báo giá trước khi giải ngân tại gói `1.2.3`. Không mua thiết bị nếu chưa thử SDK và được nhóm đồng thuận. |

Các giả định về thiết bị, dữ liệu, chi phí và phương án dự phòng trên thống nhất với tệp `05`; cấu hình máy thực tế, model thiết bị, số lượng mẫu và hạn mức chi trả vẫn là dữ kiện cần xác nhận. Vì vậy C12 trong checklist `04` tiếp tục ở trạng thái đạt một phần cho đến khi có xác nhận và đánh giá sau cân bằng tải.

---

## 6. Xác nhận số liệu đầu vào của các thành viên

| STT | Họ và tên | Vai trò | MSV | Skill Matrix & Giờ rảnh | Cấu hình laptop & Lịch tuần thi | Ghi chú cần xác nhận |
| :-: | :--- | :---: | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | PM | `2451160780` | Đã gửi Đợt 0 | Dell Inspiron 16 giả lập: i7-13620H, 16GB DDR5, RTX 3050 6GB, SSD 512GB, Windows 11 | Cấu hình được cung cấp; đánh dấu là giả lập, chờ xác nhận thực tế |
| 2 | Nguyễn Thị Ngọc Khánh | BA | `2451160797` | Đã gửi Đợt 0 | i7-13620H, 16GB LPDDR5, Intel UHD, NVMe SSD; thiếu model/HĐH | Cần xác nhận model máy, phiên bản Windows và ngày thi |
| 3 | Nguyễn Đăng Quyền | DEV1 | `2451160818` | `[Chờ xác nhận lại]` | Chưa cung cấp thông số laptop; thông tin kỹ thuật hiện có chỉ là IDE/React/Postman/Git/VS Code | Cần xác nhận máy, CPU/RAM/GPU/HĐH, lịch thi và vai trò `DEV1` |
| 4 | Nguyễn Duy Kiên | DEV2 | `2451160799` | Đã gửi Đợt 0 | ASUS Vivobook 15; i5-12450H, 16GB DDR4, Intel UHD, SSD 512GB, Windows 11 | Cấu hình cơ bản đã đủ; xác nhận VRAM/GPU riêng nếu có |
| 5 | Nguyễn Thùy Dương | QA | `2451160764` | Đã gửi Đợt 0 | Lenovo IdeaPad Slim 5; i5-13420H, 16GB DDR5, Intel UHD, SSD 512GB, Windows 11 | Cấu hình cơ bản đã đủ; xác nhận model cụ thể và lịch thi |

> **Các mục cần xác nhận để đóng hồ sơ năng lực:** lịch thi thực tế của cả nhóm; điểm kỹ năng DEV1; cấu hình giả định của Hoàng, Quyền, Dương; CPU và model/VRAM GPU của Kiên; phiên bản Windows và model máy của Khánh; webcam/đầu đọc được chọn và kết quả thử SDK; số lượng mẫu thu thập. Cấu hình Hoàng, Quyền, Dương đang là giả định, không phải số liệu thực tế đã xác minh. Trạng thái các mục liên quan C09, C11, C12 được theo dõi tại checklist `04`.

---

## 7. Nhật ký phiên bản

| Phiên bản | Ngày | Người thực hiện | Nội dung |
| :-: | :-: | :--- | :--- |
| `v1.3` | 31/12/2026 | Nhóm `nhom4-66httt1` | **Lịch Tết cố định:** 12 h/tuần, W6/W12 `5.25 h`, W9 nghỉ Tết `0 h`; Capacity `118.50 h/thành viên`, tổng `592.50 h`. |
