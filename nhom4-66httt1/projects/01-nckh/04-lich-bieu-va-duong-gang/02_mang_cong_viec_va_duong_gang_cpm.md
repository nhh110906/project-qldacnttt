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
- **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$):** `2027-02-28` *(Chủ nhật, Tuần 12 — Tổng số ngày lịch: **84 ngày**)*
- **Nhiệm vụ:** Bài thực hành 04 (Task 04) – Bước 3, Bước 4 và Bước 5
- **Người phụ trách tệp:** Nguyễn Đăng Quyền (`DEV1`, MSV `2451160818`, `@dquyen14`)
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

### 2.1. Phiếu tính CPM chi tiết 28 gói WBS

| Mã WBS | Issue # | Tên gói công việc | $D$ (ngày) | Tiền nhiệm (PDM & Lead/Lag) | ES | EF | LS | LF | TF | FF | Găng ($TF=0$)? |
| :-: | :-: | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :-: |
| `1.1.1` | `#7` | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh | 10 | `—` *(Khởi đầu)* | 0 | 10 | 0 | 10 | **0** | 0 | **Có** |
| `1.1.2` | `#2` | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | 18 | `1.1.1` (`SS+1d`) | 1 | 19 | 1 | 19 | **0** | 0 | **Có** |
| `1.1.3` | `#3` | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Acceptance) | 22 | `1.1.2` (`SS+2d`) | 3 | 25 | 3 | 25 | **0** | 0 | **Có** |
| `1.1.4` | `#4` | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | 28 | `1.1.3` (`SS+2d`) | 5 | 33 | 5 | 33 | **0** | 0 | **Có** |
| `1.1.5` | `#5, #6` | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi *(QA Gate)* | 12 | `1.1.3` (`SS+2d`), `1.1.4` (`SS+2d`) | 7 | 19 | 21 | 33 | 14 | 14 | Không |
| `1.1.6` | `#8` | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | 11 | `1.1.2`, `1.1.3`, `1.1.4`, `1.1.5` (`FS`) | 33 | 44 | 33 | 44 | **0** | 0 | **Có** |
| `1.2.1` | `#9` | Khảo sát quy trình điểm danh thực tế & xác nhận giả định `GĐ-01`–`GĐ-07` | 12 | `1.1.3`, `1.1.6` (`FS`) | 44 | 56 | 44 | 56 | **0** | 0 | **Có** |
| `1.2.2` | `#10` | Soạn thảo SRS, Use Case & luồng nghiệp vụ `F1`–`F9` | 32 | `1.2.1` (`SS+2d`) | 46 | 78 | 46 | 78 | **0** | 0 | **Có** |
| `1.2.3` | `#11` | Đánh giá & chốt công nghệ (AI/CV, BE, FE, CSDL) và thiết bị/SDK vân tay | 10 | `1.2.1` (`SS+1d`) | 45 | 55 | 64 | 74 | 19 | 0 | Không |
| `1.2.4` | `#12` | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | 17 | `1.2.2` (`SS+4d`), `1.2.3` (`FS`) | 55 | 72 | 74 | 91 | 19 | 19 | Không |
| `1.2.5` | `#13` | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | 12 | `1.2.2` (`FS-2d`), `1.2.4` (`SS+2d`) | 76 | 88 | 76 | 88 | **0** | 0 | **Có** |
| `1.2.6` | `#14` | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | 10 | `1.2.2` (`FS-2d`) | 76 | 86 | 116 | 126 | 40 | 20 | Không |
| `1.3.1` | `#15` | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận) | 11 | `1.2.1`, `1.2.3` (`FS`) | 56 | 67 | 108 | 119 | 52 | 11 | Không |
| `1.3.2` | `#16` | Thiết lập môi trường phát triển, khởi tạo CSDL & Seed Data | 14 | `1.2.3`, `1.2.5` (`FS`) | 88 | 102 | 88 | 102 | **0** | 0 | **Có** |
| `1.3.3` | `#17` | Phát triển Module nhận diện khuôn mặt (`F5`) | 35 | `1.2.4`, `1.3.1`, `1.3.2` (`FS`) | 102 | 137 | 119 | 154 | 17 | 17 | Không |
| `1.3.4` | `#18` | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (`F6`) | 39 | `1.2.3`, `1.2.4`, `1.3.2` (`FS`) | 102 | 141 | 115 | 154 | 13 | 13 | Không |
| `1.3.5` | `#19` | Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`) | 52 | `1.2.2`, `1.2.4`, `1.2.5`, `1.3.2` (`FS`) | 102 | 154 | 102 | 154 | **0** | 0 | **Có** |
| `1.3.6` | `#20` | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (`F1`–`F9`) | 28 | `1.2.6` (`FS`), `1.3.5` (`SS+4d`) | 106 | 134 | 126 | 154 | 20 | 20 | Không |
| `1.3.7` | `#21` | Tích hợp toàn hệ thống (Camera + Vân tay + BE + FE + CSDL), Code Review | 13 | `1.3.3`, `1.3.4`, `1.3.5`, `1.3.6` (`FS`) | 154 | 167 | 154 | 167 | **0** | 0 | **Có** |
| `1.4.1` | `#22` | Lập Kế hoạch kiểm thử (Test Plan), kịch bản Test Cases & dữ liệu test | 35 | `1.2.2`, `1.3.1` (`FS`) | 78 | 113 | 132 | 167 | 54 | 54 | Không |
| `1.4.2` | `#23` | Kiểm thử chức năng các phân hệ (`F1`–`F4`, `F7`–`F9`) & phân quyền RBAC | 15 | `1.3.7`, `1.4.1` (`FS`) | 167 | 182 | 167 | 182 | **0** | 0 | **Có** |
| `1.4.3` | `#24` | Kiểm thử đo độ chính xác khuôn mặt (`MT1 ≥ 90%`) & vân tay (`MT2 ≥ 95%`) | 15 | `1.3.1`, `1.3.7`, `1.4.1` (`FS`) | 167 | 182 | 167 | 182 | **0** | 0 | **Có** |
| `1.4.4` | `#25` | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy | 14 | `1.4.2`, `1.4.3` (`FS`) | 182 | 196 | 182 | 196 | **0** | 0 | **Có** |
| `1.4.5` | `#26` | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu | 8 | `1.4.4` (`FS`) | 196 | 204 | 196 | 204 | **0** | 0 | **Có** |
| `1.5.1` | `#27` | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD) | 22 | `1.3.7` (`FS`), `1.4.5` (`SS+1d`) | 197 | 219 | 197 | 219 | **0** | 0 | **Có** |
| `1.5.2` | `#28` | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | 17 | `1.4.4` (`FS`), `1.4.5` (`FS`), `1.5.1` (`SS+2d`) | 204 | 221 | 232 | 249 | 28 | 28 | Không |
| `1.5.3` | `#29` | Kiểm tra quy chuẩn kho GitHub (`.gitignore`, bảo mật) & mở PR nộp bài | 30 | `1.5.1` (`FS`), `1.5.2` (`FF`) | 219 | 249 | 219 | 249 | **0** | 0 | **Có** |
| `1.5.4` | `#30` | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | 7 | `1.5.2`, `1.5.3` (`FS`) | 249 | 256 | 249 | 256 | **0** | 0 | **Có** |

> **Tổng thời lượng dự án trước nén tiến độ:** $T_{\text{dự án}} = \max(EF) = \mathbf{256\text{ ngày lịch}}$ (tương đương ~36.6 tuần theo công suất hiện tại chưa nén, vượt hạn chót `84 ngày`).

### 2.2. Kiểm tra số học CPM và các nút hội tụ / phân nhánh trọng yếu

**Bảng kiểm tra tự động 4 quy tắc bắt buộc (Bước 3.3):**

| Tiêu chí kiểm tra | Kết quả | Minh chứng kiểm chứng |
| :--- | :---: | :--- |
| $EF_i = ES_i + D_i$ và $LS_i = LF_i - D_i$ ở 100% gói | **Đạt (28/28)** | Mọi dòng từ `1.1.1` đến `1.5.4` đều thỏa tuyệt đối. |
| $TF_i = LS_i - ES_i = LF_i - EF_i \ge 0$ ở 100% gói | **Đạt (28/28)** | Nhỏ nhất là `0` (18 nút trên 2 nhánh găng); không có `TF < 0`. |
| $0 \le FF_i \le TF_i$ ở 100% gói | **Đạt (28/28)** | Không có dòng nào `FF > TF` hay `FF < 0` (ví dụ `1.2.3`: `FF=0 ≤ TF=19`; `1.2.6`: `FF=20 ≤ TF=40`; `1.3.1`: `FF=11 ≤ TF=52`). |
| $T_{\text{dự án}} = \max(EF)$ khớp tổng cộng dồn chuỗi Đường găng | **Đạt (`256 ngày`)** | Chuỗi găng `1.1.1 → ... → 1.5.4` cộng dồn đúng `256 ngày` (`EF_1.5.4 = 256`). |

**Kiểm tra phép `MAX` (duyệt xuôi) và `MIN` (duyệt ngược) tại các nút giao trọng yếu:**
- **Nút `1.1.6` (hội tụ 4 tiền nhiệm):** `MAX(19, 25, 33, 19) = 33` (chốt theo `1.1.4`).
- **Nút `1.2.4` (hội tụ `1.2.2 SS+4d` và `1.2.3 FS`):** `MAX(46+4, 55) = MAX(50, 55) = 55` (bị chi phối bởi `1.2.3`).
- **Nút `1.2.5` (hội tụ `1.2.2 FS-2d` và `1.2.4 SS+2d`):** `MAX(78-2, 55+2) = MAX(76, 57) = 76` (bị chi phối bởi `1.2.2`).
- **Nút `1.3.7` (hội tụ 4 module `1.3.3`–`1.3.6`):** `MAX(137, 141, 154, 134) = 154` (bị chi phối bởi `1.3.5`).
- **Nút `1.5.3` (hội tụ `1.5.1 FS` và `1.5.2 FF`):** `MAX(219, 221 - 30) = MAX(219, 191) = 219` (bị chi phối bởi `1.5.1`).
- **Nút `1.5.2` (phân nhánh `FF` sang `1.5.3` và `FS` sang `1.5.4`):** `LF_1.5.2 = MIN(LF_1.5.3, LS_1.5.4) = MIN(249, 249) = 249`, dẫn đến `TF_1.5.2 = 249 - 221 = 28 ngày`.
- **Nút `1.2.3` (phân nhánh sang `1.2.4`, `1.3.1`, `1.3.2`, `1.3.4`):** `ES_1.2.4 = 55` khớp đúng `EF_1.2.3 = 55`, nên `FF_1.2.3 = 0` dù `TF_1.2.3 = 19 ngày` (nếu `1.2.3` trễ 1 ngày sẽ đẩy `ES` của `1.2.4`, nhưng chưa đẩy hạn cuối dự án).

---

## 3. Sơ đồ mạng PDM (Mermaid) và chốt Đường găng (Bước 4)

### 3.1. Sơ đồ mạng PDM trực quan (`flowchart LR`)

Các nút **màu đỏ viền đậm (`:::crit`)** là các gói nằm trên **Đường găng ($TF = 0$)** gồm **hai nhánh song song đối xứng qua `1.4.2` và `1.4.3`**:

```mermaid
flowchart LR
    W111["1.1.1 (10d)<br/>ES:0 EF:10 | TF:0"]:::crit
    W112["1.1.2 (18d)<br/>ES:1 EF:19 | TF:0"]:::crit
    W113["1.1.3 (22d)<br/>ES:3 EF:25 | TF:0"]:::crit
    W114["1.1.4 (28d)<br/>ES:5 EF:33 | TF:0"]:::crit
    W115["1.1.5 (12d)<br/>ES:7 EF:19 | TF:14"]
    W116["1.1.6 (11d)<br/>ES:33 EF:44 | TF:0"]:::crit

    W121["1.2.1 (12d)<br/>ES:44 EF:56 | TF:0"]:::crit
    W122["1.2.2 (32d)<br/>ES:46 EF:78 | TF:0"]:::crit
    W123["1.2.3 (10d)<br/>ES:45 EF:55 | TF:19"]
    W124["1.2.4 (17d)<br/>ES:55 EF:72 | TF:19"]
    W125["1.2.5 (12d)<br/>ES:76 EF:88 | TF:0"]:::crit
    W126["1.2.6 (10d)<br/>ES:76 EF:86 | TF:40"]

    W131["1.3.1 (11d)<br/>ES:56 EF:67 | TF:52"]
    W132["1.3.2 (14d)<br/>ES:88 EF:102 | TF:0"]:::crit
    W133["1.3.3 (35d)<br/>ES:102 EF:137 | TF:17"]
    W134["1.3.4 (39d)<br/>ES:102 EF:141 | TF:13"]
    W135["1.3.5 (52d)<br/>ES:102 EF:154 | TF:0"]:::crit
    W136["1.3.6 (28d)<br/>ES:106 EF:134 | TF:20"]
    W137["1.3.7 (13d)<br/>ES:154 EF:167 | TF:0"]:::crit

    W141["1.4.1 (35d)<br/>ES:78 EF:113 | TF:54"]
    W142["1.4.2 (15d)<br/>ES:167 EF:182 | TF:0"]:::crit
    W143["1.4.3 (15d)<br/>ES:167 EF:182 | TF:0"]:::crit
    W144["1.4.4 (14d)<br/>ES:182 EF:196 | TF:0"]:::crit
    W145["1.4.5 (8d)<br/>ES:196 EF:204 | TF:0"]:::crit

    W151["1.5.1 (22d)<br/>ES:197 EF:219 | TF:0"]:::crit
    W152["1.5.2 (17d)<br/>ES:204 EF:221 | TF:28"]
    W153["1.5.3 (30d)<br/>ES:219 EF:249 | TF:0"]:::crit
    W154["1.5.4 (7d)<br/>ES:249 EF:256 | TF:0"]:::crit

    %% Giai đoạn 1
    W111 -->|SS+1d| W112
    W112 -->|SS+2d| W113
    W112 --> W116
    W113 -->|SS+2d| W114
    W113 -->|SS+2d| W115
    W113 --> W116
    W113 --> W121
    W114 -->|SS+2d| W115
    W114 --> W116
    W115 --> W116
    W116 --> W121

    %% Giai đoạn 2
    W121 -->|SS+2d| W122
    W121 -->|SS+1d| W123
    W121 --> W131
    W122 -->|SS+4d| W124
    W122 -->|FS-2d| W125
    W122 -->|FS-2d| W126
    W122 --> W135
    W122 --> W141
    W123 --> W124
    W123 --> W131
    W123 --> W132
    W123 --> W134
    W124 -->|SS+2d| W125
    W124 --> W133
    W124 --> W134
    W124 --> W135
    W125 --> W132
    W125 --> W135
    W126 --> W136

    %% Giai đoạn 3
    W131 --> W133
    W131 --> W141
    W131 --> W143
    W132 --> W133
    W132 --> W134
    W132 --> W135
    W133 --> W137
    W134 --> W137
    W135 --> W137
    W135 -->|SS+4d| W136
    W136 --> W137
    W137 --> W142
    W137 --> W143
    W137 --> W151

    %% Giai đoạn 4
    W141 --> W142
    W141 --> W143
    W142 --> W144
    W143 --> W144
    W144 --> W145
    W144 --> W152

    %% Giai đoạn 5
    W145 -->|SS+1d| W151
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
| **Đường găng 1 (`CP1`)** | `1.1.1 → 1.1.2 → 1.1.3 → 1.1.4 → 1.1.6 → 1.2.1 → 1.2.2 → 1.2.5 → 1.3.2 → 1.3.5 → 1.3.7 → 1.4.2 → 1.4.4 → 1.4.5 → 1.5.1 → 1.5.3 → 1.5.4` | **256 ngày** | **0** | Không được phép trễ dù 1 ngày; gói dài nhất là `1.3.5` (52d), `1.2.2` (32d), `1.5.3` (30d). |
| **Đường găng 2 (`CP2` – song song)** | Giống `CP1`, đi qua `1.3.7 → 1.4.3 → 1.4.4` thay cho `1.4.2` | **256 ngày** | **0** | Hai nhánh test (`1.4.2` và `1.4.3`) có cùng $D=15\text{ ngày}$, nên nếu trễ một trong hai nhánh đều làm trễ `1.4.4` và toàn dự án. |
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

> **Quy tắc chọn gói cho $\sigma_{CP}$ khi có 2 đường găng song song:** Hai đường găng `CP1` (đi qua `1.4.2`) và `CP2` (đi qua `1.4.3`) có 16 gói chung và 2 gói đối xứng nhau hoàn toàn về mọi tham số ($E = 14.84\text{ h}$, $\sigma_E = 1.78\text{ h}$, quỹ giờ $= 7.13\text{ h/w}$, $D = 15\text{ ngày}$, $\sigma_D = 1.75\text{ ngày}$). Vì vậy, bảng dưới đây cộng đúng phương sai của **01 chuỗi Đường găng đơn (17 gói)** để tính $\sigma_{CP}$, không cộng trùng hai nhánh song song.

| Mã WBS (thuộc `CP1`) | $E$ (h) | $\sigma_E$ (h) | Quỹ giờ/tuần ($h/w$) | $D_i$ (ngày) | $\sigma_{D,i}$ (ngày) | Phương sai $\sigma^2_{D,i}$ ($\text{ngày}^2$) |
| :-: | ---: | ---: | ---: | ---: | ---: | ---: |
| `1.1.1` | 9.20 | 1.48 | 6.98 | 10 | 1.48 | 2.2030 |
| `1.1.2` | 10.98 | 1.48 | 4.50 | 18 | 2.30 | 5.3002 |
| `1.1.3` | 14.84 | 1.78 | 4.88 | 22 | 2.55 | 6.5192 |
| `1.1.4` | 18.10 | 2.08 | 4.65 | 28 | 3.13 | 9.8043 |
| `1.1.6` | 10.98 | 1.48 | 7.13 | 11 | 1.45 | 2.1113 |
| `1.2.1` | 11.28 | 1.19 | 7.13 | 12 | 1.17 | 1.3649 |
| `1.2.2` | 21.66 | 2.08 | 4.88 | 32 | 2.98 | 8.9019 |
| `1.2.5` | 11.28 | 1.19 | 6.98 | 12 | 1.19 | 1.4242 |
| `1.3.2` | 9.20 | 1.48 | 4.73 | 14 | 2.19 | 4.7973 |
| **`1.3.5`** *(Tâm điểm rủi ro)* | **25.52** | **2.97** | **3.49** | **52** | **5.96** | **35.4861** |
| `1.3.7` | 16.62 | 2.37 | 9.38 | 13 | 1.77 | 3.1281 |
| `1.4.2` *(Đối xứng `1.4.3` ở `CP2`)* | 14.84 | 1.78 | 7.13 | 15 | 1.75 | 3.0539 |
| `1.4.4` | 18.10 | 2.08 | 9.38 | 14 | 1.55 | 2.4094 |
| `1.4.5` | 12.76 | 1.48 | 12.00 | 8 | 0.86 | 0.7453 |
| `1.5.1` | 14.84 | 1.78 | 4.88 | 22 | 2.55 | 6.5192 |
| `1.5.3` | 7.42 | 0.89 | 1.76 | 30 | 3.54 | 12.5300 |
| `1.5.4` | 7.67 | 1.14 | 8.74 | 7 | 0.91 | 0.8336 |
| **Tổng trên `CP1` (17 gói đóng góp vào chuỗi găng)** | — | — | — | **$D_{CP} = 256$** | **$\sigma_{CP1} = 10.35$** | **$\sum \sigma^2_{D,i} = 107.1322$** |

*(Ghi chú: (1) Tổng thời lượng chuỗi găng $D_{CP} = 256\text{ ngày}$ đã khấu trừ các đoạn gối đầu do `SS+1d`, `SS+2d`, `FS-2d`, `SS+1d`. (2) Trên chuỗi `CP1` có 17 nút đóng góp thời lượng nối tiếp nhau trong mạng PDM; `1.4.3` trên nhánh song song `CP2` cũng cho kết quả $\sigma_{CP2} = 10.35\text{ ngày}$. Nếu cộng gộp cả 18 nút có `TF = 0` thì $\sum \sigma^2 = 110.1861\text{ ngày}^2 \Rightarrow \sigma = 10.50\text{ ngày}$, không làm thay đổi kết luận ở Mục 4.2.)*

### 4.2. Phiếu tính Z-score và kết luận khả thi tiến độ

| Thông số thống kê | Biểu thức thay số của nhóm | Kết quả |
| :--- | :--- | :---: |
| Tổng thời lượng Đường găng ($D_{CP}$) | $\max(EF)$ trên chuỗi Đường găng `CP1` / `CP2` | **256 ngày** |
| Tổng phương sai trên Đường găng | $\sum \sigma^2_{D,i}\ (i \in CP1)$ | **107.1322 ngày²** |
| Độ lệch chuẩn Đường găng ($\sigma_{CP}$) | $\sqrt{107.1322}$ | **10.35 ngày** |
| Hạn chót mục tiêu học phần ($T_{\text{mục tiêu}}$) | Số ngày lịch từ `2026-12-07` đến `2027-02-28` | **84 ngày** |
| Chỉ số chuẩn hóa $Z$ | $Z = (84 - 256) / 10.35 = -172 / 10.35$ | **$-16.62$** |
| Xác suất hoàn thành đúng hạn $P(X \le 84)$ | Tra bảng phân phối chuẩn chuẩn hóa với $Z = -16.62$ | **$\approx 0.00\%$** *($< 50.0\%$)* |
| **Kết luận hành động** | `[ ] Đạt chuẩn (P ≥ 85%)` \| **`[x] Cần nén tiến độ ở Bước 6`** | **Bắt buộc nén tiến độ** |

> **Phân tích nguyên nhân mất khả thi trước khi nén ($Z = -16.62$):**
> 1. Với mức phân bổ nguồn lực sau Task 03 (`Effort Baseline = 400.00 h`) và lịch rảnh cá nhân ban đầu (~`2.4 h/tuần/người` sau `Focus Factor 0.75`), các gói găng đơn lẻ bị kéo giãn thành chuỗi dài quá mức khung 12 tuần (ví dụ: `1.3.5` dài **52 ngày**, `1.2.2` dài **32 ngày**, `1.5.3` dài **30 ngày**, `1.1.4` dài **28 ngày**).
> 2. Riêng gói **`1.3.5` (Backend/API nghiệp vụ)** chiếm tới **33.1% phương sai toàn Đường găng** ($\sigma_D = 5.96\text{ ngày}$, $\sigma^2_D = 35.4861\text{ ngày}^2$), là gói kỹ thuật có độ bất định cao nhất cần ưu tiên nén và chia tải đầu tiên ở Bước 6.
> 3. Vì vậy, theo đúng quy trình Task 04, nhóm **bắt buộc thực hiện nén tiến độ (Fast Tracking + Crashing có kiểm soát tải Task 03)** trong tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` để đưa $D_{CP} \le 84\text{ ngày}$ và $Z \ge +1.645$ ($P \ge 95\%$).

---

## 5. Đầu vào bàn giao cho Bước 6 & Bước 7 (`03_bieu_do_gantt_va_toi_uu_tien_do.md`)

1. **Tâm điểm kịch bản trễ 7 ngày (Bước 6.1):** Chọn gói **`1.3.5` – Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`)**, vì đây là gói kỹ thuật nằm trên Đường găng có độ lệch chuẩn lớn nhất ($\sigma_D = 5.96\text{ ngày}$, $D = 52\text{ ngày}$). Nếu `1.3.5` trễ 7 ngày do lỗi tích hợp API / xử lý dữ liệu hoặc trùng lịch thi Tuần 6, $D_{CP}$ tăng từ `256` lên **`263 ngày`** ($Z = -17.30$).
2. **Mục tiêu nén tiến độ (Bước 6.2 & 6.3):** Cần rút tổng Đường găng từ `256 ngày` (và xử lý thêm kịch bản trễ `+7 ngày`) xuống **$\le 84\text{ ngày}$**, đồng thời kiểm tra lại các nhánh cận găng **`1.3.4` ($TF = 13\text{d}$)**, **`1.1.5` ($TF = 14\text{d}$)**, **`1.3.3` ($TF = 17\text{d}$)**, **`1.2.3 → 1.2.4` ($TF = 19\text{d}$)** và **`1.3.6` ($TF = 20\text{d}$)** để tránh phát sinh Đường găng mới vượt hạn `84 ngày`, và bảo đảm không thành viên nào có `Utilization > 100%`.

### 5.1. Rà soát tính lại CPM sau nén (`[FINAL-03]` – phối hợp `PM` + `DEV1`)

> **Kết luận rà soát (`30/12/2026`):** Với dữ liệu hiện có, **chưa thể chứng minh lịch sau nén đạt hạn `84 ngày`**; các tiêu chí `S16`–`S20` trong checklist Task 04 tiếp tục để `[ ]`. Nguyên nhân gốc là **lệch quỹ giờ tại `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.2 và 4.3)**, không phải do thiếu phương án Fast-tracking/Crashing.

**a) Giới hạn của phương án nén đang đề xuất (`03_bieu_do_gantt_va_toi_uu_tien_do.md`, Mục 4.1–4.3):**

| Nhóm hành động | Mức rút tối đa theo tài liệu (ngày) |
| :--- | ---: |
| 04 nhóm hành động ưu tiên tại Mục 4.3 (FT Backend–UI `4` + FT Test Plan–kiểm thử `3–5` + Crashing Backend/Tích hợp `2–3` + song song PR/tài liệu `1–2`) | `10–14` |
| Nếu lấy toàn bộ cận trên của mọi hành động tại Mục 4.1–4.2 (`FT: 4 + 3 + 5 + 2`; `Crashing: 4 + 3 + 3 + 2`) | `26` |

- Ngay cả khi cộng **toàn bộ cận trên `26 ngày`** (bỏ qua xung đột nguồn lực và nguy cơ phát sinh đường găng mới), $D_{CP}$ chỉ giảm từ `256` xuống còn **`≥ 230 ngày`** — vẫn vượt hạn `84 ngày` tới `146 ngày`; nếu giữ $\sigma_{CP} = 10.35$ ngày thì $Z = (84 - 230)/10.35 \approx \mathbf{-14.11}$ (xác suất đúng hạn vẫn xấp xỉ `0%`).
- Vì vậy **không thể** dùng các mức rút `10–14 ngày` (hoặc tối đa `26 ngày`) để chứng minh `D_CP ≤ 84 ngày`; cần xử lý gốc ở quỹ giờ trước khi lập bảng CPM mới.

**b) Cận dưới theo năng lực thực tế (rào cản vật lý của bài toán effort–capacity):**

- Tổng nỗ lực Baseline PERT: $\sum E = 400.00\text{ h}$ (`02_bang_uoc_luong_pert_wbs.md`, Mục 3.2).
- Theo Bảng 4.2 tệp `01` (mức khai báo `3.0–3.5 h/tuần/người`, `Focus Factor = 0.75`), năng lực hiệu dụng của nhóm là `2.25 + 2.625 + 2.40 + 2.475 + 2.25 = 12.00 h/tuần`.
- Dù bỏ qua mọi phụ thuộc PDM và cho phép song song hoàn toàn, thời gian tối thiểu vẫn là $400.00 / 12.00 = 33.33\text{ tuần} \approx \mathbf{233.3\text{ ngày}} > 84\text{ ngày}$ (`D_CP = 256 ngày` hiện tại chỉ cộng thêm `22.7 ngày` hao phí do phụ thuộc và làm tròn `ceil`). Do đó **Fast-tracking/Crashing không thể đưa dự án về `84 ngày` nếu giữ nguyên quỹ giờ 4.2 và phạm vi `400.00 h`**.
- Để hoàn thành `400.00 h` trong `84 ngày` (`12 tuần`), nhóm cần năng lực hiệu dụng tối thiểu $400.00 / 12 = \mathbf{33.33\text{ h/tuần}}$ (`6.67 h/tuần/người`), tương đương **`≈ 8.89 h/tuần/người` giờ rảnh** ở `Focus Factor = 0.75` — gấp **`≈ 2.78 lần`** mức `2.40 h/tuần/người` hiện tại. Cách duy nhất còn lại là cắt giảm phạm vi xuống `≤ 12.00 × 12 = 144.00 h` (bớt `256.00 h` ≈ `64%` khối lượng), không khả thi vì `F1`–`F9` đã khóa Scope Baseline.

**c) Lệch số liệu gốc cần `BA` + `PM` chốt trước khi tính lại CPM:**

| Hạng mục | Bảng 4.2 tệp `01` Task 03 | Bảng 4.3 tệp `01` Task 03 | Hệ quả cho Task 04 |
| :--- | :--- | :--- | :--- |
| Giờ rảnh/tuần/người | `3.0–3.5 h/tuần` (TB `3.2 h/tuần`) | Không nêu; suy ra `≈ 11.11 h/tuần` nếu `100 h/người` ÷ `12 tuần` ÷ `0.75` | Duration hiện dùng `2.25–2.63 h/tuần` hiệu dụng (theo 4.2) |
| Quỹ 12 tuần/người | `24.75–27.75 h` (tính theo công thức 4.1; tổng nhóm `130.95 h`) | Ghi `100.00 h/người` (`500.00 h` nhóm) | `D_CP = 256 ngày`; nếu dùng `8.33 h/tuần/người` hiệu dụng thì mọi `D` phải tính lại |
| Tổng các ô theo giai đoạn | Không áp dụng | `20 + 20 + 40 + 20 + 20 = 120.00 h/người` (`600.00 h` nhóm), **không khớp** dòng tổng `100.00 h`/`500.00 h` | Bảng 4.3 chưa tự nhất quán về số học |

- **Hướng A — Giữ quỹ khai báo thực tế `130.95 h` (Bảng 4.2):** giữ nguyên CPM hiện tại (`D_CP = 256 ngày`, `Z = -16.62`) và kết luận trung thực rằng mốc `84 ngày` **chưa khả thi**; `PM` cần đưa ra quyết định/xin ý kiến GVHD về nới hạn, giảm phạm vi hoặc tăng thời gian làm việc. Không được đánh dấu `S16`–`S20`.
- **Hướng B — Giữ quỹ kế hoạch `100.00 h/người` (`8.33 h/tuần/người` hiệu dụng, `41.67 h/tuần` nhóm):** phải sửa Bảng 4.2 và 4.3 cho khớp `100.00 h/người` (ví dụ phân bổ theo tuần), rồi **tính lại toàn bộ 28 Duration, CPM, `σ_D`, `Z` và bảng tải nguồn lực**. Cận dưới effort khi đó là $400.00 / 41.67 = 9.6\text{ tuần} \approx 67.2\text{ ngày}$, chỉ còn `≈ 16.8 ngày` cho phụ thuộc, tuần thi và làm tròn — **chưa đủ cơ sở kết luận đạt `84 ngày`** nếu chưa chạy lại CPM đầy đủ.
- **Khuyến nghị của `DEV1`:** chọn **Hướng A** cho báo cáo trung thực (số liệu khai báo của thành viên), đồng thời trình bày **Hướng B** như kịch bản what-if nếu nhóm xác nhận tăng thời gian làm việc; chỉ cập nhật Schedule Baseline sau khi có phép tính CPM mới và phê duyệt của `PM`/nhóm.

**d) Lỗi kỹ thuật đã sửa trong đợt rà soát:**

- `04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1): sửa $\sigma$ của PERT từ `9.72 h` thành **`9.71 h`** cho khớp `02_bang_uoc_luong_pert_wbs.md` Mục 3.2 ($\sqrt{94.2944} = 9.7105$).
- `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.3): bổ sung ghi chú rà soát nêu rõ quỹ `130.95 h` theo Bảng 4.2 vs quỹ kế hoạch `100.00 h/người`/`500.00 h` ở Bảng 4.3 và lỗi cộng `120.00 h/người`; chưa tự sửa số vì cần `BA` + `PM` chốt hướng A/B.
- **Còn chờ dữ liệu cá nhân:** `DEV1` chưa cung cấp thông số laptop thực tế và xác nhận lại điểm Skill Matrix nên `C11`, `C12` (Task 03) vẫn để `[ ]`; không tự suy đoán cấu hình/điểm số.

---

## 6. Nhật ký phiên bản và xác nhận rà soát

| Phiên bản | Ngày | Người thực hiện | Nội dung | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 21/12/2026 | Nguyễn Đăng Quyền (`DEV1` – MSV `2451160818`) | Hoàn thiện tính toán CPM 28 gói WBS (`ES`, `EF`, `LS`, `LF`, `TF`, `FF`), sơ đồ mạng PDM Mermaid `flowchart LR` tô nổi bật 2 đường găng song song (`1.4.2`/`1.4.3`), bảng nhánh cận găng và tính toán PERT–CPM (`σ_CP = 10.35 ngày`, `Z = -16.62`). | **Đã hoàn thiện bản thảo** – *Sẵn sàng chuyển sang Bước 6 & 7 tại tệp `03`* |
| `v1.1` | 30/12/2026 | Nguyễn Đăng Quyền (`DEV1` – MSV `2451160818`, `@dquyen14`) | Bổ sung Mục `5.1` rà soát tính lại CPM sau nén theo `[FINAL-03]` (`Refs #34`): chứng minh mức rút tối đa `26 ngày` và cận dưới năng lực `233.3 ngày` không thể đạt hạn `84 ngày` nếu giữ quỹ giờ Bảng 4.2; nêu lệch số liệu Bảng 4.2/4.3 và 02 hướng xử lý; sửa lỗi $\sigma = 9.71\text{ h}$. | **Đã rà soát** – *Chờ `BA` + `PM` chốt hướng A/B và dữ liệu xác nhận của `DEV1`* |
