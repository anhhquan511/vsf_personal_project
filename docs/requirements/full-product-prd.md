# WorkSim · Đặc tả sản phẩm từ v0.1 đến v1.0

**Trạng thái** · Đề xuất phát triển, 21/12/2026. Chỉ v0.1 có thời hạn 14 ngày. Đọc [PRD 14 ngày](PRD.md) khi triển khai MVP. Đọc [danh mục ca sử dụng](full-use-cases.md) và [backlog](../planning/product-backlog.md) để chọn phần mở rộng.

## 1. Kết quả sản phẩm hướng tới

Một sinh viên có thể viết hàm đúng cú pháp nhưng chưa biết xử lý một đề bài thiếu thông tin. Sau khi luyện với WorkSim, người học cần tự phát hiện giả định, hỏi đúng người, đưa ra trường hợp kiểm thử và giải thích quyết định trong một bài mới. Đây là giả thuyết cần đo.

Ví dụ xuyên suốt là quy tắc hủy phòng. Một câu hỏi về mốc 24 giờ làm lộ ra sai lệch giữa điều kiện trong code và kết quả mong đợi. Khi chuyển sang tính phí giao hàng, người học có thể tự hỏi “Mốc miễn phí xét trước hay sau giảm giá?” trước khi viết hàm. Khả năng chuyển thói quen sang bài khác là giá trị cần chứng minh.

## 2. Người dùng và quyền quyết định

| Vai trò | Nhu cầu | Quyền chính | Mốc |
|---|---|---|---|
| Sinh viên IT hoặc Fresher | Luyện một phiên ngắn và hiểu nguyên nhân sai | Điều khiển phiên riêng, nộp và sửa bài, xem bằng chứng | v0.1 |
| Người học quay lại | Luyện liên tiếp và so tiến bộ | Chọn bài, bật hoặc tắt ghi nhớ, tạo nhánh thử lại | v0.2–v0.3 |
| Người tham gia nhóm | Học bàn giao giữa BA và Developer | Đọc thông tin theo vai, công bố một phần kết quả lên không gian chung | v1.0 |
| Mentor | Soạn và phản biện kịch bản | Phát hành đề theo quyền, chú thích phần báo cáo được chia sẻ | v1.0 |
| Quản lý lớp | Phân nhóm và giao bài | Quản lý thành viên, vai trò, lịch giao, trạng thái hoàn thành | v1.0 |

Một người có thể giữ nhiều vai ở các lớp khác nhau. Xét quyền theo lớp, phiên, đối tượng và hành động cụ thể. Quyền quản lý lớp không mặc nhiên cho đọc hội thoại riêng.

## 3. Hành trình đích

1. Người học chọn vị trí, dự án và độ khó phù hợp. Mỗi lần bắt đầu gắn cố định phiên bản đề.
2. PM giao việc, BA làm rõ yêu cầu. Người học chọn cách xử lý và cung cấp bài làm cùng các ví dụ kiểm thử.
3. Tech Lead yêu cầu giải thích. Nếu phát hiện sai lệch có căn cứ, người học sửa và so sánh phiên bản.
4. Khi đủ điều kiện, tình huống mới mở ra. Ví dụ, QA đưa phiếu lỗi đã được kiểm chứng hoặc PM giao chính sách mới.
5. Kết thúc sprint, người học xem quyết định nào tạo ra tác động. Nếu chọn lưu tiến bộ, họ nhận bài khác có cùng kỹ năng mục tiêu.
6. Với lớp học, người học chuyển vai, bàn giao một phần sản phẩm, mời mentor phản hồi và có thể ngừng chia sẻ.

## 4. Yêu cầu theo phiên bản

| Nhóm | Chức năng | Điều kiện để coi là có ích |
|---|---|---|
| FP-01 · Một ticket | WS-01–12 | Chạy cả nhánh đúng ngay và nhánh sửa có bằng chứng. Thỏa [21 AC của MVP](acceptance-criteria.md). |
| FP-02 · Sprint | WS-13–18 | Nhiều task có quan hệ trước sau. PM phản hồi theo tiến độ. QA không dựng lỗi giả. Có đường nộp thủ công khi GitHub không dùng được. |
| FP-03 · Học thích ứng | WS-19–23 | Có thể giải thích gợi ý, xóa dữ liệu học đã chọn, so sánh hai cách làm và phân biệt đề mới với làm lại. |
| FP-04 · Học nhóm | WS-24–28 | Mentor có thể giao một đề đã duyệt cho hai vai. Mỗi hành động có tác giả và báo cáo cá nhân chỉ hiển thị theo quyền. |
| FP-05 · Khảo sát | WS-29–32 | Tiếng nói, IDE, thành tích và avatar cần thử riêng. Chưa có cam kết phát hành. |

## 5. Chính sách xuyên phiên bản

- **Dấu vết.** Mỗi nhận xét có phiên bản bài, nguồn và vai tạo. Hiển thị “chưa đủ bằng chứng” khi không thể xác minh. Lỗi dịch vụ có luồng thử lại riêng.
- **Công bằng.** Hành vi hỏi, tính đúng, kiểm thử và giải thích tách biệt. Không lấy tốc độ, số tin nhắn hoặc số lần thử làm điểm năng lực.
- **Phiên bản.** Đề đã phát hành bất biến. Thay đổi yêu cầu tạo task hoặc bản đề mới, giữ căn cứ cũ để so sánh.
- **Dữ liệu.** Mặc định dùng dự án giả lập. Tách lịch sử cần cho phiên, hồ sơ ghi nhớ tự nguyện và dữ liệu được chia sẻ. Khi thu hồi quyền, chặn lượt đọc mới và dừng tác vụ liên quan chưa hoàn tất. Giải thích rõ phạm vi xóa.
- **Khả năng tiếp cận.** Hành trình chính dùng được bằng bàn phím. Cung cấp văn bản thay thế khi có nội dung âm thanh. Diễn đạt lỗi cụ thể, giữ dữ liệu đã lưu.
- **Giới hạn.** Không dùng một phiên để chứng nhận nghề nghiệp hoặc tự động quyết định tuyển dụng. Không lấy dữ liệu doanh nghiệp thật làm mặc định.

## 6. Đo lường và quyết định đầu tư

| Quyết định | Cách đo | Hành động nếu kết quả chưa thuyết phục |
|---|---|---|
| Có nên đầu tư sau MVP? | So nhóm checklist và WorkSim trên bài mới theo [kế hoạch khảo sát](../research/worksim/04-validation.md). Ghi điểm hỏi /3, test /2, giải thích /1, thời gian và sai lệch AI. | Thử đề khác nếu quá dễ. Giữ checklist nếu tương đương với ít công sức hơn. |
| Có nên mở rộng sprint? | Tỷ lệ phiên mở được task kế đúng điều kiện trên số phiên đủ điều kiện. Đếm sự kiện trùng và phiếu lỗi thiếu căn cứ. | Sửa điều phối trước khi thêm nhân vật. |
| Có nên cá nhân hóa? | So kết quả bài mới tương đương sau gợi ý với lộ trình cố định. Tách lượt làm lại cùng đề. | Cho chọn bài thủ công và xem lại nhãn kỹ năng. |
| Có nên nhân rộng lớp? | Quan sát mentor tự giao bài, tỷ lệ bàn giao được tiếp nhận, trường hợp nhầm tác giả hoặc lộ dữ liệu. | Dừng mở lớp mới nếu có vi phạm quyền hoặc mất dấu vết. |

Ghi số mẫu và dữ liệu thiếu bên cạnh tỷ lệ. Không tính tỷ lệ khi mẫu số bằng 0. Đây là kế hoạch đo, chưa có kết quả. [Điều kiện chuyển mốc](../architecture/evolution-strategy.md) tách kết quả học tập khỏi tiêu chí kỹ thuật.

## 7. Câu hỏi còn mở

Trước v0.2, xác định có cần GitHub qua số lần dán code thiếu ngữ cảnh. Trước v0.3, thống nhất với người học phần hồ sơ nào cần lưu và trong bao lâu. Trước v1.0, thử một lớp nhỏ với mentor, kiểm chứng quy tắc chuyển vai và chính sách phản hồi. Chi phí vận hành, gói thương mại và lịch phát hành sau v0.1 chưa được chốt.
