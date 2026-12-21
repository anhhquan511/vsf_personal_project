# Lưu trữ và nhất quán dữ liệu

PostgreSQL, khóa chính UUID do server cấp, thời gian có múi giờ và hiển thị theo múi giờ người dùng. Tên dưới đây là hợp đồng thiết kế. Khi có migration, kiểm tra lại từng ràng buộc với schema thực.

```mermaid
erDiagram
    USERS ||--o{ LOGINS : owns
    USERS ||--o{ SESSIONS : practices
    TEMPLATES ||--o{ SESSIONS : fixes
    SESSIONS ||--o{ MESSAGES : contains
    SESSIONS ||--o{ OPERATIONS : tracks
    SESSIONS ||--o{ SUBMISSIONS : versions
    SUBMISSIONS ||--o| REVIEWS : receives
    REVIEWS ||--o{ DEFENSES : prompts
    SESSIONS ||--o| REPORTS : closes
```

## Từ điển tối thiểu

Mỗi bảng có id và created_at. FK trỏ tới id cùng kiểu. Cột tùy chọn chỉ dùng khi dữ liệu đó chưa tồn tại ở bước hiện tại.

| Bảng | Cột trọng tâm | Ràng buộc và mục đích |
|---|---|---|
| users | username text, password_hash text, active boolean | username duy nhất, không lưu mật khẩu gốc |
| logins | user_id, token_digest text, expires_at, revoked_at tùy chọn | Digest duy nhất. Đăng xuất thu hồi phiên đăng nhập, không xóa phiên học |
| templates | code text, version int, public_ticket text, rules jsonb | Duy nhất (code, version), bản đã phát hành bất biến. Chỉ trả trường công khai |
| sessions | owner_id, template_id, state text, revision int, updated_at | Sáu trạng thái BR-03. Chỉ mục (owner_id, updated_at). Mỗi thay đổi tăng revision |
| operations | owner_id, session_id, key text, payload_digest text, kind text, attempt int, status text, deadline, result_ref tùy chọn, error_code tùy chọn | Duy nhất (owner_id, key). Một PENDING mỗi phiên bằng chỉ mục duy nhất có điều kiện. Tăng attempt khi thử lại |
| messages | session_id, operation_id, role text, body text, turn int, rule_ids jsonb | Duy nhất (session_id, turn), (operation_id, role). Ticket, câu hỏi, câu trả lời. Không lưu prompt trong phần công khai |
| submissions | session_id, operation_id, version int, code text, cases jsonb | Duy nhất (session_id, version) và operation_id. Giữ từng bản bất biến |
| reviews | submission_id, findings jsonb, question text, prompt_version text | submission_id duy nhất. Ghi sau khi xác minh bằng chứng |
| defenses | review_id, operation_id, answer text, decision tùy chọn, reason tùy chọn | Mỗi lần bổ sung tạo dòng mới. operation_id duy nhất. Khi lỗi giữ câu trả lời |
| reports | session_id, final_submission_id, evidence jsonb, next_step text | Một báo cáo mỗi phiên. Kiểm tra chứng cứ trỏ đúng phiên và bản nộp |

## Giao dịch và cạnh tranh

- Tạo phiên cùng lệnh CREATE và message PM trong một giao dịch. Chèn khóa lệnh duy nhất. Nếu xung đột, rollback và đọc lại lệnh đã commit của chính chủ tài khoản.
- Những lệnh tiếp theo khóa dòng phiên theo owner và ID. Kiểm tra phát lại trước khi kiểm tra revision để một lượt gửi lại hợp lệ sau khi trạng thái thay đổi. Lệnh khác với revision cũ bị từ chối. Cập nhật và ghi tác vụ trong cùng transaction.
- Không giữ khóa khi gọi mô hình. Ghi kết quả bằng điều kiện status=PENDING, attempt khớp, đúng phiên bản và chưa quá hạn. Cạnh tranh giữa hai writer phải chỉ tạo một review. Ghi báo cáo và COMPLETED nguyên tử.
- Đảm bảo tham chiếu cùng phiên qua FK ghép khi lưu cả session_id và ID con, hoặc truy vấn join và kiểm tra trong cùng giao dịch nếu chỉ lưu ID con. Trả DTO theo danh sách trường cho phép.

## Vòng đời

Seed hai tài khoản thử từ biến cục bộ và BE-101@1 một lần. Tạo phiên bản template mới khi chính sách đổi. Không sửa bản cũ. Thống nhất hạn lưu với người thử trước khi thu dữ liệu. Khi kết thúc đợt thử, xóa hoặc ẩn danh bản sao theo thỏa thuận. Không đưa hội thoại hoặc mã nộp vào Git.

Khi chuyển sang nhiều task, tạo task_instances, sao chép trạng thái từng phiên thành task đầu, kiểm tra tổng số trước khi chuyển luồng đọc. Hoãn thay đổi đó đến khi có nghiệp vụ nhiều task.
