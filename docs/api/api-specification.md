# Hợp đồng API dự kiến · v0.1

Tiền tố `/api/v1`. JSON UTF-8. Định danh UUID. Dùng cookie đăng nhập mờ, HttpOnly, SameSite=Lax, Secure khi dùng HTTPS. Cùng origin qua proxy. Kiểm tra Origin và CSRF cho thao tác ghi đã đăng nhập. Sau đăng xuất thu hồi trên server. Đặc tả chưa phải endpoint đang chạy.

## Quy ước chung

- GET không tạo công việc. Khi mở phiên, đọc `revision` và `active_operation` nếu có. Lệnh tạo phiên, bắt đầu, hỏi, nộp và phản biện dùng `Idempotency-Key` mới cho mỗi ý định. Các lệnh vào phiên hiện hữu gửi `If-Match` chứa revision dạng `"3"`. Thử lại dùng khóa và số attempt của tác vụ gốc.
- Kiểm tra quyền trước. Phát lại cùng khóa và cùng phương thức, đường dẫn, payload chuẩn hóa trả mã tài nguyên đã tạo cùng trạng thái hiện tại. Khác nội dung trả 409. Lệnh mới dùng revision cũ trả 412, tải lại trước khi quyết định.
- S là `/sessions/{id}`. Mọi truy cập con đi qua S và được kiểm tra thuộc cùng chủ. Danh sách phiên trả items và next_cursor, mặc định 20 dòng, sắp updated_at rồi id giảm dần.

| Phương thức và đường dẫn | Dữ liệu gửi | Kết quả thành công |
|---|---|---|
| POST /auth/login | username, password | 200, user, csrf_token và cookie |
| POST /auth/logout | Rỗng | 204, hủy cookie và thu hồi đăng nhập |
| GET /me | — | 200, user và csrf_token cho trang tải lại |
| GET /simulations | — | 200, danh sách code, version, title, duration_minutes |
| POST /sessions | template_code, template_version | 201, id, state, revision, ticket |
| GET /sessions | cursor tùy chọn | 200, lịch sử riêng |
| GET S | — | 200, id, state, revision, ticket, active_operation, latest_version, next_actions |
| POST S/start | Rỗng | 200, IN_PROGRESS và revision |
| GET S/messages | — | 200, các lượt công khai theo thứ tự |
| POST S/messages | text | 202, operation_id và message_id |
| POST S/submissions | code, cases | 202, operation_id, version, IN_REVIEW |
| GET S/submissions/{version} | — | 200, bản đã nộp, review nếu có và các lượt phản biện |
| POST S/submissions/{version}/defenses | answer | 202, operation_id và defense_id |
| GET S/operations/{op} | — | 200, status, attempt, deadline, error_code nếu có |
| POST S/operations/{op}/retry | attempt, khóa tác vụ cũ | 202, cùng ID và attempt mới khi RETRYABLE |
| GET S/report | — | 200, evidence theo từng R, changes, next_step khi COMPLETED |

## Ví dụ nộp một bản chưa đủ test để hoàn thành

```json
{
  "code": "int refundPercent(String status, int minutes) { return minutes > 1440 ? 100 : 50; }",
  "cases": [{"status":"CONFIRMED","minutes":1440,"expected":100}]
}
```

Giá trị minutes và expected là số nguyên. Kiểm tra đủ trường khi nộp. Chính sách sai vẫn nhận để phản biện. Không cho phép code trắng hoặc cases rỗng. Response minh họa sau khi đã ghi v1.

```json
{"operation_id":"5e5939d1-26ac-4667-83bd-621b622b9f18","version":1,"state":"IN_REVIEW","revision":4}
```

Client theo dõi mỗi 1–2 giây khi còn PENDING, dừng khi hoàn tất, lỗi hoặc rời trang. Sau SUCCEEDED tải lại S và tài nguyên tương ứng. RETRYABLE hiện thử lại. Retry cùng attempt đã tiếp nhận chỉ trả trạng thái, không khởi chạy lần nữa. Không phát lại lệnh nộp mới để xin review.

## Lỗi

| HTTP | Mã ví dụ | Cách xử lý |
|---|---|---|
| 401 | LOGIN_REQUIRED | Đăng nhập lại |
| 403 | INVALID_ORIGIN | Từ chối ghi, tải lại từ ứng dụng |
| 404 | RESOURCE_NOT_FOUND | Dùng chung khi không tồn tại hay không thuộc chủ |
| 409 | INVALID_STATE, KEY_REUSED, BUSY, NO_CHANGE | Hiện lý do và thao tác hợp lệ |
| 412 | STALE_REVISION | Đồng bộ lại phiên trước khi ghi |
| 422 | INVALID_INPUT | Chỉ rõ trường cần sửa, giữ mẫu nhập |
| 503 | TEMPORARILY_UNAVAILABLE | Gửi lại cùng mã nếu chưa biết giao dịch thành công |

```json
{"error":{"code":"INVALID_INPUT","field":"cases","message":"Thêm ít nhất một ví dụ kiểm thử.","request_id":"demo-001"}}
```

Lỗi LLM sau 202 nằm ở tài nguyên tác vụ với AI_TIMEOUT hoặc INVALID_EVIDENCE. Không trả stack trace, prompt hoặc dữ liệu nội bộ. Khi triển khai, kiểm tra tài liệu tự sinh với bảng trên và ghi lại sai khác trước khi đổi client.
