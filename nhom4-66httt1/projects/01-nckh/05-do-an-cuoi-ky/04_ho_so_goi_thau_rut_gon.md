# 04. HỒ SƠ MỜI THẦU RÚT GỌN VÀ ĐÁNH GIÁ NHÀ THẦU

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`)
- **Nhóm:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay
- **Người phụ trách:** Nguyễn Thị Ngọc Khánh (`BA`) – `[FINAL-05]`

> **Dữ liệu mô phỏng:** chủ đầu tư, các nhà thầu `NT-A`, `NT-B`, `NT-C`, giá và điểm đều giả lập để thực hành đấu thầu.

> **Tình huống giả định:** hồ sơ này xét phương án thuê ngoài toàn bộ phần thực hiện thay cho nhóm tự làm, nhằm thực hành quản lý mua sắm. Baseline chi phí và tiến độ của nhóm không thay đổi.

## 1. Thông tin gói thầu

| Mục | Nội dung |
| :--- | :--- |
| Tên gói thầu | Xây dựng và triển khai thử nghiệm hệ thống điểm danh khuôn mặt – vân tay |
| Giá gói thầu | **`91.280.200 VNĐ`** (bằng `BAC`, gồm dự phòng `10%`) |
| Hình thức | Mời thầu rút gọn (mô phỏng), một giai đoạn |
| Loại hợp đồng | Trọn gói |
| Phát hành hồ sơ mời thầu | `16/11/2026` (mô phỏng) |
| Hạn nộp hồ sơ dự thầu | `30/11/2026` (mô phỏng) |
| Công bố kết quả | `04/12/2026` (mô phỏng) |
| Thời gian thực hiện | Không quá `84 ngày` kể từ ngày bắt đầu |
| Phương pháp đánh giá | Kết hợp kỹ thuật `70%` và giá `30%` |

## 2. Phạm vi công việc và yêu cầu

- Triển khai 09 phân hệ `F1`–`F9` theo Tuyên bố phạm vi; chạy cục bộ/LAN với 01 webcam và 01 đầu đọc vân tay USB, có Simulator dự phòng.
- Độ chính xác khuôn mặt `≥ 90%`; xác thực vân tay thành công `≥ 95%` trên thiết bị thật. Nhà thầu phải nêu tập kiểm thử và cách đo.
- Dữ liệu sinh trắc học chỉ thu khi có đồng ý, lưu dạng đặc trưng hoặc mã hóa, xóa khi kết thúc thử nghiệm; tuân thủ quy định hiện hành về bảo vệ dữ liệu cá nhân.
- Ngoài phạm vi: Mobile App, cổng sinh viên, CCTV toàn phòng, 3D Liveness, tích hợp LMS/SSO, Cloud dài hạn.
- Sản phẩm bàn giao: mã nguồn, SRS, thiết kế, báo cáo kiểm thử, biên bản chạy thử (khoảng 20 sinh viên), hướng dẫn sử dụng.

## 3. Hồ sơ dự thầu cần nộp

Đơn dự thầu và bảng giá; đề xuất kỹ thuật; kế hoạch tiến độ; danh sách nhân sự; kinh nghiệm dự án tương tự; cam kết bảo mật dữ liệu. Hiệu lực hồ sơ `30 ngày`; bảo hành `03 tháng`.

## 4. Tiêu chuẩn đánh giá

1. **Hợp lệ:** đủ hồ sơ, đúng hạn, giá không vượt giá gói thầu, tiến độ không quá `84 ngày`.
2. **Kỹ thuật:** đạt khi tổng điểm `≥ 70/100` và mỗi tiêu chí `≥ 50%` điểm tối đa.
3. **Giá:** chỉ xét hồ sơ đạt kỹ thuật. `Điểm giá = giá thấp nhất / giá dự thầu × 100`.
4. **Tổng hợp:** `0.7 × điểm kỹ thuật + 0.3 × điểm giá`; điểm cao nhất được đề xuất trúng thầu.

## 5. Đánh giá ba nhà thầu

### 5.1. Kiểm tra hợp lệ

| Nội dung | NT-A | NT-B | NT-C |
| :--- | :-: | :-: | :-: |
| Giá dự thầu (`VNĐ`) | 88.500.000 | 84.900.000 | 79.000.000 |
| Tiến độ đề xuất (ngày) | 77 | 82 | 70 |
| Đủ hồ sơ | Đạt | Đạt | Đạt |
| Kết luận | Hợp lệ | Hợp lệ | Hợp lệ |

### 5.2. Điểm kỹ thuật

| Tiêu chí | Tối đa | NT-A | NT-B | NT-C |
| :--- | --: | --: | --: | --: |
| Hiểu yêu cầu và giải pháp kỹ thuật (`F1`–`F9`, `MT1`, `MT2`) | 30 | 26 | 22 | 19 |
| Kinh nghiệm dự án tương tự | 20 | 16 | 14 | 10 |
| Nhân sự chủ chốt | 20 | 17 | 15 | 12 |
| Kế hoạch tiến độ, kiểm thử, bàn giao | 15 | 12 | 11 | 9 |
| Bảo mật dữ liệu sinh trắc học | 15 | 13 | 11 | 7 |
| **Tổng** | **100** | **84** | **73** | **57** |

- **NT-A:** giải pháp đầy đủ, có Simulator và phương án đo độ chính xác.
- **NT-B:** đạt yêu cầu, nhưng kế hoạch kiểm thử và bảo mật còn chung chung.
- **NT-C:** **không đạt** (`57 < 70`, bảo mật dưới `50%`); tiến độ ngắn và giá thấp nhưng thiếu cơ sở. Loại, không xét giá.

### 5.3. Điểm tổng hợp

| Nhà thầu | Điểm kỹ thuật | Điểm giá | Điểm tổng hợp | Xếp hạng |
| :-: | --: | --: | --: | :-: |
| **NT-A** | 84 | 95.93 | **87.58** | 1 |
| **NT-B** | 73 | 100.00 | **81.10** | 2 |

## 6. Kết luận và điều kiện hợp đồng

Đề xuất lựa chọn **NT-A** với giá `88.500.000 VNĐ` (thấp hơn giá gói thầu `2.780.200 VNĐ`), dù giá cao hơn NT-B.

| Đợt thanh toán | Điều kiện nghiệm thu | Tỷ lệ |
| :-: | :--- | --: |
| 1 | Duyệt SRS và thiết kế | 30% |
| 2 | Hệ thống tích hợp, đạt kiểm thử | 40% |
| 3 | Chạy thử, bàn giao đủ tài liệu | 30% |

Chậm tiến độ do lỗi nhà thầu: phạt `0,5%` giá trị hợp đồng mỗi ngày, tối đa `8%`.