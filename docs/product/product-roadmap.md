# WorkSim · Lộ trình phát triển sản phẩm

**Bản đề xuất ngày 21/12/2026** · [Tầm nhìn](product-vision.md) · [Tổng quan](product-overview.md) · [Danh mục chức năng](full-feature-list.md)

Chỉ v0.1 có khung thời gian 14 ngày. Các mốc sau thể hiện thứ tự ưu tiên dự kiến, phụ thuộc kết quả thử nghiệm và nguồn lực. Mã WS dùng để tra cứu trong danh mục. Phiên bản tài liệu PRD 1.0 mô tả bản sản phẩm v0.1.

| Mốc | Câu hỏi cần trả lời | Phạm vi dự kiến |
|---|---|---|
| v0.1 · Một ticket | Người học có hoàn thành được vòng hỏi, nộp, phản biện và sửa? | WS-01 đến WS-12 |
| v0.2 · Một sprint | Quyết định ở task trước có ảnh hưởng hợp lý tới task sau? | WS-13 đến WS-18 |
| v0.3 · Luyện tập thích ứng | Bài được gợi ý có giúp xử lý tốt hơn tình huống mới? | WS-19 đến WS-23 |
| v1.0 · Học theo nhóm | Mentor có tổ chức được buổi học nhiều vai mà vẫn phân biệt đóng góp cá nhân? | WS-24 đến WS-28 |

## v0.1 · Hoàn thành một ticket

**Nguồn lực giả định** — Một người phát triển, 4–5 giờ mỗi ngày. Ưu tiên chạy được từ đầu đến cuối trước khi mở rộng giao diện.

| Ngày | Kết quả bàn giao | Bài kiểm tra cuối chặng |
|---|---|---|
| 1–2 | Ticket, chính sách ẩn, dữ liệu biên và checklist đối chứng | Cho người học đọc riêng phần công khai. Nhờ mentor chỉ ra dữ kiện không thể tự suy ra. |
| 3–5 | Một phiên hoàn chỉnh với AI giả lập, có lưu tiến độ | Chạy cả nhánh đúng ngay và nhánh cần sửa bằng cùng dữ liệu mẫu. |
| 6–8 | BA và Tech Lead với ngữ cảnh riêng | Kiểm tra diễn đạt tương đương, câu ngoài phạm vi, lỗi AI và trích dẫn sai. |
| 9–10 | Phiên bản bài nộp, phản biện và báo cáo | Tải lại khi chờ review, nộp trùng và mở lại phiên đã kết thúc. |
| 11–12 | Nhật ký nghiệm thu và phản hồi người dùng nếu có | Đối chiếu các AC, ghi riêng thử nghiệm mô hình thật và phản hồi giả. |
| 13–14 | Bản demo hai nhánh, hướng dẫn chạy và giới hạn | Thử lại từ tài khoản mới, ghi lỗi chưa xử lý và quyết định phát hành. |

**Điều kiện phát hành** — AC-01 đến AC-21 trong `docs/requirements/acceptance-criteria.md` đều đạt trên cùng bản dựng. Các lượt bắt buộc kiểm tra bằng mô hình thật phải có kết quả riêng. Khi chưa chạy được, ghi “bị chặn”. Một demo dùng AI giả chỉ chứng minh luồng nghiệp vụ.

**Điều kiện đầu tư tiếp** — Quan sát người học ở bài mới theo [kế hoạch đo](product-vision.md). Nếu chưa tuyển được người thử, tiếp tục kiểm chứng trước khi tăng số vai. Nếu bị trễ, gộp giao diện và bỏ hiệu ứng. Giữ phân quyền, bằng chứng, thử lại khi lỗi và vòng sửa bài.

## v0.2 · Từ một ticket đến một sprint

Thêm một chuỗi gồm sửa chính sách, nhận báo lỗi và xử lý thay đổi. PM điều phối theo sự kiện. AI Tester chỉ sử dụng lỗi đã được xác nhận từ kịch bản hoặc kết quả kiểm thử có nguồn. Thử tích hợp GitHub ở chế độ đọc phần thay đổi do người học chọn nếu việc dán code gây mất ngữ cảnh.

**Qua mốc khi** cùng một kịch bản chạy lại được với lịch sử nhất quán, thay đổi ở task sau không viết lại đánh giá trước đó và mọi bug đều truy được tới bằng chứng. Nếu người dùng mất nhiều thời gian điều hướng hơn giải quyết công việc, giữ một màn hình và hoãn tích hợp.

## v0.3 · Luyện tập thích ứng

Gắn từng nhiệm vụ với kỹ năng có thể quan sát. Lưu lịch sử qua phiên khi được đồng ý, gợi ý bài kế tiếp và cho phép thử một lựa chọn khác từ điểm lưu. Ví dụ, người học thường bỏ sót điều kiện bằng ngưỡng sẽ được giao bài có mốc phí và ngoại lệ mới.

**Qua mốc khi** người học hiểu được lý do gợi ý và có thể bỏ qua, nhánh thử lại giữ nguyên bằng chứng của lần gốc, mentor kiểm tra được sự tiến bộ trên bài chưa từng thấy. Nếu chưa có đủ dữ liệu, dùng lộ trình cố định.

## v1.0 · Luyện tập theo nhóm và vai trò

Thử trước với hai vai BA và Backend Developer. Mở thêm QA hoặc nhóm ngành khác sau khi có kịch bản do người hiểu nghề thẩm định. Cung cấp cho mentor cách chọn bài, phân vai và xem báo cáo được phép chia sẻ.

**Qua mốc khi** mentor tự tổ chức được một phiên, người tham gia biết ai được xem dữ liệu nào, báo cáo nhóm tách được quyết định cá nhân và hệ thống vượt qua kiểm thử truy cập chéo giữa các nhóm.

## Ngoài lịch phát hành

Hội thoại giọng nói, IDE trực tuyến, thực thi mã, thành tích và avatar chỉ được xét khi có nhu cầu cụ thể. Thực thi mã cần đánh giá riêng về cách ly môi trường, tài nguyên và chi phí. Sau mỗi thử nghiệm, ghi ngày, nhóm người thử, bằng chứng, quyết định giữ hoặc bỏ và ảnh hưởng tới phạm vi.
