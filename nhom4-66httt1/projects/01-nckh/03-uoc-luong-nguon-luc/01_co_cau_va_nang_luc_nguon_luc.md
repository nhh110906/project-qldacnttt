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
- **Phiên bản tài liệu:** `v1.0 – Dự thảo (Draft)` *(Đã hoàn thiện khung RBS, Skill Matrix và công thức Available Hours; các ô `[Điền ...]` chờ 05 thành viên cung cấp số liệu thực tế để chốt trước khi tính Utilization)*

> **Lưu ý về tính trung thực dữ liệu:** Các thông tin về vai trò, 28 gói công việc WBS và định hướng sản phẩm được kế thừa trực tiếp từ hồ sơ Task 01 của nhóm. Các số liệu cá nhân chưa thu thập (điểm kỹ năng 1–5, số giờ rảnh/tuần đã trừ lịch học/thi, cấu hình laptop chi tiết, model thiết bị vân tay) được để ở trạng thái **`[Chờ xác nhận]`** để từng thành viên tự điền đúng thực tế, tránh ước lượng cảm tính hoặc bịa đặt số liệu.

---

## MỤC LỤC

1. [Mục đích và phạm vi áp dụng](#1-mục-đích-và-phạm-vi-áp-dụng)
2. [Cấu trúc phân rã nguồn lực (RBS – Resource Breakdown Structure)](#2-cấu-trúc-phân-rã-nguồn-lực-rbs--resource-breakdown-structure)
   - [2.1. Sơ đồ phân cấp RBS (4 nhóm nguồn lực)](#21-sơ-đồ-phân-cấp-rbs-4-nhóm-nguồn-lực)
   - [2.2. Bảng chi tiết 4 nhóm nguồn lực của dự án](#22-bảng-chi-tiết-4-nhóm-nguồn-lực-của-dự-án)
3. [Ma trận kỹ năng của nhóm dự án (Skill Matrix)](#3-ma-trận-kỹ-năng-của-nhóm-dự-án-skill-matrix)
   - [3.1. Quy ước thang điểm đánh giá năng lực (1–5)](#31-quy-ước-thang-điểm-đánh-giá-năng-lực-15)
   - [3.2. Bảng Skill Matrix theo kỹ năng cốt lõi của đề tài](#32-bảng-skill-matrix-theo-kỹ-năng-cốt-lõi-của-đề-tài)
   - [3.3. Lưu ý rà soát khoảng trống kỹ năng và điểm nghẽn đơn điểm (SPOF)](#33-lưu-ý-rà-soát-khoảng-trống-kỹ-năng-và-điểm-nghẽn-đơn-điểm-spof)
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
| **RBS-1** | **Nhân lực (Human Resources)** | 05 thành viên lớp `66HTTT1` theo đúng phân vai tại `danhsachnhom.md` và `04_raci_va_kiem_soat_pham_vi.md`: `PM` (Hoàng), `BA` (Khánh), `DEV1` (Quyền), `DEV2` (Kiên), `QA` (Dương). | Giờ công (`person-hours`) | Đã xác định 5 thành viên; quỹ giờ thực tế áp dụng `Focus Factor` (`0.70–0.80`) khai báo ở Mục 4. |
| **RBS-2** | **Hạ tầng tính toán & Thiết bị (Hardware / Compute)** | - 05 máy tính cá nhân của thành viên (trọng tâm `DEV1`, `DEV2` chạy nhận dạng khuôn mặt, backend, CSDL, UI).<br>- `01` Camera (Webcam laptop hoặc USB Camera phổ thông).<br>- `01` Đầu đọc vân tay USB có SDK hỗ trợ *(kèm phương án Simulator dự phòng theo `GĐ-02`)*.<br>- Tài nguyên GPU Cloud miễn phí (Colab/Kaggle) *(chỉ dùng nếu cần thử nghiệm/đánh giá mô hình nặng)*. | `GB RAM` / `Giờ GPU` / `Số thiết bị` | Cấu hình chi tiết & model thiết bị đang ở trạng thái `[Chờ xác nhận]` tại Mục 5.1 (chốt chính thức ở gói `1.2.3`). |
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

Các kỹ năng dưới đây được trích xuất trực tiếp từ phạm vi `F1`–`F9` (`02_tuyen_bo_pham_vi.md`) và 28 gói công việc WBS (`03_wbs_phan_ra_cong_viec.md`). **Mỗi thành viên tự điền điểm thật của mình (1–5) vào cột tương ứng:**

| STT | Nhóm kỹ năng cốt lõi của dự án `01-nckh` | Gói WBS liên quan | PM *(Hoàng)* | BA *(Khánh)* | DEV1 *(Quyền)* | DEV2 *(Kiên)* | QA *(Dương)* | Mức tối thiểu cần cho người làm chính (`R`) |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **K1** | Quản lý dự án (Lập kế hoạch, WBS, Gantt, Rủi ro, Điều phối, Git/GitHub) | `1.1.1`–`1.1.6`, `1.5.3` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K2** | Phân tích nghiệp vụ (Khảo sát, SRS, Use Case, Activity, UI Flow, HDSD) | `1.1.3`, `1.2.1`, `1.2.2`, `1.2.6`, `1.5.1` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K3** | Thị giác máy tính & Nhận dạng khuôn mặt (Python/OpenCV, Face Embedding, so khớp ngưỡng) | `1.2.3`, `1.2.4`, `1.3.3`, `1.3.7` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K4** | Tích hợp phần cứng & SDK Vân tay (Driver/SDK USB, mô hình Adapter/Simulator) | `1.2.3`, `1.2.4`, `1.3.4`, `1.3.7` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K5** | Thiết kế & Lập trình Cơ sở dữ liệu (ERD, SQL, bảo mật lưu trữ vector/template) | `1.2.5`, `1.3.2` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K6** | Phát triển Backend/API & Xử lý nghiệp vụ (RBAC, buổi học, chống trùng, xuất báo cáo) | `1.3.5`, `1.3.7`, `1.4.4` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K7** | Phát triển Giao diện người dùng (Frontend Web/Desktop theo Wireframe `F1`–`F9`) | `1.3.6`, `1.3.7`, `1.4.4` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K8** | Thu thập & Quản lý dữ liệu mẫu sinh trắc học (có đồng thuận, đa điều kiện ánh sáng/góc) | `1.3.1`, `1.4.5` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K9** | Kiểm thử phần mềm & Đánh giá độ chính xác AI/Sinh trắc học (Test Plan, Test Cases, Accuracy, Pilot) | `1.1.5`, `1.4.1`–`1.4.5` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |
| **K10** | Tổng hợp báo cáo khoa học & Thuyết trình đồ án | `1.5.2`, `1.5.4` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | `[Điền 1–5]` | ≥ 3 |

### 3.3. Lưu ý rà soát khoảng trống kỹ năng và điểm nghẽn đơn điểm (SPOF)

Dựa trên cấu trúc phân công RACI tại `04_raci_va_kiem_soat_pham_vi.md`, sau khi điền điểm ở Bảng 3.2, nhóm cần kiểm tra đặc biệt 03 điểm rủi ro sau để đánh giá chi tiết tại tệp `03_danh_gia_va_can_bang_nguon_luc.md`:

1. **Nguy cơ SPOF ở `K3` (Nhận dạng khuôn mặt – `1.3.3`) và `K4` (SDK Vân tay – `1.3.4`):** Hiện tại chỉ có `DEV1` (Quyền) giữ vai trò `A/R`. Nếu `DEV2` (Kiên) chấm điểm `K3`/`K4` dưới mức `3`, hai gói này trở thành **Single Point of Failure (SPOF)** — cần phân bổ quỹ giờ tìm hiểu chéo ở Tuần 3–4 và áp dụng cơ chế `Pair Work` / `Code Review`.
2. **Nguy cơ Skill Gap ở `K4` (Phần cứng vân tay thực tế):** Đa số sinh viên ít tiếp xúc với SDK đầu đọc vân tay vật lý trước đó; cần đối chiếu điểm tự đánh giá thực tế để cấp thêm thời gian nghiên cứu SDK trong `1.2.3` và giữ cơ chế Simulator trong `1.3.4`.
3. **Nguy cơ tải cao ở `K5`/`K6`/`K7` (`DEV2`):** `DEV2` giữ `A/R` đồng thời ở `1.2.5`, `1.3.2`, `1.3.5`, `1.3.6` — cần kiểm tra kỹ quỹ giờ khả dụng ở Tuần 5–8.

---

## 4. Quỹ giờ khả dụng thực tế (Available Hours)

### 4.1. Công thức và nguyên tắc xác định

Áp dụng đúng quy chuẩn của Nhiệm vụ 03:

```text
Quỹ giờ khả dụng thực tế (Available Hours) = (Số tuần thực hiện) × (Số giờ rảnh/tuần) × Focus_Factor
```

Trong đó:
- **Số giờ rảnh/tuần:** Là số giờ thực tế thành viên có thể dành riêng cho đồ án `01-nckh`, **đã trừ** lịch học chính khóa trên lớp, lịch làm bài tập các môn khác, lịch thi giữa kỳ/cuối kỳ và thời gian sinh hoạt/bận cá nhân (`C09`).
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Chọn trong khoảng **`0.70 – 0.80`** *(đề xuất nhóm thống nhất dùng chung `0.75` hoặc tự khai báo theo mức độ tập trung cá nhân trong dải `0.70–0.80`)* để phản ánh hao hụt do chuyển đổi ngữ cảnh, cài đặt môi trường, trao đổi vặt và nghỉ ngơi (`C08`).

> **Ví dụ minh họa cách tính (không phải số liệu thật của nhóm):**
> Giả sử thành viên X rảnh thực tế `10 giờ/tuần` và áp dụng `Focus Factor = 0.75`:
> - Quỹ giờ khả dụng/tuần = `10 × 0.75 = 7.5 giờ/tuần`.
> - Trong Giai đoạn 3 (4 tuần, Tuần 5–8), nếu có 1 tuần thi giữa kỳ chỉ còn `6 giờ/tuần`:
>   `Available Hours (Giai đoạn 3) = (3 × 10 + 1 × 6) × 0.75 = 27.0 giờ`.

### 4.2. Bảng khai báo giờ rảnh thực tế và Focus Factor theo thành viên

**Mỗi thành viên tự khai báo thông tin thật của mình vào bảng dưới đây:**

| STT | Thành viên | Vai trò | Số giờ rảnh/tuần bình thường *(đã trừ lịch học)* | Các tuần bận đặc biệt *(lịch thi / việc riêng)* | Giờ rảnh tại tuần bận *(giờ/tuần)* | `Focus Factor` *(0.70–0.80)* | Giờ khả dụng trung bình/tuần *(giờ)* |
| :-: | :--- | :---: | :---: | :--- | :---: | :---: | :---: |
| 1 | Nguyễn Huy Hoàng | **PM** | `[Điền số]` | `[VD: Tuần 7 thi GK...]` | `[Điền số]` | `[Đề xuất: 0.75]` | `= Giờ rảnh × FF` |
| 2 | Nguyễn Thị Ngọc Khánh | **BA** | `[Điền số]` | `[Điền lịch thi/bận]` | `[Điền số]` | `[Đề xuất: 0.75]` | `= Giờ rảnh × FF` |
| 3 | Nguyễn Đăng Quyền | **DEV1** | `[Điền số]` | `[Điền lịch thi/bận]` | `[Điền số]` | `[Đề xuất: 0.75]` | `= Giờ rảnh × FF` |
| 4 | Nguyễn Duy Kiên | **DEV2** | `[Điền số]` | `[Điền lịch thi/bận]` | `[Điền số]` | `[Đề xuất: 0.75]` | `= Giờ rảnh × FF` |
| 5 | Nguyễn Thùy Dương | **QA** | `[Điền số]` | `[Điền lịch thi/bận]` | `[Điền số]` | `[Đề xuất: 0.75]` | `= Giờ rảnh × FF` |

### 4.3. Bảng tổng hợp Available Hours theo 5 giai đoạn (12 tuần)

Khớp 1–1 với 5 Milestone Cấp 2 trong `03_wbs_phan_ra_cong_viec.md` *(số tuần là 12 tuần dự kiến theo tệp `01`, cập nhật nếu lịch học phần thay đổi)*:

| Thành viên | Vai trò | GĐ 1 (`1.1`)<br>Tuần 1–2 *(2 tuần)* | GĐ 2 (`1.2`)<br>Tuần 3–4 *(2 tuần)* | GĐ 3 (`1.3`)<br>Tuần 5–8 *(4 tuần)* | GĐ 4 (`1.4`)<br>Tuần 9–10 *(2 tuần)* | GĐ 5 (`1.5`)<br>Tuần 11–12 *(2 tuần)* | **Tổng Available Hours (12 tuần)** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Nguyễn Huy Hoàng | **PM** | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | **`[Tổng PM]`** |
| Nguyễn Thị Ngọc Khánh | **BA** | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | **`[Tổng BA]`** |
| Nguyễn Đăng Quyền | **DEV1** | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | **`[Tổng DEV1]`** |
| Nguyễn Duy Kiên | **DEV2** | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | **`[Tổng DEV2]`** |
| Nguyễn Thùy Dương | **QA** | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | `[Tính theo 4.2]` | **`[Tổng QA]`** |
| **Tổng quỹ giờ cả nhóm** | | **`[Tổng GĐ1]`** | **`[Tổng GĐ2]`** | **`[Tổng GĐ3]`** | **`[Tổng GĐ4]`** | **`[Tổng GĐ5]`** | **`[Tổng Dự Án]`** |

---

## 5. Hiện trạng hạ tầng tính toán, thiết bị, phần mềm và dữ liệu

### 5.1. Cấu hình máy tính cá nhân và thiết bị ngoại vi

| Hạng mục thiết bị | Chủ sở hữu / Phụ trách | Thông số hiện có *(CPU, RAM, GPU/VRAM, HĐH / Model thiết bị)* | Đáp ứng cho công việc WBS | Trạng thái |
| :--- | :---: | :--- | :--- | :---: |
| Laptop cá nhân #1 (`PM`) | Hoàng | `[Điền CPU / RAM / HĐH]` | Soạn thảo tài liệu QLDA, quản lý Git, chạy demo/kiểm tra | `[Chờ xác nhận]` |
| Laptop cá nhân #2 (`BA`) | Khánh | `[Điền CPU / RAM / HĐH]` | Soạn thảo SRS, vẽ sơ đồ, Wireframe, HDSD, hỗ trợ test dữ liệu | `[Chờ xác nhận]` |
| Laptop cá nhân #3 (`DEV1`) | Quyền | `[Điền CPU / RAM / GPU / HĐH]` | Phát triển & chạy module AI khuôn mặt (`1.3.3`), SDK vân tay (`1.3.4`), tích hợp (`1.3.7`) | `[Chờ xác nhận]` |
| Laptop cá nhân #4 (`DEV2`) | Kiên | `[Điền CPU / RAM / GPU / HĐH]` | Phát triển Backend, CSDL, Giao diện người dùng (`1.3.2`, `1.3.5`, `1.3.6`) | `[Chờ xác nhận]` |
| Laptop cá nhân #5 (`QA`) | Dương | `[Điền CPU / RAM / HĐH]` | Chạy bản dựng tích hợp để thực thi Test Cases, đo độ chính xác (`1.4.2`–`1.4.5`) | `[Chờ xác nhận]` |
| Camera / Webcam | Nhóm `nhom4-66httt1` | `[VD: Webcam tích hợp 720p/1080p hoặc USB Camera ngoài]` | Thu ảnh mẫu (`1.3.1`), nhận dạng khuôn mặt (`1.3.3`, `1.4.3`, `1.4.5`) | `[Chờ chốt ở 1.2.3]` |
| Đầu đọc vân tay USB | Nhóm `nhom4-66httt1` | `[Điền model dự kiến, VD: ZKTeco/R307/AS608... hoặc Simulator nếu chưa mua]` | Xác thực vân tay (`1.3.4`, `1.4.3`, `1.4.5`) — *giả định `GĐ-02`* | `[Chờ chốt ở 1.2.3]` |
| Tài nguyên Cloud GPU *(nếu cần)* | `DEV1` | `[VD: Google Colab / Kaggle bản miễn phí — 0 GB nếu chạy hoàn toàn trên CPU/GPU máy cá nhân]` | Thử nghiệm mô hình nhận diện nếu máy cá nhân hạn chế | `[Tùy chọn dự phòng]` |

### 5.2. Phần mềm, thư viện, công cụ và nguồn dữ liệu NCKH

| Nhóm công cụ / dữ liệu | Tên công cụ / nguồn dự kiến | Quy mô / Hạn mức / Dung lượng | Chi phí dự kiến | Trạng thái xác nhận |
| :--- | :--- | :--- | :---: | :---: |
| **Quản lý mã nguồn & Tiến độ** | Git, GitHub (kho Fork `nhom4-66httt1`), GitHub Projects (Task 02) | 05 tài khoản GitHub cá nhân miễn phí | 0 VNĐ | **Đã có** |
| **Soạn thảo & Sơ đồ** | VS Code / Trình soạn Markdown, Draw.io / Mermaid, Excel / Google Sheets | Miễn phí cho 05 thành viên | 0 VNĐ | **Đã có** |
| **Thư viện AI/CV khuôn mặt** | Thư viện mã nguồn mở *(nhóm sẽ chốt cụ thể tại gói `1.2.3`, VD: OpenCV + InsightFace / dlib / face_recognition)* | Chạy cục bộ, không tốn phí API | 0 VNĐ | `[Chờ DEV chốt ở 1.2.3]` |
| **SDK Thiết bị vân tay** | SDK đi kèm đầu đọc vân tay lựa chọn + Simulator nội bộ | Theo phần cứng chốt ở `1.2.3` | 0 VNĐ *(chỉ tốn chi phí thiết bị nếu mua)* | `[Chờ DEV chốt ở 1.2.3]` |
| **Backend, Frontend & CSDL** | Stack quen thuộc của `DEV1`/`DEV2` *(giả định `GĐ-06`, chốt tại `1.2.3`)* | Chạy local/LAN thử nghiệm | 0 VNĐ | `[Chờ DEV chốt ở 1.2.3]` |
| **Bộ dữ liệu ảnh khuôn mặt & vân tay mẫu** | Tự thu thập từ thành viên nhóm & sinh viên tình nguyện *(tối thiểu 01 nhóm/lớp mẫu theo `MT5`, có xác nhận đồng thuận, lưu nội bộ không đưa lên GitHub)* | Dự kiến `[Điền số lượng người mẫu / số ảnh mỗi người]` (~ `< 1 GB` nội bộ) | 0 VNĐ | `[Thu thập ở 1.3.1]` |

---

## 6. Xác nhận số liệu đầu vào của các thành viên

Để đảm bảo `100%` thành viên tự xác nhận năng lực và quỹ thời gian thực tế trước khi chốt ước lượng PERT và cân bằng tải (`C09`, `C11`, `C14`), các thành viên rà soát và đánh dấu hoàn thành phần khai báo của mình tại đây:

| STT | Họ và tên | Vai trò | MSV | Đã điền Skill Matrix (Mục 3.2) | Đã điền Available Hours (Mục 4.2–4.3) | Đã điền cấu hình máy (Mục 5.1) | Ngày xác nhận |
| :-: | :--- | :---: | :-: | :-: | :-: | :-: | :-: |
| 1 | Nguyễn Huy Hoàng | PM | `2451160780` | `[ ]` | `[ ]` | `[ ]` | — |
| 2 | Nguyễn Thị Ngọc Khánh | BA | `2451160797` | `[ ]` | `[ ]` | `[ ]` | — |
| 3 | Nguyễn Đăng Quyền | DEV1 | `2451160818` | `[ ]` | `[ ]` | `[ ]` | — |
| 4 | Nguyễn Duy Kiên | DEV2 | `2451160799` | `[ ]` | `[ ]` | `[ ]` | — |
| 5 | Nguyễn Thùy Dương | QA | `2451160764` | `[ ]` | `[ ]` | `[ ]` | — |
