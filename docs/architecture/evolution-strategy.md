# Chiến lược nâng cấp và quay lui

[PRD toàn sản phẩm](../requirements/full-product-prd.md) · [Kiến trúc đích](target-architecture.md) · [Backlog](../planning/product-backlog.md)

Mỗi mốc cần hai quyết định riêng. Nhóm kỹ thuật xác nhận có thể vận hành phiên bản mới. Người phụ trách sản phẩm xác nhận vấn đề được giải quyết đáng để đầu tư tiếp. Các tiêu chí dưới đây là đề xuất cho giai đoạn sau, chưa phải kết quả nghiệm thu.

## 1. Giữ v0.1 gọn trong 14 ngày

Một người học, một ticket, PM theo mẫu, hai vai AI, review tĩnh. Giữ mã phiên, version kịch bản, giao diện nhà cung cấp và trích dẫn bài nộp ổn định. Chưa thêm bảng nhóm, trí nhớ liên phiên hay worker riêng.

- Điều kiện kỹ thuật theo [PRD](../requirements/PRD.md) và [test report](../testing/test-report.md). 21 AC và 5 lượt bổ sung với mô hình thật cần được ghi riêng trên cùng bản dựng. Nếu còn bị chặn, công bố giới hạn của demo.
- Điều kiện nghiên cứu theo [kế hoạch kiểm chứng](../research/worksim/04-validation.md). So sánh với checklist. Ghi rõ khi chưa có dữ liệu thật.
- Khi thiếu thời gian, giảm số màn hình, giữ đủ hai nhánh, thử lại và phân quyền.

## 2. v0.1 → v0.2 · Từ phiên đơn tới nhiều task

**Thứ tự.** Thêm task_instances, tạo một hàng cho mỗi phiên cũ, sao chép trạng thái học tập và gắn bản nộp vào task. Chạy thử trên bản sao dữ liệu, so số lượng, trạng thái và thứ tự. Tạm dừng ghi trong cửa sổ chuyển đổi nhỏ nếu chưa có cơ chế đồng bộ thay đổi. Bật đọc mới cho nhóm thử trước khi mở tạo sprint.

**Điều kiện mở rộng.** Phiên đơn cũ vẫn qua AC-01–21. Chạy BE-101 và BE-102, phát hai lần cùng sự kiện, chỉ xuất hiện một task mới. Không có kết luận QA thiếu nguồn. Thử khi không có quyền GitHub. Nếu GitHub chưa đem lại lợi ích rõ, giữ nộp thủ công.

**Quay lui.** Tắt tạo sprint mới. Trả luồng đơn về cách đọc cũ sau khi đồng bộ lại các thay đổi tương thích. Giữ phiên nhiều task ở chế độ chỉ đọc trên bản tương thích cho đến khi khắc phục. Không ép gộp nhiều task thành một.

## 3. v0.2 → v0.3 · Học thích ứng

**Thứ tự.** Bật quyền ghi nhớ trước, sau đó mới lập hồ sơ. Ban đầu chỉ ghi nhận bằng chứng người học chọn. So gợi ý với lộ trình cố định. Thử checkpoint riêng trước khi dùng kết quả phân nhánh trong phân tích.

**Điều kiện mở rộng.** Người từ chối vẫn học được. Sau thu hồi không có đề xuất mới dựa trên hồ sơ cũ. Nhánh mới giữ nguyên dữ liệu gốc. Đánh giá tiến bộ trên bài tương đương chưa làm. Nếu chưa có hai bài tương thích, không công bố kết luận tiến bộ.

**Quay lui.** Tắt gợi ý và tạo nhánh mới, trả lộ trình cố định. Tiếp tục xử lý yêu cầu xóa. Trước khi khôi phục bản sao phải áp dụng lại thông tin thu hồi để tránh phục hồi quyền đã mất.

## 4. v0.3 → v1.0 · Nhiều vai và lớp

**Thứ tự.** Tạo thư viện đề phiên bản, quyền soạn và duyệt, nhóm và vai. Chạy thử một lớp, hai nhóm, hai vai BA và Developer. Mở chia sẻ báo cáo sau khi kiểm chứng bảng quyền.

| Thao tác | Người học | Đồng đội | Quản lý lớp | Mentor |
|---|---|---|---|---|
| Mở chat cá nhân | Chính chủ | Không | Không | Không |
| Đọc bàn giao nhóm | Khi đúng vai | Khi là người nhận | Không mặc định | Khi được giao vai nhận |
| Xem tiến độ lớp | Phần của mình | Không | Lớp phụ trách | Khi được cấp quyền lớp |
| Chú thích báo cáo | Xem phản hồi của mình | Không | Không mặc định | Đúng phần được chia sẻ và còn hạn |

**Điều kiện mở rộng.** Từ chối truy cập khác nhóm, đổi vai giữa lượt và thu hồi khi đang tạo nhận xét đều đúng. Mọi bàn giao có tác giả. Mentor tự tổ chức được phiên. Dừng mở lớp nếu có lộ dữ liệu.

**Quay lui.** Khóa chức năng tạo lớp và chia sẻ mới, ngăn tiếp tục đọc phạm vi có sự cố. Giữ phiên cá nhân độc lập. Lưu dấu vết đã ẩn dữ liệu để xác định ảnh hưởng và kiểm tra lại trước khi bật.

## 5. Quyết định cần lưu sau mỗi lần thử

Ghi phiên bản nguồn và đích, ID WS, commit, trạng thái trước/sau migration, kết quả test, dấu hiệu sử dụng thật, sự cố, người phụ trách và quyết định tiếp tục, chỉnh sửa hoặc hoãn. Cập nhật ADR liên quan khi thay đổi quyết định kiến trúc. Không xóa cấu trúc cũ trong cùng lần phát hành khi vẫn cần quay lui.
