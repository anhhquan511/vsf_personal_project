# Kiến trúc WorkSim v0.1

**Đề xuất triển khai.** Một ứng dụng web, một backend chia module, một PostgreSQL. Trình duyệt chỉ nhận nội dung được phép công khai. Không cần dịch vụ hàng đợi riêng cho thử nghiệm cá nhân.

```mermaid
flowchart TD
    UI[React và TypeScript] --> API[FastAPI]
    API --> APP[Ca sử dụng]
    APP --> SIM[Quy tắc mô phỏng]
    APP --> DB[Kho phiên và giao dịch]
    APP --> AI[Điều phối BA và Tech Lead]
    DB --> PG[(PostgreSQL)]
    AI --> FAKE[Phản hồi giả]
    AI --> REAL[Bộ chuyển đổi LLM]
```

## Ranh giới trách nhiệm

| Module | Sở hữu | Giao tiếp với phần khác |
|---|---|---|
| Identity | Tài khoản demo, đăng nhập, thu hồi phiên đăng nhập | Cung cấp ID người dùng cho mỗi ca sử dụng |
| Simulation | Kịch bản, phiên, quy tắc chuyển trạng thái | Xác minh hành động theo bước và phiên bản |
| Conversation | Hỏi BA, dấu vết xác minh | Gửi chủ đề và phần ngữ cảnh được phép |
| Submission | Phiên bản code, test, phản biện | Cho đánh giá đúng phiên bản bất biến |
| Evaluation | Quy tắc, bằng chứng, quyết định và báo cáo | Đọc tĩnh, trả kết luận có căn cứ |
| AI | Hợp đồng phản hồi, ngữ cảnh và nhà cung cấp | Trả đề xuất có cấu trúc, không có quyền ghi trạng thái |

## Luồng ghi quan trọng

```mermaid
sequenceDiagram
    participant U as Người học
    participant A as API
    participant D as PostgreSQL
    participant W as Tác vụ AI
    U->>A: Nộp code và test
    A->>D: Khóa phiên, ghi v1 và tác vụ
    D-->>A: Đã commit
    A-->>U: 202 và mã tác vụ
    W->>D: Nhận việc đúng lần thử
    W->>W: Gọi mô hình và kiểm tra nguồn
    W->>D: Ghi review nếu còn hiệu lực
    U->>A: Đọc lại phiên
    A-->>U: Review hoặc cách thử lại
```

Thiết kế cho phép tác vụ nền cùng tiến trình sau commit. Khi tiến trình chết, bản ghi còn tồn tại để người học thử lại. Không giữ transaction trong thời gian đợi LLM. Mỗi lượt ghi cuối so khớp phiên, bản nộp, attempt và hạn xử lý. Xem [dữ liệu](../database/database-design.md) và [API](../api/api-specification.md).

## Cách mở rộng

Khi thử nhiều task, chuyển trạng thái học tập vào từng task instance và giữ tiến độ tổng của phiên riêng. Chỉ thêm worker độc lập nếu đo được tình trạng chờ tác vụ hoặc nhu cầu phục hồi tự động. Trước khi dùng dữ liệu thực, đánh giá lại phạm vi chia sẻ và thời gian lưu.

## Lựa chọn công nghệ ban đầu

| Phạm vi | Lựa chọn đề xuất | Khi nào xem lại |
|---|---|---|
| Giao diện | React, TypeScript và Vite. Form HTML có nhãn, CSS đơn giản hoặc Tailwind nếu đã cài | Chỉ bổ sung thư viện component khi các màn hình thật sự dùng chung |
| API | Python 3.12, FastAPI, Pydantic và HTTP polling | Cân nhắc SSE khi đo được chi phí polling cao hoặc cần stream nội dung |
| Dữ liệu | PostgreSQL, SQLAlchemy và Alembic | Chưa cần vector DB cho ba quy tắc có thể tra theo mã |
| Mô hình | Fake trước, thêm một adapter thật theo khóa được phép sử dụng | Chọn nhà cung cấp sau khi so độ chính xác tiếng Việt, chi phí và timeout |
| Điều phối | Hàm và bảng chuyển trạng thái. LangGraph là lựa chọn mở | Dùng graph khi có nhánh dài, lặp nhiều bước và cần quan sát từng nút |
| Đóng gói | Docker Compose cho môi trường demo | Chưa quyết định nền tảng production |

Repository hiện có tài liệu, chưa khóa phiên bản thư viện. Chỉ chọn SDK thực sự dùng và ghi phiên bản khi dựng môi trường.
