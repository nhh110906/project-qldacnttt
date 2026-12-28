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

**Schedule Baseline** là phiên bản tiến độ đã được chốt để theo dõi: chỉ thay đổi qua Change Request hoặc quyết định phê duyệt tiến độ. Ngày `Start date`/`Target date` dưới đây lấy từ bảng ánh xạ WBS - Issue; tên Issue phải khớp GitHub Project `#18`.

### 1.1. Baseline theo 5 giai đoạn

| Giai đoạn | Milestone | Khoảng thời gian | Issue/WBS | Kết quả bàn giao |
| :--- | :--- | :--- | :--- | :--- |
| Giai đoạn 1 | `1.1 Khởi tạo & Xác định phạm vi` | `2026-12-07` - `2026-12-20` | `#7, #2, #3, #4, #5, #6, #8` | Scope Baseline, WBS, RACI và kế hoạch tiến độ |
| Giai đoạn 2 | `1.2 Khảo sát, Phân tích & Thiết kế` | `2026-12-21` - `2027-01-03` | `#9, #10, #11, #12, #13, #14` | SRS, công nghệ, kiến trúc, ERD và wireframe |
| Giai đoạn 3 | `1.3 Dữ liệu mẫu, Xây dựng & Tích hợp` | `2027-01-04` - `2027-01-31` | `#15, #16, #17, #18, #19, #20, #21` | Dữ liệu mẫu, AI/CV, vân tay, backend, UI và tích hợp |
| Giai đoạn 4 | `1.4 Kiểm thử & Chạy thử nghiệm` | `2027-02-01` - `2027-02-14` | `#22, #23, #24, #25, #26` | Test Plan, test report, bug fix, regression và pilot |
| Giai đoạn 5 | `1.5 Hoàn thiện tài liệu & Bàn giao` | `2027-02-15` - `2027-02-28` | `#27, #28, #29, #30` | HDSD, báo cáo, PR nộp bài, demo và nghiệm thu |

### 1.2. Baseline chi tiết 28 gói WBS

| Mã WBS | Issue | Start date | Target date | Phụ thuộc chính |
| :--- | :---: | :---: | :---: | :--- |
| `1.1.1` | `#7` | `2026-12-07` | `2026-12-08` | — |
| `1.1.2` | `#2` | `2026-12-07` | `2026-12-10` | `#7` |
| `1.1.3` | `#3` | `2026-12-07` | `2026-12-12` | `#2` |
| `1.1.4` | `#4` | `2026-12-07` | `2026-12-13` | `#3` |
| `1.1.5` | `#5, #6` | `2026-12-07` | `2026-12-13` | `#3, #4` |
| `1.1.6` | `#8` | `2026-12-12` | `2026-12-20` | `#2, #3, #4, #5, #6` |
| `1.2.1` | `#9` | `2026-12-21` | `2026-12-25` | `#3, #8` |
| `1.2.2` | `#10` | `2026-12-22` | `2027-01-01` | `#9` |
| `1.2.3` | `#11` | `2026-12-21` | `2026-12-26` | `#9` |
| `1.2.4` | `#12` | `2026-12-27` | `2027-01-02` | `#10, #11` |
| `1.2.5` | `#13` | `2026-12-27` | `2027-01-03` | `#10, #12` |
| `1.2.6` | `#14` | `2026-12-28` | `2027-01-03` | `#10` |
| `1.3.1` | `#15` | `2027-01-04` | `2027-01-10` | `#9, #11` |
| `1.3.2` | `#16` | `2027-01-04` | `2027-01-08` | `#11, #13` |
| `1.3.3` | `#17` | `2027-01-05` | `2027-01-24` | `#12, #15, #16` |
| `1.3.4` | `#18` | `2027-01-11` | `2027-01-24` | `#11, #12, #16` |
| `1.3.5` | `#19` | `2027-01-06` | `2027-01-24` | `#10, #12, #13, #16` |
| `1.3.6` | `#20` | `2027-01-12` | `2027-01-28` | `#14, #19` |
| `1.3.7` | `#21` | `2027-01-25` | `2027-01-31` | `#17, #18, #19, #20` |
| `1.4.1` | `#22` | `2027-01-26` | `2027-02-03` | `#10, #15` |
| `1.4.2` | `#23` | `2027-02-01` | `2027-02-07` | `#21, #22` |
| `1.4.3` | `#24` | `2027-02-02` | `2027-02-08` | `#15, #21, #22` |
| `1.4.4` | `#25` | `2027-02-06` | `2027-02-12` | `#23, #24` |
| `1.4.5` | `#26` | `2027-02-10` | `2027-02-14` | `#25` |
| `1.5.1` | `#27` | `2027-02-15` | `2027-02-21` | `#21, #26` |
| `1.5.2` | `#28` | `2027-02-15` | `2027-02-25` | `#25, #26, #27` |
| `1.5.3` | `#29` | `2027-02-24` | `2027-02-26` | `#27, #28` |
| `1.5.4` | `#30` | `2027-02-26` | `2027-02-28` | `#28, #29` |

**Kiểm tra Baseline:** 28 gói WBS, 29 Issue thực thi do gói `1.1.5` tách thành `#5` và `#6`, tổng Effort `400.00 h`, khung lịch `2026-12-07` - `2027-02-28`.

## 2. Biểu đồ Gantt Mermaid

Biểu đồ dưới đây hiển thị riêng từng gói WBS/Issue theo đúng ngày `Start date` và `Target date` của Schedule Baseline. Gói `1.1.5` được tách thành hai Issue `#5` và `#6`, đồng thời gói `#19` được đánh dấu là gói găng cần theo dõi.

```mermaid
gantt
    title Lịch biểu dự án 01-nckh - nhom4-66httt1
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Giai đoạn 1
    [1.1.1] #7 Thành lập nhóm & kho Fork :done, w711, 2026-12-07, 2026-12-08
    [1.1.2] #2 Tổng quan & mục tiêu SMART :done, w712, 2026-12-07, 2026-12-10
    [1.1.3] #3 Tuyên bố phạm vi :done, w713, 2026-12-07, 2026-12-12
    [1.1.4] #4 Cấu trúc WBS :done, w714, 2026-12-07, 2026-12-13
    [1.1.5] #5 RACI & kiểm soát thay đổi :done, w715, 2026-12-07, 2026-12-13
    [1.1.5] #6 QA Gate kiểm soát thay đổi :done, w716, 2026-12-07, 2026-12-13
    [1.1.6] #8 Lập kế hoạch & chốt baseline :active, w118, 2026-12-12, 2026-12-20

    section Giai đoạn 2
    [1.2.1] #9 Khảo sát & xác nhận giả định :active, w121, 2026-12-21, 2026-12-25
    [1.2.2] #10 SRS & Use Case :w122, 2026-12-22, 2027-01-01
    [1.2.3] #11 Công nghệ & thiết bị :w123, 2026-12-21, 2026-12-26
    [1.2.4] #12 Kiến trúc & bảo mật :w124, 2026-12-27, 2027-01-02
    [1.2.5] #13 ERD & CSDL :w125, 2026-12-27, 2027-01-03
    [1.2.6] #14 Wireframe/UI :w126, 2026-12-28, 2027-01-03

    section Giai đoạn 3
    [1.3.1] #15 Thu thập dữ liệu sinh trắc học :w131, 2027-01-04, 2027-01-10
    [1.3.2] #16 Thiết lập môi trường/CSDL :w132, 2027-01-04, 2027-01-08
    [1.3.3] #17 Nhận diện khuôn mặt :w133, 2027-01-05, 2027-01-24
    [1.3.4] #18 Xác thực vân tay :w134, 2027-01-11, 2027-01-24
    [1.3.5] #19 Backend/API :crit, w135, 2027-01-06, 2027-01-24
    [1.3.6] #20 Giao diện người dùng :w136, 2027-01-12, 2027-01-28
    [1.3.7] #21 Tích hợp hệ thống :crit, w137, 2027-01-25, 2027-01-31

    section Giai đoạn 4
    [1.4.1] #22 Kế hoạch kiểm thử :w141, 2027-01-26, 2027-02-03
    [1.4.2] #23 Kiểm thử chức năng & RBAC :crit, w142, 2027-02-01, 2027-02-07
    [1.4.3] #24 Kiểm thử độ chính xác :crit, w143, 2027-02-02, 2027-02-08
    [1.4.4] #25 Sửa lỗi & regression :crit, w144, 2027-02-06, 2027-02-12
    [1.4.5] #26 Pilot Test :crit, w145, 2027-02-10, 2027-02-14

    section Giai đoạn 5
    [1.5.1] #27 HDSD :w151, 2027-02-15, 2027-02-21
    [1.5.2] #28 Báo cáo & slide :w152, 2027-02-15, 2027-02-25
    [1.5.3] #29 Kiểm tra kho & PR :crit, w153, 2027-02-24, 2027-02-26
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

**Phiên bản tài liệu:** `v1.1 - Gantt baseline và phương án nén dự thảo`


**Ngày rà soát:** `2026-12-28`
