# WorkSim · Tổng quan sản phẩm

**Nền tảng mô phỏng môi trường làm việc thực tế bằng AI Multi-Agent** · 21/12/2026

[Tầm nhìn](product-vision.md) · [Lộ trình](product-roadmap.md) · [Danh mục chức năng](full-feature-list.md)

## WorkSim hoạt động thế nào?

Người học tham gia một dự án giả lập, nhận việc từ quản lý dự án (PM), hỏi chuyên viên phân tích nghiệp vụ (BA), nộp bài và phản biện với trưởng nhóm kỹ thuật (Tech Lead). Hệ thống lưu lại cả quá trình để người học xem quyết định nào đã dẫn đến kết quả cuối.

Phiên bản đầu tập trung vào một buổi 20–30 phút dành cho Backend Developer Intern. Người học cần biết viết hàm Java và mô tả test cơ bản. Không cần kết nối kho mã nguồn cá nhân.

## Một phiên mẫu từ góc nhìn người học

**BE-101 · Hủy đặt phòng.** Khách muốn biết tỷ lệ hoàn tiền khi hủy. Người học nhận trạng thái đặt phòng và số phút còn lại trước giờ nhận phòng. Đầu ra là một hàm Java và các ví dụ kiểm thử.

| Bước | Hành động của người học | Phản hồi của WorkSim |
|---|---|---|
| 1. Nhận việc | Đăng nhập tài khoản demo, mở BE-101, đọc yêu cầu | PM giao ticket theo mẫu. Có thể bắt đầu mới hoặc tiếp tục phiên đã lưu. |
| 2. Làm rõ | Hỏi “Nếu khách hủy đúng một ngày trước khi nhận phòng thì sao?” | BA trả lời theo chính sách liên quan và lưu căn cứ cho câu trả lời. |
| 3. Nộp bài | Gửi hàm Java và ít nhất một ví dụ có đầu vào, kết quả mong đợi | Hệ thống lưu v1 và hiển thị trạng thái đang review. |
| 4. Phản biện | Dự đoán kết quả ở một trường hợp cụ thể, giải thích vì sao | Tech Lead đối chiếu với điều kiện trong phiên bản đang xét. |
| 5. Sửa hoặc hoàn thành | Sửa code hoặc test nếu có thiếu sót. Nếu chỉ thiếu giải thích, trả lời tiếp. | Hệ thống giữ v1, tạo v2 khi nộp lại. Bài đúng ngay có thể hoàn thành ở v1. |
| 6. Nhìn lại | Mở báo cáo và chọn nội dung cần luyện | Báo cáo nối từng quy tắc với câu hỏi, bài nộp, test và lời giải thích. |

## Ví dụ phản hồi có thể kiểm chứng

Ví dụ sau dành cho người thiết kế demo. Không hiển thị toàn bộ chính sách ngay khi giao ticket.

> **Tech Lead:** Trong v1, em dùng `minutes > 1440`. Với một phòng đã xác nhận và còn đúng 1.440 phút, hàm sẽ trả về bao nhiêu? Kết quả đó có khớp với câu trả lời của BA không?

Người học giải thích rằng v1 trả 50 trong khi BA xác nhận hoàn 100 ở đúng ngưỡng. Sau khi nộp v2 dùng `>=`, người học bổ sung hai ví dụ tại 1.440 và 1.439 phút. Các điều kiện còn lại vẫn phải đạt tiêu chí của BE-101.

| Mục báo cáo | Bằng chứng minh họa |
|---|---|
| Làm rõ yêu cầu | Lượt hỏi về đúng một ngày và câu trả lời của BA |
| Triển khai | Điều kiện so sánh thay đổi giữa v1 và v2 |
| Kiểm thử | Hai ví dụ ở sát ngưỡng với kết quả mong đợi 100 và 50 |
| Luyện tiếp | Trước khi viết hàm, thử nêu điều kiện ngay trước, đúng tại và ngay sau mỗi mốc |

WorkSim đọc tĩnh bài nộp ở v0.1. Ví dụ trên là suy luận từ đoạn mã và chính sách giả lập. Giao diện phải nói rõ khi nào chưa có bằng chứng chạy chương trình.

## Trách nhiệm của từng thành phần

| Thành phần | Quyền và trách nhiệm | Giới hạn |
|---|---|---|
| PM theo mẫu | Giao đúng phiên bản ticket và chỉ dẫn | Chưa giao việc động trong v0.1 |
| AI BA | Hiểu câu hỏi tiếng Việt, làm rõ ý mơ hồ và trả lời theo chính sách được cấp | Không tự đặt thêm chính sách hoặc gửi toàn bộ đáp án |
| AI Tech Lead | Đọc bài hiện tại, trích dẫn, đặt câu hỏi và đề xuất nhận xét | Không tự duyệt bài hoặc khẳng định đã chạy test |
| Bộ điều phối mô phỏng | Quản lý quyền, phiên, trạng thái và bản nộp. Kiểm tra căn cứ trước khi chuyển bước | Lỗi dịch vụ AI không làm mất bài hoặc giảm đánh giá |
| Người học | Chủ động hỏi, thực hiện và giải thích quyết định | Chỉ truy cập dữ liệu của mình |

## Ba màn hình cho bản đầu

1. **Danh sách phiên.** Xem bài mẫu, trạng thái, lần cập nhật và hành động tiếp theo. Khi chưa có phiên, hiện nút bắt đầu.
2. **Không gian thực tập.** Giữ ticket cạnh khung hỏi BA, vùng nhập code và test. Khi nộp xong, chuyển trọng tâm sang review và phản biện. Nếu chờ quá 30 giây, cho thử lại trên đúng dữ liệu đã lưu.
3. **Báo cáo.** Xem bằng chứng theo từng quy tắc, so sánh bản đầu và cuối khi có sửa, chọn luyện lại trong phiên riêng.

## Từ một buổi học đến nền tảng nhiều vai trò

Ở giai đoạn sau, các ticket có thể liên kết thành một sprint. Quyết định trước đó tạo dữ liệu cho nhiệm vụ sau, ví dụ QA báo một lỗi biên còn tồn tại. Khi có đủ lịch sử và sự đồng ý của người học, hệ thống có thể đề xuất bài luyện phù hợp. Xa hơn, hai người thật có thể cùng đóng vai BA và Developer trong một kịch bản có AI hỗ trợ.

Các hướng trên thuộc [lộ trình đề xuất](product-roadmap.md). Với bản 14 ngày, các file trong `docs/requirements/` quy định phạm vi và điều kiện nghiệm thu.
