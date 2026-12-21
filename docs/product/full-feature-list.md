# WorkSim · Danh mục chức năng toàn sản phẩm

**Bản đề xuất ngày 21/12/2026** · [Tầm nhìn](product-vision.md) · [Tổng quan](product-overview.md) · [Lộ trình](product-roadmap.md)

Mã WS ổn định để tham chiếu khi lập backlog. Tất cả mục đều đang ở mức đặc tả. Cột phiên bản biểu thị mốc dự kiến, không xác nhận đã triển khai. Mã FR và AC tra trong `docs/requirements/PRD.md` và `docs/requirements/acceptance-criteria.md`.

## v0.1 · Bắt buộc cho MVP 14 ngày

| Mã | Chức năng | Hành vi quan sát được | Truy vết chính |
|---|---|---|---|
| WS-01 | Tài khoản demo | Đăng nhập, đăng xuất và ngăn truy cập dữ liệu của tài khoản khác | FR-01 · AC-01, AC-02 |
| WS-02 | Chọn và tạo phiên | Xem BE-101, tạo phiên độc lập, chống nhấn trùng | FR-01 · AC-03 |
| WS-03 | Nhận việc | PM giao ticket một lần. Hướng dẫn và dữ liệu công khai tách khỏi đáp án | FR-02 · AC-04 |
| WS-04 | BA tiếng Việt | Hiểu cách diễn đạt tương đương, trả lời nhiều ý, gắn căn cứ với từng lượt | FR-03 · AC-05, AC-06 |
| WS-05 | Xử lý câu hỏi chưa rõ | Hỏi lại, ghi nhận ngoài phạm vi, giữ kín đáp án và prompt | FR-03 · AC-07 |
| WS-06 | Khôi phục khi AI lỗi | Cho thử lại sau timeout hoặc phản hồi sai. Bỏ kết quả cũ về trễ | FR-03, FR-05 · AC-08, AC-12 |
| WS-07 | Nộp bài Java | Nhận code và test dạng văn bản, lưu phiên bản, ngăn nộp trùng | FR-04 · AC-09, AC-10 |
| WS-08 | Review tĩnh | Dẫn về đúng phiên bản và điều kiện cần xem lại. Không chạy code | FR-05 · AC-11, AC-12 |
| WS-09 | Phản biện bằng văn bản | Người học giải thích kết quả. Có thể trả lời thêm trên cùng bản | FR-05 · AC-13, AC-16 |
| WS-10 | Nhánh sửa hoặc hoàn thành | Giữ bản trước, yêu cầu sửa khi có căn cứ hoặc hoàn thành ở lần đầu | FR-06 · AC-14, AC-15, AC-20 |
| WS-11 | Báo cáo bằng chứng | Tách việc hỏi BA khỏi tính đúng của bài, đối chiếu phiên bản và nêu việc cần luyện | FR-07 · AC-15, AC-17 |
| WS-12 | Lịch sử và tiếp tục | Mở đúng bước đã lưu. Phiên đã hoàn thành chỉ cho đọc | FR-08 · AC-18, AC-19 |

**Kiểm thử xuyên suốt** — AC-21 yêu cầu chạy được cả hai nhánh bằng AI giả mà không dùng khóa dịch vụ. Đây là điều kiện nghiệm thu kỹ thuật cho WS-04 đến WS-11.

## v0.2 · Đề xuất cho một sprint

| Mã | Chức năng | Kết quả mong đợi và phụ thuộc |
|---|---|---|
| WS-13 | Chuỗi task và bảng công việc | Người học nhìn thấy thứ tự, phụ thuộc và trạng thái từng task. Cần tách trạng thái task khỏi phiên. |
| WS-14 | PM tương tác | PM hỏi tiến độ, nhận báo cáo vướng mắc và ghi nhận thay đổi phạm vi theo sự kiện đã xác minh. |
| WS-15 | Tình huống động | Kích hoạt một lần khi thỏa điều kiện. Mỗi thay đổi có lý do và phiên bản yêu cầu. |
| WS-16 | AI Tester | Tạo phiếu lỗi có bước tái hiện, kỳ vọng và bằng chứng. Phân biệt dữ liệu giả lập với kết quả chạy thật. |
| WS-17 | Đọc thay đổi GitHub | Người học cấp quyền và chọn phần thay đổi. Lưu mã commit làm căn cứ review. Vẫn hỗ trợ nộp thủ công. |
| WS-18 | Tổng kết sprint | Đối chiếu kế hoạch, việc đã làm, phản hồi và một quyết định cần cải thiện. |

## v0.3 · Đề xuất cho học tập thích ứng

| Mã | Chức năng | Kết quả mong đợi và phụ thuộc |
|---|---|---|
| WS-19 | Hồ sơ kỹ năng | Tổng hợp bằng chứng qua nhiều bài, phân biệt thiếu dữ liệu và chưa đạt. |
| WS-20 | Bộ nhớ qua phiên | Người học chọn dữ liệu được giữ, xem và xóa thông tin đã lưu. |
| WS-21 | Gợi ý độ khó | Giải thích vì sao đề xuất bài mới, cho phép chọn bài khác. Cần ngân hàng bài có nhãn kỹ năng. |
| WS-22 | Thử lại từ điểm lưu | Tạo nhánh cho quyết định khác, đối chiếu hậu quả mà không sửa lịch sử gốc. |
| WS-23 | Phân tích tiến bộ | So sánh hành vi trên bài mới tương đương, phân biệt làm lại cùng đề với vận dụng sang đề khác. |

## v1.0 · Đề xuất cho nhóm và tổ chức

| Mã | Chức năng | Kết quả mong đợi và phụ thuộc |
|---|---|---|
| WS-24 | Thư viện công ty, dự án và vai trò | Chọn tình huống phù hợp theo trình độ. Mỗi vai có tiêu chí riêng do người hiểu nghề kiểm tra. |
| WS-25 | Soạn kịch bản | Mentor thiết lập dữ liệu công khai, chính sách ẩn và tiêu chí. Bản sửa không thay đổi phiên cũ. |
| WS-26 | Nhiều người cùng tham gia | BA và Developer chia sẻ dự án, mỗi người có thông tin, nhiệm vụ và bằng chứng riêng. |
| WS-27 | Quản lý lớp và nhóm | Người phụ trách phân vai, giao bài và kiểm soát quyền giữa các nhóm. |
| WS-28 | Phản hồi của mentor | Người học chia sẻ báo cáo theo phạm vi chọn. Mentor chú thích, phản biện nhận xét AI và lưu lý do điều chỉnh. |

## Ý tưởng chưa xếp lịch

| Mã | Ý tưởng | Câu hỏi cần trả lời trước khi đầu tư |
|---|---|---|
| WS-29 | Hội thoại giọng nói | Có cải thiện kỹ năng giải thích trực tiếp so với phản biện bằng văn bản? |
| WS-30 | IDE và chạy test cách ly | Khi nào đọc tĩnh chưa đủ và có thể kiểm soát chi phí, quyền thực thi bằng cách nào? |
| WS-31 | Thành tích và cấp độ | Có tăng việc luyện lại chủ động mà không thúc đẩy người học chạy theo số điểm? |
| WS-32 | Avatar và văn phòng ảo | Có giúp hiểu vai trò và luồng bàn giao tốt hơn giao diện hội thoại đơn giản? |

Khi đổi mốc, giữ mã WS và cập nhật lộ trình. Nếu đưa một mục mới vào v0.1, bổ sung yêu cầu, quy tắc và tiêu chí nghiệm thu tương ứng trước khi triển khai.
