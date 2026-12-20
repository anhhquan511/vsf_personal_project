# SimOffice · Phạm vi MVP 14 ngày

**Mục tiêu demo** — Một sinh viên hoàn thành [BE-101](../research/skill-simulator/03-scenario.md), hiểu ảnh hưởng của một giả định nghiệp vụ và nhìn thấy bằng chứng trong lần nộp của mình. Thời gian dự kiến 20–30 phút mỗi phiên.

## Phạm vi và tiêu chí nghiệm thu

| ID | Hành vi có thể kiểm tra |
|---|---|
| M1 | Tạo phiên, nhận ticket từ PM theo mẫu. Tải lại trang vẫn thấy đúng hội thoại và trạng thái. |
| M2 | BA trả lời tiếng Việt theo chính sách, chấp nhận câu hỏi diễn đạt khác nhau. Ghi ID quy tắc và tin nhắn làm bằng chứng. |
| M3 | Người học nộp đoạn Java và mô tả test. Lưu phiên bản, chặn gửi trùng, không thực thi code. |
| M4 | Tech Lead đặt câu hỏi dựa trên bài nộp và chỉ ra bằng chứng. Phản hồi thiếu bằng chứng được đánh dấu cần xem lại. |
| M5 | Cho phép sửa hoặc hoàn thành ngay khi đúng. Báo cáo hiển thị thay đổi giữa các phiên bản và nội dung cần luyện thêm. |

**Giới hạn chủ động** — Ba vai trò, trong đó PM dùng mẫu cố định, BA và Tech Lead dùng chung một nhà cung cấp LLM với ngữ cảnh riêng. Hoãn các task khác, GitHub, IDE, RAG, giọng nói và hệ thống xếp hạng. Đây là điều chỉnh giảm phạm vi so với ý tưởng ban đầu để có thời gian kiểm thử.

## Thiết kế kỹ thuật tối thiểu

- React và FastAPI giao tiếp qua HTTP. PostgreSQL lưu phiên, tin nhắn, phiên bản bài nộp và phản hồi. Khóa phiên phải ràng buộc với người sở hữu.
- Tầng nghiệp vụ quản lý các trạng thái đã giao, đang làm, chờ review, cần sửa, hoàn thành. Dùng bảng chuyển trạng thái và test trường hợp không hợp lệ. LLM chỉ đề xuất nhận xét.
- Tầng ứng dụng tách ba ca sử dụng hỏi BA, nộp bài và hoàn tất review. Mỗi ca sử dụng phụ thuộc vào giao diện nhỏ để lưu phiên và gọi AI. Dùng Adapter giả khi chạy test để có kết quả lặp lại.
- Chỉ tách Strategy khi có cách đánh giá khác nhau. Mỗi tiêu chí chấm phải có test và ví dụ thất bại. Không đặt chỉ tiêu số lượng design pattern.

## Lịch thực hiện đề xuất

| Ngày | Đầu ra có thể kiểm tra |
|---|---|
| 1–2 | Phỏng vấn, xác minh nhiệm vụ, chốt quy tắc và checklist đối chứng. |
| 3–5 | Chạy trọn luồng một ticket bằng giao diện đơn giản và AI giả lập. |
| 6–8 | Tích hợp BA, Tech Lead, lưu bằng chứng, xử lý lỗi và thử lại. |
| 9–10 | Bổ sung nhánh sửa bài, so sánh phiên bản và báo cáo. |
| 11–12 | Test tình huống biên, thử với người học và ghi số liệu theo [kế hoạch](../research/skill-simulator/04-validation.md). |
| 13–14 | Sửa lỗi, kiểm thử lại, ghi hạn chế, chuẩn bị demo và hướng dẫn chạy. |

Nếu chậm tiến độ, giữ một màn hình có ticket, hội thoại, bài nộp và phản hồi. Không cắt bộ quy tắc, bằng chứng hoặc vòng sửa bài vì đó là phần kiểm chứng giá trị của dự án.
