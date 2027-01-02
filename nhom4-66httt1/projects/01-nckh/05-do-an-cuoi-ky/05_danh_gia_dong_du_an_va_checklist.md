# 05. ĐÁNH GIÁ ĐÓNG DỰ ÁN, CHECKLIST `F01–F12` & ĐÓNG GÓP THÀNH VIÊN

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Đề tài:** *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay* (`01-nckh`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Kho Fork:** `https://github.com/nhh110906/project-qldacnttt` *(nhánh `nhom4-66httt1`)*
- **GitHub Project:** `https://github.com/users/nhh110906/projects/18` *(Milestone `M_FINAL - Đồ án Cuối kỳ CSE392`)*
- **Người phụ trách tệp:** Nguyễn Huy Hoàng (`PM`, MSV `2451160780`, `@nhh110906`) – **`[FINAL-06]` (`#37`)**
- **Ngày tổng hợp dữ liệu thực tế:** `02/01/2027` *(sau khi merge `82e69b4` đồng bộ baseline `16 h/tuần`, `BAC = 91.280.200 VNĐ`, `σ_CP = 4.38 ngày`)*

---

## 1. Bảng đối chiếu Plan vs Actual (04 trục từ dữ liệu GitHub/Git thật)

| Trục đánh giá | Kế hoạch (`Plan`) | Thực tế tại `02/01/2027` (`Actual`) | Đánh giá & hành động còn lại |
| :--- | :--- | :--- | :--- |
| **1. Phạm vi (`Scope`)** | - `29` Issues In-Scope (`#2`–`#30`, `28` gói WBS)<br>- `06` Issues `M_FINAL` (`#32`–`#37`)<br>- `03` Issues `risk:high`<br>- `01` CR Out-of-Scope (`#31`) | - WBS: **`8 / 29` Closed**, `21` Open *(đúng tiến độ GĐ 1–2)*<br>- CR: **`1 / 1` Closed** (`#31 [CR-01]` từ chối Scope Creep)<br>- `M_FINAL`: **`6 / 6` đã tạo** (`#32, #33, #37` → `In Review`; `#34, #35, #36` → `Todo`)<br>- `risk:high`: **`3 / 3` đã tạo** (`#38, #39` → `In Progress`; `#40` → `Todo`)<br>- Đã dọn sạch 9 Issues trùng `#41–#49` trên GitHub | Đạt đầy đủ `M_FINAL`, `6/6` `[FINAL]`, `3/3` `risk:high`; cần kéo các thẻ đã xong sang `Done` kèm `Closes #<id>` trước giờ khóa kho |
| **2. Tiến độ (`Schedule`)** | - Khung học phần: `07/12/2026` – `28/02/2027` (`84` ngày)<br>- Nghỉ Tết W9 (`01–07/02/2027`, `0 h`)<br>- Khóa kho `M_FINAL`: trước bảo vệ **24h** (`27/02/2027`) | - **Baseline đã thống nhất (`82e69b4`):** `16 h` rảnh/tuần (tuần thi `7 h`, nghỉ Tết `0 h`, **`592.50 h`**)<br>- Kết thúc dự kiến **`21/02/2027` (`77 ngày` + buffer `7 ngày`)**<br>- CPM thuần: `54 ngày`, **`σ_CP = 4.38 ngày`**, **`Z = 6.86`**<br>- **Tệp `01`, `02`, `03`, `04`, `05`, Slide PDF** đã hoàn thiện | Đúng tiến độ và khả thi trước hạn `28/02/2027`; chỉ còn cập nhật 2 ảnh chụp `board_final.png`, `roadmap_final.png` trước khóa kho 24h |
| **3. Đóng góp (`Contribution`)** | - `5 / 5` thành viên tham gia đều (`20%`/người)<br>- `100%` thành viên có commit `[final]` thực chất bằng tài khoản cá nhân | - Tổng lũy kế `nhom4-66httt1/`: **`78` commits** (`Khánh: 29`, `Kiên: 15`, `Quyền: 13`, `Hoàng: 11` [8+3], `Dương: 10`)<br>- **`5 / 5` thành viên (`100%`)** đã có commit **`[final]` thực chất** *(bảng SHA chi tiết tại Mục 4)* | Đạt chuẩn `F11` (`100%` thành viên có commit `[final]` thực chất) |
| **4. Chất lượng (`Quality`)** | - Task 03 Checklist: `15/15`<br>- Final Checklist: `12/12` (`F01–F12`)<br>- Tài liệu `01`–`04` đầy đủ chuẩn CSE392 | - Task 03 (`04_checklist...`): **`15 / 15` (`100%`)**<br>- Tệp `02`: `BAC = 91.280.200 VNĐ`, `6` chỉ số EVM, `10` rủi ro `R-01`–`R-10`<br>- Tệp `03`: `8` đặc tính ISO/IEC 25010, DoD, `REV-01..12`, `K = 10` kênh, `2` biên bản họp<br>- Tệp `04`: HSMT + chấm `3` nhà thầu (`NT-A 87.58`, `NT-B 81.10`, `NT-C 57` loại KT)<br>- Final (`F01–F12`): **`11 / 12` đạt** *(chi tiết tại Mục 3)* | Rà soát lại tệp `04_checklist_kiem_tra_lich_bieu.md` (`S01–S20`) và đóng thẻ `Closes #<id>` (`F10`) trước giờ khóa kho 24h |

---

## 2. Bài học kinh nghiệm (Lessons Learned)

### 2.1. Các điểm làm tốt (`≥ 03` điểm)

1. **Kiểm soát chặt phạm vi bằng Change Request (`#31 [CR-01]`):** Nhóm kiên quyết từ chối tính năng điểm danh ra về (`Check-out`, phá vỡ `GĐ-05`) ngay tại GitHub Issues và Change Log (`04_raci...` `v1.2`), bảo vệ vững Scope Baseline **`28` gói WBS / `400.00 h`**.
2. **Sửa dứt điểm lỗi gốc quỹ giờ & CPM qua phối hợp `DEV1`–`BA`–`DEV2`:** `DEV1` (`c5277cd`) phát hiện mâu thuẫn giữa quỹ giờ tuần cũ (`3.0–3.5 h/tuần`) và `500.00 h`; nhóm thống nhất quỹ thực tế **`16 h` rảnh/tuần** (`592.50 h`, nghỉ Tết W9 `0 h`), tính lại lịch kết thúc **`21/02/2027` + buffer `7 ngày`** (`82e69b4`), đồng thời phát hiện và sửa ngay lỗi nhầm cột `P/O` thành `σ_E` (`σ_CP = 4.38 ngày`, `Z = 6.86`).
3. **Liên thông số liệu xuyên suốt `01 → 02 → 03 → 04 → 05`:** Toàn bộ `400.00 h` PERT, `BAC = 91.280.200 VNĐ`, `6` chỉ số EVM (`SPI 0.9487`, `CPI 0.9359`), `10` rủi ro (`R-01`–`R-10` nối `#38–#40`), `ISO/IEC 25010` và giá gói thầu HSMT (`NT-A 87.58`) đều khớp chính xác đến từng đồng VNĐ.

### 2.2. Các hạn chế và giải pháp cải tiến (`≥ 03` điểm)

1. **Lỗi thao tác Git và ghi đè chéo tài liệu nhóm (`3d2651d`, tách nhánh `fix-baseline`):** Thành viên từng vô tình xóa tệp gốc (`.gitignore`, `README.md`, `danhsachnhom.md`), ghi đè tệp khi không `pull --rebase`, tạo trùng `9` Issues `#41–#49` và tách nhánh phụ làm phát sinh xung đột.
   - *Giải pháp cải tiến:* Luôn `git pull --rebase origin nhom4-66httt1` trước khi làm việc; kiểm tra `git status`/`git diff` và dùng chuẩn prefix `docs(nhom4-66httt1): [final] ... (Closes #<id>)`; trao đổi trên nhóm trước khi chạy script tạo Issue hàng loạt.
2. **Sai sót sao chép cột số liệu & find-replace diện rộng:** Có lỗi lấy nhầm cột `P/O` thay `σ_E (h)` trong `04/02` (đã sửa ở `82e69b4`), thay nhầm mốc lịch sử `18 → 22` Issues ở `553669b` (đã sửa ở `82e69b4`) và một số commit không đúng prefix chuẩn (`[fix]`, `[final]`).
   - *Giải pháp cải tiến:* Luôn kiểm chứng lại công thức bằng script tự động (Node/Excel) sau mỗi lần cập nhật Baseline và đọc lại diff trước khi commit.
3. **Đồng bộ nhãn `critical-path` & ảnh minh chứng live trước khóa kho:** Hiện `04/02` có **`22` Issues `TF = 0`** nhưng GitHub live đang gắn nhãn `critical-path` cho **`11` Issues GĐ3–5 mở**; 2 ảnh `board_final.png` & `roadmap_final.png` cần chụp trực tiếp từ trạng thái live cuối cùng.
   - *Giải pháp cải tiến:* Chụp lại `board_final.png` & `roadmap_final.png` **sau cùng** khi mọi thẻ `M_FINAL` đã kéo đúng trạng thái trước giờ khóa kho 24h.

---

## 3. Checklist tự kiểm tra Đồ án Cuối kỳ (`F01–F12`)

- **Trạng thái ảnh live (`02/01/2027`):** `images/board_final.png` (`303 KB`, 4 cột: `Todo 25` · `In Progress 2` · `In Review 4` · `Done 8`) và `images/roadmap_final.png` (`591 KB`, `Start date`/`Target date`, `Quarter`, đủ `39` items `#2–#40`).

### Nhóm tiêu chí `F01–F06` (Nền tảng & Quản trị)

- [x] **F01:** Sửa đủ lỗi tồn đọng Task 01–04; số liệu WBS–PERT–CPM–BAC đồng bộ. *(`400.00 h`, `592.50 h`, `21/02/2027` + buffer `7 ngày`, `σ_CP = 4.38 ngày`, `BAC = 91.280.200 VNĐ`, đã hợp nhất tại `82e69b4`)*
- [x] **F02:** Đủ Milestone `M_FINAL`, ≥ 06 Issues cuối kỳ & ≥ 03 Issues `risk:high`. *(`M_FINAL #6`, `6` Issues `#32–#37`, `3` Issues `risk:high` `#38–#40`; đã dọn trùng `#41–#49`)*
- [x] **F03:** Đủ dự toán `BAC` (`91.280.200 VNĐ`, gồm dự phòng `10%`), phân bổ `PV` theo Milestone & tính đúng `6` chỉ số EVM tại mốc `50%` (`SV`, `CV`, `SPI`, `CPI`, `EAC`, `VAC`). *(Tệp `02` Phần 1 & 2)*
- [x] **F04:** Risk Register ≥ 08 rủi ro đủ `P`, `I`, `P × I`, chiến lược & Risk Owner. *(`10` rủi ro `R-01`–`R-10`, ma trận `5 × 5`, gắn `#38–#40` tại Tệp `02` Phần 3)*
- [x] **F05:** Đủ `05` chỉ tiêu ISO/IEC 25010, DoD & ≥ 05 dòng log review/test mẫu. *(`8` đặc tính `Q-01`–`Q-08`, DoD 4 nhóm, `REV-01..12` tại Tệp `03`)*
- [x] **F06:** Có công thức kênh `K = n(n − 1)/2`, Stakeholder/Comm Plan & `02` Biên bản họp tuần. *(`K = 10` kênh nội bộ / `15` với GVHD, `2` biên bản họp thật từ `28/12/2026` tại Tệp `03`)*

### Nhóm tiêu chí `F07–F12` (Gói thầu, Đóng dự án & Git)

- [x] **F07:** Khung HSMT gắn đề tài & chấm thầu đúng `03` nhà thầu (có `01` loại kỹ thuật). *(Giá `91.280.200 VNĐ`, `NT-A 87.58` hạng 1, `NT-B 81.10` hạng 2, `NT-C 57 < 70` loại KT tại Tệp `04`)*
- [x] **F08:** Có bảng Plan vs Actual từ dữ liệu GitHub/Git thật & Lessons Learned cụ thể. *(Mục 1 & 2 tệp này)*
- [x] **F09:** Có đủ `02` ảnh mới chụp (`images/board_final.png`, `images/roadmap_final.png`) & `slide_bao_ve_cuoi_ky.pdf`. *(Đã chụp trực tiếp từ GitHub Project `#18` ngày `02/01/2027` và nhúng vào Slide 9 PDF)*
- [ ] **F10:** Mọi Issue cuối kỳ đi đúng luồng trạng thái, có liên kết `Refs`/`Closes #<id>`. *(Đã liên kết `Refs #33/#34` và `Closes #41`; cần chuyển các thẻ hoàn tất sang `Done` kèm `Closes #32..#37` trước khóa kho)*
- [x] **F11:** `100%` thành viên có commit `[final]` thực chất (không chỉ sửa 1–2 dòng chữ ký). *(`5 / 5` thành viên — bảng SHA tại Mục 4)*
- [x] **F12:** Không commit vào nhánh `main`, không sửa tệp gốc, không đẩy tệp rác (`~$*`, `.zip`, `node_modules/`).

---

## 4. Bảng đóng góp `100%` thành viên (Đồ án Cuối kỳ `CSE392`)

| STT | Họ và tên | MSV | Username GitHub | Vai trò | Issue `#` | Sản phẩm phụ trách | Commit SHA `[final]` |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- | :--- |
| 1 | Nguyễn Huy Hoàng | `2451160780` | `@nhh110906` | **PM** | `#32`, `#37` | `01_tong_hop_du_an_va_baseline.md`, `danhsachnhom.md`, `05_danh_gia_dong_du_an_va_checklist.md`, `slide_bao_ve_cuoi_ky.pdf`, ảnh Final | `0d17914`, `360cbf2` *(+ commit Tệp `05`/slide)* |
| 2 | Nguyễn Duy Kiên | `2451160799` | `@Duy-Kien1706` | **DEV2** | `#33`, `#39` | `02_chi_phi_evm_va_rui_ro.md` *(Phần 1 & 2: `BAC`, `PV`, `EVM`)*, merge & sửa `σ_CP = 4.38 d` | `d8f68f4`, `82e69b4` |
| 3 | Nguyễn Đăng Quyền | `2451160818` | `@dquyen14` | **DEV1** | `#34`, `#38` | `02_chi_phi_evm_va_rui_ro.md` *(Phần 3: `10` rủi ro `R-01`–`R-10`)*, rà soát kỹ thuật T03/04, xác nhận laptop DEV1 | `63e957c`, `c5277cd`, `4374f61` |
| 4 | Nguyễn Thùy Dương | `2451160764` | `@ThuyDuong856` | **QA** | `#35`, `#40` | `03_chat_luong_va_truyen_thong.md` *(ISO/IEC 25010, DoD, `REV-01..12`, `K = 10`, `2` biên bản họp)* | `f4acd88` |
| 5 | Nguyễn Thị Ngọc Khánh | `2451160797` | `@ngockyanh206` | **BA** | `#36`, `#40` | `04_ho_so_goi_thau_rut_gon.md` *(HSMT & chấm `NT-A/B/C`)*, tái lập baseline `16 h/tuần` / `592.50 h` / `21/02/2027` | `93b62aa`, `09d2501`, `f53d549` *(cùng chuỗi `b53daa4`–`f695cd5`)* |
