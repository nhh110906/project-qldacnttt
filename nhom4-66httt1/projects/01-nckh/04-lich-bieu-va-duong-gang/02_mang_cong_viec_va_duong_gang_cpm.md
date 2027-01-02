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
1. Quy ước và công thức
2. Bảng CPM thuần và lịch san nguồn lực
3. Sơ đồ mạng và đường găng
4. PERT – CPM
5. Đầu vào cho Bước 6, 7
6. Nhật ký phiên bản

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


## 2. Bảng tính CPM và lịch san nguồn lực

Hai bảng trả lời hai câu hỏi khác nhau: **CPM thuần** chỉ xét quan hệ PDM (dùng để tính float và đường găng); **lịch san nguồn lực** xét thêm quỹ giờ, tuần thi và nghỉ Tết (là Schedule Baseline).

### 2.1. CPM thuần cho 28 gói WBS (ngày 0 = `2026-12-07`)

| Mã WBS | Tiền nhiệm | D | ES | EF | LS | LF | TF | FF | Găng |
| :-: | :--- | --: | --: | --: | --: | --: | --: | --: | :-: |
| `1.1.1` | — | 3 | 0 | 3 | 0 | 3 | 0 | 0 | **Có** |
| `1.1.2` | `1.1.1` SS+1d | 5 | 1 | 6 | 1 | 6 | 0 | 0 | **Có** |
| `1.1.3` | `1.1.2` SS+2d | 8 | 3 | 11 | 3 | 11 | 0 | 0 | **Có** |
| `1.1.4` | `1.1.3` SS+2d | 8 | 5 | 13 | 5 | 13 | 0 | 0 | **Có** |
| `1.1.5` | `1.1.3` SS+2d, `1.1.4` SS+2d | 4 | 7 | 11 | 7 | 11 | 0 | 0 | **Có** |
| `1.1.6` | `1.1.2` FS, `1.1.3` FS, `1.1.4` SS+4d, `1.1.5` FS | 3 | 11 | 14 | 11 | 14 | 0 | 0 | **Có** |
| `1.2.1` | `1.1.3` FS, `1.1.6` FS-2d | 4 | 12 | 16 | 12 | 16 | 0 | 0 | **Có** |
| `1.2.2` | `1.2.1` SS+2d | 7 | 14 | 21 | 14 | 21 | 0 | 0 | **Có** |
| `1.2.3` | `1.2.1` SS+1d | 3 | 13 | 16 | 15 | 18 | 2 | 0 | Không |
| `1.2.4` | `1.2.2` SS+4d, `1.2.3` FS | 5 | 18 | 23 | 18 | 23 | 0 | 0 | **Có** |
| `1.2.5` | `1.2.2` FS-2d, `1.2.4` SS+2d | 5 | 20 | 25 | 20 | 25 | 0 | 0 | **Có** |
| `1.2.6` | `1.2.2` FS-2d | 4 | 19 | 23 | 26 | 30 | 7 | 7 | Không |
| `1.3.1` | `1.2.1` FS, `1.2.3` FS | 3 | 16 | 19 | 25 | 28 | 9 | 2 | Không |
| `1.3.2` | `1.2.3` FS, `1.2.5` FS-2d | 3 | 23 | 26 | 23 | 26 | 0 | 0 | **Có** |
| `1.3.3` | `1.2.4` SS+3d, `1.3.1` FS, `1.3.2` FS | 8 | 26 | 34 | 28 | 36 | 2 | 2 | Không |
| `1.3.4` | `1.2.3` FS, `1.2.4` SS+3d, `1.3.2` FS | 10 | 26 | 36 | 28 | 38 | 2 | 2 | Không |
| `1.3.5` | `1.2.2` FS, `1.2.4` FS, `1.2.5` FS, `1.3.2` FS | 10 | 26 | 36 | 26 | 36 | 0 | 0 | **Có** |
| `1.3.6` | `1.2.6` FS, `1.3.5` SS+4d | 8 | 30 | 38 | 30 | 38 | 0 | 0 | **Có** |
| `1.3.7` | `1.3.3` SS+8d, `1.3.4` SS+8d, `1.3.5` SS+8d, `1.3.6` SS+6d, `1.3.3` FF, `1.3.4` FF, `1.3.5` FF, `1.3.6` FF | 5 | 36 | 41 | 36 | 41 | 0 | 0 | **Có** |
| `1.4.1` | `1.2.2` FS, `1.3.1` FS | 7 | 21 | 28 | 32 | 39 | 11 | 11 | Không |
| `1.4.2` | `1.3.7` SS+3d, `1.4.1` FS, `1.3.7` FF | 6 | 39 | 45 | 39 | 45 | 0 | 0 | **Có** |
| `1.4.3` | `1.3.1` FS, `1.3.7` SS+3d, `1.4.1` FS, `1.3.7` FF | 6 | 39 | 45 | 39 | 45 | 0 | 0 | **Có** |
| `1.4.4` | `1.4.2` SS+3d, `1.4.3` SS+3d, `1.4.2` FF, `1.4.3` FF | 4 | 42 | 46 | 42 | 46 | 0 | 0 | **Có** |
| `1.4.5` | `1.4.4` FS-2d | 3 | 44 | 47 | 44 | 47 | 0 | 0 | **Có** |
| `1.5.1` | `1.3.7` FS, `1.4.5` SS+1d | 7 | 45 | 52 | 45 | 52 | 0 | 0 | **Có** |
| `1.5.2` | `1.4.4` FS, `1.4.5` FS-1d, `1.5.1` SS+2d | 3 | 47 | 50 | 50 | 53 | 3 | 3 | Không |
| `1.5.3` | `1.5.1` FS-2d, `1.5.2` FF | 3 | 50 | 53 | 50 | 53 | 0 | 0 | **Có** |
| `1.5.4` | `1.5.2` FS, `1.5.3` FS | 1 | 53 | 54 | 53 | 54 | 0 | 0 | **Có** |

Thời lượng CPM thuần: **`54 ngày`**.

### 2.2. Lịch san nguồn lực (Schedule Baseline)

| Mã WBS | Start | Finish | Số ngày lịch |
| :-: | :-: | :-: | --: |
| `1.1.1` | `2026-12-07` | `2026-12-20` | 14 |
| `1.1.2` | `2026-12-08` | `2026-12-16` | 9 |
| `1.1.3` | `2026-12-10` | `2026-12-17` | 8 |
| `1.1.4` | `2026-12-12` | `2026-12-19` | 8 |
| `1.1.5` | `2026-12-14` | `2026-12-17` | 4 |
| `1.1.6` | `2026-12-18` | `2026-12-20` | 3 |
| `1.2.1` | `2026-12-20` | `2026-12-30` | 11 |
| `1.2.2` | `2026-12-22` | `2026-12-28` | 7 |
| `1.2.3` | `2026-12-21` | `2026-12-23` | 3 |
| `1.2.4` | `2026-12-26` | `2026-12-30` | 5 |
| `1.2.5` | `2026-12-28` | `2027-01-01` | 5 |
| `1.2.6` | `2026-12-29` | `2027-01-08` | 11 |
| `1.3.1` | `2026-12-31` | `2027-01-02` | 3 |
| `1.3.2` | `2027-01-01` | `2027-01-05` | 5 |
| `1.3.3` | `2027-01-06` | `2027-02-09` | 35 |
| `1.3.4` | `2027-01-06` | `2027-01-23` | 18 |
| `1.3.5` | `2027-01-06` | `2027-02-10` | 36 |
| `1.3.6` | `2027-01-10` | `2027-01-24` | 15 |
| `1.3.7` | `2027-01-16` | `2027-02-10` | 26 |
| `1.4.1` | `2027-01-03` | `2027-01-09` | 7 |
| `1.4.2` | `2027-01-20` | `2027-02-10` | 22 |
| `1.4.3` | `2027-01-19` | `2027-02-10` | 23 |
| `1.4.4` | `2027-01-23` | `2027-02-10` | 19 |
| `1.4.5` | `2027-02-10` | `2027-02-12` | 3 |
| `1.5.1` | `2027-02-11` | `2027-02-17` | 7 |
| `1.5.2` | `2027-02-13` | `2027-02-20` | 8 |
| `1.5.3` | `2027-02-17` | `2027-02-20` | 4 |
| `1.5.4` | `2027-02-21` | `2027-02-21` | 1 |

Kết thúc **`2027-02-21`** (`77 ngày`), buffer **`7 ngày`** đến hạn `2027-02-28`. Lịch dài hơn CPM thuần vì một người phải chia giờ cho nhiều gói song song, tuần 6 chỉ có `5.25 h` và tuần 9 nghỉ Tết.

### 2.3. Kiểm tra MAX / MIN tại các nút trọng yếu

- **`1.1.6`:** `ES = MAX(6, 11, 9, 11) = 11`.
- **`1.2.4`:** `ES = MAX(18, 16) = 18`.
- **`1.2.5`:** `ES = MAX(19, 20) = 20`.
- **`1.3.7`:** `ES = MAX(34, 34, 34, 36, 29, 31, 31, 33) = 36`.
- **`1.5.3`:** `ES = MAX(50, 47) = 50`.
- **`1.2.3`:** `LF = MIN(18, 25, 23, 28) = 18`.
- **`1.5.2`:** `LF = MIN(53, 53) = 53`.

## 3. Sơ đồ mạng và đường găng

```mermaid
flowchart LR
    W111["1.1.1<br/>D=3, TF=0"]:::crit
    W112["1.1.2<br/>D=5, TF=0"]:::crit
    W113["1.1.3<br/>D=8, TF=0"]:::crit
    W114["1.1.4<br/>D=8, TF=0"]:::crit
    W115["1.1.5<br/>D=4, TF=0"]:::crit
    W116["1.1.6<br/>D=3, TF=0"]:::crit
    W121["1.2.1<br/>D=4, TF=0"]:::crit
    W122["1.2.2<br/>D=7, TF=0"]:::crit
    W123["1.2.3<br/>D=3, TF=2"]
    W124["1.2.4<br/>D=5, TF=0"]:::crit
    W125["1.2.5<br/>D=5, TF=0"]:::crit
    W126["1.2.6<br/>D=4, TF=7"]
    W131["1.3.1<br/>D=3, TF=9"]
    W132["1.3.2<br/>D=3, TF=0"]:::crit
    W133["1.3.3<br/>D=8, TF=2"]
    W134["1.3.4<br/>D=10, TF=2"]
    W135["1.3.5<br/>D=10, TF=0"]:::crit
    W136["1.3.6<br/>D=8, TF=0"]:::crit
    W137["1.3.7<br/>D=5, TF=0"]:::crit
    W141["1.4.1<br/>D=7, TF=11"]
    W142["1.4.2<br/>D=6, TF=0"]:::crit
    W143["1.4.3<br/>D=6, TF=0"]:::crit
    W144["1.4.4<br/>D=4, TF=0"]:::crit
    W145["1.4.5<br/>D=3, TF=0"]:::crit
    W151["1.5.1<br/>D=7, TF=0"]:::crit
    W152["1.5.2<br/>D=3, TF=3"]
    W153["1.5.3<br/>D=3, TF=0"]:::crit
    W154["1.5.4<br/>D=1, TF=0"]:::crit
    W111 -->|SS+1d| W112
    W112 -->|SS+2d| W113
    W113 -->|SS+2d| W114
    W113 -->|SS+2d| W115
    W114 -->|SS+2d| W115
    W112 -->|FS| W116
    W113 -->|FS| W116
    W114 -->|SS+4d| W116
    W115 -->|FS| W116
    W113 -->|FS| W121
    W116 -->|FS-2d| W121
    W121 -->|SS+2d| W122
    W121 -->|SS+1d| W123
    W122 -->|SS+4d| W124
    W123 -->|FS| W124
    W122 -->|FS-2d| W125
    W124 -->|SS+2d| W125
    W122 -->|FS-2d| W126
    W121 -->|FS| W131
    W123 -->|FS| W131
    W123 -->|FS| W132
    W125 -->|FS-2d| W132
    W124 -->|SS+3d| W133
    W131 -->|FS| W133
    W132 -->|FS| W133
    W123 -->|FS| W134
    W124 -->|SS+3d| W134
    W132 -->|FS| W134
    W122 -->|FS| W135
    W124 -->|FS| W135
    W125 -->|FS| W135
    W132 -->|FS| W135
    W126 -->|FS| W136
    W135 -->|SS+4d| W136
    W133 -->|SS+8d| W137
    W134 -->|SS+8d| W137
    W135 -->|SS+8d| W137
    W136 -->|SS+6d| W137
    W133 -->|FF| W137
    W134 -->|FF| W137
    W135 -->|FF| W137
    W136 -->|FF| W137
    W122 -->|FS| W141
    W131 -->|FS| W141
    W137 -->|SS+3d| W142
    W141 -->|FS| W142
    W137 -->|FF| W142
    W131 -->|FS| W143
    W137 -->|SS+3d| W143
    W141 -->|FS| W143
    W137 -->|FF| W143
    W142 -->|SS+3d| W144
    W143 -->|SS+3d| W144
    W142 -->|FF| W144
    W143 -->|FF| W144
    W144 -->|FS-2d| W145
    W137 -->|FS| W151
    W145 -->|SS+1d| W151
    W144 -->|FS| W152
    W145 -->|FS-1d| W152
    W151 -->|SS+2d| W152
    W151 -->|FS-2d| W153
    W152 -->|FF| W153
    W152 -->|FS| W154
    W153 -->|FS| W154
    classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B;
```

**Đường găng chính (CPM thuần):** `1.1.1 → 1.1.2 → 1.1.3 → 1.1.6 → 1.2.1 → 1.2.2 → 1.2.4 → 1.2.5 → 1.3.2 → 1.3.5 → 1.3.6 → 1.3.7 → 1.4.2 → 1.4.4 → 1.4.5 → 1.5.1 → 1.5.3 → 1.5.4`.

Các gói có `TF = 0`: `1.1.1`, `1.1.2`, `1.1.3`, `1.1.4`, `1.1.5`, `1.1.6`, `1.2.1`, `1.2.2`, `1.2.4`, `1.2.5`, `1.3.2`, `1.3.5`, `1.3.6`, `1.3.7`, `1.4.2`, `1.4.3`, `1.4.4`, `1.4.5`, `1.5.1`, `1.5.3`, `1.5.4`.

**Cận găng:**

| Gói | TF (ngày) |
| :-: | --: |
| `1.2.3` | 2 |
| `1.3.3` | 2 |
| `1.3.4` | 2 |
| `1.5.2` | 3 |
| `1.2.6` | 7 |
| `1.3.1` | 9 |
| `1.4.1` | 11 |

## 4. PERT – CPM

| Mã WBS | σ_E (h) | σ_D = σ_E/12×7 (ngày) | σ_D² |
| :-: | --: | --: | --: |
| `1.1.1` | 1.48 | 0.863 | 0.745 |
| `1.1.2` | 1.48 | 0.863 | 0.745 |
| `1.1.3` | 1.78 | 1.038 | 1.078 |
| `1.1.6` | 1.48 | 0.863 | 0.745 |
| `1.2.1` | 1.19 | 0.694 | 0.482 |
| `1.2.2` | 2.08 | 1.213 | 1.472 |
| `1.2.4` | 1.48 | 0.863 | 0.745 |
| `1.2.5` | 1.19 | 0.694 | 0.482 |
| `1.3.2` | 1.48 | 0.863 | 0.745 |
| `1.3.5` | 2.97 | 1.733 | 3.002 |
| `1.3.6` | 2.37 | 1.383 | 1.911 |
| `1.3.7` | 2.37 | 1.383 | 1.911 |
| `1.4.2` | 1.78 | 1.038 | 1.078 |
| `1.4.4` | 2.08 | 1.213 | 1.472 |
| `1.4.5` | 1.48 | 0.863 | 0.745 |
| `1.5.1` | 1.78 | 1.038 | 1.078 |
| `1.5.3` | 0.89 | 0.519 | 0.270 |
| `1.5.4` | 1.14 | 0.665 | 0.442 |
| **Tổng** | | | **19.150** |

`σ_CP = 4.38 ngày`. Với CPM thuần: `Z = (84 − 54) / 4.38 = 6.86`.

Giá trị Z này **không xét giới hạn nguồn lực và nghỉ Tết** nên không dùng làm xác suất đúng hạn. Mức an toàn thực tế của baseline là buffer `7 ngày`.

## 5. Đầu vào cho Bước 6 và 7

- **Kịch bản trễ 7 ngày:** nếu ngày kết thúc dịch 7 ngày thì dự án hoàn thành `2027-02-28`, vẫn đúng hạn nhưng hết buffer.
- **Fast-tracking:** các quan hệ gối đầu đã thể hiện ở Mục 2.1, kèm quan hệ `FF` để gói sau không kết thúc trước gói trước.
- **Crashing:** chỉ áp dụng khi buffer không đủ; ưu tiên gói trên đường găng và không thêm phạm vi.

### 5.1. Rà soát kỹ thuật của DEV1 (`[FINAL-03]`, `30/12/2026`) và cách xử lý

Nguyễn Đăng Quyền (`DEV1`) phát hiện quỹ giờ khai báo thực tế (`3.0–3.5 h/tuần/người`, tổng `130.95 h`) không khớp quỹ kế hoạch `500.00 h`; với quỹ khai báo thì không thể hoàn thành `400.00 h` trong `84 ngày`. DEV1 đề xuất hai hướng: (A) giữ số khai báo và kết luận chưa khả thi; (B) nâng quỹ giờ kế hoạch rồi tính lại.

**Nhóm áp dụng quỹ giờ đã xác nhận:** `16 h` rảnh/tuần (`12 h` khả dụng). Kết quả tính lại ở Mục 2–4 được khóa làm baseline Schedule/Resource.

---

## 6. Nhật ký phiên bản và xác nhận rà soát

| Phiên bản | Ngày | Người thực hiện | Nội dung | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 21/12/2026 | Nguyễn Đăng Quyền (`DEV1` – MSV `2451160818`) | Hoàn thiện cấu trúc CPM/PDM 28 gói và cơ sở tính TF/FF. | **Lịch sử cơ sở** |
| `v1.1` | 30/12/2026 | Nguyễn Đăng Quyền (`DEV1` – MSV `2451160818`, `@dquyen14`) | Bổ sung Mục `5.1` rà soát tính lại CPM sau nén theo `[FINAL-03]` (`Refs #34`): chứng minh mức rút tối đa `26 ngày` và cận dưới năng lực `233.3 ngày` không thể đạt hạn `84 ngày` nếu giữ quỹ giờ Bảng 4.2; nêu lệch số liệu Bảng 4.2/4.3 và 02 hướng xử lý; sửa lỗi $\sigma = 9.71\text{ h}$. | **Đã rà soát** – *Chờ `BA` + `PM` chốt hướng A/B và dữ liệu xác nhận của `DEV1`* |
| `v1.3` | 31/12/2026 | Nhóm `nhom4-66httt1` | **Baseline Tết:** kết thúc `21/02/2027`, buffer `7 ngày`, 12 h/tuần, W6/W12 `5.25 h`, W9 `0 h`; thêm quan hệ FF. | **Ma trận tải đạt 0 ô quá tải** |
| `v1.4` | 02/01/2027 | Nguyễn Duy Kiên (`DEV2` – MSV `2451160799`) | Sửa cột `σ_E (h)` ở Mục 4 (trước đó lấy nhầm cột `P/O` từ `03/02`): cập nhật `Σσ_D² = 19.150`, `σ_CP = 4.38 ngày`, `Z = 6.86`. | **Đã kiểm chứng số học** |