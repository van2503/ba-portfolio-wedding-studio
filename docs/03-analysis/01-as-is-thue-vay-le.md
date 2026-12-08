# Quy trình thuê váy lẻ — Hiện tại (AS-IS)

| Mã tài liệu | WSM-ANA-01 | Phiên bản | 1.0 | Nguồn | MoM-01, MoM-02 |
|---|---|---|---|---|---|

Sơ đồ BPMN mô tả quy trình thuê váy lẻ hiện tại của Studio Mây Trắng, từ khi khách liên hệ đến khi váy giặt xong và sẵn sàng cho lượt thuê tiếp theo. Các ô **màu đỏ** là bước đang phát sinh vấn đề.

![AS-IS Thuê váy lẻ](../../assets/diagrams/AS-IS-thue-vay-le.drawio.png)

📎 File nguồn: [AS-IS-thue-vay-le.drawio](../../assets/diagrams/AS-IS-thue-vay-le.drawio)

## Các điểm phát sinh vấn đề

| Bước | Vấn đề | Hậu quả | Mã |
|---|---|---|---|
| Kiểm tra váy còn trống (hỏi kho / nhớ) | Lễ tân không biết váy đang ở tiệm giặt | 2 lần cho thuê váy chưa có sẵn | P6 |
| Chạy ra tiệm giặt lấy gấp | Hậu quả của bước trên | Mất thời gian, phải nhờ tiệm giặt gấp | P6 |
| Cất căn cước / tiền | Không có nơi cất cố định | Mất thời gian tìm, khó thu tiền phạt | P10 |
| Xuất váy | Không ghi tình trạng váy lúc giao | Khách tranh cãi khi trả váy hỏng | P5 |
| Kiểm tra váy bằng mắt, dò vở | Không có checklist; ghi nhầm mã, gạch xóa | Tra cứu chậm, dữ liệu sai | P5 |
| Tự ước lượng phí phạt | Không có bảng phí cố định | Mức phạt không thống nhất | P5 |
| Nhận lại giấy tờ, tiền | Không ký xác nhận | Không có bằng chứng đã hoàn trả | P10 |
| Treo giá CHỜ GIẶT, gom, ghi vở | Trạng thái váy chỉ thể hiện qua vị trí treo | Dễ quên, sai sót | P2 |
| Giao / nhận với tiệm giặt | Chỉ đếm số lượng, không ghi mã, không ký | Mất 3 bộ váy không truy được trách nhiệm | P2 |
