# 02. TUYÊN BỐ PHẠM VI DỰ ÁN (PROJECT SCOPE STATEMENT)

- **Dự án:** Xây dựng hệ thống quản lý điểm danh sinh viên sử dụng công nghệ nhận dạng khuôn mặt và xác thực vân tay *(Tên đề tài NCKH theo hồ sơ nhóm: Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay)*
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - `nhom4-66httt1/danhsachnhom.md`
  - `nhom4-66httt1/projects/01-nckh/01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md`
  - `README.md` (Quy chuẩn quản lý tài liệu và cấu trúc kho lưu trữ của học phần)
- **Phiên bản tài liệu:** `v1.0 – Dự thảo (Draft)` *(Chờ nhóm rà soát, thống nhất và trình giảng viên hướng dẫn góp ý/phê duyệt)*
- **Ngày lập:** 07/12/2026

> **Lưu ý về tính xác thực và phạm vi tham chiếu:** Tại thời điểm lập tài liệu này, kho lưu trữ của nhóm mới có tệp `danhsachnhom.md` và `01_tong_quan_va_muc_tieu.md` (Task 01), chưa có tệp Tôn chỉ dự án (Project Charter) riêng biệt hoặc tài liệu đặc tả kỹ thuật chi tiết. Mọi thông số kỹ thuật, công nghệ, ngưỡng định lượng hoặc chi tiết nghiệp vụ chưa được nhóm chốt chính thức đều được ghi rõ là **Đề xuất** hoặc **Giả định** để nhóm thảo luận và xác nhận trước khi thiết lập đường cơ sở phạm vi (Scope Baseline).

---

## MỤC LỤC

1. [Thông tin chung về dự án](#1-thông-tin-chung-về-dự-án)
   - [1.1. Thông tin hành chính dự án](#11-thông-tin-hành-chính-dự-án)
   - [1.2. Tên dự án và khái quát giải pháp](#12-tên-dự-án-và-khái-quát-giải-pháp)
   - [1.3. Mục tiêu khái quát](#13-mục-tiêu-khái-quát)
   - [1.4. Đối tượng sử dụng](#14-đối-tượng-sử-dụng)
   - [1.5. Bối cảnh và lý do thực hiện](#15-bối-cảnh-và-lý-do-thực-hiện)
2. [Mục tiêu dự án](#2-mục-tiêu-dự-án)
   - [2.1. Mục tiêu tổng quát](#21-mục-tiêu-tổng-quát)
   - [2.2. Các mục tiêu cụ thể (SMART)](#22-các-mục-tiêu-cụ-thể-smart)
   - [2.3. Kết quả mong đợi](#23-kết-quả-mong-đợi)
3. [Mô tả phạm vi sản phẩm (Product Scope)](#3-mô-tả-phạm-vi-sản-phẩm-product-scope)
   - [3.1. Phân hệ Quản lý sinh viên](#31-phân-hệ-quản-lý-sinh-viên)
   - [3.2. Phân hệ Quản lý lớp học và môn học](#32-phân-hệ-quản-lý-lớp-học-và-môn-học)
   - [3.3. Phân hệ Quản lý tài khoản và phân quyền](#33-phân-hệ-quản-lý-tài-khoản-và-phân-quyền)
   - [3.4. Phân hệ Quản lý buổi học](#34-phân-hệ-quản-lý-buổi-học)
   - [3.5. Phân hệ Điểm danh bằng nhận dạng khuôn mặt](#35-phân-hệ-điểm-danh-bằng-nhận-dạng-khuôn-mặt)
   - [3.6. Phân hệ Xác thực bằng vân tay](#36-phân-hệ-xác-thực-bằng-vân-tay)
   - [3.7. Phân hệ Theo dõi và quản lý kết quả điểm danh](#37-phân-hệ-theo-dõi-và-quản-lý-kết-quả-điểm-danh)
   - [3.8. Phân hệ Thống kê và báo cáo](#38-phân-hệ-thống-kê-và-báo-cáo)
   - [3.9. Các chức năng quản trị hệ thống](#39-các-chức-năng-quản-trị-hệ-thống)
   - [3.10. Tổng hợp ma trận phạm vi chức năng sản phẩm](#310-tổng-hợp-ma-trận-phạm-vi-chức-năng-sản-phẩm)
4. [Phạm vi dự án (Project Scope)](#4-phạm-vi-dự-án-project-scope)
   - [4.1. Phân biệt Phạm vi sản phẩm và Phạm vi dự án](#41-phân-biệt-phạm-vi-sản-phẩm-và-phạm-vi-dự-án)
   - [4.2. Các công việc nhóm thực hiện (In-Scope Work)](#42-các-công-việc-nhóm-thực-hiện-in-scope-work)
   - [4.3. Các giai đoạn phát triển dự kiến](#43-các-giai-đoạn-phát-triển-dự-kiến)
   - [4.4. Hạng mục bàn giao ở mức dự án](#44-hạng-mục-bàn-giao-ở-mức-dự-án)
5. [Ngoài phạm vi dự án (Out of Scope)](#5-ngoài-phạm-vi-dự-án-out-of-scope)
   - [5.1. Các chức năng không được triển khai](#51-các-chức-năng-không-được-triển-khai)
   - [5.2. Những công việc không thuộc trách nhiệm của nhóm](#52-những-công-việc-không-thuộc-trách-nhiệm-của-nhóm)
   - [5.3. Giới hạn về thiết bị và tích hợp bên ngoài](#53-giới-hạn-về-thiết-bị-và-tích-hợp-bên-ngoài)
6. [Sản phẩm bàn giao (Deliverables)](#6-sản-phẩm-bàn-giao-deliverables)
7. [Các ràng buộc của dự án (Constraints)](#7-các-ràng-buộc-của-dự-án-constraints)
8. [Các giả định của dự án (Assumptions)](#8-các-giả-định-của-dự-án-assumptions)
9. [Tiêu chí nghiệm thu và đánh giá thành công](#9-tiêu-chí-nghiệm-thu-và-đánh-giá-thành-công)
   - [9.1. Tiêu chí nghiệm thu sản phẩm (Product Acceptance Criteria)](#91-tiêu-chí-nghiệm-thu-sản-phẩm-product-acceptance-criteria)
   - [9.2. Tiêu chí nghiệm thu quản lý dự án và học phần](#92-tiêu-chí-nghiệm-thu-quản-lý-dự-án-và-học-phần)
   - [9.3. Tiêu chí đánh giá thành công tổng thể](#93-tiêu-chí-đánh-giá-thành-công-tổng-thể)
10. [Các bên liên quan (Stakeholders)](#10-các-bên-liên-quan-stakeholders)
    - [10.1. Danh sách các bên liên quan](#101-danh-sách-các-bên-liên-quan)
    - [10.2. Cơ cấu nhân sự và vai trò trong nhóm dự án](#102-cơ-cấu-nhân-sự-và-vai-trò-trong-nhóm-dự-án)
11. [Quy trình phê duyệt và kiểm soát phạm vi](#11-quy-trình-phê-duyệt-và-kiểm-soát-phạm-vi)
    - [11.1. Quy trình thẩm định và phê duyệt Scope Baseline](#111-quy-trình-thẩm-định-và-phê-duyệt-scope-baseline)
    - [11.2. Quy trình kiểm soát thay đổi phạm vi (Change Request – CR)](#112-quy-trình-kiểm-soát-thay-đổi-phạm-vi-change-request--cr)
    - [11.3. Nhật ký phê duyệt và kiểm soát phiên bản tài liệu](#113-nhật-ký-phê-duyệt-và-kiểm-soát-phiên-bản-tài-liệu)

---

## 1. Thông tin chung về dự án

### 1.1. Thông tin hành chính dự án

| Hạng mục | Thông tin ghi nhận |
| :--- | :--- |
| **Tên dự án (đầy đủ)** | Xây dựng hệ thống quản lý điểm danh sinh viên sử dụng công nghệ nhận dạng khuôn mặt và xác thực vân tay |
| **Tên đề tài NCKH (theo `01_tong_quan_va_muc_tieu.md`)** | Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay |
| **Mã dự án / Thư mục đề tài** | `01-nckh` (`nhom4-66httt1/projects/01-nckh/`) |
| **Học phần** | Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT) |
| **Lớp học phần** | `66HTTT1` |
| **Nhóm thực hiện** | `nhom4-66httt1` (05 thành viên) |
| **Giảng viên hướng dẫn** | Đỗ Oanh Cường |
| **Người phụ trách phân tích phạm vi (BA)** | Nguyễn Thị Ngọc Khánh – MSV: `2451160797` |
| **Nhóm trưởng / Quản lý dự án (PM)** | Nguyễn Huy Hoàng – MSV: `2451160780` |
| **Trạng thái tài liệu Project Charter** | Chưa có tệp Project Charter riêng biệt trong kho lưu trữ; tài liệu này kế thừa và mở rộng từ `01_tong_quan_va_muc_tieu.md` |

### 1.2. Tên dự án và khái quát giải pháp

Dự án **"Xây dựng hệ thống quản lý điểm danh sinh viên sử dụng công nghệ nhận dạng khuôn mặt và xác thực vân tay"** hướng tới việc xây dựng một giải pháp phần mềm hỗ trợ ghi nhận sự có mặt của sinh viên trong buổi học một cách tự động thông qua hai yếu tố sinh trắc học:

1. **Nhận dạng khuôn mặt (qua camera):** Đóng vai trò phương thức điểm danh chính, không chạm, tốc độ nhanh, phù hợp cho bối cảnh lớp học.
2. **Xác thực vân tay (qua thiết bị đọc vân tay):** Đóng vai trò phương thức xác thực tin cậy thứ hai hoặc phương án thay thế/dự phòng khi nhận dạng khuôn mặt không đạt độ tin cậy cần thiết (ví dụ: ánh sáng yếu, đeo khẩu trang, góc camera chưa thuận lợi).

Dữ liệu điểm danh sau khi ghi nhận được lưu trữ tập trung trong cơ sở dữ liệu để phục vụ theo dõi, tra cứu và tổng hợp báo cáo chuyên cần.

### 1.3. Mục tiêu khái quát

Dự án nhằm thiết kế, xây dựng, kiểm thử và chạy thử nghiệm một hệ thống điểm danh sinh viên đa phương thức sinh trắc học (khuôn mặt + vân tay) ở quy mô đề tài nghiên cứu khoa học / đồ án học phần, giúp rút ngắn thời gian điểm danh đầu buổi, nâng cao tính chính xác, hạn chế tình trạng điểm danh hộ và chuẩn hóa dữ liệu quản lý chuyên cần.

### 1.4. Đối tượng sử dụng

Dựa trên tài liệu `01_tong_quan_va_muc_tieu.md`, các nhóm đối tượng tham gia tương tác với hệ thống được xác định như sau:

| STT | Đối tượng | Vai trò đối với hệ thống | Phạm vi thao tác dự kiến |
| :-: | :--- | :--- | :--- |
| 1 | **Giảng viên giảng dạy** | Người dùng chính (Primary User) | Đăng nhập hệ thống; mở/đóng buổi điểm danh; thực hiện hoặc giám sát phiên điểm danh bằng khuôn mặt/vân tay; xem, điều chỉnh ngoại lệ có lý do và xuất báo cáo chuyên cần của lớp phụ trách. |
| 2 | **Quản trị viên hệ thống / Bộ phận quản lý đào tạo** | Quản trị và vận hành dữ liệu | Quản lý tài khoản và phân quyền người dùng; quản lý danh mục môn học, lớp học phần, hồ sơ sinh viên; quản lý đăng ký/cập nhật dữ liệu sinh trắc học mẫu; cấu hình tham số hệ thống và theo dõi nhật ký vận hành. |
| 3 | **Sinh viên** | Đối tượng được điểm danh (End Subject) | Tham gia đăng ký dữ liệu khuôn mặt và vân tay mẫu (có sự đồng ý); thực hiện điểm danh bằng khuôn mặt hoặc xác thực vân tay tại buổi học. *(Ghi chú: Việc cấp tài khoản đăng nhập cổng tự phục vụ cho sinh viên hiện chưa được xác nhận — xem Mục 5 và Mục 8).* |

### 1.5. Bối cảnh và lý do thực hiện

Trong môi trường giáo dục đại học, điểm danh chuyên cần là nghiệp vụ bắt buộc ở mỗi buổi học nhằm làm căn cứ đánh giá ý thức học tập và phục vụ công tác quản lý đào tạo. Tuy nhiên, phương thức điểm danh truyền thống (gọi tên trực tiếp, ký danh sách giấy hoặc nhập bảng tính thủ công) bộc lộ các hạn chế đã được nhóm nhận diện trong `01_tong_quan_va_muc_tieu.md`:

- **Tốn thời gian giảng dạy:** Việc gọi tên hoặc chuyển danh sách ký tên đầu giờ làm giảm thời lượng truyền đạt kiến thức thực tế, đặc biệt ở các lớp có sĩ số lớn.
- **Nguy cơ gian lận chuyên cần:** Tình trạng nhờ bạn điểm danh hộ hoặc ký thay làm sai lệch dữ liệu đánh giá.
- **Dữ liệu phân tán, khó đối chiếu:** Hồ sơ giấy hoặc tệp bảng tính rời rạc dễ thất lạc, sai sót khi nhập liệu và mất nhiều công sức tổng hợp.
- **Hạn chế trong cảnh báo sớm:** Khó thống kê nhanh tỷ lệ vắng theo sinh viên, theo lớp và theo thời gian để phát hiện kịp thời sinh viên có nguy cơ vi phạm quy chế chuyên cần.

Trong bối cảnh các thư viện nhận dạng khuôn mặt mã nguồn mở và cảm biến vân tay phổ thông ngày càng dễ tiếp cận về mặt kỹ thuật và chi phí, việc kết hợp cả hai phương thức sinh trắc học giúp khắc phục điểm yếu đơn lẻ của từng công nghệ và phù hợp để triển khai nghiên cứu, thử nghiệm trong khuôn khổ đồ án NCKH của nhóm `nhom4-66httt1`.

---

## 2. Mục tiêu dự án

### 2.1. Mục tiêu tổng quát

Xây dựng và triển khai thử nghiệm một hệ thống quản lý điểm danh sinh viên tự động kết hợp công nghệ nhận dạng khuôn mặt và xác thực vân tay, đáp ứng yêu cầu điểm danh nhanh chóng, chính xác, hạn chế điểm danh hộ và số hóa quy trình theo dõi chuyên cần trong phạm vi lớp học thử nghiệm.

### 2.2. Các mục tiêu cụ thể (SMART)

Bảng dưới đây tổng hợp 05 mục tiêu cụ thể (MT1–MT5) theo chuẩn SMART được kế thừa từ tài liệu `01_tong_quan_va_muc_tieu.md`. *(Lưu ý: Các ngưỡng định lượng là chỉ số đề xuất ban đầu của nhóm, có thể được hiệu chỉnh sau giai đoạn khảo sát thực tế và theo góp ý của giảng viên hướng dẫn).*

| Mã | Mục tiêu | S – Cụ thể (Specific) | M – Đo lường được (Measurable) | A – Khả thi (Achievable) | R – Phù hợp (Relevant) | T – Thời hạn (Time-bound) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **MT1** | Nhận diện khuôn mặt để điểm danh | Xây dựng module nhận diện khuôn mặt sinh viên từ ảnh hoặc luồng camera và đối chiếu với hồ sơ đã đăng ký | Độ chính xác nhận diện đạt từ **≥ 90%** trên tập dữ liệu kiểm thử của nhóm *(chỉ số đề xuất)* | Sử dụng thư viện nhận diện khuôn mặt mã nguồn mở phù hợp năng lực nhóm | Giải quyết trực tiếp bài toán điểm danh nhanh, không chạm và chống điểm danh hộ | Hoàn thành trước giai đoạn kiểm thử tổng thể (dự kiến Tuần 8) |
| **MT2** | Xác thực vân tay | Tích hợp thiết bị đọc vân tay (hoặc cơ chế mô phỏng dự phòng khi phát triển) làm phương án xác thực thứ hai | Tỷ lệ xác thực thành công đạt từ **≥ 95%** đối với mẫu vân tay đã đăng ký *(chỉ số đề xuất)* | Sử dụng module đọc vân tay phổ thông có SDK hỗ trợ | Bổ sung phương án tin cậy khi nhận diện khuôn mặt gặp điều kiện bất lợi | Hoàn thành song song hoặc ngay sau MT1 (dự kiến Tuần 8) |
| **MT3** | Quản lý dữ liệu điểm danh | Thiết kế cơ sở dữ liệu tập trung và chức năng lưu trữ, tra cứu, thống kê, xuất báo cáo điểm danh | Mỗi lượt điểm danh lưu đủ thông tin (sinh viên, lớp, buổi học, thời gian, phương thức, trạng thái); xuất được báo cáo theo lớp và buổi | Sử dụng hệ quản trị CSDL quan hệ quen thuộc với nhóm | Thay thế sổ điểm danh giấy, chuẩn hóa tra cứu và tổng hợp chuyên cần | Hoàn thành trước giai đoạn kiểm thử tổng thể (dự kiến Tuần 8) |
| **MT4** | Giao diện sử dụng | Xây dựng giao diện trực quan cho giảng viên và quản trị viên | Hoàn thành đầy đủ luồng nghiệp vụ cốt lõi: đăng nhập, quản lý danh mục, mở buổi điểm danh, nhận diện/xác thực, xem và xuất báo cáo | Nhóm có thành viên DEV phụ trách giao diện và backend | Giúp giảng viên và quản trị viên thao tác thuận tiện, không cần kiến thức kỹ thuật | Hoàn thành trước giai đoạn kiểm thử tổng thể (dự kiến Tuần 8) |
| **MT5** | Kiểm thử và chạy thử nghiệm | Thực hiện kiểm thử chức năng, kiểm thử độ chính xác sinh trắc học và chạy thử với nhóm sinh viên mẫu | Có bộ kịch bản kiểm thử (Test Cases), báo cáo kết quả kiểm thử và biên bản chạy thử với tối thiểu **01 lớp hoặc nhóm sinh viên mẫu** | Nhóm có thành viên QA chuyên trách kiểm thử và chuẩn bị dữ liệu | Đảm bảo chất lượng phần mềm và tính khách quan trước khi nghiệm thu | Hoàn thành trước thời điểm nộp bài cuối học phần (dự kiến Tuần 10–12) |

### 2.3. Kết quả mong đợi

Khi hoàn thành dự án, các giá trị và kết quả kỳ vọng đạt được gồm:

1. **Về mặt sản phẩm kỹ thuật:** Một hệ thống phần mềm thử nghiệm hoạt động ổn định trong môi trường demo/phòng học mẫu, tích hợp được đồng thời hai kênh sinh trắc học (khuôn mặt và vân tay) vào cùng một quy trình điểm danh và lưu trữ tập trung.
2. **Về mặt nghiệp vụ:** Rút ngắn đáng kể thời gian điểm danh so với gọi tên/ký giấy thủ công, giảm thiểu tình trạng điểm danh hộ và cung cấp báo cáo chuyên cần tức thời theo buổi học, lớp học phần và từng sinh viên.
3. **Về mặt học thuật và quản lý dự án:** Hoàn thiện bộ hồ sơ quản lý dự án chuẩn mực theo yêu cầu học phần QLDACNTT (từ khởi tạo, xác định phạm vi, lập kế hoạch WBS/tiến độ, quản lý rủi ro đến kiểm thử và báo cáo tổng kết), làm nền tảng cho đề tài NCKH của nhóm.

---

## 3. Mô tả phạm vi sản phẩm (Product Scope)

Phạm vi sản phẩm mô tả các phân hệ chức năng và đặc tính kỹ thuật dự kiến của phần mềm cần xây dựng. Do tài liệu Đặc tả yêu cầu phần mềm (SRS) chưa được lập, các mô tả chi tiết dưới đây đóng vai trò **khung phạm vi chức năng chuẩn bị cho giai đoạn phân tích thiết kế** và chỉ được xem là cam kết xây dựng khi nằm trong ranh giới đã thống nhất.

### 3.1. Phân hệ Quản lý sinh viên

- Quản lý hồ sơ thông tin cơ bản của sinh viên: Mã sinh viên (MSV – định danh duy nhất), họ và tên, lớp sinh hoạt, email, trạng thái theo học (đang học / tạm ngưng hoặc không hoạt động).
- Hỗ trợ tìm kiếm, lọc sinh viên theo mã sinh viên, họ tên hoặc lớp sinh hoạt; hỗ trợ thêm mới, cập nhật, vô hiệu hóa bản ghi *(đề xuất hỗ trợ nhập danh sách sinh viên hàng loạt từ tệp CSV/Excel để giảm nhập liệu thủ công)*.
- Quản lý liên kết hồ sơ sinh viên với **dữ liệu sinh trắc học**:
  - Ghi nhận trạng thái đã đăng ký mẫu khuôn mặt (số lượng ảnh/vector đặc trưng, ngày cập nhật).
  - Ghi nhận trạng thái đã đăng ký mẫu vân tay (mã định danh mẫu vân tay gắn với sinh viên).
  - Ghi nhận trạng thái xác nhận đồng thuận thu thập dữ liệu sinh trắc học phục vụ nghiên cứu/điểm danh.

### 3.2. Phân hệ Quản lý lớp học và môn học

- **Quản lý môn học / học phần:** Mã môn học, tên môn học, số tín chỉ *(tùy chọn)*, mô tả ngắn.
- **Quản lý lớp học phần:** Mã lớp học phần, môn học tương ứng, học kỳ/năm học, giảng viên phụ trách chính, phòng học/lịch học dự kiến *(thông tin tham khảo)*.
- **Quản lý danh sách sinh viên của lớp học phần:** Gán hoặc gỡ sinh viên vào lớp học phần; đảm bảo một sinh viên có thể thuộc nhiều lớp học phần khác nhau nhưng không bị trùng lặp trong cùng một lớp.

### 3.3. Phân hệ Quản lý tài khoản và phân quyền

- **Xác thực người dùng hệ thống:** Đăng nhập bằng tên tài khoản/email và mật khẩu (mật khẩu lưu dưới dạng băm an toàn); đăng xuất; đổi mật khẩu.
- **Phân quyền theo vai trò (RBAC):** Dự kiến hỗ trợ 02 vai trò vận hành chính theo `01_tong_quan_va_muc_tieu.md`:
  - **Quản trị viên (Admin):** Toàn quyền quản lý tài khoản, danh mục môn học/lớp học, hồ sơ sinh viên, cấu hình hệ thống, thiết bị và xem nhật ký hệ thống.
  - **Giảng viên (Lecturer):** Chỉ thao tác trên các lớp học phần được phân công: quản lý buổi học, thực hiện phiên điểm danh, xem/cập nhật ngoại lệ kết quả điểm danh và xuất báo cáo chuyên cần của lớp mình.
- *(Đề xuất cần xác nhận: Sinh viên không cấp tài khoản đăng nhập hệ thống ở phiên bản này mà được định danh trực tiếp qua MSV và dữ liệu sinh trắc học khi điểm danh — xem Mục 8).*

### 3.4. Phân hệ Quản lý buổi học

- Cho phép giảng viên (hoặc quản trị viên hỗ trợ) tạo, xem, chỉnh sửa hoặc hủy buổi học gắn với một lớp học phần cụ thể.
- Mỗi buổi học quản lý các thuộc tính cốt lõi: Ngày học, khung giờ bắt đầu – kết thúc, trạng thái buổi học (Chưa mở / Đang mở điểm danh / Đã đóng), ghi chú buổi học.
- Quy định cơ chế **phiên điểm danh**:
  - Chỉ khi buổi học ở trạng thái *Đang mở điểm danh*, hệ thống mới cho phép ghi nhận lượt điểm danh tự động từ camera hoặc đầu đọc vân tay.
  - *(Đề xuất nghiệp vụ)* Hỗ trợ thiết lập ngưỡng thời gian tính "Có mặt đúng giờ" và "Đi muộn" (ví dụ: sau X phút kể từ lúc mở buổi học) để giảng viên cấu hình linh hoạt.

### 3.5. Phân hệ Điểm danh bằng nhận dạng khuôn mặt

- **Đăng ký mẫu khuôn mặt (Enrollment):** Cho phép thu nhận ảnh chân dung (từ camera trực tiếp hoặc tải lên từ tập ảnh mẫu đã thu thập có kiểm soát), phát hiện khuôn mặt, kiểm tra điều kiện hợp lệ (đủ rõ, một khuôn mặt trong khung hình) và trích xuất vector đặc trưng (face embedding) để lưu trữ.
- **Nhận dạng và điểm danh (Recognition & Check-in):**
  - Thu nhận luồng hình ảnh từ camera tại buổi học đang mở.
  - Phát hiện khuôn mặt trong khung hình, trích xuất đặc trưng và so khớp với tập đặc trưng của các sinh viên thuộc danh sách lớp học phần đó (giảm không gian tìm kiếm và tăng độ chính xác).
  - So sánh độ tương đồng với ngưỡng tin cậy cấu hình trước:
    - Nếu đạt ngưỡng: Hiển thị thông tin sinh viên vừa nhận diện (MSV, Họ tên, thời gian, độ tin cậy) và tự động ghi nhận kết quả điểm danh với phương thức `Khuôn mặt`.
    - Nếu sinh viên đã được ghi nhận trong cùng buổi học: Tránh ghi trùng bản ghi điểm danh (hiển thị thông báo đã điểm danh).
    - Nếu không nhận diện được hoặc độ tin cậy thấp dưới ngưỡng: Thông báo chưa xác định và gợi ý chuyển sang bước xác thực bằng vân tay.

### 3.6. Phân hệ Xác thực bằng vân tay

- **Đăng ký mẫu vân tay (Enrollment):** Giao tiếp với thiết bị đọc vân tay qua SDK để thu nhận mẫu vân tay (thường lấy mẫu 2–3 lần để đảm bảo chất lượng tạo template theo cơ chế chuẩn của đầu đọc), liên kết template/ID vân tay với đúng hồ sơ sinh viên.
- **Xác thực khi điểm danh (Verification / Identification):**
  - Cho phép sinh viên đặt tay lên thiết bị đọc vân tay trong thời gian buổi học đang mở.
  - Đối chiếu dấu vân tay thu được với dữ liệu vân tay của sinh viên trong lớp (so khớp 1-N trong phạm vi lớp học hoặc 1-1 sau khi nhập/chọn MSV nếu phần cứng yêu cầu — tùy thuộc khả năng SDK thiết bị nhóm lựa chọn).
  - Nếu khớp: Ghi nhận kết quả điểm danh với phương thức `Vân tay`.
- **Chế độ mô phỏng dự phòng (Fallback / Simulation Mode – Đề xuất kỹ thuật):** Nhằm xử lý rủi ro chậm có thiết bị đọc vân tay thật như đã nêu trong `01_tong_quan_va_muc_tieu.md`, phân hệ được thiết kế theo hướng trừu tượng hóa giao diện phần cứng để có thể chạy chế độ mô phỏng trong giai đoạn phát triển/kiểm thử đơn vị trước khi ghép nối thiết bị thật.

### 3.7. Phân hệ Theo dõi và quản lý kết quả điểm danh

- Hiển thị bảng trạng thái điểm danh theo thời gian thực trong buổi học và lịch sử sau khi kết thúc buổi học.
- Mỗi bản ghi kết quả điểm danh lưu tối thiểu các trường thông tin theo MT3: Sinh viên, Lớp học phần, Buổi học, Thời gian điểm danh, Trạng thái (Có mặt / Đi muộn / Vắng mặt / Có phép – *đề xuất*), Phương thức ghi nhận (`Khuôn mặt`, `Vân tay`, hoặc `Thủ công`).
- Cho phép tìm kiếm, lọc kết quả theo buổi học, theo trạng thái, theo phương thức điểm danh hoặc theo tên/MSV.
- **Cập nhật ngoại lệ có kiểm soát:** Cho phép giảng viên chỉnh sửa thủ công trạng thái điểm danh trong trường hợp bất khả kháng (sinh viên hỏng/trầy vân tay đồng thời không nhận diện được khuôn mặt, hoặc xin phép vắng) kèm lý do chỉnh sửa và lưu vết người thực hiện, thời điểm chỉnh sửa.

### 3.8. Phân hệ Thống kê và báo cáo

- **Thống kê theo buổi học:** Tổng sĩ số lớp, số lượng có mặt, đi muộn, vắng mặt, tỷ lệ chuyên cần (%) của buổi học và phân bố theo phương thức điểm danh (khuôn mặt vs vân tay).
- **Thống kê theo lớp học phần và từng sinh viên:** Tổng hợp số buổi có mặt/muộn/vắng của từng sinh viên qua toàn bộ các buổi đã diễn ra; tính tỷ lệ chuyên cần tích lũy.
- **Cảnh báo chuyên cần *(Đề xuất)*:** Đánh dấu trực quan trên giao diện các sinh viên có số buổi vắng vượt ngưỡng cảnh báo cấu hình (ví dụ: vắng từ 20% số buổi trở lên).
- **Xuất báo cáo:** Xuất bảng điểm danh chi tiết theo buổi hoặc bảng tổng hợp chuyên cần theo lớp học phần ra tệp dữ liệu phổ biến *(đề xuất định dạng Excel `.xlsx` hoặc `.csv`, và/hoặc `.pdf` phục vụ lưu trữ/in ấn)*.

### 3.9. Các chức năng quản trị hệ thống

- Quản lý tài khoản giảng viên và quản trị viên (tạo, sửa, khóa/mở khóa, đặt lại mật khẩu).
- Cấu hình tham số hệ thống: ngưỡng tin cậy nhận dạng khuôn mặt, khoảng thời gian cho phép điểm danh/tính đi muộn mặc định, ngưỡng cảnh báo vắng.
- Kiểm tra trạng thái kết nối và cấu hình cơ bản thiết bị ngoại vi (camera đang dùng, cổng kết nối/SDK đầu đọc vân tay).
- Xem nhật ký thao tác quan trọng (Audit Log): đăng nhập, tạo/xóa dữ liệu sinh trắc học, chỉnh sửa thủ công kết quả điểm danh, thay đổi cấu hình.
- Hỗ trợ cơ chế bảo vệ và sao lưu dữ liệu cơ bản (mã hóa hoặc lưu ở dạng vector đặc trưng đối với dữ liệu sinh trắc học, hạn chế xuất thô dữ liệu nhạy cảm).

### 3.10. Tổng hợp ma trận phạm vi chức năng sản phẩm

| Mã phân hệ | Tên phân hệ | Mức độ ưu tiên | Căn cứ xác nhận trong hồ sơ nhóm |
| :-: | :--- | :---: | :--- |
| **P1** | Quản lý sinh viên (gồm liên kết sinh trắc học) | Bắt buộc (Core) | Đã nêu tại MT4 & Mục 4 của `01_tong_quan_va_muc_tieu.md` |
| **P2** | Quản lý lớp học và môn học | Bắt buộc (Core) | Đã nêu tại MT3, MT4 & Mục 5.1 của `01_tong_quan_va_muc_tieu.md` |
| **P3** | Quản lý tài khoản và phân quyền | Bắt buộc (Core) | Đã nêu tại MT4 (đăng nhập cho GV & QTV) |
| **P4** | Quản lý buổi học | Bắt buộc (Core) | Cần thiết để thực hiện điểm danh theo buổi (MT3) |
| **P5** | Điểm danh bằng nhận dạng khuôn mặt | Bắt buộc (Core) | Đã nêu tại MT1 & Mục 4 của `01_tong_quan_va_muc_tieu.md` |
| **P6** | Xác thực bằng vân tay | Bắt buộc (Core) | Đã nêu tại MT2 & Mục 4 của `01_tong_quan_va_muc_tieu.md` |
| **P7** | Theo dõi và quản lý kết quả điểm danh | Bắt buộc (Core) | Đã nêu tại MT3 & MT4 của `01_tong_quan_va_muc_tieu.md` |
| **P8** | Thống kê và báo cáo | Bắt buộc (Core) | Đã nêu tại MT3 & MT4 (xem và xuất báo cáo) |
| **P9** | Các chức năng quản trị hệ thống | Bắt buộc (Core) / Mở rộng có chọn lọc | Cấu hình, tài khoản là Core; Audit Log/cảnh báo chi tiết là *Đề xuất* |

---

## 4. Phạm vi dự án (Project Scope)

### 4.1. Phân biệt Phạm vi sản phẩm và Phạm vi dự án

| Tiêu chí | Phạm vi sản phẩm (Product Scope) | Phạm vi dự án (Project Scope) |
| :--- | :--- | :--- |
| **Khái niệm** | Tập hợp các tính năng, phân hệ chức năng và đặc tính chất lượng mà hệ thống phần mềm điểm danh phải sở hữu (đã mô tả ở Mục 3). | Toàn bộ công việc quản lý, phân tích, thiết kế, lập trình, kiểm thử, thu thập dữ liệu mẫu và lập tài liệu mà nhóm `nhom4-66httt1` phải thực hiện để bàn giao thành công sản phẩm và hồ sơ học phần. |
| **Câu hỏi trả lời** | *Hệ thống sẽ làm được gì?* | *Nhóm dự án phải làm những việc gì để tạo ra và bàn giao hệ thống đó?* |
| **Thước đo đánh giá** | Đối chiếu với yêu cầu nghiệp vụ (SRS) và tiêu chí nghiệm thu sản phẩm (MT1–MT5). | Đối chiếu với Kế hoạch quản lý dự án (WBS, tiến độ, danh mục sản phẩm bàn giao và tiêu chí học phần). |

### 4.2. Các công việc nhóm thực hiện (In-Scope Work)

Nhóm `nhom4-66httt1` chịu trách nhiệm thực hiện đầy đủ các nhóm công việc sau:

1. **Khởi tạo và Lập kế hoạch dự án:**
   - Thành lập nhóm, phân vai (PM, BA, DEV, QA), thiết lập kho lưu trữ theo chuẩn `README.md`.
   - Xây dựng Tài liệu tổng quan và mục tiêu (`01_tong_quan_va_muc_tieu.md`), Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`), Tôn chỉ dự án (Project Charter – *nếu bổ sung*), WBS, biểu đồ tiến độ (Gantt), kế hoạch nhân lực/chi phí, ma trận RACI và Sổ đăng ký rủi ro (Risk Register).
2. **Khảo sát và Phân tích yêu cầu nghiệp vụ:**
   - Khảo sát quy trình điểm danh thực tế tại lớp học; chốt các giả định kỹ thuật và nghiệp vụ.
   - Viết tài liệu đặc tả yêu cầu (SRS), mô tả Use Case, sơ đồ luồng nghiệp vụ.
3. **Thiết kế hệ thống và Cơ sở dữ liệu:**
   - Thiết kế kiến trúc tổng thể hệ thống (tích hợp AI/CV, SDK phần cứng vân tay, Backend, Frontend).
   - Thiết kế mô hình thực thể kết hợp (ERD), cấu trúc bảng CSDL, giao diện mẫu (Wireframe/Mockup) và thiết kế bảo mật lưu trữ đặc trưng sinh trắc học.
4. **Chuẩn bị dữ liệu mẫu và Thiết lập môi trường phát triển:**
   - Thu thập bộ dữ liệu ảnh khuôn mặt và mẫu vân tay thử nghiệm từ các thành viên/nhóm sinh viên mẫu trên nguyên tắc tự nguyện và bảo mật thông tin.
   - Thiết lập môi trường lập trình, tích hợp camera và đầu đọc vân tay (hoặc mô-đun mô phỏng song song).
5. **Phát triển và Tích hợp phần mềm:**
   - Lập trình module nhận dạng khuôn mặt, module xác thực vân tay, Backend/API, Cơ sở dữ liệu và Giao diện người dùng.
   - Tích hợp liên thông các module và rà soát (code review), tối ưu hiệu năng.
6. **Kiểm thử và Chạy thử nghiệm:**
   - Lập kế hoạch kiểm thử, viết kịch bản kiểm thử (Test Cases) chức năng và phi chức năng.
   - Đánh giá độ chính xác nhận dạng khuôn mặt (mục tiêu đề xuất ≥ 90%) và tỷ lệ xác thực vân tay (mục tiêu đề xuất ≥ 95%).
   - Tổ chức chạy thử nghiệm với tối thiểu 01 lớp hoặc nhóm sinh viên mẫu; ghi nhận lỗi, sửa lỗi và lập biên bản chạy thử.
7. **Hoàn thiện tài liệu và Bàn giao đồ án:**
   - Biên soạn tài liệu hướng dẫn cài đặt, khởi chạy và hướng dẫn sử dụng.
   - Tổng hợp báo cáo đồ án, slide thuyết trình, chuẩn bị demo và nộp bài qua Pull Request đúng quy chuẩn nhánh `nhom4-66httt1`.

### 4.3. Các giai đoạn phát triển dự kiến

Lộ trình dưới đây được đồng bộ với Mục 3.3 của tài liệu `01_tong_quan_va_muc_tieu.md` *(số tuần là dự kiến và có thể điều chỉnh theo lịch học phần thực tế của giảng viên)*:

| Giai đoạn | Thời gian dự kiến | Hoạt động chính | Vai trò chủ trì / phối hợp |
| :--- | :---: | :--- | :--- |
| **Giai đoạn 1: Khởi tạo & Lập phạm vi** | Tuần 1–2 | Xác định bài toán, mục tiêu, phạm vi dự án (Task 01), lập kế hoạch sơ bộ và phân công vai trò nhóm | PM chủ trì; BA phối hợp; cả nhóm thống nhất |
| **Giai đoạn 2: Phân tích & Thiết kế** | Tuần 3–4 | Khảo sát yêu cầu, chốt công nghệ & phần cứng, viết đặc tả yêu cầu, thiết kế kiến trúc, UI và CSDL | BA chủ trì phân tích; DEV chủ trì thiết kế kỹ thuật; QA rà soát tính kiểm thử |
| **Giai đoạn 3: Xây dựng & Tích hợp** | Tuần 5–8 | Thu thập dữ liệu mẫu có đồng thuận; phát triển module khuôn mặt, vân tay, backend/CSDL và giao diện; tích hợp hệ thống | DEV chủ trì lập trình; QA chuẩn bị test data & test cases; BA hỗ trợ làm rõ nghiệp vụ |
| **Giai đoạn 4: Kiểm thử & Chạy thử nghiệm** | Tuần 9–10 | Thực thi kiểm thử chức năng, kiểm thử độ chính xác, sửa lỗi, tối ưu và chạy thử với nhóm sinh viên mẫu | QA chủ trì kiểm thử; DEV sửa lỗi; cả nhóm tham gia chạy thử |
| **Giai đoạn 5: Hoàn thiện & Bàn giao** | Tuần 11–12 | Hoàn thiện tài liệu HDSD, báo cáo tổng kết đồ án, slide thuyết trình, đóng gói kho lưu trữ và nghiệm thu | BA viết HDSD; PM tổng hợp báo cáo & nộp bài; cả nhóm bảo vệ/demo |

### 4.4. Hạng mục bàn giao ở mức dự án

Ở cấp độ quản lý dự án, toàn bộ đầu ra của nhóm được tổ chức theo cấu trúc thư mục quy chuẩn của học phần trong `nhom4-66httt1/` (gồm hồ sơ quản lý dự án, bộ tài liệu kỹ thuật/kiểm thử/hướng dẫn sử dụng, cơ sở dữ liệu, mã nguồn ứng dụng thử nghiệm và báo cáo tổng kết đồ án). Chi tiết từng sản phẩm bàn giao được quy định cụ thể tại **Mục 6**.

---

## 5. Ngoài phạm vi dự án (Out of Scope)

Để kiểm soát rủi ro phình to phạm vi (Scope Creep) trong quỹ thời gian học phần có hạn, các hạng mục dưới đây được xác định rõ là **nằm ngoài phạm vi thực hiện** của dự án, trừ khi có yêu cầu thay đổi (Change Request) được nhóm và giảng viên hướng dẫn phê duyệt chính thức.

### 5.1. Các chức năng không được triển khai

1. **Tích hợp cổng thông tin/ứng dụng di động riêng cho sinh viên (Mobile App Native):** Không xây dựng ứng dụng iOS/Android cài đặt riêng cho sinh viên tự điểm danh từ xa hay theo dõi lịch học cá nhân trên điện thoại.
2. **Điểm danh tự động diện rộng qua hệ thống camera giám sát (CCTV) hành lang/toàn phòng học:** Hệ thống tập trung nhận dạng qua camera đặt tại điểm check-in/bàn giảng viên theo phiên điểm danh, không xử lý bài toán theo dõi hành vi, cảm xúc hay đếm người liên tục suốt buổi học.
3. **Chống giả mạo sinh trắc học chuyên sâu cấp công nghiệp (3D Liveness / Anti-Spoofing phần cứng chuyên dụng):** Không triển khai các cơ chế phần cứng hồng ngoại/độ sâu 3D chuyên dụng nếu không có thiết bị hỗ trợ *(chỉ áp dụng kiểm tra cơ bản ở mức phần mềm nếu điều kiện kỹ thuật cho phép – đề xuất)*.
4. **Nghiệp vụ ngoài điểm danh lớp học:** Không bao gồm chấm công cán bộ/giảng viên, tính điểm rèn luyện, xét học bổng, quản lý học phí hay cảnh báo học vụ cấp trường.
5. **Thông báo tự động qua SMS / Zalo / Hệ thống gửi Email hàng loạt quy mô lớn:** Không tích hợp các dịch vụ nhắn tin trả phí hoặc hạ tầng thông báo đa kênh tự động cho phụ huynh/sinh viên.

### 5.2. Những công việc không thuộc trách nhiệm của nhóm

1. **Mua sắm, thi công và lắp đặt hạ tầng phần cứng cố định tại giảng đường:** Nhóm chỉ sử dụng thiết bị phục vụ phát triển, kiểm thử và demo trong phạm vi đề tài; không chịu trách nhiệm trang bị camera hay máy quét vân tay hàng loạt cho các phòng học thực tế của nhà trường.
2. **Triển khai vận hành chính thức (Production Rollout) và bảo trì thương mại sau học phần:** Không chịu trách nhiệm thuê máy chủ cloud dài hạn, trực hỗ trợ kỹ thuật 24/7 hay vận hành chính thức cho toàn trường sau khi kết thúc học phần.
3. **Xử lý tranh chấp hành chính hoặc ban hành quy chế đào tạo:** Hệ thống chỉ cung cấp dữ liệu và công cụ hỗ trợ giảng viên; quyết định xử lý kỷ luật hay đánh giá học phần vẫn thuộc thẩm quyền của giảng viên và nhà trường.

### 5.3. Giới hạn về thiết bị và tích hợp bên ngoài

1. **Không tích hợp trực tiếp với hệ thống quản lý đào tạo / LMS / ERP / SSO (Single Sign-On) hiện có của nhà trường:** Dữ liệu môn học, lớp học phần và sinh viên được quản lý độc lập trong CSDL của hệ thống (hoặc nhập từ tệp dữ liệu mẫu), không kết nối API trực tiếp tới hệ thống nội bộ của trường do giới hạn quyền truy cập và bảo mật.
2. **Không tích hợp hệ thống kiểm soát ra vào tòa nhà (cửa từ, barrier, thẻ từ RFID/NFC):** Hệ thống chỉ dùng cho điểm danh lớp học bằng khuôn mặt và vân tay.
3. **Giới hạn cấu hình phần cứng thử nghiệm:** Hệ thống được thiết kế để vận hành thử nghiệm trên môi trường máy tính cá nhân / mạng cục bộ (localhost hoặc LAN thử nghiệm) với 01 camera kết nối trực tiếp và 01 thiết bị đọc vân tay USB phổ thông (hoặc bộ mô phỏng tương ứng), không cam kết tối ưu cho hệ thống phân tán đa điểm quy mô hàng nghìn truy cập đồng thời.

---

## 6. Sản phẩm bàn giao (Deliverables)

Tất cả sản phẩm bàn giao của nhóm phải được lưu trữ đúng vị trí trong thư mục `nhom4-66httt1/` theo quy chuẩn tại `README.md` và `danhsachnhom.md`.

| STT | Nhóm sản phẩm bàn giao | Mô tả chi tiết hạng mục | Định dạng / Vị trí dự kiến | Người phụ trách chính |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Hồ sơ quản lý dự án & Tài liệu phân tích yêu cầu** | - Danh sách nhóm & phân công (`danhsachnhom.md`)<br>- Tổng quan & mục tiêu (`01_tong_quan_va_muc_tieu.md`)<br>- Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`)<br>- WBS, kế hoạch tiến độ, quản lý rủi ro<br>- Tài liệu đặc tả yêu cầu phần mềm (SRS), đặc tả Use Case, luồng nghiệp vụ điểm danh | Markdown / `.docx` / `.pdf` / `.xlsx` trong `nhom4-66httt1/projects/...` hoặc `nhom4-66httt1/docs/` *(theo thống nhất cấu trúc thư mục của nhóm)* | **BA** (Nguyễn Thị Ngọc Khánh) & **PM** (Nguyễn Huy Hoàng) |
| **2** | **Tài liệu thiết kế hệ thống** | - Sơ đồ kiến trúc tổng thể (kết nối Camera, SDK Vân tay, Module AI, Backend, CSDL, Giao diện)<br>- Thiết kế CSDL mức quan niệm/logic/vật lý (ERD, Từ điển dữ liệu)<br>- Thiết kế luồng xử lý nhận dạng & bảo mật dữ liệu sinh trắc học<br>- Thiết kế giao diện mẫu (Wireframe/UI flow) | Markdown / `.pdf` / hình ảnh sơ đồ | **DEV** (Nguyễn Đăng Quyền, Nguyễn Duy Kiên) phối hợp **BA** |
| **3** | **Cơ sở dữ liệu** | - Tập lệnh khởi tạo lược đồ CSDL (DDL script)<br>- Dữ liệu danh mục mẫu (môn học, lớp, sinh viên, tài khoản thử nghiệm) phục vụ chạy demo và kiểm thử<br>- Hướng dẫn thiết lập và khôi phục CSDL | `.sql` / migration scripts trong `src/database/` | **DEV** (Nguyễn Duy Kiên, Nguyễn Đăng Quyền) |
| **4** | **Mã nguồn ứng dụng** | - Module nhận dạng khuôn mặt (đăng ký mẫu, trích xuất đặc trưng, nhận diện)<br>- Module xác thực vân tay (giao tiếp SDK đầu đọc hoặc giao diện mô phỏng)<br>- Backend xử lý nghiệp vụ, phân quyền và kết nối CSDL<br>- Mã nguồn sạch, tuân thủ `.gitignore` (không chứa `.env`, `node_modules/`, `venv/`, dữ liệu nhạy cảm) | Mã nguồn trong `src/backend/` *(và thư mục module AI/biometric tương ứng)* | **DEV** (Nguyễn Đăng Quyền, Nguyễn Duy Kiên) |
| **5** | **Giao diện hệ thống** | - Giao diện sử dụng dành cho Giảng viên và Quản trị viên đầy đủ các màn hình chức năng trong phạm vi (đăng nhập, quản lý sinh viên/lớp/buổi học, màn hình điểm danh trực tiếp, tra cứu & xuất báo cáo) | Mã nguồn trong `src/frontend/` (hoặc giao diện desktop tùy stack kỹ thuật đã chốt) | **DEV** (Nguyễn Duy Kiên, Nguyễn Đăng Quyền) |
| **6** | **Tài liệu kiểm thử** | - Kế hoạch kiểm thử (Test Plan)<br>- Bộ kịch bản kiểm thử (Test Cases) chức năng & phi chức năng<br>- Báo cáo kết quả kiểm thử (Test Report), kết quả đo độ chính xác khuôn mặt & tỷ lệ xác thực vân tay<br>- Biên bản chạy thử nghiệm với lớp/nhóm sinh viên mẫu | `.xlsx` / `.docx` / `.pdf` / `.md` | **QA** (Nguyễn Thùy Dương) |
| **7** | **Tài liệu hướng dẫn sử dụng & Báo cáo tổng kết** | - Tài liệu hướng dẫn cài đặt, cấu hình môi trường và khởi chạy mã nguồn (cập nhật cả trong `danhsachnhom.md` / `README.md` nhóm)<br>- Tài liệu hướng dẫn sử dụng cho Giảng viên, Quản trị viên và hướng dẫn sinh viên khi tham gia đăng ký/điểm danh<br>- Báo cáo tổng kết đồ án & Slide trình bày | `.md` / `.pdf` / `.pptx` | **BA** (Nguyễn Thị Ngọc Khánh) chủ trì HDSD; **Cả nhóm** hoàn thiện báo cáo tổng kết |

---

## 7. Các ràng buộc của dự án (Constraints)

| Nhóm ràng buộc | Mô tả chi tiết ràng buộc | Tác động đến phạm vi và kế hoạch |
| :--- | :--- | :--- |
| **1. Thời gian** | Dự án thực hiện trong khuôn khổ thời gian học phần QLDACNTT, lộ trình dự kiến gồm **12 tuần** (5 giai đoạn theo `01_tong_quan_va_muc_tieu.md`), có thể điều chỉnh theo lịch học phần thực tế của giảng viên. | Bắt buộc giới hạn phạm vi ở các tính năng cốt lõi (MVP); không thể mở rộng các tích hợp ngoài phạm vi hoặc tính năng phức tạp kéo dài thời gian. |
| **2. Nhân lực** | Nhóm gồm **05 thành viên** sinh viên lớp `66HTTT1` (01 PM, 01 BA, 01 QA, 02 DEV), mỗi thành viên phân bổ 20% đóng góp, làm việc bán thời gian song song với các học phần khác. | Cần phân công công việc rõ ràng (WBS/RACI), song song hóa giữa phát triển module sinh trắc học, giao diện và chuẩn bị kiểm thử. |
| **3. Công nghệ** | Ưu tiên sử dụng thư viện nhận dạng khuôn mặt mã nguồn mở, SDK phổ thông của thiết bị đọc vân tay, hệ quản trị CSDL và ngôn ngữ/framework mà đội ngũ DEV có thể làm chủ trong thời gian ngắn *(công nghệ cụ thể chưa được chốt chính thức)*. | Tránh lựa chọn công nghệ quá mới, ít tài liệu hoặc tự huấn luyện mô hình AI từ đầu (from scratch) gây vượt thời gian và nguồn lực. |
| **4. Thiết bị phần cứng** | Phụ thuộc vào khả năng tiếp cận camera (webcam/USB camera) và thiết bị đọc vân tay vật lý có SDK tương thích; nhóm có thể đối mặt rủi ro chậm có hoặc thiếu thiết bị vân tay (`01_tong_quan_va_muc_tieu.md`). | Cần chốt thiết bị sớm ở Giai đoạn 2; thiết kế kiến trúc module vân tay cho phép mô phỏng để không làm tắc nghẽn tiến độ lập trình và kiểm thử logic. |
| **5. Dữ liệu & Quyền riêng tư** | Ảnh khuôn mặt và mẫu vân tay là **dữ liệu sinh trắc học cá nhân nhạy cảm**: chỉ được thu thập khi có sự đồng ý của người tham gia thử nghiệm; lưu trữ ở dạng đặc trưng (embedding/template) hoặc mã hóa; hạn chế quyền truy cập và **tuyệt đối không đưa dữ liệu sinh trắc học thật lên kho lưu trữ GitHub công khai**. | Giới hạn quy mô tập dữ liệu ở mức phục vụ kiểm thử và chạy thử mẫu; cần quy trình thu thập có đồng thuận và cơ chế xóa/ẩn dữ liệu mẫu sau nghiệm thu nếu người tham gia yêu cầu. |
| **6. Quy chuẩn học phần** | Tuân thủ nghiêm ngặt cấu trúc thư mục `nhom4-66httt1/`, quy tắc nhánh Git riêng `nhom4-66httt1`, quy tắc `.gitignore` và không chỉnh sửa tệp ngoài phạm vi nhóm theo `README.md`. | Mọi tài liệu và mã nguồn phải được chuẩn hóa định dạng, đặt đúng đường dẫn trước khi tạo Pull Request nộp bài. |

---

## 8. Các giả định của dự án (Assumptions)

Bảng dưới đây liệt kê các giả định được sử dụng để thiết lập phạm vi và lập kế hoạch ban đầu. Vì nhiều quyết định kỹ thuật và vận hành chưa được ghi nhận trong tài liệu phê duyệt chính thức của nhóm, **tất cả các giả định này cần được cả nhóm họp rà soát và xác nhận** ở Giai đoạn 1–2.

| Mã | Giả định của dự án | Hạng mục liên quan | Tác động nếu giả định không đúng | Trạng thái xác nhận |
| :-: | :--- | :--- | :--- | :---: |
| **GĐ-01** | **Kiến trúc ứng dụng triển khai dạng Web App cục bộ/nội bộ hoặc Desktop App** chạy trên máy trạm phục vụ trình diễn lớp học (chưa triển khai máy chủ Cloud công khai diện rộng). | Phạm vi sản phẩm, Công nghệ | Nếu triển khai phân tán đa phòng học qua Internet, cần bổ sung hạ tầng máy chủ, bảo mật truyền tải và cơ chế đồng bộ thiết bị ngoại vi (đầu đọc vân tay USB gắn máy trạm). | **Chưa xác nhận – Đề xuất nhóm chốt** |
| **GĐ-02** | **Đầu đọc vân tay vật lý được trang bị kịp thời** trong Giai đoạn 2–3 và có SDK/driver tương thích với hệ điều hành phát triển của nhóm (Windows 10/11 hoặc Linux). | Thiết bị phần cứng, MT2 | Nếu không có thiết bị thật kịp hạn, nhóm phải sử dụng hoàn toàn chế độ mô phỏng phần cứng vân tay khi demo và ghi rõ giới hạn trong báo cáo nghiệm thu. | **Chưa xác nhận – Cần chốt sớm** |
| **GĐ-03** | **Sinh viên không cần tài khoản đăng nhập riêng** vào hệ thống; sinh viên chỉ tương tác thông qua việc đăng ký mẫu sinh trắc học và thực hiện điểm danh trên thiết bị tại lớp. | Phân hệ Tài khoản & Phân quyền | Nếu giảng viên hướng dẫn yêu cầu có cổng thông tin cho sinh viên tự xem lịch sử chuyên cần hoặc tự đăng ký ảnh mẫu, phạm vi sản phẩm và khối lượng công việc DEV/QA sẽ tăng thêm. | **Chưa xác nhận – Đề xuất Out of Scope** |
| **GĐ-04** | **Dữ liệu sinh viên và lớp học mẫu do nhóm tự chuẩn bị hoặc nhập thủ công/CSV**, không phụ thuộc vào việc xin cấp dữ liệu thật hay API từ phòng đào tạo nhà trường. | Dữ liệu, Out of Scope | Nếu không có nguồn dữ liệu mẫu tự nguyện đủ lớn (ít nhất 1 nhóm/lớp sinh viên mẫu), việc đánh giá độ chính xác nhận dạng ở MT1, MT2 và MT5 sẽ thiếu tính thực tiễn. | **Chưa xác nhận – Đề xuất nhóm thống nhất** |
| **GĐ-05** | **Mỗi buổi học chỉ cần điểm danh một lượt xác nhận có mặt** (không bắt buộc điểm danh liên tục đầu giờ – cuối giờ để kiểm soát bỏ tiết giữa buổi). | Phân hệ Buổi học & Điểm danh | Nếu yêu cầu điểm danh 2 lần (Check-in và Check-out), cần bổ sung trạng thái và logic tổng hợp chuyên cần tương ứng. | **Chưa xác nhận – Đề xuất giữ ở mức Check-in** |
| **GĐ-06** | **Ngôn ngữ lập trình và Hệ quản trị CSDL** (ví dụ đề xuất: Python cho AI/CV + Web/API, PostgreSQL hoặc MySQL cho CSDL) phù hợp năng lực sẵn có của 02 thành viên DEV. | Công nghệ, Nhân lực | Nếu nhóm chọn công nghệ hoàn toàn mới với cả 02 DEV, thời gian học công nghệ có thể làm chậm mốc Tuần 5–8. | **Chưa xác nhận – DEV cần chốt** |
| **GĐ-07** | **Các thành viên duy trì ổn định tỷ lệ đóng góp (20%/người) và lịch họp tuần** trong suốt 12 tuần dự kiến của học phần. | Nhân lực, Tiến độ | Nếu thiếu hụt nhân sự hoặc chậm trễ giữa chừng, PM phải điều phối lại công việc hoặc đề xuất thu hẹp tính năng thứ yếu thông qua Change Request. | **Chưa xác nhận – Nhóm cam kết** |
| **GĐ-08** | **Khung thời gian thực tế của học phần đủ cho 12 tuần** hoặc điều chỉnh linh hoạt theo lịch giảng viên công bố mà không cắt giảm quá mức giai đoạn kiểm thử. | Thời gian, MT5 | Nếu lịch nộp bài cuối kỳ sớm hơn dự kiến 12 tuần, cần rút ngắn phạm vi tính năng mở rộng để giữ nguyên chất lượng kiểm thử lõi. | **Chưa xác nhận – Theo lịch GVHD** |

---

## 9. Tiêu chí nghiệm thu và đánh giá thành công

### 9.1. Tiêu chí nghiệm thu sản phẩm (Product Acceptance Criteria)

Hệ thống được xem là đạt yêu cầu nghiệm thu về mặt sản phẩm khi đáp ứng đầy đủ các tiêu chí sau *(lưu ý: các ngưỡng phần trăm kế thừa dưới dạng đề xuất từ `01_tong_quan_va_muc_tieu.md`)*:

| STT | Hạng mục kiểm chứng | Tiêu chí nghiệm thu cụ thể | Phương pháp kiểm chứng |
| :-: | :--- | :--- | :--- |
| **1** | **Chức năng quản lý nghiệp vụ** | Các phân hệ quản lý tài khoản, phân quyền (Admin/Giảng viên), sinh viên, lớp học phần, môn học, buổi học hoạt động đúng quy trình CRUD, đảm bảo toàn vẹn dữ liệu và phân quyền chặt chẽ. | Kiểm thử chức năng theo Test Cases của QA |
| **2** | **Độ chính xác nhận dạng khuôn mặt (MT1)** | Nhận diện đúng sinh viên qua camera/ảnh trên tập dữ liệu kiểm thử của nhóm với độ chính xác đạt **≥ 90%** *(ngưỡng đề xuất)*. Không ghi nhận trùng bản ghi trong cùng buổi học. | Kiểm thử đánh giá độ chính xác trên tập dữ liệu test (Confusion Matrix / Accuracy Report) |
| **3** | **Tỷ lệ xác thực vân tay (MT2)** | Xác thực thành công đạt **≥ 95%** *(ngưỡng đề xuất)* đối với vân tay đã đăng ký; hoạt động ổn định trong kịch bản dự phòng khi nhận dạng khuôn mặt thất bại. | Kiểm thử thực tế với thiết bị đọc vân tay (hoặc kết quả kiểm thử tích hợp theo kịch bản đã chốt) |
| **4** | **Quản lý kết quả & Báo cáo (MT3)** | Mỗi lượt điểm danh ghi nhận đầy đủ: Sinh viên, Lớp học phần, Buổi học, Thời gian, Trạng thái, Phương thức (`Khuôn mặt` / `Vân tay` / `Thủ công`). Xuất được báo cáo theo buổi và theo lớp học phần mà không sai lệch số liệu. | Kiểm thử đối chiếu CSDL và tệp báo cáo xuất ra |
| **5** | **Giao diện & Tính dễ sử dụng (MT4)** | Giảng viên và Quản trị viên thực hiện được toàn bộ luồng nghiệp vụ chính trên giao diện đồ họa mà không cần thao tác câu lệnh kỹ thuật; thông báo trạng thái rõ ràng khi điểm danh thành công/thất bại. | Kiểm thử giao diện & Đánh giá trải nghiệm khi chạy thử |
| **6** | **Chạy thử nghiệm thực tế (MT5)** | Hệ thống được chạy thử thành công với tối thiểu **01 lớp hoặc nhóm sinh viên mẫu**, có biên bản ghi nhận kết quả và phản hồi. | Biên bản chạy thử nghiệm (Pilot Test Report) |
| **7** | **Chất lượng phần mềm & Bảo mật cơ bản** | Không còn lỗi nghiêm trọng mức cản trở luồng chính (Blocker/Critical) chưa được xử lý; mật khẩu tài khoản được băm; dữ liệu sinh trắc học không lưu dưới dạng lộ lọt trái phép và không commit lên GitHub. | Báo cáo kiểm thử (Test Report) & Kiểm tra kho lưu trữ |

### 9.2. Tiêu chí nghiệm thu quản lý dự án và học phần

- Hoàn thành đầy đủ 07 nhóm sản phẩm bàn giao nêu tại **Mục 6** đúng thời hạn quy định của học phần.
- Tuân thủ 100% quy chuẩn kỹ thuật kho lưu trữ theo `README.md`: làm việc trên nhánh `nhom4-66httt1`, toàn bộ tệp đặt trong thư mục `nhom4-66httt1/`, đầy đủ `danhsachnhom.md`, không chứa tệp rác (`.env`, `node_modules/`, `venv/`...) và không ảnh hưởng thư mục của nhóm khác.
- Được **Giảng viên hướng dẫn (Đỗ Oanh Cường)** thẩm định, đánh giá đạt yêu cầu môn học Quản Lý Dự Án Công Nghệ Thông Tin.

### 9.3. Tiêu chí đánh giá thành công tổng thể

Dự án được đánh giá là **thành công toàn diện** khi đồng thời thỏa mãn 03 trụ cột:

1. **Đạt mục tiêu nghiệp vụ:** Giải quyết được các vấn đề của điểm danh thủ công đã nêu ở Mục 1.5 (rút ngắn thao tác điểm danh, chống điểm danh hộ nhờ kết hợp khuôn mặt và vân tay, dữ liệu tập trung dễ thống kê).
2. **Tuân thủ ràng buộc Phạm vi – Tiến độ – Chất lượng:** Không để xảy ra trễ hạn nộp bài học phần hoặc vỡ phạm vi (Scope Creep) không kiểm soát; kiểm soát tốt các rủi ro đã nhận diện.
3. **Sự phối hợp hiệu quả trong nhóm:** Các thành viên hoàn thành đúng vai trò PM/BA/DEV/QA, đóng góp công bằng và minh bạch trên hệ thống quản lý mã nguồn/tài liệu.

---

## 10. Các bên liên quan (Stakeholders)

### 10.1. Danh sách các bên liên quan

Danh sách được chuẩn hóa từ Mục 5.1 của `01_tong_quan_va_muc_tieu.md`, bổ sung góc độ quản lý giao tiếp và kỳ vọng đối với phạm vi dự án:

| STT | Bên liên quan | Phân loại | Vai trò trong dự án | Mối quan tâm / Kỳ vọng chính | Mức ảnh hưởng | Cách thức phối hợp & quản lý |
| :-: | :--- | :---: | :--- | :--- | :---: | :--- |
| **1** | **Giảng viên hướng dẫn học phần (Đỗ Oanh Cường)** | Bên ngoài nhóm / Bảo trợ học thuật | Hướng dẫn phương pháp, thẩm định phạm vi, đánh giá và nghiệm thu đồ án | Đúng quy chuẩn QLDA và cấu trúc Git/GitHub, đúng tiến độ, tính khoa học của tài liệu và chất lượng sản phẩm demo | **Cao** | Báo cáo tiến độ theo mốc học phần; xin ý kiến khi duyệt Scope Baseline và các Change Request lớn |
| **2** | **Nhóm dự án `nhom4-66httt1`** | Nội bộ dự án | Trực tiếp lập kế hoạch, phân tích, thiết kế, lập trình, kiểm thử và bàn giao dự án | Hoàn thành đúng phạm vi, đúng hạn, phân công công bằng, đạt điểm đánh giá tốt | **Cao** | Họp nhóm định kỳ hàng tuần; đồng bộ công việc qua nhánh `nhom4-66httt1` và kênh trao đổi nhóm |
| **3** | **Giảng viên giảng dạy (Người dùng chính)** | Người dùng cuối | Sử dụng hệ thống để mở buổi học, điểm danh và xem/xuất báo cáo chuyên cần | Thao tác nhanh gọn, nhận diện chính xác, dễ xử lý ngoại lệ và tra cứu số liệu | **Cao** | Khảo sát nhu cầu sử dụng; mời tham gia chạy thử và thu thập phản hồi cải thiện UI/UX |
| **4** | **Sinh viên (Đối tượng được điểm danh)** | Người dùng tương tác / Đối tượng dữ liệu | Cung cấp dữ liệu khuôn mặt, vân tay mẫu (tự nguyện) và thực hiện điểm danh khi chạy thử | Quy trình điểm danh nhanh, thuận tiện; được đảm bảo quyền riêng tư và an toàn dữ liệu sinh trắc học | **Trung bình** | Thông báo rõ mục đích sử dụng dữ liệu trước khi thu thập; thực hiện chạy thử nghiệm có hướng dẫn |
| **5** | **Quản trị viên hệ thống / Bộ phận quản lý đào tạo** | Người dùng quản trị | Quản lý hồ sơ sinh viên, lớp học, môn học, tài khoản và theo dõi dữ liệu tổng hợp | Dữ liệu nhất quán, dễ nhập/xuất, phân quyền rõ ràng, hệ thống ổn định | **Trung bình** | Thu thập yêu cầu về cấu trúc dữ liệu/báo cáo; cung cấp tài liệu hướng dẫn quản trị |
| **6** | **Nhà cung cấp thiết bị (Camera, Đầu đọc vân tay)** | Bên ngoài | Cung cấp phần cứng và tài liệu/SDK kết nối kỹ thuật | Thiết bị hoạt động ổn định, có driver/SDK rõ ràng và tương thích môi trường phát triển | **Thấp** | Rà soát kỹ thông số kỹ thuật & tài liệu SDK trước khi chọn thiết bị ở Giai đoạn 2 |

### 10.2. Cơ cấu nhân sự và vai trò trong nhóm dự án

Thông tin đồng bộ từ `danhsachnhom.md` và `01_tong_quan_va_muc_tieu.md`:

| STT | Họ và tên | Mã sinh viên | Vai trò dự án | Trách nhiệm chính liên quan đến phạm vi và bàn giao | Tỷ lệ đóng góp dự kiến |
| :-: | :--- | :-: | :---: | :--- | :---: |
| 1 | Nguyễn Huy Hoàng | `2451160780` | **PM** (Nhóm trưởng) | Lập Project Charter, WBS, kế hoạch tiến độ; điều phối nhóm; kiểm soát tiến độ và phê duyệt thay đổi phạm vi cấp nhóm | 20% |
| 2 | Nguyễn Thị Ngọc Khánh | `2451160797` | **BA** | Phân tích yêu cầu, xây dựng Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`), viết tài liệu đặc tả (SRS), biên soạn tài liệu hướng dẫn sử dụng | 20% |
| 3 | Nguyễn Thùy Dương | `2451160764` | **QA** | Lập kế hoạch kiểm thử, viết kịch bản kiểm thử (Test Cases), chuẩn bị dữ liệu test, chủ trì kiểm thử độ chính xác và chạy thử nghiệm | 20% |
| 4 | Nguyễn Duy Kiên | `2451160799` | **DEV** | Phát triển chức năng phần mềm, xây dựng giao diện, xử lý Backend, kết nối CSDL, phối hợp kiểm thử và sửa lỗi | 20% |
| 5 | Nguyễn Đăng Quyền | `2451160818` | **DEV** | Thiết kế giải pháp kỹ thuật (kiến trúc, tích hợp sinh trắc học), lập trình chức năng, review và tối ưu code, phối hợp triển khai và xử lý sự cố | 20% |

---

## 11. Quy trình phê duyệt và kiểm soát phạm vi

Nhằm đảm bảo mọi thành viên hiểu thống nhất về ranh giới công việc và kiểm soát chặt chẽ rủi ro phình to phạm vi đã cảnh báo ở Mục 6 của `01_tong_quan_va_muc_tieu.md`, nhóm áp dụng quy trình phê duyệt và kiểm soát phạm vi như sau:

### 11.1. Quy trình thẩm định và phê duyệt Scope Baseline

1. **Soạn thảo (BA):** Thành viên BA hoàn thiện dự thảo tài liệu `02_tuyen_bo_pham_vi.md` dựa trên `01_tong_quan_va_muc_tieu.md` và `danhsachnhom.md`.
2. **Rà soát nội bộ (PM, DEV, QA):**
   - **DEV** rà soát tính khả thi kỹ thuật của các phân hệ (đặc biệt là module khuôn mặt, vân tay, công nghệ và thiết bị) và xác nhận các giả định `GĐ-01`, `GĐ-02`, `GĐ-06`.
   - **QA** rà soát tính đo lường được của các tiêu chí nghiệm thu tại Mục 9.
   - **PM** rà soát sự tương thích giữa phạm vi công việc với nguồn lực 05 thành viên và quỹ thời gian dự kiến.
3. **Thống nhất và Trình duyệt:** Sau khi chỉnh sửa theo góp ý nội bộ, PM và BA trình tài liệu cho **Giảng viên hướng dẫn (Đỗ Oanh Cường)** xem xét, góp ý và xác nhận.
4. **Thiết lập Đường cơ sở phạm vi (Scope Baseline):** Khi được thống nhất, tài liệu này cùng với WBS và Từ điển WBS (sẽ lập ở bước kế hoạch tiếp theo) trở thành cơ sở chính thức để thực hiện và kiểm soát toàn bộ dự án.

### 11.2. Quy trình kiểm soát thay đổi phạm vi (Change Request – CR)

Bất kỳ đề xuất nào làm thêm mới, loại bỏ hoặc thay đổi chức năng sản phẩm, tiêu chí nghiệm thu hay sản phẩm bàn giao sau khi Scope Baseline được thiết lập đều bắt buộc đi qua 05 bước sau:

| Bước | Tên bước | Người thực hiện | Nội dung thực hiện |
| :-: | :--- | :--- | :--- |
| **1** | **Gửi yêu cầu thay đổi (Submit CR)** | Thành viên nhóm hoặc Giảng viên hướng dẫn | Mô tả rõ nội dung muốn thêm/sửa/bớt, lý do thay đổi và mức độ cấp thiết. |
| **2** | **Phân tích tác động (Impact Analysis)** | **BA** phối hợp **DEV** và **QA** | Đánh giá tác động của thay đổi tới: (a) Phạm vi chức năng, (b) Tiến độ các mốc Tuần 1–12, (c) Khối lượng công việc và rủi ro kỹ thuật/kiểm thử. |
| **3** | **Thẩm định và Quyết định (Review & Decision)** | **PM** chủ trì họp nhóm *(tham vấn GVHD nếu thay đổi lớn)* | Hội đồng nhóm (PM, BA, DEV, QA) quyết định: **Chấp thuận**, **Từ chối** hoặc **Hoãn lại ngoài phạm vi**. Các thay đổi ảnh hưởng đến mục tiêu cốt lõi (MT1–MT5) hoặc lịch nộp bài phải xin ý kiến Giảng viên hướng dẫn. |
| **4** | **Cập nhật Baseline & Thông báo** | **BA** & **PM** | Cập nhật lại phiên bản tài liệu `02_tuyen_bo_pham_vi.md`, WBS, Kế hoạch tiến độ và Risk Register (nếu phát sinh rủi ro mới); thông báo toàn nhóm để đồng bộ thực hiện. |
| **5** | **Theo dõi và Lưu vết (Tracking)** | **PM** | Ghi nhận vào Nhật ký thay đổi phạm vi (Change Log) để phục vụ báo cáo tổng kết đồ án. |

### 11.3. Nhật ký phê duyệt và kiểm soát phiên bản tài liệu

| Phiên bản | Ngày | Người thực hiện | Mô tả thay đổi | Trạng thái phê duyệt |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 07/12/2026 | BA (Nguyễn Thị Ngọc Khánh) – *Dự thảo* | Khởi tạo tài liệu Tuyên bố phạm vi dự án đầy đủ theo bối cảnh `01_tong_quan_va_muc_tieu.md` và `danhsachnhom.md`. | **Dự thảo (Draft)** – *Chờ nhóm rà soát, xác nhận các giả định (Mục 8) và trình GVHD phê duyệt* |

**Bảng xác nhận phê duyệt Scope Baseline *(dành cho nhóm và GVHD điền sau khi rà soát)*:**

| Vai trò | Họ và tên | Trạng thái xác nhận | Ngày xác nhận | Ghi chú |
| :--- | :--- | :---: | :---: | :--- |
| Nhóm trưởng (PM) | Nguyễn Huy Hoàng | *[Chờ xác nhận]* | — | |
| Phân tích nghiệp vụ (BA) | Nguyễn Thị Ngọc Khánh | *[Chờ xác nhận]* | — | |
| Kiểm thử (QA) | Nguyễn Thùy Dương | *[Chờ xác nhận]* | — | |
| Phát triển (DEV) | Nguyễn Duy Kiên | *[Chờ xác nhận]* | — | |
| Phát triển (DEV) | Nguyễn Đăng Quyền | *[Chờ xác nhận]* | — | |
| Giảng viên hướng dẫn | Đỗ Oanh Cường | *[Chờ duyệt/góp ý]* | — | |
