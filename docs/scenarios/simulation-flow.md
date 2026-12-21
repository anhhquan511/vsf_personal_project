# Vòng đời phiên và tác vụ AI

Một phiên có một task. Ưu tiên [BR-03](../requirements/business-rules.md) khi thay đổi sơ đồ. Mỗi lần luyện tạo phiên riêng.

```mermaid
stateDiagram-v2
    [*] --> ASSIGNED
    ASSIGNED --> IN_PROGRESS : Bắt đầu
    IN_PROGRESS --> IN_REVIEW : Nộp v1
    IN_REVIEW --> AWAITING_DEFENSE : Review hợp lệ
    AWAITING_DEFENSE --> AWAITING_DEFENSE : Hỏi rõ thêm
    AWAITING_DEFENSE --> CHANGES_REQUESTED : Sai code hoặc test
    CHANGES_REQUESTED --> IN_REVIEW : Nộp bản sửa
    AWAITING_DEFENSE --> COMPLETED : Đủ bằng chứng
    COMPLETED --> [*]
```

## Phân biệt trạng thái học tập và trạng thái xử lý

| Tác vụ | Trước khi gọi mô hình | Khi xử lý thành công | Khi lỗi |
|---|---|---|---|
| BA | Lưu câu hỏi, giữ IN_PROGRESS hoặc CHANGES_REQUESTED | Lưu câu trả lời, giữ bước cũ | Câu hỏi còn nguyên |
| REVIEW | Lưu bản nộp, chuyển IN_REVIEW | Lưu review và chuyển AWAITING_DEFENSE | Vẫn ở IN_REVIEW |
| DEFENSE | Lưu lời giải thích ở AWAITING_DEFENSE | Áp dụng bảng quyết định | Cho thử lại trên lời giải thích đã lưu |

Một tác vụ đi từ PENDING sang SUCCEEDED hoặc RETRYABLE. Thử lại chuyển RETRYABLE về PENDING, tăng số lần thử. Đọc trang không gọi lại AI. Khi hết 30 giây, giao diện báo lỗi và cho thử lại. Backend kiểm tra hạn trước khi nhận kết quả. Với tác vụ BA bị lỗi, người học có thể bỏ qua và nộp bài. Khi đó đóng tác vụ cũ là SUPERSEDED. Với REVIEW hoặc DEFENSE phải xử lý xong trước khi chuyển bước.

## Khôi phục

Phiên đang có một tác vụ PENDING chỉ nhận truy vấn đọc và phát lại cùng lệnh. Sau khi tải lại, dùng mã tác vụ đã lưu để theo dõi. Nếu tiến trình bị dừng, trình xử lý kiểm tra hạn khi đọc hoặc ghi, đánh dấu quá hạn trước khi thử lại. Bản nháp chưa gửi nằm trong trình duyệt của phiên hiện tại, không hứa khôi phục sau khi đóng tab.
