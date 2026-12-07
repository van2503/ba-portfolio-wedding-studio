# Project Overview — Wedding Studio Management System

| Thông tin | Nội dung |
|---|---|
| Mã tài liệu | WSM-INIT-01 |
| Phiên bản | 1.0 |
| Người soạn | Vân – Business Analyst |
| Ngày cập nhật | 06/12/2026 |

### Lịch sử thay đổi
| Phiên bản | Ngày | Người sửa | Nội dung thay đổi |
|---|---|---|---|
| 0.1 | 04/12/2026 | Vân | Tạo bản nháp |
| 1.0 | 06/12/2026 | Vân | Cập nhật theo kết quả phỏng vấn MoM-01, MoM-02 |

---

## 1. Bối cảnh doanh nghiệp

Studio Mây Trắng (doanh nghiệp giả lập) là studio chụp ảnh cưới quy mô nhỏ, cung cấp hai loại dịch vụ: **gói chụp ảnh cưới** (bao gồm trang điểm, váy, chụp tại phòng hoặc ngoại cảnh) và **cho thuê váy cưới lẻ** (1–3 ngày). Studio có 2 phòng chụp, 3 thợ ảnh, 2 chuyên viên trang điểm cố định (thuê thêm cộng tác viên vào mùa cưới) và khoảng 150 bộ váy giá trị 8–20 triệu đồng/bộ. Mùa cao điểm là tháng 9–12.

## 2. Vấn đề hiện tại (AS-IS)

| # | Vấn đề | Hậu quả | Nguồn |
|---|---|---|---|
| P1 | Lịch chụp được ghi ở sổ và nhóm Zalo, không có nơi xem tập trung lịch của thợ ảnh, chuyên viên trang điểm, phòng chụp | Trùng lịch 1–2 lần/tháng (mùa thấp điểm), 4–5 lần/tháng (mùa cưới); phải dời lịch, xin lỗi khách | MoM-01 |
| P2 | Giao nhận váy với tiệm giặt chỉ ghi số lượng, không ghi mã, không ký nhận | Mất 3 bộ váy từ đầu năm (8–20 triệu/bộ), không truy được trách nhiệm | MoM-01, MoM-02 |
| P3 | Doanh thu được tổng hợp thủ công cuối tháng từ sổ, phiếu thu, sao kê | Báo cáo chậm 5–10 ngày; số liệu lệch vài triệu/tháng | MoM-01 |
| P4 | Giảm giá và tiền cọc chưa được kiểm soát theo quy định | Có hợp đồng giảm 15% vượt mức cho phép 10%; khách quen cọc thấp hơn quy định | MoM-01 |
| P5 | Không ghi nhận tình trạng váy khi giao cho khách; mức phạt hư hỏng do nhân viên tự ước lượng | Khách tranh cãi, studio thất thu tiền phạt | MoM-02 |
| P6 | Lễ tân không biết tình trạng váy (đang thuê, đang giặt…) | 2 lần cho thuê váy đang ở tiệm giặt | MoM-02 |
| P7 | Chủ studio không xem được lịch và doanh thu khi đi vắng | Phải nhắn hỏi lễ tân, phản hồi chậm | MoM-01 |

## 3. Mục tiêu dự án

| # | Mục tiêu | Chỉ số đo lường | Giải quyết |
|---|---|---|---|
| G1 | Loại bỏ trùng lịch thợ ảnh, chuyên viên trang điểm, phòng chụp | Số lần trùng lịch = 0 sau 3 tháng sử dụng | P1 |
| G2 | Truy vết được 100% váy theo mã | 100% lượt giao nhận giặt có phiếu ghi mã và xác nhận; số váy mất không rõ nguyên nhân = 0 | P2, P6 |
| G3 | Chủ studio xem được doanh thu theo thời gian thực | Doanh thu ngày/tháng hiển thị ngay khi phát sinh giao dịch; chênh lệch với sao kê ngân hàng < 1% | P3, P7 |
| G4 | Áp dụng thống nhất quy định cọc, giảm giá, phạt | 100% hợp đồng giảm giá vượt hạn mức có phê duyệt của chủ studio | P4, P5 |

## 4. Phạm vi

### 4.1 Trong phạm vi (In-scope)
- **M1. Quản lý khách hàng**
- **M2. Quản lý gói dịch vụ & bảng giá**
- **M3. Quản lý lịch chụp & phân công nguồn lực** (thợ ảnh, chuyên viên trang điểm, phòng chụp)
- **M4. Quản lý hợp đồng & thanh toán** (cọc, phát sinh, giảm giá, đổi/hủy lịch)
- **M5. Quản lý váy** (danh mục váy, cho thuê, nhận trả, kiểm tra hư hỏng)
- **M6. Quản lý giặt váy** (phiếu giao nhận với tiệm giặt)
- **M7. Báo cáo & dashboard** (doanh thu, lịch, tình trạng váy) – dùng được trên điện thoại
- **M8. Quản trị người dùng & phân quyền**

### 4.2 Ngoài phạm vi (Out-of-scope)
- Lưu trữ, chỉnh sửa, bàn giao file ảnh cho khách
- Bán hàng online / thanh toán trực tuyến qua cổng thanh toán
- Quản lý lương, chấm công nhân viên
- Kế toán tổng hợp (sổ sách thuế); hệ thống chỉ cung cấp số liệu doanh thu
- Ứng dụng mobile native (sử dụng web responsive trên điện thoại)

## 5. Giả định & Ràng buộc

| Loại | Nội dung |
|---|---|
| Giả định | Nhân viên có điện thoại thông minh và biết sử dụng cơ bản |
| Giả định | Studio có kết nối Internet ổn định |
| Giả định | Tiệm giặt đồng ý ký phiếu giao nhận (đã xác nhận – Q09) |
| Ràng buộc | Hệ thống chạy trên trình duyệt web, giao diện tương thích điện thoại |
| Ràng buộc | Đưa vào sử dụng trước mùa cưới tháng 9/2027 |

## 6. Rủi ro

| Rủi ro | Mức độ | Hướng xử lý |
|---|---|---|
| Nhân viên ngại chuyển từ sổ sách sang phần mềm | Trung bình | Giao diện đơn giản; đào tạo; chạy song song 2 tuần |
| Dữ liệu váy cũ (150 bộ) chưa được mã hóa thống nhất | Cao | Kiểm kê, dán nhãn mã váy trước khi triển khai |
| Nhân viên vẫn nhận lịch qua Zalo cá nhân, không nhập hệ thống | Cao | Quy định: lịch không có trên hệ thống thì không được tính |
