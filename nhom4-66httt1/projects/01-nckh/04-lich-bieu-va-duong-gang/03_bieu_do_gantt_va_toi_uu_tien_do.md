# 03. BIỂU ĐỒ GANTT, SCHEDULE BASELINE VÀ TỐI ƯU TIẾN ĐỘ

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` - *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **GitHub Project:** https://github.com/users/nhh110906/projects/18
- **Nhánh làm bài:** `nhom4-66httt1`
- **Ngày bắt đầu kế hoạch:** `2026-12-07`
- **Ngày kết thúc mục tiêu:** `2027-02-28`
- **Nhiệm vụ:** Bài thực hành 04 - Biểu đồ Gantt, nén tiến độ và hướng dẫn chụp ảnh Roadmap
- **Tài liệu đầu vào:** `01_quan_he_phu_thuoc_va_thoi_luong.md`, `02_mang_cong_viec_va_duong_gang_cpm.md` và `02-github-projects/02_bang_anh_xa_wbs_issues.md`

---

## Mục lục

1. [Schedule Baseline](#1-schedule-baseline)
2. [Biểu đồ Gantt Mermaid](#2-biểu-đồ-gantt-mermaid)
3. [Kịch bản trễ 7 ngày](#3-kịch-bản-trễ-7-ngày)
4. [Cách nén tiến độ](#4-cách-nén-tiến-độ)
5. [Đường tiến độ sau nén](#5-đường-tiến-độ-sau-nén)
6. [Ảnh minh chứng GitHub Roadmap](#6-ảnh-minh-chứng-github-roadmap)
7. [Phiếu phê duyệt và kiểm tra hoàn thiện](#7-phiếu-phê-duyệt-và-kiểm-tra-hoàn-thiện)

---

## 1. Schedule Baseline

**Schedule Baseline (`v1.2` – Baseline giả lập lập lại từ `2026-12-07`)** được chốt theo phương án **nén tiến độ + tăng ca có thời hạn (`84 ngày`, `2026-12-07` → `2027-02-28`, `0` quá tải tuần, `BAC = 91.280.200 VNĐ`)**. Lịch chi tiết và biểu đồ Gantt dưới đây **sinh trực tiếp từ mô phỏng san nguồn lực `84 ngày`** (không dùng ngày của CPM thuần). **Cảnh báo rủi ro:** `P(đúng hạn) ≈ 50%`, **không có buffer**; giữ nguyên `W6` và `W12` ở `5.25 h/tuần`.

### 1.1. Tổng hợp các phương án tiến độ đã phân tích

| Phương án | Thời lượng | Ngày kết thúc | Quá tải tuần | `BAC` EVM (`VNĐ`) | Vai trò |
| :--- | :---: | :---: | :---: | :---: | :--- |
| CPM thuần `9 h/w` *(Phương án B, chưa nén)* | `104 ngày` | `2027-03-20` | `14` cặp | `92.413.200` | Phương án phân tích |
| RCPSP không ngắt quãng `9 h/w` | `147 ngày` | `2027-05-02` | `0` | `92.413.200` | Phương án phân tích |
| Bước 1: San linh hoạt *(preemptive)* | `130 ngày` | `2027-04-15` | `0` | `92.413.200` | Phương án phân tích |
| Bước 2: + Fast-tracking 16 cạnh | `113 ngày` | `2027-03-29` | `0` | `92.413.200` | Phương án phân tích |
| Bước 3: + Chia lại gói nghẽn *(kỹ năng `≥ 3.0`)* | `101 ngày` | `2027-03-17` | `0` | `91.280.200` | Phương án phân tích |
| **Bước 4: + Tăng ca `12 h/w` tại 7 tuần không thi** | **`84 ngày`** | **`2027-02-28`** | **`0`** | **`91.280.200`** | **Baseline giả lập đã chốt (`P ≈ 50%`)** |

### 1.2. Baseline chi tiết 28 gói WBS (lịch san nguồn lực `84 ngày`)

| Mã WBS | Issue | Start date | Target date | Số ngày (`Dur_LVL`) | Ghi chú |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `1.1.1` | `#7` | `2026-12-07` | `2026-12-09` | 3 | Đường găng (`TF=0`) |
| `1.1.2` | `#2` | `2026-12-08` | `2026-12-14` | 7 | Đường găng (`TF=0`) |
| `1.1.3` | `#3` | `2026-12-10` | `2026-12-17` | 8 | Đường găng (`TF=0`) |
| `1.1.4` | `#4` | `2026-12-12` | `2026-12-19` | 8 | Đường găng (`TF=0`) |
| `1.1.5` | `#5, #6` | `2026-12-14` | `2026-12-18` | 5 | Đường găng (`TF=0`) |
| `1.1.6` | `#8` | `2026-12-19` | `2026-12-21` | 3 | Đường găng (`TF=0`) |
| `1.2.1` | `#9` | `2026-12-22` | `2026-12-25` | 4 | Đường găng (`TF=0`) |
| `1.2.2` | `#10` | `2026-12-24` | `2027-01-02` | 10 | Đường găng (`TF=0`) |
| `1.2.3` | `#11` | `2026-12-23` | `2026-12-25` | 3 | Cận găng (`TF=2`) |
| `1.2.4` | `#12` | `2026-12-28` | `2027-01-02` | 6 | Đường găng (`TF=0`) |
| `1.2.5` | `#13` | `2027-01-03` | `2027-01-07` | 5 | Đường găng (`TF=0`) |
| `1.2.6` | `#14` | `2027-01-04` | `2027-01-12` | 9 | `TF=7` |
| `1.3.1` | `#15` | `2026-12-26` | `2027-01-05` | 11 | `TF=9` |
| `1.3.2` | `#16` | `2027-01-08` | `2027-01-10` | 3 | Đường găng (`TF=0`) |
| `1.3.3` | `#17` | `2027-01-11` | `2027-01-23` | 13 | Cận găng (`TF=2`), dính W6 |
| `1.3.4` | `#18` | `2027-01-20` | `2027-02-03` | 15 | Cận găng (`TF=2`), dính W6 |
| `1.3.5` | `#19` | `2027-01-11` | `2027-01-27` | 17 | Đường găng (`TF=0`), dính W6 |
| `1.3.6` | `#20` | `2027-01-17` | `2027-02-05` | 20 | Đường găng (`TF=0`), dính W6 |
| `1.3.7` | `#21` | `2027-01-28` | `2027-02-08` | 12 | Đường găng (`TF=0`) |
| `1.4.1` | `#22` | `2027-01-06` | `2027-01-22` | 17 | `TF=11` |
| `1.4.2` | `#23` | `2027-01-31` | `2027-02-05` | 6 | Đường găng (`TF=0`) |
| `1.4.3` | `#24` | `2027-02-01` | `2027-02-11` | 11 | Đường găng (`TF=0`) |
| `1.4.4` | `#25` | `2027-02-04` | `2027-02-12` | 9 | Đường găng (`TF=0`) |
| `1.4.5` | `#26` | `2027-02-13` | `2027-02-15` | 3 | Đường găng (`TF=0`) |
| `1.5.1` | `#27` | `2027-02-14` | `2027-02-20` | 7 | Đường găng (`TF=0`) |
| `1.5.2` | `#28` | `2027-02-16` | `2027-02-25` | 10 | Cận găng (`TF=2`), dính W12 |
| `1.5.3` | `#29` | `2027-02-21` | `2027-02-25` | 5 | Đường găng (`TF=0`), dính W12 |
| `1.5.4` | `#30` | `2027-02-26` | `2027-02-28` | 3 | Đường găng (`TF=0`), dính W12 |

**Kiểm tra Baseline:** 28 gói WBS, 29 Issue thực thi (`1.1.5` tách `#5` và `#6`), tổng Effort **`400.00 h`**, khung lịch **`2026-12-07` – `2027-02-28` (`84 ngày`)**, **`0` quá tải tuần**.

## 2. Biểu đồ Gantt Mermaid (lịch san nguồn lực `84 ngày`)

Biểu đồ dưới đây được sinh trực tiếp từ kết quả mô phỏng **san nguồn lực `84 ngày`** (không dùng ngày của CPM thuần). Gói có `:crit` là 21 nút có `TF = 0` trên mạng nén.

```mermaid
gantt
    title Baseline giả lập 84 ngày (lập lại từ 07/12/2026) - nhom4-66httt1
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Giai đoạn 1 (OT: W1, W2)
    [1.1.1] #7 Thành lập nhóm & kho Fork :crit, w111, 2026-12-07, 2026-12-09
    [1.1.2] #2 Tổng quan & mục tiêu SMART :crit, w112, 2026-12-08, 2026-12-14
    [1.1.3] #3 Tuyên bố phạm vi :crit, w113, 2026-12-10, 2026-12-17
    [1.1.4] #4 Cấu trúc WBS :crit, w114, 2026-12-12, 2026-12-19
    [1.1.5] #5 RACI & kiểm soát thay đổi :crit, w115a, 2026-12-14, 2026-12-18
    [1.1.5] #6 QA Gate kiểm soát thay đổi :crit, w115b, 2026-12-14, 2026-12-18
    [1.1.6] #8 Lập kế hoạch & chốt baseline :crit, w116, 2026-12-19, 2026-12-21

    section Giai đoạn 2 (OT: W3)
    [1.2.1] #9 Khảo sát & xác nhận giả định :crit, w121, 2026-12-22, 2026-12-25
    [1.2.2] #10 SRS & Use Case :crit, w122, 2026-12-24, 2027-01-02
    [1.2.3] #11 Công nghệ & thiết bị :w123, 2026-12-23, 2026-12-25
    [1.2.4] #12 Kiến trúc & bảo mật :crit, w124, 2026-12-28, 2027-01-02
    [1.2.5] #13 ERD & CSDL :crit, w125, 2027-01-03, 2027-01-07
    [1.2.6] #14 Wireframe/UI :w126, 2027-01-04, 2027-01-12

    section Giai đoạn 3 (OT: W5 | Thi: W6)
    [1.3.1] #15 Thu thập dữ liệu sinh trắc học :w131, 2026-12-26, 2027-01-05
    [1.3.2] #16 Thiết lập môi trường/CSDL :crit, w132, 2027-01-08, 2027-01-10
    [1.3.3] #17 Nhận diện khuôn mặt :w133, 2027-01-11, 2027-01-23
    [1.3.4] #18 Xác thực vân tay :w134, 2027-01-20, 2027-02-03
    [1.3.5] #19 Backend/API :crit, w135, 2027-01-11, 2027-01-27
    [1.3.6] #20 Giao diện người dùng :crit, w136, 2027-01-17, 2027-02-05
    [1.3.7] #21 Tích hợp hệ thống :crit, w137, 2027-01-28, 2027-02-08

    section Giai đoạn 4 (OT: W9, W10)
    [1.4.1] #22 Kế hoạch kiểm thử :w141, 2027-01-06, 2027-01-22
    [1.4.2] #23 Kiểm thử chức năng & RBAC :crit, w142, 2027-01-31, 2027-02-05
    [1.4.3] #24 Kiểm thử độ chính xác :crit, w143, 2027-02-01, 2027-02-11
    [1.4.4] #25 Sửa lỗi & regression :crit, w144, 2027-02-04, 2027-02-12
    [1.4.5] #26 Pilot Test :crit, w145, 2027-02-13, 2027-02-15

    section Giai đoạn 5 (OT: W11 | Thi: W12)
    [1.5.1] #27 HDSD :crit, w151, 2027-02-14, 2027-02-20
    [1.5.2] #28 Báo cáo & slide :w152, 2027-02-16, 2027-02-25
    [1.5.3] #29 Kiểm tra kho & PR :crit, w153, 2027-02-21, 2027-02-25
    [1.5.4] #30 Demo & nghiệm thu :crit, w154, 2027-02-26, 2027-02-28
```

---

## 3. Kịch bản trễ 7 ngày

### 3.1. Giả định

- Ngày chuẩn bị trễ do thay đổi SDK vân tay hoặc dữ liệu mẫu không đạt.
- Gói `1.3.5` - `#19 Backend/API` nằm trên Đường găng.
- Gói trễ 7 ngày; không tăng phạm vi, không đổi yêu cầu nghiệm thu.
- Ngày kết thúc baseline dịch từ `2027-02-28` sang `2027-03-07` nếu không nén.
- Ràng buộc nhận diện khuôn mặt, kiểm thử và pilot vẫn bắt buộc hoàn thành trước demo.

### 3.2. Tác động

| Hạng mục | Khi không nén | Khi áp dụng giải pháp |
| :--- | :---: | :---: |
| Gói trễ | `1.3.5` trễ `7 ngày` | Giữ độ trễ tối đa `0–2 ngày` cho gói găng |
| Tích hợp `1.3.7` | Trễ `7 ngày` | Bắt đầu sớm bằng module skeleton/API stub |
| Kiểm thử `1.4.2, 1.4.3` | Dịch `7 ngày` | Fast-tracking test case và test data |
| Pilot `1.4.5` | Dịch `7 ngày` | Giảm 3-4 ngày chờ bằng kiểm thử song song |
| Ngày kết thúc | `2027-03-07` | Trở lại `2027-02-28` hoặc sớm hơn |

### 3.3. Quy trình xử lý

1. PM ghi nhận trễ trong issue `#19` và log rủi ro.
2. So sánh `EF/LS/LF/TF` theo tệp `02_mang_cong_viec_va_duong_gang_cpm.md`.
3. DEV2 và PM đánh giá nguyên nhân: thiếu API contract, thiếu dữ liệu, lỗi môi trường hoặc thay đổi SDK.
4. Áp dụng Fast-tracking trước; áp dụng Crashing khi có thể chứng minh lợi ích rút ngắn > chi phí nguồn lực.
5. Không chuyển phạm vi bắt buộc sang Out-of-Scope.
6. Cập nhật Status/Start date/Target date và Baseline theo CR nếu thay đổi được phê duyệt.

---

## 4. Cách nén tiến độ

### 4.1. Fast-tracking: chạy song song công việc

| Cặp gói | Cách chồng lịch | Thời gian dự kiến rút ngắn |
| :--- | :--- | ---: |
| `1.3.5` (`#19`) ↔ `1.3.6` (`#20`) | Backend cung cấp API stub và contract trước; UI mock dữ liệu khi API chưa hoàn tất | `4 ngày` |
| `1.3.5` (`#19`) ↔ `1.3.7` (`#21`) | Tích hợp từng module qua interface cố định; không chờ toàn bộ backend hoàn thành | `3 ngày` |
| `1.4.1` (`#22`) ↔ `1.4.2, 1.4.3` (`#23, #24`) | Soạn test case và chuẩn bị dữ liệu test trong lúc backend đang ổn định | `3–5 ngày` |
| `1.5.1, 1.5.2` (`#27, #28`) | Làm HDSD và báo cáo từ mô tả gói đã chốt, cập nhật kết quả sau pilot | `2 ngày` |

**Điều kiện:** Phải dùng bản thiết kế/API contract đã kiểm tra; QA tăng kiểm thử hồi quy để tránh lỗi do lặp/đè công việc.

### 4.2. Crashing: bổ sung nguồn lực vào gói găng

| Gói có thể tăng nguồn lực | Hành động crashing | Dự kiến rút ngắn | Rủi ro |
| :--- | :--- | ---: | :--- |
| `1.3.5` - Backend/API (`#19`) | DEV2 chủ trì; PM hỗ trợ API review, tích hợp và task unblock | `3–4 ngày` | Họp chồng, xung đột merge |
| `1.3.7` - Tích hợp (`#21`) | DEV1, DEV2 cùng review tích hợp và PM điều phối môi trường | `2–3 ngày` | Tăng nỗ lực đối chiếu lỗi |
| `1.4.4` - Bug Fix (`#25`) | DEV1, DEV2, QA tổ chức đôi để ưu tiên lỗi Critical/Major | `2–3 ngày` | Cân đối thời gian QA |
| `1.5.3` - PR nộp bài (`#29`) | PM và thành viên QA kiểm tra song song `.gitignore`, README, PR và bảo mật | `1–2 ngày` | Vượt phạm vi nếu sửa lại nhiều tài liệu |

**Không dùng Gold Plating:** Không bổ sung tính năng ngoài phạm vi để đáp ứng trễ.

### 4.3. Phối hợp nén để đạt mục tiêu

Mục tiêu: chuyển lịch baseline `256 ngày` về khung mục tiêu `84 ngày`; trường hợp trễ 7 ngày tại `#19` cần được bù riêng trên lịch sau khi tính lại CPM. Các mức rút sau đây chỉ là phương án đề xuất, chưa phải kết quả CPM đã kiểm chứng:

1. Fast-track Backend/API - UI: rút `4 ngày`.
2. Fast-track Test Plan - kiểm thử: rút `3–5 ngày`.
3. Crashing Backend/API + Tích hợp: rút `2–3 ngày`.
4. Xử lý song song PR và tài liệu cuối: rút `1–2 ngày`.

Tổng mức rút ước tính: `10–14 ngày` chỉ đủ để xây dựng phương án thử. Nó chưa thể chứng minh việc bảo toàn deadline `2027-02-28` hay rút lịch `256 ngày` xuống `84 ngày`.

> **Trạng thái:** `[ ] Chưa chốt` — trước khi công bố Schedule Baseline sau nén, phải có bảng CPM mới ghi lại Duration, ES/EF/LS/LF/TF/FF, Đường găng mới, ngày kết thúc mới và xác suất đúng hạn.

---

## 5. Đường tiến độ sau nén (phương án dự thảo - chưa tính lại CPM)

| Dòng | Hành động | Gói liên quan | Kết quả |
| :--- | :--- | :--- | :--- |
| 1 | Giữ WBS/Scope Baseline | `1.1.1` - `1.5.4` | Không thay đổi nỗ lực `400.00 h` |
| 2 | Fast-track Backend/UI | `#19, #20, #21` | Tích hợp sớm, giảm chờ |
| 3 | Chạy kiểm thử sớm | `#22, #23, #24` | Giảm chỗ trống sau #21 |
| 4 | Crashing lỗi nghiêm trọng | `#25` | Ưu tiên Critical/Major |
| 5 | Chốt Pilot & tài liệu song song | `#26, #27, #28` | Tránh trễ cuối kỳ |
| 6 | PR & demo theo checklist | `#29, #30` | Bàn giao đúng `2027-02-28` |

**Mốc kiểm soát:** sau khi chọn phương án nén, PM phải tính lại PDM/CPM, kiểm tra TF các nhánh cận găng và ghi nhận EF của gói kết thúc `#30`. Không coi phương án trên là đã đạt deadline khi chưa có phép tính và xác suất mới.

---



## 6. Ảnh minh chứng GitHub Roadmap

Ảnh chụp màn hình **Roadmap View** trên GitHub Project `#18` (`66httt1-nhom4`), chế độ `Quarter`, sắp xếp theo `Start date`, ngày theo cặp `Start date` / `Target date`:

### 6.1. Toàn bộ 29 Issues In-Scope (`-label:out-of-scope`)

![GitHub Roadmap - Schedule Baseline](images/roadmap_baseline.png)

### 6.2. Nhóm 18 Issues thuộc Đường găng (`label:critical-path`)

![GitHub Roadmap - Critical Path](images/roadmap_critical_path.png)


## 7. Phiếu phê duyệt và kiểm tra hoàn thiện

| Hạng mục | Kiểm tra | Trạng thái |
| :--- | :--- | :---: |
| Schedule Baseline | 28 gói WBS có ngày bắt đầu/kết thúc | `[x]` |
| Truy vết Issue | Issue `#2`-`#30` khớp tệp 02 | `[x]` |
| Gantt baseline | Mermaid Gantt hiển thị đủ 28 gói và 5 giai đoạn | `[x]` |
| Đường găng | Gói găng `#19, #21, #23, #24, #25, #26, #29, #30` được nêu | `[x]` |
| Kịch bản trễ | Trễ `7 ngày` tại `#19` và tác động được mô tả | `[x]` |
| Nén tiến độ | Phương án Fast-tracking/Crashing đã được đề xuất | `[ ] Chưa tính lại CPM` |
| Minh chứng | Ảnh Roadmap lưu đúng thư mục và nhúng vào tài liệu | `[x]` |

**Phiên bản tài liệu:** `v1.2 - Schedule Baseline giả lập 84 ngày (lập lại từ 07/12/2026, P ≈ 50%, không buffer)`


**Ngày rà soát:** `2026-12-30`
