# WorkSim · Kiến trúc đa tác tử

[Thiết kế Agent v0.1](agent-design.md) · [Điều phối hiện tại](agent-workflow.md) · [Bộ máy kịch bản](../scenarios/scenario-engine.md)

Một vai mô phỏng không nhất thiết cần một mô hình hoặc tiến trình riêng. WorkSim định nghĩa vai bằng nhiệm vụ, ngữ cảnh được nhận, kiểu đầu ra và giới hạn thao tác. Bộ điều phối chọn vai theo sự kiện đã xác thực.

## Phân công và ranh giới thông tin

| Vai | Mốc | Nhận | Trả về | Không được làm |
|---|---|---|---|---|
| PM theo mẫu | v0.1 | Ticket công khai đã khóa phiên bản | Lời giao việc cố định | Tự thay hạn hoặc yêu cầu |
| AI BA | v0.1 | Lượt hỏi và các cặp hỏi đáp liên quan trong phiên | Ý định, đề nghị làm rõ hoặc câu trả lời theo luật đã duyệt | Đưa lời giải Java hay toàn bộ test ẩn |
| AI Tech Lead | v0.1 | Bản nộp, test, phản biện và quy tắc được phép | Nhận xét có nguồn và một câu hỏi | Thực thi code, tự chấm đạt, gán lỗi giả |
| PM tương tác | v0.2 | Việc đang mở, trở ngại được báo và thay đổi đã duyệt | Câu hỏi tiến độ hoặc gợi ý bước tiếp | Tự thay đổi hợp đồng đã giao |
| AI Tester | v0.2 | Phiếu nguồn có bằng chứng và phiên bản liên quan | Mô tả tái hiện, kỳ vọng, sai lệch và loại nguồn | Gọi dữ liệu mẫu là kết quả chạy thực |
| Trợ lý luyện tập | v0.3 | Hồ sơ được cho phép, nhãn kỹ năng, đề khả dụng | Lý do đề xuất và phương án thay thế | Suy diễn đặc điểm cá nhân ngoài phạm vi |
| Hỗ trợ mentor | v1.0 | Báo cáo đang được chia sẻ | Tóm tắt có trích dẫn chờ mentor duyệt | Đọc hội thoại riêng, tự công bố đánh giá |

Senior Developer, Customer và HR là vai tùy chọn cho kịch bản khác. Chưa có yêu cầu phải xây thêm Agent độc lập cho các vai này. Đánh giá cuối do luật nghiệp vụ xử lý. Công cụ biên soạn có thể gợi ý tình huống nháp, mentor kiểm tra trước khi phát hành.

## Trao đổi qua sự kiện

```mermaid
sequenceDiagram
    participant L as Người học
    participant O as Bộ điều phối
    participant B as BA
    participant T as Tech Lead
    participant E as Đánh giá
    L->>O: Câu hỏi trước khi nộp
    O->>B: Chủ đề và ngữ cảnh được cấp
    B-->>O: Ý định và căn cứ
    O-->>L: Trả lời hợp lệ
    L->>O: Nộp bản đã chọn
    O->>T: Mã bản và dữ liệu cần review
    T-->>O: Trích dẫn và câu hỏi
    O-->>L: Yêu cầu giải thích
    L->>O: Phản biện
    O->>E: Bằng chứng đúng phiên bản
    E-->>O: Kết quả theo luật
```

## Hợp đồng xử lý

Một lệnh nội bộ có operation_id, attempt, role, session_id, task_id khi có, scenario_version, submission_version nếu liên quan, allowed_refs và deadline. Backend tự cấp quyền truy xuất từng nguồn. Không lấy trường quyền từ nội dung chat. Sau MVP bổ sung branch_id và phạm vi nhóm khi các chức năng đó được bật.

Ví dụ đề xuất nội bộ cho QA sau MVP. Các ID là ví dụ giả lập.

```json
{
  "role": "qa",
  "kind": "issue_candidate",
  "task_id": "BE-102",
  "source_type": "scenario_fixture",
  "evidence_refs": ["fixture:BE-102@1:F01"],
  "summary": "Dữ liệu mô phỏng cho thấy mức hoàn sai ở biên.",
  "needs_review": true
}
```

Bộ điều phối kiểm tra ID nguồn tồn tại, vai có quyền, nguồn gắn đúng bản và sai lệch có thật. Chỉ tạo phiếu một lần nếu đạt. Nếu đầu ra thiếu căn cứ, chuyển thành câu hỏi cần làm rõ hoặc đánh dấu lỗi, không làm giảm kết quả học.

## Bộ nhớ, chi phí và trường hợp bất thường

- v0.1 chỉ dùng ngữ cảnh phiên đang mở theo vai. v0.2 chỉ chuyển kết luận cần thiết qua task. v0.3 yêu cầu đồng ý riêng trước khi dùng lại dữ liệu giữa các phiên. v1.0 tách riêng kênh nhóm.
- Không để các vai tự gọi nhau vô hạn. Mỗi lượt có số lần thử, hạn và mã tác vụ. MVP dùng hạn 30 giây theo BR-09. Kết quả đến trễ hoặc sau khi quyền bị thu hồi không được công bố.
- Khi BA và Tech Lead diễn giải khác nhau, đối chiếu phiên bản chính sách đã gắn lúc giao. Ghi nhận mâu thuẫn để xem lại, giữ trạng thái cho đến khi có căn cứ hợp lệ.
- Theo dõi số token, chi phí, độ trễ và tỷ lệ lỗi theo tác vụ. Nếu vượt ngân sách đề xuất cho phiên, dừng gọi và cho lưu tiến độ. Không thay bằng dữ liệu giả rồi hiển thị như kết quả thật.

## Ca kiểm tra trước khi mở thêm vai

| Tình huống | Điều phải quan sát |
|---|---|
| Hai phiên cùng người, hai phiên bản chính sách | BA không lấy câu trả lời của phiên trước |
| Tech Lead nhận đoạn trích từ bản cũ | Từ chối nhận xét và giữ bản mới |
| QA chỉ nhận dự đoán từ mô hình | Không tạo phiếu xác nhận lỗi |
| Mentor bị rút quyền trong lúc tóm tắt | Không hiển thị hoặc gửi bản tóm tắt |
| Hai Agent cùng đề nghị chuyển trạng thái | Chỉ một lệnh hợp lệ theo revision được ghi |
