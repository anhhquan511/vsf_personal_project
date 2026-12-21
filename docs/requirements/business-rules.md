# WorkSim · Quy tắc nghiệp vụ

**Phiên bản 1.0 · BE-101** · [PRD](PRD.md) · [Ca sử dụng](use-cases.md) · [Nghiệm thu](acceptance-criteria.md)

## 1. Phiên và quyền truy cập

**BR-01 · Chủ sở hữu.** Mỗi phiên thuộc đúng một tài khoản demo đã xác thực. Backend xác định chủ sở hữu từ phiên đăng nhập và kiểm tra trên mọi thao tác, kể cả truy cập trực tiếp vào tin nhắn, bản nộp, review và báo cáo. Từ chối trước khi gọi AI. Đăng xuất không xóa tiến độ.

**BR-02 · Tính độc lập.** Mỗi lần bắt đầu mới có mã lệnh riêng. Tạo phiên, gắn phiên bản kịch bản và giao ticket đúng một lần cho mã lệnh đó. Không sử dụng ngữ cảnh giữa các phiên, kể cả cùng tài khoản. Khi mở lại, đọc trạng thái đã lưu. Không hồi tố thay đổi chính sách cho phiên đang làm.

**BR-03 · Chuyển trạng thái.** Mỗi phiên MVP có một task, dùng chung một trạng thái. Backend kiểm tra trạng thái hiện tại và số phiên bản trước khi ghi. Hành động ngoài bảng bị từ chối, giữ nguyên dữ liệu. Đọc và tải lại không gây chuyển trạng thái.

| Trạng thái hiện tại | Sự kiện và điều kiện | Trạng thái sau |
|---|---|---|
| Chưa có phiên | Khởi tạo và lưu ticket thành công | ASSIGNED |
| ASSIGNED | Người học chọn bắt đầu | IN_PROGRESS |
| IN_PROGRESS hoặc CHANGES_REQUESTED | Hỏi BA hoặc đọc phản hồi | Giữ nguyên |
| IN_PROGRESS hoặc CHANGES_REQUESTED | Lưu thành công bản nộp hợp lệ | IN_REVIEW |
| IN_REVIEW | Review đúng phiên bản, có bằng chứng và câu hỏi | AWAITING_DEFENSE |
| AWAITING_DEFENSE | Cần nói rõ hơn hoặc chỉ thiếu lời giải thích | AWAITING_DEFENSE |
| AWAITING_DEFENSE | Xác định điểm cần sửa trong code hoặc test | CHANGES_REQUESTED |
| AWAITING_DEFENSE | Đủ tiêu chí BR-11 | COMPLETED |
| COMPLETED | Mở báo cáo | COMPLETED, chỉ đọc |

## 2. Phần công khai và chính sách ẩn

**BR-04 · Ticket công khai.** PM giao văn bản cố định sau. Các phần còn lại của tài liệu dùng cho thiết kế và kiểm thử.

> BE-101 · Hủy đặt phòng. Khách muốn biết tỷ lệ hoàn tiền khi hủy. Hãy làm rõ chính sách với BA, nộp hàm Java nhận trạng thái đặt phòng và số phút nguyên còn lại trước giờ nhận phòng, kèm các ví dụ kiểm thử có kết quả kỳ vọng. Quy ước -1 nghĩa là không được hủy.

**BR-05 · Quyết định hoàn tiền.** Dữ liệu giả lập, đầu vào hợp lệ có trạng thái chuẩn và số phút nguyên. Xét theo thứ tự dưới đây, dừng ở điều kiện khớp đầu tiên. Không làm tròn thành số ngày.

| Quy tắc | Điều kiện | Kết quả |
|---|---|---|
| R1 | Trạng thái khác CONFIRMED hoặc số phút ≤ 0 | -1 |
| R2 | CONFIRMED và còn ít nhất 1.440 phút | 100 |
| R3 | CONFIRMED và còn từ 1 đến 1.439 phút | 50 |

Không suy diễn phí, thuế, đổi phòng, giao dịch thanh toán hay chính sách đặc biệt. Không yêu cầu người học viết API hoặc xử lý trạng thái null trong bài này.

**BR-06 · Giới hạn theo vai.** PM chỉ nhận nội dung công khai. Backend ánh xạ ý định hỏi sang các quy tắc liên quan trước khi sinh câu trả lời của BA. Cho phép hỏi nhiều ý và diễn đạt tương đương. Không trả đáp án mẫu, prompt hay bộ test ẩn khi người học yêu cầu. Câu hỏi mơ hồ cần hỏi lại. Câu ngoài phạm vi được ghi là chưa có chính sách. Mỗi câu trả lời có căn cứ lưu ID tin nhắn và quy tắc. Chỉ trả ra trình duyệt phần đã được phép hiển thị. Tech Lead nhận bản nộp cần đánh giá và quy tắc của chính phiên đó.

## 3. Bản nộp và xử lý sự cố

**BR-07 · Đầu vào.** Bắt buộc có văn bản Java không rỗng và ít nhất một ví dụ test ghi trạng thái, số phút và giá trị kỳ vọng. Cho phép nộp dù chưa hỏi BA. Nội dung được coi là dữ liệu để đọc tĩnh. Không thực thi, không dùng đoạn code làm lệnh cho Agent. Nếu yêu cầu sửa, bản mới phải thay đổi code hoặc test sau khi bỏ khoảng trắng ở hai đầu.

**BR-08 · Phiên bản và gửi trùng.** Mỗi lần nộp hợp lệ tạo bản bất biến tăng dần từ v1. Cùng mã thao tác và nội dung trả lại kết quả đã lưu. Dùng lại mã với nội dung khác bị từ chối. Hai yêu cầu đồng thời chỉ tạo một phiên bản nếu cùng xuất phát từ một trạng thái được phép nộp. Chỉ lưu một review hợp lệ cho mỗi bản. Phản hồi đến muộn không được ghi đè phiên bản mới.

**BR-09 · AI lỗi.** Khi hết 30 giây, lỗi nhà cung cấp, sai cấu trúc hoặc sai tham chiếu, đánh dấu lượt cần thử lại. Giữ nguyên trạng thái nghiệp vụ và đầu vào đã lưu. Dùng cùng mã thao tác để thử lại, bỏ kết quả cũ về trễ. Không ghi nhận lỗi hệ thống thành lỗi người học. Ghi lý do kỹ thuật trong nhật ký, giao diện chỉ hiển thị thông báo phù hợp.

## 4. Review, phản biện và kết quả

**BR-10 · Nhận xét có căn cứ.** Review phải chỉ ra phiên bản, quy tắc, trích đoạn tồn tại và một câu hỏi liên quan. Với test bị thiếu, nêu rõ bộ test đã nộp và giá trị biên cần bổ sung. Nếu code chưa đủ để suy luận, yêu cầu làm rõ. Không khẳng định đã chạy code. Khi bài đúng, đặt câu hỏi về lý do xử lý trạng thái hoặc giá trị biên. Không tạo lỗi giả.

**BR-11 · Điều kiện chốt bài.** Backend đối chiếu các trường đánh giá có cấu trúc với quy tắc của kịch bản. LLM không được ghi trạng thái trực tiếp. MVP chỉ đánh giá bằng đọc tĩnh và lập luận, không chứng nhận chương trình chạy đúng.

| Tiêu chí | Điều kiện hoàn thành |
|---|---|
| Triển khai | Có căn cứ cho thấy code xử lý cả R1, R2 và R3, không còn mâu thuẫn đã xác nhận. |
| Kiểm thử | Có ví dụ kỳ vọng đúng cho CONFIRMED tại 1.440, 1.439, 1 và 0 phút, cùng CANCELLED tại 2.880 phút. Không còn test sai. |
| Giải thích | Trả lời đúng câu hỏi review, chỉ ra kết quả hoặc nhánh xử lý và giải thích lý do theo quy tắc. |
| Hỏi BA | Ghi nhận riêng từng ý đã hỏi. Không đặt số lượt hỏi tối thiểu làm điều kiện hoàn thành. |

Sau phản biện, nếu có thiếu sót cụ thể trong code hoặc test, chuyển sang cần sửa và nêu rõ điều cần bổ sung. Nếu chỉ giải thích chưa rõ, cho trả lời lại trên cùng bản. Khi AI thiếu căn cứ, giữ nguyên bước và áp dụng BR-09. Nếu không còn thiếu sót, hoàn thành ngay, kể cả ở v1.

**BR-12 · Báo cáo.** Với từng R1–R3, lưu riêng trạng thái đã hỏi, nhận xét triển khai, test và bằng chứng. Dùng “chưa đủ bằng chứng” cho phần không xác minh được. Chỉ gắn nguồn tồn tại thuộc đúng phiên. Khi có nhiều phiên bản, trình bày ít nhất một thay đổi có căn cứ giữa bản đầu và cuối. Luôn có một gợi ý luyện tập. Không suy ra năng lực tuyển dụng hoặc điểm tổng hợp từ một ticket.
