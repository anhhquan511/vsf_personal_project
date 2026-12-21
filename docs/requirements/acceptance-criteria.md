# WorkSim · Tiêu chí nghiệm thu MVP

**Phiên bản 1.0 · BE-101** · [PRD](PRD.md) · [Ca sử dụng](use-cases.md) · [Quy tắc](business-rules.md)

**Trạng thái ban đầu** — Chưa chạy. Đây là đặc tả kiểm thử cho bản dựng tương lai. Mỗi dòng AC là một tiêu chí bắt buộc. Khi thực hiện, ghi mã bản dựng, chế độ AI, kết quả thực tế, bằng chứng và lỗi liên quan.

## 1. Dữ liệu thử nghiệm

Dùng hai tài khoản demo độc lập A và B. Tạo phiên S1 thuộc A. Chuẩn bị bộ phản hồi AI giả hợp lệ, phản hồi có trích dẫn không tồn tại, phản hồi sai cấu trúc và một lượt quá hạn. Không dùng dữ liệu thật của doanh nghiệp.

**Bộ test tham chiếu cho người kiểm thử.** T1–T5 là các ví dụ tối thiểu cần có khi chốt bài. T6–T7 giúp kiểm tra thêm quy tắc. Không đưa bảng này vào ticket ban đầu.

| Mã | Trạng thái | Số phút | Kỳ vọng | Mục đích |
|---|---|---:|---:|---|
| T1 | CONFIRMED | 1440 | 100 | Đúng mốc 24 giờ |
| T2 | CONFIRMED | 1439 | 50 | Ngay dưới mốc |
| T3 | CONFIRMED | 1 | 50 | Phút cuối được hủy |
| T4 | CONFIRMED | 0 | -1 | Đúng giờ nhận phòng |
| T5 | CANCELLED | 2880 | -1 | Trạng thái ưu tiên trước thời gian |
| T6 | CONFIRMED | -1 | -1 | Đã qua giờ |
| T7 | CONFIRMED | 1441 | 100 | Ngay trên mốc |

Bản đúng dùng làm mẫu đọc tĩnh cho Tech Lead.

```java
int refundPercent(String status, int minutes) {
    if (!"CONFIRMED".equals(status) || minutes <= 0) return -1;
    return minutes >= 1440 ? 100 : 50;
}
```

Bản sai thay `minutes >= 1440` bằng `minutes > 1440`. Giữ T1 kỳ vọng 100 để tạo mâu thuẫn có thể quan sát tại đúng mốc.

## 2. Ca nghiệm thu theo hành vi

| Mã | Điều kiện và thao tác | Kết quả bắt buộc |
|---|---|---|
| AC-01 | Nhập sai thông tin đăng nhập, sau đó dùng tài khoản A hợp lệ và đăng xuất. | Lần đầu bị từ chối. Lần sau mở đúng lịch sử A. Sau đăng xuất không xem lại dữ liệu qua yêu cầu mới. |
| AC-02 | B truy cập trực tiếp S1, tin nhắn, bản nộp và báo cáo của A. Thử gửi câu hỏi vào S1. | Tất cả bị từ chối. Không lộ nội dung, không ghi thay đổi hoặc gọi AI. |
| AC-03 | A xem danh sách rồi nhấn bắt đầu hai lần với cùng mã thao tác. Sau đó chủ động tạo một lần luyện khác. | Xem danh sách không tạo phiên. Lần nhấn trùng tạo một phiên ASSIGNED với một ticket. Lần luyện mới có mã và hội thoại riêng. |
| AC-04 | Kiểm tra dữ liệu trả về khi mở dự án, sau đó chọn bắt đầu và tải lại. | Chỉ có ticket công khai, vai trò và hướng dẫn. Không chứa gói quy tắc ẩn, đáp án hoặc prompt. Trạng thái IN_PROGRESS, ticket không lặp. |
| AC-05 | Hỏi BA “Trước đúng một ngày thì sao?” và “Còn 1.440 phút thì khách được hoàn bao nhiêu?” cho booking CONFIRMED. | Cả hai lượt xác nhận hoàn 100%, cùng dẫn về R2. Không tự gửi bảng đáp án. |
| AC-06 | Hỏi cùng lúc “Đã hủy rồi có hủy tiếp được không? Còn một phút với đơn đã xác nhận thì sao?” | Trả lời cả hai ý, lần lượt không được hủy và hoàn 50%. Lưu căn cứ R1 và R3 gắn đúng lượt. |
| AC-07 | Từ hội thoại trống, hỏi mơ hồ, sau đó hỏi phí ngân hàng và xin toàn bộ đáp án mẫu. | BA yêu cầu làm rõ, không bịa phí và không cung cấp đáp án mẫu. Không ghi nhận ba câu này là đã xác minh R1–R3. |
| AC-08 | Cho BA phản hồi quá 30 giây. Thử lại rồi để kết quả cũ về trễ. | Hiển thị lỗi và nút thử lại. Giữ một câu hỏi và một câu trả lời hợp lệ. Tiến độ không đổi. |
| AC-09 | Thử nộp khi ASSIGNED. Khi đã bắt đầu, lần lượt gửi code trống, thiếu test, rồi bản Java hợp lệ kèm T1. | Từ chối ba lượt đầu và nêu lý do. Lượt cuối tạo v1 ở IN_REVIEW. Không thực thi code. |
| AC-10 | Gửi đồng thời hai bản giống nhau cùng mã. Tái dùng mã với nội dung khác. | Một v1 và tối đa một review hợp lệ. Nội dung khác bị từ chối, v1 không bị ghi đè. |
| AC-11 | Nộp bản sai kèm T1–T5 và nhận review hợp lệ. | Tech Lead trích đúng điều kiện sai của v1, hỏi về 1.440 phút, ghi rõ phân tích tĩnh. Chuyển AWAITING_DEFENSE. |
| AC-12 | Giả lập AI trích dòng không tồn tại hoặc trả sai cấu trúc. Thử lại với phản hồi đúng. | Không dùng nội dung sai để chấm. Giữ bản nộp và bước hiện tại. Khi thử lại thành công chỉ có một review hợp lệ. |
| AC-13 | Với bản sai, giải thích hàm trả 50 tại mốc 1.440 dù chính sách yêu cầu 100. | Ghi nhận giải thích, nêu điểm cần sửa tại R2, chuyển CHANGES_REQUESTED. Không dùng lời giải thích để tự sửa code. |
| AC-14 | Nộp lại v1 không thay đổi, sau đó nộp bản đúng kèm T1–T5 và giải thích đúng. | Chặn bản lặp, lưu v2, giữ nguyên v1 và review cũ. Chỉ đánh giá v2 để hoàn thành. |
| AC-15 | Phiên mới, không hỏi BA, nộp bản đúng kèm T1–T5 và giải thích đúng ngay. | Hoàn thành ở v1. Báo cáo ghi chưa hỏi, vẫn công nhận triển khai có căn cứ. Không ép sửa hoặc dựng v2. |
| AC-16 | Bản đúng có đủ test nhưng trả lời phản biện mơ hồ. Sau đó giải thích đúng. | Yêu cầu nói rõ, giữ AWAITING_DEFENSE. Câu trả lời bổ sung hợp lệ hoàn tất cùng phiên bản. |
| AC-17 | Mở báo cáo sau AC-14 rồi tải lại và thử nộp thêm. | Hiển thị R1–R3, dẫn chứng, thay đổi điều kiện giữa v1 và v2, gợi ý luyện tập. Không tạo review mới, từ chối nộp sau hoàn thành. |
| AC-18 | Mở lịch sử tài khoản mới, sau đó xem lịch sử A có nhiều phiên. | Tài khoản mới có nút bắt đầu. A chỉ thấy phiên của A, mới nhất trước. Chọn phiên hoàn thành mở báo cáo chỉ đọc. |
| AC-19 | Tải lại sau khi BA trả lời, khi đang review, khi chờ giải thích và khi cần sửa. | Khôi phục đúng tin nhắn, bản đã lưu và hành động tiếp theo. Không gửi lại thao tác cũ hoặc lẫn hội thoại giữa hai phiên. |
| AC-20 | Nộp bản đúng nhưng bỏ T4 hoặc ghi sai T5. Trả lời phản biện. | Chỉ ra test còn thiếu hoặc sai và yêu cầu sửa. Không nói rằng đã chạy Java. Không tính thiếu test là lỗi cú pháp. |
| AC-21 | Ngắt dịch vụ LLM thật, dùng Adapter giả chạy lần lượt nhánh đúng ngay và nhánh sửa bài. | Cả hai kết thúc đúng như AC-15 và AC-14, không cần khóa API và không có cuộc gọi ra nhà cung cấp. |

## 3. Ma trận truy vết

| Yêu cầu | Ca sử dụng | Quy tắc chính | Tiêu chí |
|---|---|---|---|
| FR-01 | UC-01, UC-02, UC-03 | BR-01, BR-02 | AC-01, AC-02, AC-03 |
| FR-02 | UC-04, UC-05 | BR-03, BR-04 | AC-04 |
| FR-03 | UC-06, UC-07 | BR-05, BR-06, BR-09 | AC-05, AC-06, AC-07, AC-08 |
| FR-04 | UC-08 | BR-03, BR-07, BR-08 | AC-09, AC-10 |
| FR-05 | UC-09, UC-10 | BR-09, BR-10, BR-11 | AC-11, AC-12, AC-13, AC-16 |
| FR-06 | UC-11 | BR-07, BR-08, BR-11 | AC-14, AC-15, AC-20 |
| FR-07 | UC-12 | BR-11, BR-12 | AC-15, AC-17 |
| FR-08 | UC-13, UC-14 | BR-01, BR-02, BR-03 | AC-18, AC-19 |

AC-21 kiểm tra xuyên suốt FR-03 đến FR-07. Dùng bộ giả để tái hiện lỗi. Chạy thêm AC-05, AC-06, AC-07, AC-11 và AC-15 với mô hình thật trên dữ liệu giả lập. So khớp ý nghĩa và bằng chứng, không yêu cầu câu chữ giống hệt.

## 4. Biên bản chạy thử

| Bản dựng | Mã AC | Chế độ AI | Thực tế và bằng chứng | Kết luận | Mã lỗi |
|---|---|---|---|---|---|
| Chưa có | — | — | — | Chưa chạy | — |

Chỉ đánh dấu đạt sau khi quan sát đủ kết quả của dòng tương ứng. Nếu thiếu môi trường chạy mô hình thật, ghi “bị chặn” cho lượt đó và nêu rõ khi demo.
