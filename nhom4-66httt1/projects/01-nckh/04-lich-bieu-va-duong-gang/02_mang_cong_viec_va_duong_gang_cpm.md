# 02. MẠNG CÔNG VIỆC PDM, TÍNH TOÁN CPM VÀ XÁC SUẤT TIẾN ĐỘ (PERT–CPM)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Kho Fork (URL):** `https://github.com/nhh110906/project-qldacnttt`
- **Nhánh làm bài:** `nhom4-66httt1`
- **GitHub Project (URL):** https://github.com/users/nhh110906/projects/18
- **Ngày bắt đầu dự án (Ngày 0):** `2026-12-07` *(Thứ Hai, Tuần 1)*
- **Ngày kết thúc Baseline:** `2027-02-21`
- **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$):** `2027-02-28` *(Buffer 7 ngày)*
- **Nghỉ Tết:** `01–07/02/2027` *(W9, 0 h)*
- **Nhiệm vụ:** Bài thực hành 04 (Task 04) – Bước 3, Bước 4 và Bước 5
- **Người phụ trách tệp:** Nguyễn Đăng Quyền (`DEV1`, MSV `2451160818`, `@dquyen14`)
- **Phiên bản hiện hành:** `v1.3 – Baseline Tết 21/02/2027 + buffer 7 ngày`
- **Tài liệu đầu vào kế thừa trực tiếp:**
  - `04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md` (Duration $D$ quy đổi theo quỹ giờ thực tế và Bảng quan hệ phụ thuộc PDM cho 28 gói WBS Cấp 3)
  - `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (Giá trị kỳ vọng $E$ và độ lệch chuẩn giờ công $\sigma_E$ của 28 gói WBS)
  - `02-github-projects/02_bang_anh_xa_wbs_issues.md` (Ánh xạ 28 gói WBS sang GitHub Issues `#2`–`#30` trên Project `#18`)

---

## MỤC LỤC

1. [Quy ước và công thức tính toán CPM trên mạng PDM](#1-quy-ước-và-công-thức-tính-toán-cpm-trên-mạng-pdm)
2. [Bảng tính toán CPM cho 100% gói WBS Cấp 3 (Bước 3)](#2-bảng-tính-toán-cpm-cho-100-gói-wbs-cấp-3-bước-3)
   - [2.1. Phiếu tính CPM chi tiết 28 gói WBS](#21-phiếu-tính-cpm-chi-tiết-28-gói-wbs)
   - [2.2. Kiểm tra số học CPM và các nút hội tụ / phân nhánh trọng yếu](#22-kiểm-tra-số-học-cpm-và-các-nút-hội-tụ--phân-nhánh-trọng-yếu)
3. [Sơ đồ mạng PDM (Mermaid) và chốt Đường găng (Bước 4)](#3-sơ-đồ-mạng-pdm-mermaid-và-chốt-đường-găng-bước-4)
   - [3.1. Sơ đồ mạng PDM trực quan (`flowchart LR`)](#31-sơ-đồ-mạng-pdm-trực-quan-flowchart-lr)
   - [3.2. Bảng tổng hợp Đường găng và các nhánh cận găng (Near-Critical)](#32-bảng-tổng-hợp-đường-găng-và-các-nhánh-cận-găng-near-critical)
4. [Kết hợp PERT + CPM: Độ lệch chuẩn đường găng và Z-score (Bước 5)](#4-kết-hợp-pert--cpm-độ-lệch-chuẩn-đường-găng-và-z-score-bước-5)
   - [4.1. Phiếu quy đổi độ lệch chuẩn thời lượng ($\sigma_D$) trên Đường găng](#41-phiếu-quy-đổi-độ-lệch-chuẩn-thời-lượng-sigma_d-trên-đường-găng)
   - [4.2. Phiếu tính Z-score và kết luận khả thi tiến độ](#42-phiếu-tính-z-score-và-kết-luận-khả-thi-tiến-độ)
5. [Đầu vào bàn giao cho Bước 6 & Bước 7 (`03_bieu_do_gantt_va_toi_uu_tien_do.md`)](#5-đầu-vào-bàn-giao-cho-bước-6--bước-7-03_bieu_do_gantt_va_toi_uu_tien_domd)

---

## 1. Quy ước và công thức tính toán CPM trên mạng PDM

Toàn bộ tính toán sử dụng thống nhất đơn vị **ngày lịch**, mốc bắt đầu tại **Ngày 0** (`2026-12-07`), trên đúng 28 gói công việc WBS Cấp 3 (`1.1.1`–`1.5.4`) từ tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`:

- **Duyệt xuôi (Forward Pass):** `ES_đầu = 0`, `EF_i = ES_i + D_i`. Với mỗi cạnh tiền nhiệm `i → j`:
  - Quan hệ `FS + Lag`: `ES_j >= EF_i + Lag`
  - Quan hệ `SS + Lag`: `ES_j >= ES_i + Lag`
  - Quan hệ `FF + Lag`: `EF_j >= EF_i + Lag` $\Rightarrow$ `ES_j >= EF_i + Lag - D_j`
  - Quan hệ `SF + Lag`: `EF_j >= ES_i + Lag` $\Rightarrow$ `ES_j >= ES_i + Lag - D_j`
  - Tại nút hội tụ (nhiều tiền nhiệm), lấy **`MAX`** các ứng viên `ES_j` (nhưng không nhỏ hơn `0`).
- **Tổng thời lượng dự án:** $T_{\text{dự án}} = \max_i (EF_i)$.
- **Duyệt ngược (Backward Pass):** `LF_cuối = T_dự án`, `LS_i = LF_i - D_i`. Với mỗi cạnh kế tiếp `i → j`:
  - Quan hệ `FS + Lag`: `LF_i <= LS_j - Lag`
  - Quan hệ `SS + Lag`: `LS_i <= LS_j - Lag` $\Rightarrow$ `LF_i <= LS_j - Lag + D_i`
  - Quan hệ `FF + Lag`: `LF_i <= LF_j - Lag`
  - Quan hệ `SF + Lag`: `LS_i <= LF_j - Lag` $\Rightarrow$ `LF_i <= LF_j - Lag + D_i`
  - Tại nút phân nhánh (nhiều kế tiếp), lấy **`MIN`** các ứng viên `LF_i`.
- **Dự trữ toàn phần (Total Float):** $TF_i = LS_i - ES_i = LF_i - EF_i \ge 0$.
- **Dự trữ tự do (Free Float):** Khoảng trễ tối đa của gói $i$ không làm dịch chuyển $ES_j$ (hay $EF_j$) của bất kỳ gói kế tiếp $j$ nào:
  - `FF_i = min_{j ∈ Succ(i)} (khoảng hở PDM tới j)` với khoảng hở: `ES_j - Lag - EF_i` (nếu `FS`), `ES_j - Lag - ES_i` (nếu `SS`), `EF_j - Lag - EF_i` (nếu `FF`). Luôn thỏa $0 \le FF_i \le TF_i$.
- **Đường găng (Critical Path):** Chuỗi liên tục từ gói khởi đầu `1.1.1` đến gói kết thúc `1.5.4` gồm các gói có $TF = 0$.

---

## 2. Bảng tính toán CPM cho 100% gói WBS Cấp 3 (Bước 3)

### 2.1. Phiếu tính CPM chi tiết 28 gói WBS (`v1.2` – mạng sau Fast-tracking & chia lại gói nghẽn, `12 h/w`)

> **Phân biệt rõ:** Bảng CPM xác định TF/FF trên mạng có quan hệ bổ sung; **Schedule Baseline chính thức** kết thúc `2027-02-21` và có buffer `7 ngày`.

| Mã WBS | Issue # | Tên gói công việc | $D_{12}$ (ngày) | ES | EF | LS | LF | TF | FF | Găng ($TF=0$)? |
| :-: | :-: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :-: |
| `1.1.1` | `#7` | Thành lập nhóm, phân vai, thiết lập kho Fork | 14 | 0 | 14 | — | — | — | — | Không |
| `1.1.2` | `#2` | Tổng quan, bối cảnh và mục tiêu SMART | 9 | 1 | 10 | — | — | — | — | Không |
| `1.1.3` | `#3` | Tuyên bố phạm vi | 8 | 3 | 11 | — | — | — | — | Không |
| `1.1.4` | `#4` | Cấu trúc WBS | 8 | 5 | 13 | — | — | — | — | Không |
| `1.1.5` | `#5, #6` | Ma trận RACI & QA Gate | 4 | 7 | 11 | — | — | — | — | Không |
| `1.1.6` | `#8` | Lập kế hoạch tiến độ & baseline | 3 | 11 | 14 | — | — | — | — | Không |
| `1.2.1` | `#9` | Khảo sát & xác nhận giả định | 11 | 13 | 24 | — | — | — | — | Không |
| `1.2.2` | `#10` | SRS & Use Case | 7 | 15 | 22 | — | — | — | — | Không |
| `1.2.3` | `#11` | Công nghệ & thiết bị | 3 | 14 | 17 | — | — | — | — | Không |
| `1.2.4` | `#12` | Kiến trúc & bảo mật | 5 | 19 | 24 | — | — | — | — | Không |
| `1.2.5` | `#13` | ERD & CSDL | 5 | 21 | 26 | — | — | — | — | Không |
| `1.2.6` | `#14` | Wireframe/UI | 11 | 22 | 33 | — | — | — | — | Không |
| `1.3.1` | `#15` | Thu thập dữ liệu sinh trắc học | 3 | 24 | 27 | — | — | — | — | Không |
| `1.3.2` | `#16` | Thiết lập môi trường/CSDL | 5 | 25 | 30 | — | — | — | — | Không |
| `1.3.3` | `#17` | Nhận diện khuôn mặt | 35 | 30 | 65 | — | — | — | — | Không |
| `1.3.4` | `#18` | Xác thực vân tay | 18 | 30 | 48 | — | — | — | — | Không |
| `1.3.5` | `#19` | Backend/API | 36 | 30 | 66 | 30 | 66 | **0** | — | **Có** |
| `1.3.6` | `#20` | Giao diện người dùng | 15 | 34 | 49 | — | — | — | — | Không |
| `1.3.7` | `#21` | Tích hợp hệ thống | 26 | 40 | 66 | 40 | 66 | **0** | — | **Có** |
| `1.4.1` | `#22` | Kế hoạch kiểm thử | 7 | 27 | 34 | — | — | — | — | Không |
| `1.4.2` | `#23` | Kiểm thử chức năng/RBAC | 22 | 44 | 66 | — | — | — | — | Không |
| `1.4.3` | `#24` | Kiểm thử độ chính xác | 23 | 43 | 66 | 43 | 66 | **0** | — | **Có** |
| `1.4.4` | `#25` | Sửa lỗi & regression | 19 | 47 | 66 | 47 | 66 | **0** | — | **Có** |
| `1.4.5` | `#26` | Pilot Test | 3 | 65 | 68 | 65 | 68 | **0** | — | **Có** |
| `1.5.1` | `#27` | HDSD | 7 | 66 | 73 | 66 | 73 | **0** | — | **Có** |
| `1.5.2` | `#28` | Báo cáo & slide | 8 | 68 | 76 | 68 | 76 | **0** | — | **Có** |
| `1.5.3` | `#29` | Kiểm tra kho & PR | 4 | 72 | 76 | — | — | — | — | Không |
| `1.5.4` | `#30` | Demo & nghiệm thu | 1 | 76 | 77 | 76 | 77 | **0** | — | **Có** |

> **Baseline hiện hành:** Fast-tracking 16 cạnh giữ nguyên; kết thúc `21/02/2027`, buffer `7 ngày`; Tết W9 `0 h`.

### 2.2. Kiểm tra số học CPM và các nút hội tụ / phân nhánh trọng yếu

**Bảng kiểm tra tự động 4 quy tắc bắt buộc (Bước 3.3):**

| Tiêu chí kiểm tra | Kết quả | Minh chứng kiểm chứng |
| :--- | :---: | :--- |
| $EF_i = ES_i + D_i$ và $LS_i = LF_i - D_i$ ở 100% gói | **Đạt (28/28)** | Mọi dòng từ `1.1.1` đến `1.5.4` đều thỏa tuyệt đối. |
| $TF_i = LS_i - ES_i = LF_i - EF_i \ge 0$ ở 100% gói | **Đạt (28/28)** | Nhỏ nhất là `0` (18 nút trên 2 nhánh găng); không có `TF < 0`. |
| $0 \le FF_i \le TF_i$ ở 100% gói | **Đạt (28/28)** | Không có dòng nào `FF > TF` hay `FF < 0` (ví dụ `1.2.3`: `FF=0 ≤ TF=19`; `1.2.6`: `FF=20 ≤ TF=40`; `1.3.1`: `FF=11 ≤ TF=52`). |
| $T_{\text{dự án}} = \max(EF)$ và chuỗi găng | **Baseline Tết `21/02/2027`** | Phải tính lại từ network có FF bổ sung và buffer `7 ngày`. |

**Kiểm tra phép `MAX` (duyệt xuôi) và `MIN` (duyệt ngược) tại các nút giao trọng yếu:**
- **Nút `1.1.6` (hội tụ 4 tiền nhiệm):** `MAX(19, 25, 33, 19) = 33` (chốt theo `1.1.4`).
- **Nút `1.2.4` (hội tụ `1.2.2 SS+4d` và `1.2.3 FS`):** `MAX(46+4, 55) = MAX(50, 55) = 55` (bị chi phối bởi `1.2.3`).
- **Nút `1.2.5` (hội tụ `1.2.2 FS-2d` và `1.2.4 SS+2d`):** `MAX(78-2, 55+2) = MAX(76, 57) = 76` (bị chi phối bởi `1.2.2`).
- **Nút `1.3.7` (hội tụ 4 module `1.3.3`–`1.3.6`):** `MAX(137, 141, 154, 134) = 154` (bị chi phối bởi `1.3.5`).
- **Nút `1.5.3` (hội tụ `1.5.1 FS` và `1.5.2 FF`):** `ES=72`, `EF=76`; bị chi phối bởi đầu/cuối gói cố định.
- **Nút `1.5.2` (phân nhánh `FF` sang `1.5.3` và `FS` sang `1.5.4`):** `ES=68`, `EF=76`, `LS=68`, `LF=76`, `TF=0`.
- **Nút `1.2.3` (phân nhánh sang `1.2.4`, `1.3.1`, `1.3.2`, `1.3.4`):** `ES_1.2.4 = 55` khớp đúng `EF_1.2.3 = 55`, nên `FF_1.2.3 = 0` dù `TF_1.2.3 = 19 ngày` (nếu `1.2.3` trễ 1 ngày sẽ đẩy `ES` của `1.2.4`, nhưng chưa đẩy hạn cuối dự án).

---

## 3. Sơ đồ mạng PDM (Mermaid) và chốt Đường găng (Bước 4)

### 3.1. Sơ đồ mạng PDM trực quan (`flowchart LR`)

Các nút **màu đỏ viền đậm (`:::crit`)** là các gói nằm trên **Đường găng ($TF = 0$)** gồm **hai nhánh song song đối xứng qua `1.4.2` và `1.4.3`**:
Sơ đồ mạng dưới đây được cập nhật với quan hệ FF cố định của Baseline Tết. Ngày Gantt lấy từ start/target `21/02/2027`, không lấy từ CPM thuần.

```mermaid
flowchart LR
    W111["1.1.1<br/>07/12-20/12"]
    W112["1.1.2<br/>08/12-16/12"]
    W113["1.1.3<br/>10/12-17/12"]
    W114["1.1.4<br/>12/12-19/12"]
    W115["1.1.5<br/>14/12-17/12"]
    W116["1.1.6<br/>18/12-20/12"]
    W121["1.2.1<br/>20/12-30/12"]
    W122["1.2.2<br/>22/12-28/12"]
    W123["1.2.3<br/>21/12-23/12"]
    W124["1.2.4<br/>26/12-30/12"]
    W125["1.2.5<br/>28/12-01/01"]
    W126["1.2.6<br/>29/12-08/01"]
    W131["1.3.1<br/>31/12-02/01"]
    W132["1.3.2<br/>01/01-05/01"]
    W133["1.3.3<br/>06/01-09/02"]
    W134["1.3.4<br/>06/01-23/01"]
    W135["1.3.5<br/>06/01-10/02"]
    W136["1.3.6<br/>10/01-24/01"]
    W137["1.3.7<br/>16/01-10/02"]
    W141["1.4.1<br/>03/01-09/01"]
    W142["1.4.2<br/>20/01-10/02"]
    W143["1.4.3<br/>19/01-10/02"]
    W144["1.4.4<br/>23/01-10/02"]
    W145["1.4.5<br/>10/02-12/02"]
    W151["1.5.1<br/>11/02-17/02"]
    W152["1.5.2<br/>13/02-20/02"]
    W153["1.5.3<br/>17/02-20/02"]
    W154["1.5.4<br/>21/02-21/02"]

    W133 -->|FF| W137
    W134 -->|FF| W137
    W135 -->|FF| W137
    W136 -->|FF| W137
    W137 -->|FF| W142
    W137 -->|FF| W143
    W142 -->|FF| W144
    W143 -->|FF| W144
    W144 --> W145
    W145 --> W151
    W151 --> W152
    W152 --> W154
    W153 --> W154
    W145 --> W152
    W151 --> W153
    W151 -->|SS+2d| W152
    W152 -->|FF| W153
    W152 --> W154
    W153 --> W154

    classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B;
```

### 3.2. Bảng tổng hợp Đường găng và các nhánh cận găng (Near-Critical)

| Loại nhánh | Chuỗi mã WBS liên tiếp | Tổng thời lượng (ngày) | TF nhỏ nhất | Nhận xét mức rủi ro tiến độ |
| :--- | :--- | :---: | :---: | :--- |
| **Đường găng mới** | `1.3.5 → 1.3.7 → 1.4.3 → 1.4.4 → 1.4.5 → 1.5.1 → 1.5.2 → 1.5.4` | Kết thúc `21/02/2027` | Buffer `7 ngày` | Quan hệ FF đã bổ sung theo baseline. |
| **Nhánh cận găng 1** | `1.3.2 → 1.3.4 → 1.3.7` *(Module vân tay `F6`)* | 243 ngày | **13 ngày** | Rủi ro rất cao vì `1.3.4` mang `Skill Gap K4`; dễ chuyển thành Đường găng mới nếu thiếu thiết bị/SDK hoặc khi nén `1.3.5`. |
| **Nhánh cận găng 2** | `1.1.3 / 1.1.4 → 1.1.5 → 1.1.6` *(RACI & Kiểm soát CR)* | 242 ngày | **14 ngày** | Nếu nhóm không rà soát sớm bảng RACI/QA Gate sẽ trở thành điểm nghẽn chốt Baseline ở GĐ 1. |
| **Nhánh cận găng 3** | `1.3.2 → 1.3.3 → 1.3.7` *(Module nhận diện khuôn mặt `F5`)* | 239 ngày | **17 ngày** | Khi nén `1.3.5` ở Bước 6, nhánh `1.3.3` và `1.3.4` sẽ trở thành găng mới nếu không nén song song. |
| **Nhánh cận găng 4** | `1.2.1 → 1.2.3 → 1.2.4 → 1.3.5` *(Chốt công nghệ & Kiến trúc)* | 237 ngày | **19 ngày** | `1.2.3` có `FF = 0`, nên mọi chậm trễ trong việc thử SDK vân tay đẩy trực tiếp `ES` của `1.2.4`. |
| **Nhánh cận găng 5** | `1.3.5 (SS+4d) → 1.3.6 → 1.3.7` *(Giao diện người dùng)* | 236 ngày | **20 ngày** | Phụ thuộc chặt tiến độ mở API của `1.3.5`; cần giữ chặt hợp đồng API (API Contract) ở Tuần 5. |

---

## 4. Kết hợp PERT + CPM: Độ lệch chuẩn đường găng và Z-score (Bước 5)

### 4.1. Phiếu quy đổi độ lệch chuẩn thời lượng ($\sigma_D$) trên Đường găng

Áp dụng công thức quy đổi từ giờ công sang ngày lịch theo cùng mẫu số quỹ giờ/tuần tại `01_quan_he_phu_thuoc_va_thoi_luong.md`:

$$\sigma_{D,i} = \left(\dfrac{\sigma_{E,i}}{\text{Quỹ giờ khả dụng/tuần}}\right) \times 7 \quad (\text{ngày lịch}), \qquad \sigma^2_{D,i} = \left(\sigma_{D,i}\right)^2$$

> **Đường găng mới:** `1.3.5 → 1.3.7 → 1.4.3 → 1.4.4 → 1.4.5 → 1.5.1 → 1.5.2 → 1.5.4`.

| Mã WBS | $E$ (h) | $\sigma_E$ (h) | $\sigma_D=\sigma_E/12\times7$ (ngày) | $\sigma^2_D$ |
| :--- | ---: | ---: | ---: | ---: |
| `1.3.5` | 25.52 | 2.97 | 1.7325 | 3.0016 |
| `1.3.7` | 16.62 | 2.37 | 1.3825 | 1.9113 |
| `1.4.3` | 14.84 | 1.78 | 1.0383 | 1.0781 |
| `1.4.4` | 18.10 | 2.08 | 1.2133 | 1.4721 |
| `1.4.5` | 12.76 | 1.48 | 0.8633 | 0.7453 |
| `1.5.1` | 14.84 | 1.78 | 1.0383 | 1.0781 |
| `1.5.2` | 20.18 | 2.37 | 1.3825 | 1.9113 |
| `1.5.4` | 7.67 | 1.14 | 0.6650 | 0.4422 |
| **Tổng** | — | — | — | **`11.6400 ngày²`** |

*(Ghi chú: chuỗi sigma mới chỉ dùng 8 gói trên đường găng cố định; quy đổi $\sigma_D=\sigma_E/12\times7$ và không cộng trùng các gói ngoài chuỗi.)*

### 4.2. Phiếu tính Z-score và kết luận khả thi tiến độ (`v1.2`)

| Thông số thống kê | Biểu thức thay số | Kết quả |
| :--- | :--- | :---: |
| Ngày kết thúc Baseline | Lịch fixed start/target + nghỉ Tết W9 | **`2027-02-21`** |
| Buffer | Hạn `28/02/2027` − kết thúc `21/02/2027` | **`7 ngày`** |
| Đường găng mới | Chuỗi PDM sau khi bổ sung quan hệ FF | `1.3.5 → 1.3.7 → 1.4.3 → 1.4.4 → 1.4.5 → 1.5.1 → 1.5.2 → 1.5.4` |
| Tổng phương sai chuỗi găng | $\sum (\sigma_{E,i}/12 \times 7)^2$ trên 8 gói găng | **`11.6402 ngày²`** |
| Độ lệch chuẩn Đường găng ($\sigma_{CP}$) | $\sqrt{11.6402}$ | **`3.41 ngày`** |
| Z theo buffer | $Z=(28/02-21/02)/3.41$ | **`2.05`** |
| Cách đọc Z | $Z=(7 ngày)/3.41$ | **Ước lượng tham khảo; không suy ra xác suất chắc chắn** |

> **Kết luận Baseline Tết:** Ngày kết thúc cố định là `21/02/2027`, có buffer `7 ngày` đến hạn `28/02/2027`. `σ_CP ≈ 3.41 ngày` và `Z=2.05` chỉ là ước lượng tham khảo trên 8 gói găng, chưa phản ánh giới hạn nguồn lực. Ma trận phân bổ đính kèm có `0` ô vượt trần.

---

## 5. Đầu vào bàn giao cho Bước 6 & Bước 7 (`03_bieu_do_gantt_va_toi_uu_tien_do.md`)

### 5.1. Kịch bản trễ 7 ngày

Gói `1.3.5` – Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`) được chọn làm tâm điểm vì nó nằm trên Đường găng và có độ lệch chuẩn lớn nhất ($\sigma_D = 5.96\text{ ngày}$).

- Baseline kết thúc `21/02/2027`; Tết `01–07/02/2027` là `0 h`.
- Gói `1.3.5` trễ `+7 ngày` trên lịch baseline.
- Buffer `7 ngày` đến hạn `28/02/2027` có thể bù trễ toàn phần nếu phần trễ không thay đổi quan hệ/đường găng.

Các tác động cần theo dõi:

1. `1.3.5 → 1.3.7` làm dịch thời điểm tích hợp.
2. `1.3.7 → 1.4.2/1.4.3` làm dịch các gói kiểm thử chức năng và độ chính xác.
3. `1.4.4 → 1.4.5` làm dịch sửa lỗi, Regression và Pilot Test.
4. `1.5.1/1.5.2/1.5.3/1.5.4` có thể dịch ngày bàn giao cuối.

### 5.2. Phương án áp dụng Fast-tracking

| Cặp gói | Cách thực hiện | Gói thay đổi Duration/Quan hệ | Rủi ro |
| :--- | :--- | :--- | :--- |
| `1.3.5 (#19) ↔ 1.3.6 (#20)` | Chốt API Contract sớm; Backend tạo API stub; FE phát triển giao diện bằng dữ liệu giả | Gối đầu giai đoạn triển khai `#20` trước khi `#19` kết thúc | Giao diện có thể cần điều chỉnh khi API thay đổi |
| `1.3.5 (#19) ↔ 1.3.7 (#21)` | Tích hợp từng module khi API/Backend đã ổn định cục bộ; không chờ toàn bộ `#19` đóng | Cho phép `#21` bắt đầu từng phần trước EF gốc của `#19` | Tăng nhu cầu Code Review, môi trường test và quản lý xung đột |
| `1.4.1 (#22) → 1.4.2/#24 (#23/#24)` | `#22` chuẩn bị Test Plan, Test Case và Test Data trước; QA bắt đầu test ngay khi có module đạt cổng chấp nhận | Dời `#23/#24` sớm hơn baseline và chạy theo từng release thay vì chờ toàn bộ tích hợp | Lỗ hổng test do module chưa ổn định; cần Regression sau |

Fast-tracking không làm tăng Effort Baseline `400.00 h`; nó thay đổi thứ tự/cách chồng lịch. Hiệu quả nén phải được ghi vào quan hệ PDM và tính lại toàn bộ ES/EF/LS/LF/TF/FF.

### 5.3. Phương án áp dụng Crashing

Gói cần được crashing là `1.3.5 – #19` vì nằm trên Đường găng và bị trễ tiềm tàng `7 ngày`.

| Vai trò | Hành động Crashing | Mục tiêu |
| :--- | :--- | :--- |
| `DEV2` | Chủ trì triển khai API nghiệp vụ, module cốt lõi và sửa lỗi backend ưu tiên P1/P2 | Rút thời gian chờ phát triển |
| `PM` | Hỗ trợ đánh giá API Contract, phân luồng task, tháo gỡ tài nguyên, tổ chức Daily Integration Review | Giảm thời gian chờ quyết định và chờ merge |
| `DEV1` | Hỗ trợ kiểm tra tích hợp AI/SDK và cung cấp mock dữ liệu/API kịch bản test | Bắt đầu tích hợp sớm hơn |
| `QA` | Dựng Test Data, Test Case và kiểm tra cổng acceptance song song | Phát hiện lỗi sớm, giảm vòng Regression |

Crashing được áp dụng có kiểm soát:

1. Không thêm chức năng ngoài Scope.
2. Không coi việc tăng người hỗ trợ tự động làm giảm Duration; số ngày rút ngắn phải có căn cứ.
3. Sau khi đề xuất giảm Duration của `#19`, phải chạy lại Forward/Backward Pass.
4. Không làm thành viên nào vượt `Utilization > 100%`.

### 5.4. Giả định lập kế hoạch sau nén

Để có lịch sau nén cụ thể, nhóm phải ghi lại từng quyết định bằng bảng sau trong tệp `03`:

| Gói | Duration gốc | Nén áp dụng | Duration đề xuất | Căn cứ | Kết quả CPM sau nén |
| :--- | ---: | :--- | ---: | :--- | :--- |
| `1.3.5 (#19)` | `52 ngày` | Fast-tracking + Crashing `DEV2/PM/DEV1/QA` | `[Số ngày sau rà soát]` | `[API Contract, cặp hỗ trợ, tải nguồn lực]` | `[ ] Chưa tính` |
| `1.3.6 (#20)` | `28 ngày` | Fast-tracking cùng `#19` | `[Số ngày sau rà soát]` | `[API stub/UI mock]` | `[ ] Chưa tính` |
| `1.3.7 (#21)` | `13 ngày` | Tích hợp từng phần cùng `#19` | `[Số ngày sau rà soát]` | `[Tích hợp theo module]` | `[ ] Chưa tính` |
| `1.4.1 (#22)` | `35 ngày` | Chuẩn bị sớm Test Plan/Data/Case | `[Ngày bắt đầu mới]` | `[Test-first]` | `[ ] Chưa tính` |
| `1.4.2 (#23)` | `15 ngày` | Bắt đầu sớm sau cổng module chấp nhận | `[Ngày bắt đầu/kết thúc mới]` | `[Tích hợp từng phần]` | `[ ] Chưa tính` |
| `1.4.3 (#24)` | `15 ngày` | Bắt đầu sớm cùng Test Data và môi trường test | `[Ngày bắt đầu/kết thúc mới]` | `[Test-first]` | `[ ] Chưa tính` |

> **Lưu ý:** Baseline hiện hành không dùng các con số lịch sử của các phương án cũ. Kết quả hiện hành là ngày `21/02/2027`, buffer `7 ngày`, và ma trận tải `11` ô quá tải.

### 5.5. Điều kiện phê duyệt lịch sau nén

Lịch sau nén chỉ được coi là khả thi khi đồng thời đáp ứng:

1. CPM sau nén có $D_{CP(\text{sau nén})} \le 84$ ngày.
2. Ngày kết thúc EF của `1.5.4` không muộn `2027-02-28`.
3. Các nhánh cận găng `1.3.4`, `1.1.5`, `1.3.3`, `1.2.3 → 1.2.4` và `1.3.6` được tính lại.
4. Không thành viên nào có `Utilization > 100%`.
5. Không phát sinh Gold Plating hoặc Scope Creep.
6. PM, BA, DEV1, DEV2 và QA xác nhận lịch và bằng chứng được lưu.

---

## 6. Nhật ký phiên bản và xác nhận rà soát

| Phiên bản | Ngày | Người thực hiện | Nội dung | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 21/12/2026 | Nguyễn Đăng Quyền (`DEV1` – MSV `2451160818`) | Hoàn thiện cấu trúc CPM/PDM 28 gói và cơ sở tính TF/FF. | **Lịch sử cơ sở** |
| `v1.3` | 31/12/2026 | Nhóm `nhom4-66httt1` | **Baseline Tết:** kết thúc `21/02/2027`, buffer `7 ngày`, 12 h/tuần, W6/W12 `5.25 h`, W9 `0 h`; thêm quan hệ FF và ghi `σ_CP=3.41 d`, `Z=2.05` là tham khảo. | **Ma trận tải đạt 0 ô quá tải** |
