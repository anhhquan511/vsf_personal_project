# Clean Architecture và lựa chọn mẫu thiết kế

Tổ chức các lớp theo chiều phụ thuộc. Domain chỉ chứa quy tắc. Application gọi domain và định nghĩa các cổng. Infrastructure thực hiện cổng. Presentation chuyển HTTP thành lệnh. Đặt chỗ lắp ghép phụ thuộc ở điểm khởi tạo FastAPI.

| Quyết định | Lý do | Dấu hiệu kiểm tra trong code review |
|---|---|---|
| Adapter cho LLM | Chuyển giữa phản hồi giả và thật | Chạy AC-21 không có khóa, không import SDK trong domain |
| Repository cho phiên | Gom thao tác tải có kiểm tra chủ sở hữu và ghi có kiểm soát phiên bản | Không có truy vấn theo ID trần trong router |
| Bảng chuyển trạng thái | Sáu trạng thái có tập sự kiện nhỏ | Mỗi cạnh hợp lệ và ít nhất một cạnh cấm có test |
| Strategy khi cách chấm khác nhau | Chấm test bằng dữ liệu, chấm lập luận bằng bằng chứng | Thay chiến lược không đổi logic lưu phiên |
| Factory đơn giản khi cần | Chọn bộ chuyển đổi theo cấu hình được cho phép | Không dựng nhiều lớp chỉ vì có hai vai AI |
| Observer sau MVP | Chỉ tách sự kiện khi nhiều bên cùng theo dõi | Ghi báo cáo cần nhất quán vẫn nằm trong giao dịch hoàn thành |

## Áp dụng SOLID vào một thay đổi

Ví dụ thay mô hình trong chức năng hỏi BA. Tách chuẩn hóa đầu vào, gọi mô hình và áp dụng quy tắc thành trách nhiệm riêng (S). Thêm adapter mới qua cổng đã có (O). Bộ giả và thật tuân cùng cấu trúc lỗi, trích dẫn và timeout (L). BA chỉ nhận cổng trả lời, không cần quyền nộp bài (I). Ca sử dụng phụ thuộc hợp đồng do ứng dụng định nghĩa (D).

## Kiểm tra phụ thuộc

Test đơn vị gọi trực tiếp hàm quyết định với dữ liệu giả. Test tích hợp kiểm tra transaction và ràng buộc trong PostgreSQL. Test hợp đồng dùng cùng dữ liệu cho các adapter và so hành vi nghiệp vụ thay vì so từng chữ. Khi một pattern làm tăng số lớp mà chưa có điểm thay đổi thực, dùng hàm hoặc bảng dữ liệu.
