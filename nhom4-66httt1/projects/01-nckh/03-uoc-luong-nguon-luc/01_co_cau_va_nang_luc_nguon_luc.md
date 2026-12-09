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
- **Phiên bản tài liệu:** `v1.1 – Đã cập nhật số liệu Đợt 0` *(Chờ xác nhận bổ sung: (1) kiểm tra lại tên thành viên DEV1, (2) chốt số thứ tự tuần thi cụ thể, và (3) bổ sung cấu hình laptop)*

> **Lưu ý về tính trung thực dữ liệu:** Điểm kỹ năng (`K1`–`K10`) và quỹ giờ rảnh/tuần được cập nhật từ số liệu khảo sát nội bộ nhóm (Đợt 0). Các điểm còn thiếu hoặc cần rà soát lại gồm:
> 1. Trong phiếu khảo sát gửi về, mục thành viên DEV thứ hai bị ghi nhầm tên thành `Nguyễn Thị Ngọc Khánh _DEV` — tạm ánh xạ vào **Nguyễn Đăng Quyền (`DEV1`)** theo `danhsachnhom.md` và gắn cờ `[Cần DEV1 xác nhận lại]`.
> 2. Các thành viên đã cung cấp mức giờ rảnh khi bận/thi nhưng chưa ghi số thứ tự tuần thi cụ thể (`Tuần mấy?`) — bảng tổng hợp theo 5 giai đoạn tạm áp dụng **giả định 02 tuần thi** (01 tuần thi giữa kỳ ở GĐ 3 – Tuần 6 và 01 tuần thi cuối kỳ ở GĐ 5 – Tuần 12) với `Focus Factor = 0.75` *(đề xuất trong dải 0.70–0.80)*.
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
5. [Hiện trạng hạ tầng tính toán, thiết bị, phần mềm và dữ liệu](#5-hiện-trạng-hạ-tầng-tính-toán-thiết-bị-phần-mềm-và-dữ-liệu)
   - [5.1. Cấu hình máy tính cá nhân và thiết bị ngoại vi](#51-cấu-hình-máy-tính-cá-nhân-và-thiết-bị-ngoại-vi)
   - [5.2. Phần mềm, thư viện, công cụ và nguồn dữ liệu NCKH](#52-phần-mềm-thư-viện-công-cụ-và-nguồn-dữ-liệu-nckh)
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
| **RBS-1** | **Nhân lực (Human Resources)** | 05 thành viên lớp `66HTTT1` theo đúng phân vai tại `danhsachnhom.md` và `04_raci_va_kiem_soat_pham_vi.md`: `PM` (Hoàng), `BA` (Khánh), `DEV1` (Quyền), `DEV2` (Kiên), `QA` (Dương). | Giờ công (`person-hours`) | Tổng quỹ giờ khả dụng dự kiến toàn nhóm là **`130.95 giờ`** trong 12 tuần (chi tiết Mục 4). |
| **RBS-2** | **Hạ tầng tính toán & Thiết bị (Hardware / Compute)** | - 05 máy tính cá nhân của thành viên (trọng tâm `DEV1`, `DEV2` chạy nhận dạng khuôn mặt, backend, CSDL, UI).<br>- `01` Camera (Webcam laptop hoặc USB Camera phổ thông).<br>- `01` Đầu đọc vân tay USB có SDK hỗ trợ *(kèm phương án Simulator dự phòng theo `GĐ-02`)*.<br>- Tài nguyên GPU Cloud miễn phí (Colab/Kaggle) *(chỉ dùng nếu cần thử nghiệm/đánh giá mô hình nặng)*. | `GB RAM` / `Giờ GPU` / `Số thiết bị` | Cấu hình chi tiết laptop và model đầu đọc vân tay đang ở trạng thái `[Chờ bổ sung]` tại Mục 5.1. |
| **RBS-3** | **Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)** | - **QLDA & Giao tiếp:** Git, GitHub, GitHub Projects, công cụ vẽ sơ đồ (Draw.io/Mermaid), trình soạn thảo Markdown/Office.<br>- **Phát triển:** IDE (VS Code...), thư viện nhận dạng khuôn mặt mã nguồn mở, SDK thiết bị vân tay, framework Backend/Frontend, Hệ quản trị CSDL quan hệ.<br>- **Dữ liệu:** Tập ảnh khuôn mặt & mẫu vân tay thử nghiệm tự thu thập có đồng thuận (lưu nội bộ, không đẩy lên GitHub) + bộ dữ liệu danh mục giả lập (Seed Data). | `Số tài khoản` / `Số bộ mẫu` / `Dung lượng (GB)` | Dùng phần mềm miễn phí / mã nguồn mở (0đ bản quyền); Tech Stack cụ thể chốt ở gói `1.2.3` (`GĐ-06`). |
| **RBS-4** | **Ngân sách & Dự phòng (Budget & Contingency)** | - **Chi phí trực tiếp:** Chi phí mua/mượn đầu đọc vân tay USB hoặc webcam *(nếu chưa có sẵn)*, chi phí in ấn phiếu đồng thuận/báo cáo.<br>- **Chi phí nhân công quy đổi giả định:** Đơn giá giờ công giả định theo vai trò PM/BA/DEV/QA để thực hành lập dự toán CNTT.<br>- **Dự phòng rủi ro:** Khoản `Contingency Reserve` tách riêng từ **10%–20%** tổng nỗ lực/chi phí ước lượng. | `VNĐ` | Chi tiết bảng dự toán do nhóm lập đồng bộ tại `02_bang_uoc_luong_pert_wbs.md` và `05_du_toan_chi_phi_va_ha_tang.md`. |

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
   - **Hệ quả ước lượng:** Khi ước lượng PERT cho gói `1.2.3` và `1.3.4`, cần cộng thêm quỹ giờ nghiên cứu tài liệu SDK và giữ biên độ bất định (`P - O`) cao; đồng thời bố trí `PM` tham gia hỗ trợ kỹ thuật bước đầu và giữ cơ chế Simulator dự phòng (`GĐ-02`).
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
- **Số giờ rảnh/tuần:** Theo số liệu từng thành viên tự khai báo ở Đợt 0 (đã trừ lịch học chính khóa và lịch bận cá nhân).
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Áp dụng thống nhất **`0.75`** *(đề xuất nằm chính giữa khoảng chuẩn `0.70–0.80`)* để trừ hao thời gian họp nhanh, chuyển đổi ngữ cảnh và cài đặt môi trường.
- **Giả định phân bổ tuần thi/bận *(chờ chốt lịch thi thật)*:** Do các thành viên đã cung cấp số giờ rảnh khi bận/thi nhưng chưa ghi số thứ tự tuần (`Tuần mấy?`), bảng 4.3 tạm giả định mỗi thành viên có **02 tuần bận/thi** trong lộ trình 12 tuần: **01 tuần giữa kỳ tại Giai đoạn 3 (Tuần 6)** và **01 tuần cuối kỳ tại Giai đoạn 5 (Tuần 12)**. *(Nếu nhóm chốt số lượng hoặc vị trí tuần thi khác, sẽ cập nhật lại trực tiếp theo công thức bên dưới).*

### 4.2. Bảng khai báo giờ rảnh thực tế và Focus Factor theo thành viên

| STT | Thành viên | Vai trò | Giờ rảnh tuần bình thường *(giờ/tuần)* | Giờ rảnh tuần bận / thi *(giờ/tuần)* | Tuần thi / bận *(Giả định tạm chờ chốt)* | `Focus Factor` *(Đề xuất)* | Khả dụng tuần bình thường *(giờ/tuần)* | Khả dụng tuần thi *(giờ/tuần)* |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Nguyễn Huy Hoàng | **PM** | 3.0 | 1.7 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(tạm giả định)* | 0.75 | 2.25 | 1.28 *(1.275)* |
| 2 | Nguyễn Thị Ngọc Khánh | **BA** | 3.5 | 1.0 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(tạm giả định)* | 0.75 | 2.63 *(2.625)* | 0.75 |
| 3 | Nguyễn Đăng Quyền *(chờ xác nhận)* | **DEV1** | 3.2 | 1.8 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(tạm giả định)* | 0.75 | 2.40 | 1.35 |
| 4 | Nguyễn Duy Kiên | **DEV2** | 3.3 | 1.3 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(tạm giả định)* | 0.75 | 2.48 *(2.475)* | 0.98 *(0.975)* |
| 5 | Nguyễn Thùy Dương | **QA** | 3.0 | 1.5 | Tuần 6 (GĐ3), Tuần 12 (GĐ5) *(tạm giả định)* | 0.75 | 2.25 | 1.13 *(1.125)* |

### 4.3. Bảng tổng hợp Available Hours theo 5 giai đoạn (12 tuần)

Cách tính chi tiết cho từng giai đoạn (làm tròn 2 chữ số thập phân khi hiển thị, cộng tổng theo giá trị chính xác):
- **GĐ 1 (`1.1`, Tuần 1–2):** `2 × Giờ_bt × 0.75`
- **GĐ 2 (`1.2`, Tuần 3–4):** `2 × Giờ_bt × 0.75`
- **GĐ 3 (`1.3`, Tuần 5–8):** `(3 × Giờ_bt + 1 × Giờ_thi) × 0.75`
- **GĐ 4 (`1.4`, Tuần 9–10):** `2 × Giờ_bt × 0.75`
- **GĐ 5 (`1.5`, Tuần 11–12):** `(1 × Giờ_bt + 1 × Giờ_thi) × 0.75`

| Thành viên | Vai trò | GĐ 1 (`1.1`)<br>Tuần 1–2 *(2w)* | GĐ 2 (`1.2`)<br>Tuần 3–4 *(2w)* | GĐ 3 (`1.3`)<br>Tuần 5–8 *(3w bt + 1w thi)* | GĐ 4 (`1.4`)<br>Tuần 9–10 *(2w)* | GĐ 5 (`1.5`)<br>Tuần 11–12 *(1w bt + 1w thi)* | **Tổng Available Hours (12 tuần)** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Nguyễn Huy Hoàng | **PM** | 4.50 | 4.50 | 8.03 | 4.50 | 3.53 | **25.05 giờ** |
| Nguyễn Thị Ngọc Khánh | **BA** | 5.25 | 5.25 | 8.63 | 5.25 | 3.38 | **27.75 giờ** |
| Nguyễn Đăng Quyền *(chờ xác nhận)* | **DEV1** | 4.80 | 4.80 | 8.55 | 4.80 | 3.75 | **26.70 giờ** |
| Nguyễn Duy Kiên | **DEV2** | 4.95 | 4.95 | 8.40 | 4.95 | 3.45 | **26.70 giờ** |
| Nguyễn Thùy Dương | **QA** | 4.50 | 4.50 | 7.88 | 4.50 | 3.38 | **24.75 giờ** |
| **Tổng quỹ giờ cả nhóm** | | **24.00 giờ** | **24.00 giờ** | **41.48 giờ** | **24.00 giờ** | **17.48 giờ** | **130.95 giờ** |

> **Cảnh báo sớm cho bước lập PERT (`02`) và Đánh giá tải (`03`):** Với quỹ thời gian trung bình `~3.0–3.5 giờ/tuần/người`, tổng quỹ giờ khả dụng thực tế của **toàn nhóm trong 12 tuần là `130.95 giờ`** (trung bình `~25–28 giờ/người`, riêng Giai đoạn 3 xây dựng hệ thống chỉ có `~7.9–8.6 giờ/người`). Khi ước lượng PERT cho 28 gói WBS ở tệp `02`, nhóm cần bám sát ràng buộc quỹ giờ thực tế này hoặc kiểm tra xem thành viên có thể tăng giờ rảnh vào Giai đoạn 3–4 nếu `Utilization > 100%`.

---

## 5. Hiện trạng hạ tầng tính toán, thiết bị, phần mềm và dữ liệu

### 5.1. Cấu hình máy tính cá nhân và thiết bị ngoại vi

| Hạng mục thiết bị | Chủ sở hữu / Phụ trách | Thông số hiện có *(CPU, RAM, GPU/VRAM, HĐH / Model thiết bị)* | Đáp ứng cho công việc WBS | Trạng thái |
| :--- | :---: | :--- | :--- | :---: |
| Laptop cá nhân #1 (`PM`) | Hoàng | `[Chưa cung cấp trong Đợt 0 — Cần bổ sung CPU/RAM/HĐH]` | Soạn thảo tài liệu QLDA, quản lý Git, chạy demo/kiểm tra | `[Chờ bổ sung]` |
| Laptop cá nhân #2 (`BA`) | Khánh | `[Chưa cung cấp trong Đợt 0 — Cần bổ sung CPU/RAM/HĐH]` | Soạn thảo SRS, vẽ sơ đồ, Wireframe, HDSD, hỗ trợ test dữ liệu | `[Chờ bổ sung]` |
| Laptop cá nhân #3 (`DEV1`) | Quyền | `[Chưa cung cấp trong Đợt 0 — Cần bổ sung CPU/RAM/GPU/HĐH]` | Phát triển & chạy module AI khuôn mặt (`1.3.3`), SDK vân tay (`1.3.4`), tích hợp (`1.3.7`) | `[Chờ bổ sung]` |
| Laptop cá nhân #4 (`DEV2`) | Kiên | `[Chưa cung cấp trong Đợt 0 — Cần bổ sung CPU/RAM/GPU/HĐH]` | Phát triển Backend, CSDL, Giao diện người dùng (`1.3.2`, `1.3.5`, `1.3.6`) | `[Chờ bổ sung]` |
| Laptop cá nhân #5 (`QA`) | Dương | `[Chưa cung cấp trong Đợt 0 — Cần bổ sung CPU/RAM/HĐH]` | Chạy bản dựng tích hợp để thực thi Test Cases, đo độ chính xác (`1.4.2`–`1.4.5`) | `[Chờ bổ sung]` |
| Camera / Webcam | Nhóm `nhom4-66httt1` | `[Chờ chốt ở gói 1.2.3: Webcam tích hợp laptop hoặc USB Camera]` | Thu ảnh mẫu (`1.3.1`), nhận dạng khuôn mặt (`1.3.3`, `1.4.3`, `1.4.5`) | `[Chờ chốt ở 1.2.3]` |
| Đầu đọc vân tay USB | Nhóm `nhom4-66httt1` | `[Chờ chốt ở gói 1.2.3: Model có SDK hỗ trợ hoặc Simulator dự phòng theo GĐ-02]` | Xác thực vân tay (`1.3.4`, `1.4.3`, `1.4.5`) | `[Chờ chốt ở 1.2.3]` |
| Tài nguyên Cloud GPU *(nếu cần)* | `DEV1` | `[Tùy chọn dự phòng: Google Colab / Kaggle bản miễn phí]` | Chỉ sử dụng nếu laptop cá nhân không đủ năng lực thử nghiệm mô hình | `[Tùy chọn dự phòng]` |

### 5.2. Phần mềm, thư viện, công cụ và nguồn dữ liệu NCKH

| Nhóm công cụ / dữ liệu | Tên công cụ / nguồn dự kiến | Quy mô / Hạn mức / Dung lượng | Chi phí dự kiến | Trạng thái xác nhận |
| :--- | :--- | :--- | :---: | :---: |
| **Quản lý mã nguồn & Tiến độ** | Git, GitHub (kho Fork `nhom4-66httt1`), GitHub Projects (Task 02) | 05 tài khoản GitHub cá nhân miễn phí | 0 VNĐ | **Đã có** |
| **Soạn thảo & Sơ đồ** | VS Code / Trình soạn Markdown, Draw.io / Mermaid, Excel / Google Sheets | Miễn phí cho 05 thành viên | 0 VNĐ | **Đã có** |
| **Thư viện AI/CV khuôn mặt** | Thư viện mã nguồn mở *(nhóm sẽ chốt cụ thể tại gói `1.2.3`, VD: OpenCV + InsightFace / dlib / face_recognition)* | Chạy cục bộ, không tốn phí API | 0 VNĐ | `[Chờ DEV chốt ở 1.2.3]` |
| **SDK Thiết bị vân tay** | SDK đi kèm đầu đọc vân tay lựa chọn + Simulator nội bộ | Theo phần cứng chốt ở `1.2.3` | 0 VNĐ *(chỉ tốn chi phí thiết bị nếu mua)* | `[Chờ DEV chốt ở 1.2.3]` |
| **Backend, Frontend & CSDL** | Stack quen thuộc của `DEV1`/`DEV2` *(giả định `GĐ-06`, chốt tại `1.2.3`)* | Chạy local/LAN thử nghiệm | 0 VNĐ | `[Chờ DEV chốt ở 1.2.3]` |
| **Bộ dữ liệu ảnh khuôn mặt & vân tay mẫu** | Tự thu thập từ thành viên nhóm & sinh viên tình nguyện *(tối thiểu 01 nhóm/lớp mẫu theo `MT5`, có xác nhận đồng thuận, lưu nội bộ không đưa lên GitHub)* | Dự kiến `[Chốt số lượng mẫu ở 1.3.1]` (~ `< 1 GB` nội bộ) | 0 VNĐ | `[Thu thập ở 1.3.1]` |

---

## 6. Xác nhận số liệu đầu vào của các thành viên

| STT | Họ và tên | Vai trò | MSV | Skill Matrix & Giờ rảnh | Cấu hình laptop & Lịch tuần thi | Ghi chú cần xác nhận |
| :-: | :--- | :---: | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | PM | `2451160780` | Đã gửi Đợt 0 | `[Chờ bổ sung]` | Xác nhận lịch tuần thi cụ thể và cấu hình laptop |
| 2 | Nguyễn Thị Ngọc Khánh | BA | `2451160797` | Đã gửi Đợt 0 | `[Chờ bổ sung]` | Xác nhận lịch tuần thi cụ thể và cấu hình laptop |
| 3 | Nguyễn Đăng Quyền | DEV1 | `2451160818` | `[Chờ xác nhận lại]` | `[Chờ bổ sung]` | Xác nhận số liệu mục `DEV` cuối trong Đợt 0 là của Quyền; bổ sung cấu hình máy & tuần thi |
| 4 | Nguyễn Duy Kiên | DEV2 | `2451160799` | Đã gửi Đợt 0 | `[Chờ bổ sung]` | Xác nhận lịch tuần thi cụ thể và cấu hình laptop |
| 5 | Nguyễn Thùy Dương | QA | `2451160764` | Đã gửi Đợt 0 | `[Chờ bổ sung]` | Xác nhận lịch tuần thi cụ thể và cấu hình laptop |
