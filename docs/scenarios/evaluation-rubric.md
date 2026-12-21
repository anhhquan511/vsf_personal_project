# Đánh giá theo bằng chứng

Mục đích là xác định bước luyện tiếp. Không cộng điểm tổng, không chấm số lượt chat. [BR-11 và BR-12](../requirements/business-rules.md) là điều kiện chốt bài.

| Trục | Dữ kiện cần có | Ví dụ nhận xét phù hợp |
|---|---|---|
| Xác minh yêu cầu | Cặp tin nhắn BA theo R1–R3. Với mỗi ý ghi đã hỏi hoặc chưa hỏi | “Em đã xác nhận mốc 24 giờ nhưng chưa hỏi trạng thái nào được hủy.” |
| Triển khai | Trích đoạn của bản đang xét. Đánh giá riêng R1, R2, R3 | “v1 dùng > ở dòng 3 nên đúng 1.440 phút đi vào nhánh 50.” |
| Test | T1–T5 đúng, mọi test thêm đều nhất quán | “Bộ test chưa có trường hợp đúng giờ nhận phòng.” |
| Giải thích | Câu trả lời chỉ ra nhánh, kết quả và lý do | “Em đã phân biệt được điều kiện hợp lệ và mức hoàn.” |

## Quyết định sau phản biện theo thứ tự ưu tiên

1. Dữ liệu AI không hợp lệ, hết thời gian hoặc sai nguồn → RETRYABLE. Không ghi lỗi cho người học.
2. Bằng chứng chỉ ra sai code, test sai hoặc thiếu test bắt buộc → CHANGES_REQUESTED. Nêu đúng chỗ cần sửa, không thay code.
3. Chưa hiểu được ý nghĩa đoạn code hoặc lời giải thích → AWAITING_DEFENSE. Yêu cầu giải thích thêm, không kết luận từ việc thiếu bằng chứng.
4. Đủ căn cứ R1–R3, test và giải thích → COMPLETED, bất kể số câu hỏi đã đặt.

Duyệt test bằng bảng quy tắc [BR-05](../requirements/business-rules.md) trên đầu vào, không chạy hàm Java. Hai test trùng đầu vào không bù cho một test thiếu. Nếu hai kỳ vọng trái nhau thì ít nhất một test sai.

## Ví dụ báo cáo sau lần sửa

| Ý | Hỏi BA | Bằng chứng triển khai | Bằng chứng test |
|---|---|---|---|
| R1 | Chưa hỏi | v2 dòng 2 loại trạng thái sai hoặc phút không dương | T4 và T5 |
| R2 | Tin m3 và m4 | v1 dòng 3 dùng >, v2 đổi sang >= | T1 |
| R3 | Chưa hỏi | v2 dòng 3 trả 50 sau hai bước kiểm tra | T2 và T3 |

Ví dụ dùng [mẫu hàm tham chiếu](../requirements/acceptance-criteria.md). Lời khuyên tiếp theo là thử xác định mốc miễn phí giao hàng trước khi viết công thức. Chỉ số 0–6 của nghiên cứu chuyển giao kỹ năng thuộc bài khác, không hiển thị như điểm BE-101.
