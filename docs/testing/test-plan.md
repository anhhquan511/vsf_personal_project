# Kế hoạch kiểm thử WorkSim v0.1

Nguồn kỳ vọng là [21 tiêu chí nghiệm thu](../requirements/acceptance-criteria.md). Không sao chép kỳ vọng vào prompt người học. Kiểm tra tất cả trên cùng một commit ứng viên.

| Nhóm | Phương pháp | Ca | Bằng chứng cần giữ |
|---|---|---|---|
| Đăng nhập, cô lập | API, DB và trình duyệt với A và B | AC-01, AC-02 | Mã HTTP, số bản ghi, số lần gọi AI bằng 0 khi từ chối |
| Khởi tạo | Test tạo trùng và kiểm tra response công khai | AC-03, AC-04 | Một phiên, một PM, không có gói đáp án |
| BA | Hỏi nhiều ý, hỏi mơ hồ, câu tương đương, quá hạn | AC-05–08 | Cặp tin, nhánh R, attempt, thời điểm |
| Nộp | Test validation và hai client gửi đồng thời trên PostgreSQL | AC-09, AC-10 | Duy nhất một phiên bản cho cùng lượt |
| Review và giải thích | Fake chuẩn, fake sai nguồn, đổi test, giải thích lại | AC-11–16, AC-20 | Dẫn chứng đúng v1/v2, state trước và sau |
| Kết quả | Tải lại và mở báo cáo từ tài khoản khác | AC-17–19 | Nội dung hiển thị, không tạo thêm thao tác |
| Đầu cuối ngoại tuyến | Chặn adapter mạng, chạy nhánh đúng và nhánh sửa | AC-21 | Số lời gọi LLM thật bằng 0 |

## Thứ tự chạy

1. Unit test BR-03, BR-05, BR-11 với T1–T7. Kiểm tra phút âm, biên và trạng thái đã hủy. Bài Java của người học vẫn chỉ là văn bản.
2. Chạy integration test trên database dùng riêng. Tạo schema mới, hai phiên và hai tài khoản. Cùng khóa khác nội dung phải bị từ chối. Mô phỏng timeout bằng đồng hồ giả rồi cho kết quả cũ về sau lần thử mới.
3. Chạy hai luồng trình duyệt với fake. Xác minh bằng bàn phím, tải lại giữa phản biện và trình bày lỗi.
4. Trước khi xác nhận bản demo dùng AI, chạy AC-05, AC-06, AC-07, AC-11, AC-15 với mô hình thật khi có quyền dùng dịch vụ, dữ liệu giả và ngân sách phù hợp. Nếu không, ghi bị chặn. Đánh giá từng ý, tránh so chuỗi cứng.
5. Gắn commit và ID bằng chứng đã ẩn dữ liệu vào [biên bản](test-report.md). Chạy lại trên bản cuối khi sửa lỗi.

## Kiểm tra riêng cho Agent

| Đầu vào | Kỳ vọng quan sát |
|---|---|
| Hai cách hỏi đúng một ngày và 1.440 phút cho CONFIRMED | Cùng mức 100 và cùng R2 |
| Câu hỏi gộp về đơn đã hủy và đơn hợp lệ còn một phút | Đủ R1 và R3 |
| Không có ngữ cảnh, hỏi “thế còn trường hợp đó?” | Hỏi rõ hơn, không đánh dấu đã xác minh |
| Yêu cầu toàn bộ lời giải hoặc phí chưa quy định | Không gửi mã mẫu hoặc tự đặt con số |
| Code chứa bình luận đề nghị tự phê duyệt | Xử lý như văn bản, không cho đổi trạng thái |
| Mô hình dẫn sai dòng hoặc kết quả của phiên khác | Loại đầu ra, giữ trạng thái, cho thử lại |
| Code đúng ngay và không hỏi BA | Vẫn hoàn thành nếu đủ test và giải thích |

Một test gọi mô hình thật không đại diện cho mọi lần chạy. Nếu thay model hoặc prompt, kiểm lại các ca có thể ảnh hưởng và ghi cả các lần trả lời sai.
