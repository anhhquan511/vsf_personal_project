# 03 · Một phiên thực tập Backend

Quy trình phục vụ đào tạo do dự án thiết kế. [Tài liệu GitHub về review pull request](https://docs.github.com/en/pull-requests/reference/pull-request-reviews) mô tả việc bình luận, yêu cầu sửa và chấp thuận. Dự án mượn ba hành động này cho bài tập. Thứ tự giao việc và vai trò bên dưới chưa được xác nhận là quy trình của bất kỳ công ty cụ thể nào.

## Phần hiển thị cho người học

**BE-101 — Hủy đặt phòng.** Khách cần biết tỷ lệ được hoàn khi hủy phòng. Hãy hỏi BA để làm rõ chính sách, rồi nộp hàm Java tính tỷ lệ hoàn tiền cùng các trường hợp kiểm thử. PM cung cấp ticket, BA trả lời câu hỏi, Tech Lead nhận xét bài làm. Người học có thể sửa và gửi lại.

## Phần dành cho người thiết kế kịch bản

Tách nội dung này khỏi màn hình người học. Không gửi toàn bộ đáp án sang trình duyệt. Các con số do dự án đặt ra.

| Mã | Điều cần hỏi | Câu trả lời chuẩn của BA |
|---|---|---|
| R1 | Booking nào được hủy? | Chỉ CONFIRMED và chưa tới giờ nhận phòng. Trường hợp khác trả về -1, nghĩa là không được hủy. |
| R2 | Điều kiện hoàn toàn bộ | Còn ít nhất 24 giờ đến lúc nhận phòng thì hoàn 100%. Tính theo số phút thực tế còn lại. |
| R3 | Nếu hủy muộn thì sao? | Còn từ 1 đến 1.439 phút thì được hủy và hoàn 50%. |

Dữ liệu đầu vào gồm trạng thái và số phút nguyên còn lại. Thử với CONFIRMED ở 1.440, 1.439, 1 và 0 phút, kỳ vọng lần lượt 100, 50, 50, -1. Thử CANCELLED ở 2.880 phút, kỳ vọng -1. Loại trừ tính thuế, phí và xử lý thanh toán thật.

## Vai trò và diễn biến

1. PM giao BE-101 theo mẫu cố định. BA nhận câu hỏi tự do. Nếu người học hỏi nhiều điều trong một lượt, chấp nhận mọi ý đúng, không buộc họ nhập từ khóa.
2. Backend chỉ cấp cho BA những quy tắc liên quan đến câu hỏi. Nếu chưa rõ ý, BA đề nghị làm rõ. Nếu chính sách chưa quy định, ghi nhận câu hỏi mở. Không tự đặt tỷ lệ mới.
3. Người học gửi đoạn code và mô tả test. Tech Lead dẫn đúng dòng điều kiện và hỏi “Nếu còn đúng 1.440 phút, hàm trả về gì?”. Ghi rõ nhận xét dựa trên đọc tĩnh. MVP không chạy code Java người dùng gửi.
4. Nếu câu trả lời hoặc test mâu thuẫn với R2, yêu cầu sửa. Nếu đúng ngay, hỏi vì sao phải kiểm tra trạng thái trước khi xét thời gian. Không tạo lỗi giả để ép người học sửa.
5. Báo cáo nối từng quy tắc với câu hỏi, câu trả lời, đoạn code và test. Phân biệt “đã hỏi”, “đã xử lý đúng” và “chưa đủ bằng chứng”.

## Tiêu chí kiểm thử kịch bản

- Hai cách hỏi “trước đúng một ngày” và “còn 1.440 phút” phải dẫn tới cùng kết luận.
- Nếu LLM không phản hồi, giữ nguyên lượt và cho phép thử lại. Gửi trùng một lần nộp chỉ tạo một bản review.
- Người học chưa hỏi về R2 nhưng code đúng vẫn nhận điểm triển khai. Chấm việc xác minh yêu cầu bằng bằng chứng riêng.
- Mentor cần nhận xét mức chân thực, tính hợp lý của thông tin ban đầu và quyền sửa bài trước khi dùng với lớp học.
