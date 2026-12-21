# Mô hình dữ liệu đích · WorkSim

Đây là mô hình khái niệm. Với v0.1 sử dụng [từ điển bảng hiện hành](database-design.md). Các thực thể bổ sung được đưa vào từng mốc cùng migration và kiểm tra hồi quy.

## 1. Phiên và kịch bản

```mermaid
erDiagram
    COMPANY ||--o{ PROJECT : hosts
    PROJECT ||--o{ TEMPLATE : defines
    TEMPLATE ||--|{ TEMPLATE_VERSION : publishes
    TEMPLATE_VERSION ||--|{ TASK_DEF : describes
    TEMPLATE_VERSION ||--o{ SESSION : pins
    SESSION ||--|{ TASK_INSTANCE : contains
    TASK_DEF ||--o{ TASK_INSTANCE : instantiates
    TASK_INSTANCE ||--o{ TASK_EVENT : records
    TASK_INSTANCE ||--o{ SUBMISSION : receives
    SUBMISSION ||--o| REVIEW : has
    REVIEW ||--o{ DEFENSE : prompts
```

| Thực thể | Khóa nghiệp vụ hoặc tham chiếu | Bất biến |
|---|---|---|
| TEMPLATE_VERSION | template_id, version | Phát hành xong thì bất biến. Bản nháp chưa cần có đầy đủ task. |
| TASK_DEF | template_version_id, task_code | Nguồn luật, vai và rubric cùng một bản phát hành. |
| TASK_INSTANCE | session_id, task_def_id, occurrence | Trạng thái và revision riêng. Chỉ tạo phiên bản nhiệm vụ khác khi nghiệp vụ cho phép. |
| TASK_EVENT | task_instance_id, trigger_code, cause_id | Duy nhất theo bộ ba. Ghi lại nguyên nhân, tác giả và kết quả. |
| SUBMISSION | task_instance_id, version | Bài nộp bất biến. Có thể kèm commit nguồn và đường dẫn đã chọn. |
| OPERATION | owner_id, key | Nối tác vụ bất đồng bộ với đúng task, vai và lần thử. Giữ ngữ nghĩa BR-08. |

Quan hệ phụ thuộc giữa hai TASK_DEF dùng bảng nối có parent_id và child_id. Chỉ chấp nhận cạnh trong cùng bản đề, không tự trỏ và không tạo chu trình. Khi đổi chính sách tạo task mới với bộ luật riêng đã duyệt.

## 2. Bằng chứng, hồ sơ và nhánh thử lại

```mermaid
erDiagram
    SESSION ||--o{ CHECKPOINT : captures
    CHECKPOINT o|--o{ SESSION : forks
    TASK_INSTANCE ||--o{ EVIDENCE : produces
    SKILL ||--o{ EVIDENCE : labels
    USER ||--o{ CONSENT : grants
    CONSENT ||--o{ PROFILE_ITEM : allows
    EVIDENCE ||--o{ PROFILE_ITEM : supports
    USER ||--o{ RECOMMENDATION : receives
```

- CHECKPOINT lưu mã phiên cha, thứ tự sự kiện, bản đề và ảnh chụp tại mốc. Mỗi phiên nhánh có tối đa một checkpoint nguồn. Không ghi ngược lên cha, không sao chép kết quả đang chờ AI.
- EVIDENCE gắn người tạo, kỹ năng, quy tắc, mã nguồn tham chiếu, phiên bản và loại nguồn. Bằng chứng dùng cho nhiều kỹ năng có thể có nhiều liên kết, không nhân đôi sự kiện gốc khi thống kê.
- CONSENT lưu người học, mục đích, thời gian và trạng thái. PROFILE_ITEM chỉ được dùng nếu quyền còn hiệu lực. Xóa phần ghi nhớ dẫn tới loại bỏ dữ liệu dẫn xuất và tính lại hoặc hủy gợi ý phụ thuộc.
- Phân biệt xóa hồ sơ luyện tập với xóa lịch sử gốc. Chỉ giữ lịch sử gốc theo chính sách người học đã được thông báo. Không khôi phục dữ liệu đã xóa bằng việc tự lập lại hồ sơ lúc đăng nhập.

## 3. Lớp, quyền và phản hồi

```mermaid
erDiagram
    CLASS ||--o{ TEAM : contains
    TEAM ||--o{ MEMBERSHIP : assigns
    USER ||--o{ MEMBERSHIP : joins
    TEAM ||--o{ ASSIGNMENT : receives
    TEMPLATE_VERSION ||--o{ ASSIGNMENT : targets
    ASSIGNMENT o|--o{ SESSION : launches
    SESSION ||--o{ HANDOFF : exchanges
    SESSION ||--o{ REPORT : produces
    REPORT ||--o{ REPORT_SHARE : scopes
    REPORT_SHARE ||--o{ ANNOTATION : permits
```

| Đối tượng | Dữ liệu tối thiểu | Kiểm tra đọc và ghi |
|---|---|---|
| MEMBERSHIP | user, team, role, valid_from, valid_until | Vai đang hiệu lực trong nhóm đích |
| HANDOFF | task, author, revision, nội dung công bố, người nhận | Chặn xác nhận phiên bản cũ, không kèm chat riêng |
| REPORT | session, phạm vi cá nhân hoặc nhóm, người liên quan | Một báo cáo mỗi phạm vi và chủ thể. Bản nhóm chỉ dùng phần công khai. |
| REPORT_SHARE | report, viewer, fields, expires_at, revoked_at | Còn hạn, chưa thu hồi và đúng người xem |
| ANNOTATION | share, author, evidence, text, created_at | Chỉ ghi trên phần được cấp và giữ riêng với phản hồi AI |

## 4. Đối chiếu khi nâng cấp

| v0.1 | Đích | Kiểm chứng |
|---|---|---|
| templates có code và version | TEMPLATE và TEMPLATE_VERSION | Mỗi phiên cũ trỏ đúng bản chính sách |
| state trên sessions | TASK_INSTANCE và trạng thái tổng phiên | Phiên đơn hiển thị đúng trạng thái cũ |
| submissions theo session | submissions theo task | Không trùng thứ tự, không mất review |
| reports duy nhất theo session | theo phạm vi và chủ thể | Mọi báo cáo cũ vẫn là riêng tư |
| owner_id cá nhân | Giữ chủ cá nhân, thêm assignment nếu tham gia lớp | Không tự thêm người xem vào dữ liệu lịch sử |

Trước chuyển đổi, đối chiếu số phiên theo trạng thái, thứ tự bài nộp, nguồn bằng chứng và quyền A/B. Sau chuyển đổi, cả dữ liệu giả nhiều task lẫn phiên đơn phải qua [kế hoạch chuyển mốc](../architecture/evolution-strategy.md).
