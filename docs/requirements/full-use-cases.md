# WorkSim · Ca sử dụng toàn sản phẩm

Mã UC-01 đến UC-14 giữ nguyên ở [đặc tả MVP](use-cases.md). UC-15 đến UC-30 là đề xuất sau MVP. Mỗi ca mới gắn với một WS và một tiêu chí kiểm tra dự kiến. Bốn ý tưởng chưa xếp lịch chưa được gán UC để tránh biến chúng thành phạm vi bắt buộc.

## Quy ước áp dụng

Xác nhận danh tính và quyền trên từng đối tượng, kiểm tra bước hiện tại, xử lý lệnh lặp cùng mã đúng một lần. Khi AI mất phản hồi, giữ đầu vào đã lưu và cho thử lại. Những thao tác thay đổi vai, phát hành, chia sẻ và thu hồi phải lưu được người thực hiện, thời điểm và phiên bản. Không dùng nội dung lời thoại làm căn cứ cấp quyền.

## v0.1 · Một ticket

| Mã | Tình huống | Căn cứ |
|---|---|---|
| UC-01 | Đăng nhập và đăng xuất | FR-01 · AC-01, AC-02, AC-03 |
| UC-02 | Chọn bài thực tập | FR-01 · AC-01, AC-02, AC-03 |
| UC-03 | Tạo phiên | FR-01 · AC-01, AC-02, AC-03 |
| UC-04 | Đọc bối cảnh dự án | FR-02 · AC-04 |
| UC-05 | Nhận ticket từ PM | FR-02 · AC-04 |
| UC-06 | Gửi câu hỏi cho BA | FR-03 · AC-05, AC-06, AC-07, AC-08 |
| UC-07 | Làm rõ điều kiện nghiệp vụ | FR-03 · AC-05, AC-06, AC-07, AC-08 |
| UC-08 | Nộp phiên bản Java | FR-04 · AC-09, AC-10 |
| UC-09 | Nhận review của Tech Lead | FR-05 · AC-11, AC-12, AC-13, AC-16 |
| UC-10 | Giải thích quyết định kỹ thuật | FR-05 · AC-11, AC-12, AC-13, AC-16 |
| UC-11 | Chỉnh sửa và nộp lại | FR-06 · AC-14, AC-15, AC-20 |
| UC-12 | Xem báo cáo | FR-07 · AC-15, AC-17 |
| UC-13 | Xem lịch sử cá nhân | FR-08 · AC-18, AC-19 |
| UC-14 | Tiếp tục phiên | FR-08 · AC-18, AC-19 |

Xem [ngoại lệ và điều kiện đầu cuối](acceptance-criteria.md) và [bảng chuyển trạng thái](business-rules.md). AC-21 kiểm tra xuyên phiên bản bài nộp bằng mô hình giả.

## v0.2 · Làm việc theo sprint

### UC-15 · Chạy chuỗi nhiệm vụ · WS-13

- **Tác nhân và điều kiện** — Người học · đã có phiên.
- **Luồng chính** — Xem sơ đồ phụ thuộc, hoàn thành BE-101, mở nhiệm vụ kế tiếp.
- **Ngoại lệ** — Thiếu phần trước thì hiện lý do bị khóa. Không tạo task trùng khi tải lại.
- **Kết quả cần kiểm tra** — Hai lượt mở đồng thời chỉ tạo một task con và giữ nguyên kết quả cha.

### UC-16 · Báo vướng mắc cho PM · WS-14

- **Tác nhân và điều kiện** — Người học · có task đang làm.
- **Luồng chính** — Chọn task, mô tả điều đang chờ, PM xác nhận nội dung và gợi ý người phụ trách.
- **Ngoại lệ** — Thiếu thông tin thì hỏi lại. PM không tự thay hạn hoặc chốt nhiệm vụ.
- **Kết quả cần kiểm tra** — Ghi được một trở ngại gắn đúng task và xác nhận khi đã giải quyết.

### UC-17 · Nhận thay đổi yêu cầu · WS-15

- **Tác nhân và điều kiện** — Người học · có sự kiện đủ điều kiện.
- **Luồng chính** — Hệ thống công bố phần thay đổi, người học xác nhận ảnh hưởng rồi nhận task mới.
- **Ngoại lệ** — Sự kiện cũ đến muộn thì bỏ qua. Nếu đề mới chưa duyệt, giữ phiên cũ.
- **Kết quả cần kiểm tra** — Phát lại cùng sự kiện chỉ tạo một ticket thay đổi, không sửa báo cáo trước.

### UC-18 · Tái hiện lỗi từ QA · WS-16

- **Tác nhân và điều kiện** — Người học · phiếu nguồn có bằng chứng.
- **Luồng chính** — Đọc đầu vào, kỳ vọng và dấu vết sai lệch. Đề xuất sửa, bổ sung test và gửi lại.
- **Ngoại lệ** — Thiếu bằng chứng thì giữ ở dạng câu hỏi. Đóng phiếu khi đủ căn cứ.
- **Kết quả cần kiểm tra** — QA phân biệt fixture mô phỏng với kết quả chạy thật và dẫn đúng bản nộp.

### UC-19 · Nhập thay đổi từ GitHub · WS-17

- **Tác nhân và điều kiện** — Người học · có quyền đọc và chọn repo.
- **Luồng chính** — Chọn commit và tệp, xem trước nội dung sẽ nhập, xác nhận rồi tạo phiên bản nộp.
- **Ngoại lệ** — Khi hết quyền, dừng nhập, không lưu dở, cho nộp thủ công.
- **Kết quả cần kiểm tra** — Kết quả gắn commit cố định, không đổi khi nhánh nguồn cập nhật.

### UC-20 · Tổng kết sprint · WS-18

- **Tác nhân và điều kiện** — Người học · có ít nhất một task.
- **Luồng chính** — Đối chiếu mục tiêu với kết quả từng task, chọn một quyết định để ghi nhận và một hành động luyện tiếp.
- **Ngoại lệ** — Có task dở thì chỉ tạo bản tạm, không tính đã xong.
- **Kết quả cần kiểm tra** — Báo cáo cuối khớp từng phiên bản đã chốt, không tính hai lần bản sửa.

## v0.3 · Luyện tập thích ứng

### UC-21 · Xem hồ sơ kỹ năng · WS-19

- **Tác nhân và điều kiện** — Người học · đã chọn lưu tiến bộ.
- **Luồng chính** — Nhóm bằng chứng theo kỹ năng, mở từng ví dụ, xem xu hướng theo loại bài.
- **Ngoại lệ** — Không có nguồn còn hợp lệ thì hiện thiếu dữ liệu.
- **Kết quả cần kiểm tra** — Loại bằng chứng đã xóa khỏi hồ sơ và kết quả tổng hợp.

### UC-22 · Quản lý ghi nhớ · WS-20

- **Tác nhân và điều kiện** — Người học · có tài khoản.
- **Luồng chính** — Xem trước loại dữ liệu, chọn mục đích, bật lưu. Có thể xem, tắt và yêu cầu xóa dữ liệu đã chọn.
- **Ngoại lệ** — Từ chối vẫn mở được bài cơ bản. Xóa lỗi thì thông báo đang chờ, không dùng lại dữ liệu.
- **Kết quả cần kiểm tra** — Thu hồi chặn ngay lần truy xuất kế tiếp. Xóa xong không còn gợi ý dựa vào hồ sơ ấy.

### UC-23 · Chọn bài theo điểm cần luyện · WS-21

- **Tác nhân và điều kiện** — Người học · có hồ sơ và bài có nhãn.
- **Luồng chính** — Nhận một gợi ý có lý do, xem trước kỹ năng, chấp nhận hoặc chọn bài khác.
- **Ngoại lệ** — Thiếu bằng chứng hoặc từ chối thì dùng danh sách cố định.
- **Kết quả cần kiểm tra** — Bỏ gợi ý không làm thay đổi kết quả học.

### UC-24 · Thử lại từ điểm lưu · WS-22

- **Tác nhân và điều kiện** — Người học · có checkpoint của phiên cá nhân.
- **Luồng chính** — Chọn mốc trước một quyết định, tạo nhánh, thay đổi câu hỏi hoặc bản nộp, xem hai kết quả.
- **Ngoại lệ** — Từ chối checkpoint của người khác. Thiếu bản đề gốc thì không tạo nhánh.
- **Kết quả cần kiểm tra** — Phiên gốc và báo cáo giữ nguyên, nhánh mới có lịch sử độc lập.

### UC-25 · So sánh tiến bộ · WS-23

- **Tác nhân và điều kiện** — Người học · có bài cũ và bài mới cùng kỹ năng.
- **Luồng chính** — Chọn hai bài có rubric tương thích, so cách đặt câu hỏi, kiểm thử và giải thích.
- **Ngoại lệ** — Nếu chỉ có lần làm lại thì hiển thị luyện lại, chưa kết luận chuyển giao.
- **Kết quả cần kiểm tra** — Không dùng nhánh cùng đề làm bằng chứng tiến bộ trên đề mới.

## v1.0 · Nhóm và lớp học

### UC-26 · Chọn bối cảnh nghề nghiệp · WS-24

- **Tác nhân và điều kiện** — Người học · có quyền vào thư viện.
- **Luồng chính** — Lọc vai, ngành và mức độ, đọc mô tả, chọn bản đề đang phát hành.
- **Ngoại lệ** — Không có bài phù hợp thì cho bỏ bộ lọc. Không hiển thị bản nháp.
- **Kết quả cần kiểm tra** — Phiên mới giữ đúng mã đề và vai đã chọn dù thư viện thay đổi.

### UC-27 · Soạn và phát hành đề · WS-25

- **Tác nhân và điều kiện** — Mentor · có quyền biên soạn.
- **Luồng chính** — Tách thông tin công khai, luật ẩn, vai, đích học và test. Xem trước theo vai, duyệt và phát hành phiên bản.
- **Ngoại lệ** — Thiếu kiểm thử, lộ luật hoặc chu trình phụ thuộc thì giữ nháp.
- **Kết quả cần kiểm tra** — Sửa đề đã phát hành tạo phiên bản mới, phiên cũ vẫn đọc được.

### UC-28 · Bàn giao giữa BA và Developer · WS-26

- **Tác nhân và điều kiện** — Hai người học · cùng nhóm, khác vai.
- **Luồng chính** — BA công bố phần đã thống nhất. Developer xác nhận, làm bài và gắn nguồn bàn giao.
- **Ngoại lệ** — Hai người sửa cùng lúc thì yêu cầu tải bản mới. Nếu mất quyền, ngừng đọc và ghi.
- **Kết quả cần kiểm tra** — Báo cáo nhóm chỉ gồm dữ liệu đã chia sẻ và đúng tác giả từng hành động.

### UC-29 · Tổ chức lớp · WS-27

- **Tác nhân và điều kiện** — Quản lý lớp · có đề đã duyệt.
- **Luồng chính** — Tạo nhóm, thêm thành viên, phân vai, giao phiên bản đề và theo dõi trạng thái.
- **Ngoại lệ** — Nếu đổi vai, kiểm tra quyền trước khi mở tài liệu mới. Không cấp quyền đọc ngược hội thoại riêng.
- **Kết quả cần kiểm tra** — Người ngoài lớp không xem được phiếu giao và danh sách thành viên.

### UC-30 · Xin nhận xét của mentor · WS-28

- **Tác nhân và điều kiện** — Người học và mentor · có báo cáo.
- **Luồng chính** — Chọn phần báo cáo, người xem và thời hạn. Mentor thêm nhận xét có nguồn. Người học xem và thu hồi quyền.
- **Ngoại lệ** — Quyền hết hạn thì dừng truy cập. Phản biện AI được lưu cạnh nhận xét ban đầu.
- **Kết quả cần kiểm tra** — Thu hồi chặn lần mở mới. Nhận xét không ghi đè kết luận gốc.
