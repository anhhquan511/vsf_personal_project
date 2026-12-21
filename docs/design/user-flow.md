# Bố cục và hành trình người học

Mục tiêu là thực hiện toàn bộ BE-101 bằng bàn phím hoặc chuột, kể cả khi cần tải lại giữa lượt AI.

```mermaid
flowchart TD
    A[Đăng nhập] --> B[Lịch sử cá nhân]
    B --> C[BE-101]
    B --> D[Phiên đang làm]
    C --> D
    D --> E[Hỏi BA và soạn bài]
    E --> F[Review và phản biện]
    F -->|Cần sửa| E
    F -->|Nói rõ hơn| F
    F -->|Đạt| G[Báo cáo]
    B -->|Đã hoàn thành| G
```

## Bố cục từng màn hình

| Màn hình | Ưu tiên hiển thị | Hành động chính | Trạng thái trống hoặc lỗi |
|---|---|---|---|
| Đăng nhập | Tên tài khoản demo, mật khẩu, cách nhận tài khoản | Đăng nhập | “Thông tin đăng nhập chưa đúng.” |
| Trang chủ | Phiên gần nhất, thời gian, nhãn tiến độ, lịch sử | Tiếp tục hoặc luyện mới | Giới thiệu vai trò, 20–30 phút và nút xem BE-101 |
| Ticket | Tên dự án, người giao, đầu ra, giới hạn review | Bắt đầu làm | Lỗi tải thì thử lại cùng phiên |
| Workspace | Ticket ghim, chat BA và form gồm code cùng danh sách test | Gửi câu hỏi hoặc nộp bài | Lỗi tại dòng test, giữ bản nháp trong tab |
| Review | Phiên bản, đoạn trích, câu hỏi của Tech Lead | Gửi lời giải thích | “Chưa nhận được phản hồi. Bài v1 vẫn được lưu.” |
| Báo cáo | Quy tắc, căn cứ, thay đổi giữa hai bản, bước luyện mới | Xem lại bằng chứng hoặc tạo phiên mới | Ẩn đối chiếu khi chỉ có v1 |

## Chi tiết Workspace

Trên màn hình rộng, đặt ticket và hội thoại bên trái, vùng code cùng test bên phải. Vùng nhập code dùng phông đơn cách và giữ xuống dòng. Mỗi test có trạng thái, số phút và kết quả mong đợi. Khi review, giữ bản nộp chỉ đọc cạnh đoạn trích, nhấn “Sửa bài” để tạo bản nháp từ phiên bản trước. Trên màn hình hẹp dùng ba thẻ Đề bài, Trao đổi, Bài làm. Đổi thẻ không làm mất nội dung.

## Quy tắc tương tác

- Khi chờ, khóa nút gửi trùng, hiển thị hành động đang diễn ra, thông báo trạng thái qua vùng đọc màn hình. Không dựa vào màu để phân biệt lỗi với hoàn thành.
- Dùng nhãn liên kết với từng trường, thứ tự Tab theo thứ tự đọc, focus rõ. Đưa focus tới lỗi đầu tiên sau khi nộp thiếu trường.
- Trong IN_REVIEW, hiển thị đang đọc tĩnh, không dùng nhãn “đang chạy test”. Khi cần làm rõ, giữ nguyên bản và mở lại vùng trả lời.
- Trang báo cáo cho phép chuyển tới tin nhắn hoặc dòng code đã trích. Đăng xuất xóa dữ liệu hiển thị và cache của tài khoản trên trình duyệt.
