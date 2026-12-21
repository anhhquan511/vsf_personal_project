# WorkSim · Yêu cầu sản phẩm

**Phiên bản 1.0 · 21/12/2026 · Đề xuất cho MVP 14 ngày**

[Ca sử dụng](use-cases.md) · [Quy tắc nghiệp vụ](business-rules.md) · [Tiêu chí nghiệm thu](acceptance-criteria.md)

## 1. Quyết định sản phẩm

WorkSim mô phỏng một buổi thực tập Backend bằng các vai trò AI. Trong 20–30 phút, người học nhận một yêu cầu chưa đầy đủ, hỏi chuyên viên phân tích nghiệp vụ (BA), nộp một hàm Java kèm ví dụ kiểm thử và giải thích quyết định của mình trước Tech Lead. Cuối buổi, họ thấy một lựa chọn trong code liên quan thế nào đến câu hỏi đã hỏi hoặc bỏ sót.

**Vấn đề cần kiểm chứng.** Sinh viên đã biết viết API có thể tự đặt ra quy tắc khi ticket thiếu thông tin. Một bài làm có thể đúng với giả định của người viết và sai với chính sách sản phẩm. Chẳng hạn, dùng phép so sánh lớn hơn thay vì lớn hơn hoặc bằng sẽ làm thay đổi kết quả ngay tại mốc hoàn tiền.

Đối tượng chính là sinh viên CNTT cuối khóa và Fresher biết Java cơ bản, ít trải nghiệm nhận ticket từ BA. Mentor hỗ trợ kiểm chứng kịch bản ngoài ứng dụng. Chưa có dữ liệu thử nghiệm để khẳng định WorkSim cải thiện kỹ năng hay phản ánh quy trình của một công ty cụ thể.

## 2. Lợi ích và giới hạn

| Người dùng cần làm gì? | WorkSim hỗ trợ ra sao? | Bằng chứng nhìn thấy sau buổi học |
|---|---|---|
| Nhận ra dữ kiện còn thiếu | BA trả lời bằng tiếng Việt theo những nội dung người học thực sự hỏi | Câu hỏi và câu trả lời gắn với từng quy tắc |
| Chuyển chính sách thành hành vi của hàm | Tech Lead trích điều kiện trong code, yêu cầu dự đoán một kết quả cụ thể | Đoạn code, ví dụ kiểm thử và lời giải thích |
| Biết cần cải thiện ở đâu | Cho phép sửa, nộp lại và xem lịch sử | Khác biệt giữa hai phiên bản hoặc bài luyện tiếp nếu đúng ngay |

Giả thuyết khác biệt là khả năng theo dõi từ một câu hỏi nghiệp vụ đến lần sửa code. Để kiểm tra, so sánh với người học dùng checklist và đáp án mẫu trên một bài mới.

## 3. Phạm vi phát hành

Giữ năm mục M1–M5 của bản phạm vi ban đầu. Chọn một dự án đặt phòng và một ticket BE-101. PM giao việc bằng mẫu cố định. BA và Tech Lead là hai vai trò AI có ngữ cảnh riêng, dùng chung nhà cung cấp. Backend giữ trạng thái, giới hạn dữ liệu từng vai và quyết định chuyển bước.

| Mã | Yêu cầu bắt buộc | Ca sử dụng |
|---|---|---|
| FR-01 · M1 | Vào bằng tài khoản demo riêng, xem kịch bản và bắt đầu phiên có chủ sở hữu. | UC-01–03 |
| FR-02 · M1 | Đọc bối cảnh và nhận ticket công khai trước khi làm bài. | UC-04–05 |
| FR-03 · M2 | Hỏi BA nhiều lượt, chấp nhận cách diễn đạt tương đương, lưu căn cứ từng câu trả lời. | UC-06–07 |
| FR-04 · M3 | Nhận mã Java dạng văn bản và mô tả test, lưu bản nộp bất biến, chống gửi trùng. | UC-08 |
| FR-05 · M4 | Review tĩnh, dẫn chứng đúng phiên bản và đặt một câu hỏi phản biện. | UC-09–10 |
| FR-06 · M5 | Cho sửa khi có vấn đề hoặc hoàn thành ngay nếu đủ bằng chứng. | UC-11 |
| FR-07 · M5 | Báo cáo từng quy tắc, cách xử lý, điều chưa rõ và việc cần luyện tiếp. | UC-12 |
| FR-08 · M1 | Xem lịch sử, mở lại phiên đúng bước và giữ những lượt đã lưu. | UC-13–14 |

**Hoãn sau MVP** — Đăng ký công khai, quản trị kịch bản, nhiều vị trí, tích hợp GitHub, IDE, thực thi mã, thoại, xếp hạng và chứng chỉ. Không cần thêm Agent chỉ để trình diễn. Khi thiếu thời gian, gộp giao diện thành một trang nhưng vẫn giữ vòng sửa bài.

## 4. Trải nghiệm đầu cuối

1. **Trang phiên thực tập.** Người học chọn BE-101 hoặc tiếp tục phiên cũ. Mỗi lần luyện mới có lịch sử riêng.
2. **Không gian làm việc.** Ticket nằm cạnh hội thoại với BA. Người học có thể chuyển sang soạn bài mà không bị buộc phải hỏi đủ số câu.
3. **Nộp và phản biện.** Người học thấy mã phiên bản, trạng thái xử lý, nhận xét gắn với code và câu hỏi của Tech Lead. Khi AI lỗi, giao diện cho phép thử lại đúng bước.
4. **Kết quả.** Nếu cần sửa, chỉ rõ điều chưa đạt. Khi hoàn thành, hiển thị bằng chứng và một hành động luyện tập cụ thể.

## 5. Yêu cầu phi chức năng

| Mã | Yêu cầu kiểm chứng được | Kiểm tra |
|---|---|---|
| NFR-01 | Phiên, hội thoại, bản nộp và báo cáo chỉ hiển thị cho chủ sở hữu. Trình duyệt không nhận gói đáp án ẩn. | AC-02, AC-04 |
| NFR-02 | Tải lại trang giữ dữ liệu đã lưu. Gửi lại cùng thao tác không tạo bản ghi thứ hai. | AC-10, AC-17, AC-19 |
| NFR-03 | Mỗi lượt AI chờ tối đa 30 giây theo cấu hình demo. Lỗi có đường thử lại, không phạt người học. | AC-08, AC-12 |
| NFR-04 | Nhận xét phải truy được tới bằng chứng. Không chạy Java, không công bố kết quả chạy giả. | AC-09, AC-11, AC-20 |
| NFR-05 | Có thể kiểm thử toàn bộ hai nhánh bằng phản hồi AI giả lập, không cần khóa dịch vụ. | AC-21 |

## 6. Đánh giá sản phẩm

**Điều kiện phát hành bản demo** — Toàn bộ tiêu chí bắt buộc trong [bộ nghiệm thu](acceptance-criteria.md) đạt trên cùng một bản dựng. Ghi riêng kết quả chạy với mô hình thật và mô hình giả.

**Kiểm chứng giá trị học tập** — Mời 4–6 người học, chia theo mức kinh nghiệm. So sánh nhóm dùng checklist và nhóm dùng WorkSim. Sau BE-101, giao cùng một bài tính phí giao hàng chưa từng thấy. Mentor chấm số nội dung chủ động hỏi (0–3), test biên đúng (0–2) và giải thích (0–1). Ghi thêm thời gian và số lần AI bịa quy tắc. Nếu nhóm dùng WorkSim hỏi tốt hơn mà chất lượng test không giảm, thử lại với mẫu lớn hơn. Điểm này thuộc nghiên cứu, tách khỏi báo cáo BE-101.

## 7. Kế hoạch và rủi ro

| Ngày | Kết quả mong đợi |
|---|---|
| 1–2 | Mentor đọc ticket, sinh viên thử hỏi, chỉnh tình huống và đóng phiên bản quy tắc. |
| 3–5 | Chạy hết một phiên với AI giả, gồm lưu và mở lại. |
| 6–8 | Tích hợp BA và Tech Lead, kiểm tra giới hạn ngữ cảnh và lỗi nhà cung cấp. |
| 9–10 | Hoàn thiện nhánh sửa bài, báo cáo và đối chiếu phiên bản. |
| 11–12 | Chạy nghiệm thu, thu phản hồi và kiểm tra bài mới nếu tuyển được người thử. |
| 13–14 | Sửa lỗi, chạy lại các ca thất bại và chuẩn bị demo hai nhánh. |

Rủi ro lớn nhất là AI đưa ra nhận xét thuyết phục nhưng thiếu căn cứ. Backend kiểm tra nguồn trích trước khi công bố. Nếu chưa có người thử, chỉ báo cáo mức hoàn thiện tính năng. Các mốc 30 giây và cơ chế tài khoản demo là lựa chọn thiết kế đề xuất, có thể điều chỉnh sau thử nghiệm.
