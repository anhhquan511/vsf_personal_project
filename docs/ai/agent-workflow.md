# Điều phối Agent, bộ nhớ và kiểm tra đầu ra

## Chọn đường xử lý

| Sự kiện | Ngữ cảnh | Xử lý và kiểm tra | Cách ghi |
|---|---|---|---|
| Tạo phiên | Ticket BR-04 đã công khai | Không gọi LLM | Ghi ASSIGNED một lần |
| Hỏi BA | Phiên hiện tại và câu hỏi mới | Nhận diện ý, loại nhãn lạ, giới hạn chủ đề, dùng chính sách trả lời | Ghi liên kết cặp tin nhắn và R đã xác nhận |
| Nộp | Bản bất biến và test | Tính chênh lệch T1–T5, lấy nhận xét với nguồn hợp lệ | Ghi một review hợp lệ cho phiên bản |
| Trả lời phản biện | Review mới nhất và câu trả lời | Đối chiếu giải thích, gọi hàm quyết định BR-11 | Lưu bằng chứng, đổi bước hợp lệ, tạo báo cáo nếu đạt |

## Thuật toán xử lý một lần thử

1. Kiểm tra quyền, trạng thái, khóa chống gửi trùng, phiên bản và kích thước đầu vào. Lưu đầu vào rồi giải phóng transaction.
2. Nạp ngữ cảnh đã cho phép. Không gửi thông tin đăng nhập hoặc lịch sử phiên khác. Dùng phiên bản prompt và kịch bản cố định cho lượt.
3. Đặt một hạn 30 giây cho cả lượt, kể cả khi có nhiều bước. Kiểm tra JSON, kiểu dữ liệu, nhãn hợp lệ, trích dẫn tồn tại và sự khớp đúng phiên bản. Nếu chỉ vì code khó hiểu, yêu cầu làm rõ. Sai cấu trúc hoặc sai nguồn là lỗi hệ thống.
4. Khóa bản ghi và kiểm tra lại số lần thử, trạng thái, thời hạn, chủ sở hữu và phiên bản. Nếu kết quả cũ, bỏ qua. Nếu hợp lệ, lưu đúng một kết quả.
5. Ghi mã tác vụ, độ trễ, loại lỗi, phiên bản prompt và lượng token khi nhà cung cấp có trả. Không ghi toàn bộ hội thoại vào log vận hành.

## Lựa chọn triển khai

Dùng hàm điều phối theo loại tác vụ trong MVP. Nếu chọn LangGraph, biểu diễn cùng các bước dưới dạng nút và giữ PostgreSQL làm nguồn trạng thái chính. Không thêm vòng tự gọi không giới hạn. Khi có quá ít ngữ cảnh cho câu hỏi nối tiếp, hỏi lại thay vì đoán.

## Đánh giá thay đổi prompt

Dùng cùng bộ câu hỏi và phiên bản dữ liệu. Lặp lại với các cách diễn đạt tương đương, kiểm tra nội dung chứ không khóa văn phong. Đếm số lượt trả lời đúng / lượt có đáp án, số tiết lộ ngoài phạm vi, số nhận xét không có căn cứ, timeout và độ trễ theo vai. Ghi cả mẫu số, tên mô hình và trường hợp thất bại. Bất kỳ lỗi bịa quy tắc hay lộ đáp án nào đều cần sửa và chạy lại trước buổi thử tiếp. Xem [bộ kiểm thử](../testing/test-plan.md).
