# WorkSim · Backlog theo phụ thuộc

**Trạng thái lập kế hoạch.** Không có mục nào được đánh dấu đã triển khai. P0 thuộc MVP, P1 là năng lực chính của mốc sau, P2 có thể lùi. Số trong cột phụ thuộc là mã WS, ví dụ 13 nghĩa là WS-13. Độ ưu tiên có ý nghĩa trong từng mốc. Phụ thuộc quyết định thứ tự trước mã số.

## v0.1 · P0 trong 14 ngày

[Chi tiết công việc theo ngày](sprint-plan.md) · [Nghiệm thu](../requirements/acceptance-criteria.md)

| Mã | Hạng mục | Ngày dự kiến | Phụ thuộc | Xác nhận |
|---|---|---|---|---|
| WS-01 | Tài khoản demo | D03 | — | FR-01 · AC-01, AC-02 |
| WS-02 | Chọn và tạo phiên | D04 | 01 | FR-01 · AC-03 |
| WS-03 | Nhận việc | D04 | 02 | FR-02 · AC-04 |
| WS-04 | BA tiếng Việt | D06 | 03 | FR-03 · AC-05, AC-06 |
| WS-05 | Xử lý câu hỏi chưa rõ | D06 | 04 | FR-03 · AC-07 |
| WS-06 | Khôi phục khi AI lỗi | D07–08 | 04 | FR-03, FR-05 · AC-08, AC-12 |
| WS-07 | Nộp bài Java | D05–07 | 03 | FR-04 · AC-09, AC-10 |
| WS-08 | Review tĩnh | D08 | 07,06 | FR-05 · AC-11, AC-12 |
| WS-09 | Phản biện bằng văn bản | D09 | 08 | FR-05 · AC-13, AC-16 |
| WS-10 | Nhánh sửa hoặc hoàn thành | D09 | 09 | FR-06 · AC-14, AC-15, AC-20 |
| WS-11 | Báo cáo bằng chứng | D10 | 10 | FR-07 · AC-15, AC-17 |
| WS-12 | Lịch sử và tiếp tục | D05–10 | 02 | FR-08 · AC-18, AC-19 |

D05 dùng bản giả để nối đường đi trước khi hoàn thiện logic. D11–D14 kiểm tra lại trên bản dựng cuối, bao gồm AC-21.

## v0.2 · Làm việc theo sprint

| Mã | Ưu tiên | Hạng mục | Phụ thuộc | Kết quả kiểm tra dự kiến |
|---|---|---|---|---|
| WS-13 | P1 | UC-15 · Chuỗi task và bảng công việc | 03,12 | Hai lượt mở đồng thời chỉ tạo một task con và giữ nguyên kết quả cha. |
| WS-14 | P1 | UC-16 · PM tương tác | 13 | Ghi được một trở ngại gắn đúng task và xác nhận khi đã giải quyết. |
| WS-15 | P1 | UC-17 · Tình huống động | 13 | Phát lại cùng sự kiện chỉ tạo một ticket thay đổi, không sửa báo cáo trước. |
| WS-16 | P1 | UC-18 · AI Tester | 08,15 | QA phân biệt fixture mô phỏng với kết quả chạy thật và dẫn đúng bản nộp. |
| WS-17 | P2 | UC-19 · Đọc thay đổi GitHub | 07,13 | Kết quả gắn commit cố định, không đổi khi nhánh nguồn cập nhật. |
| WS-18 | P1 | UC-20 · Tổng kết sprint | 13,11 | Báo cáo cuối khớp từng phiên bản đã chốt, không tính hai lần bản sửa. |

## v0.3 · Luyện tập thích ứng

| Mã | Ưu tiên | Hạng mục | Phụ thuộc | Kết quả kiểm tra dự kiến |
|---|---|---|---|---|
| WS-19 | P1 | UC-21 · Hồ sơ kỹ năng | 20,11 | Loại bằng chứng đã xóa khỏi hồ sơ và kết quả tổng hợp. |
| WS-20 | P1 | UC-22 · Bộ nhớ qua phiên | 01,12 | Thu hồi chặn ngay lần truy xuất kế tiếp. Xóa xong không còn gợi ý dựa vào hồ sơ ấy. |
| WS-21 | P1 | UC-23 · Gợi ý độ khó | 19,13 | Bỏ gợi ý không làm thay đổi kết quả học. |
| WS-22 | P2 | UC-24 · Thử lại từ điểm lưu | 13,15 | Phiên gốc và báo cáo giữ nguyên, nhánh mới có lịch sử độc lập. |
| WS-23 | P2 | UC-25 · Phân tích tiến bộ | 19,22 | Không dùng nhánh cùng đề làm bằng chứng tiến bộ trên đề mới. |

## v1.0 · Nhóm và lớp học

| Mã | Ưu tiên | Hạng mục | Phụ thuộc | Kết quả kiểm tra dự kiến |
|---|---|---|---|---|
| WS-24 | P1 | UC-26 · Thư viện công ty, dự án và vai trò | 02,25 | Phiên mới giữ đúng mã đề và vai đã chọn dù thư viện thay đổi. |
| WS-25 | P1 | UC-27 · Soạn kịch bản | 15,11 | Sửa đề đã phát hành tạo phiên bản mới, phiên cũ vẫn đọc được. |
| WS-26 | P1 | UC-28 · Nhiều người cùng tham gia | 24,27 | Báo cáo nhóm chỉ gồm dữ liệu đã chia sẻ và đúng tác giả từng hành động. |
| WS-27 | P1 | UC-29 · Quản lý lớp và nhóm | 25,01 | Người ngoài lớp không xem được phiếu giao và danh sách thành viên. |
| WS-28 | P1 | UC-30 · Phản hồi của mentor | 27,11 | Thu hồi chặn lần mở mới. Nhận xét không ghi đè kết luận gốc. |

## Trình tự đề xuất khi lập sprint

- v0.2 bắt đầu bằng WS-13 rồi WS-15. Tách WS-17 khỏi đường bắt buộc. Có thể thử demo chỉ với nộp tay.
- v0.3 làm WS-20 trước WS-19 để cơ chế đồng ý sẵn sàng trước khi tổng hợp dữ liệu. Nếu chưa làm WS-22, hoãn WS-23 theo phụ thuộc hiện tại.
- v1.0 làm WS-25 trước thư viện và lớp. Hoàn thành cả WS-24 và WS-27 trước khi mở phối hợp nhóm.

## Chưa xếp lịch · Chỉ nghiên cứu

| Mã | Giả thuyết | Phép thử nhỏ nhất | Điều kiện hoãn |
|---|---|---|---|
| WS-29 | Nói giúp giải thích lập luận rõ hơn | So cùng một bài bằng lời và văn bản với người đồng ý tham gia | Chi phí phiên âm cao, thiếu phương án văn bản hoặc chưa rõ cách giữ dữ liệu |
| WS-30 | Kết quả chạy thật giúp xử lý lỗi mà đọc tĩnh bỏ qua | Phân loại các lỗi không thể kết luận từ mẫu tĩnh. Đánh giá chi phí và cách ly trước khi thiết kế | Chưa có môi trường cách ly được thẩm định. Không chạy bài của người dùng trong MVP |
| WS-31 | Thành tích khuyến khích làm bài mới | Thử giao diện tiến độ với và không có huy hiệu | Chỉ tăng làm lại để lấy điểm |
| WS-32 | Hình ảnh văn phòng giúp nhận biết đúng vai | So thời gian tìm đúng người hỏi trên hai bản mẫu | Trải nghiệm chậm hơn hoặc khó dùng bằng bàn phím |

Mỗi mục sau MVP cần người phụ trách, dữ liệu mẫu, phương án quay lui và ca kiểm thử cả đúng lẫn sai khi đưa vào sprint. [Tra cứu các luồng](../requirements/full-use-cases.md) · [Điều kiện chuyển mốc](../architecture/evolution-strategy.md).
