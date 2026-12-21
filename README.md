# WorkSim

**Nền tảng mô phỏng môi trường làm việc thực tế bằng AI Multi-Agent.**

WorkSim giúp sinh viên, thực tập sinh và người mới đi làm trải nghiệm quy trình làm việc trong doanh nghiệp. Khi tham gia dự án mô phỏng, người học nhận nhiệm vụ, làm rõ yêu cầu và phối hợp với đồng nghiệp AI để xử lý tình huống phát sinh. Họ có cơ hội bảo vệ quyết định của mình, nhận phản hồi và điều chỉnh cách làm.

WorkSim hướng đến việc thu hẹp khoảng cách giữa kiến thức được học và năng lực làm việc thực tế.

> **Trạng thái v0.1 · Đang thiết kế.** Kho mã hiện có đặc tả sản phẩm, kịch bản và kế hoạch kiểm thử. Chưa có ứng dụng để chạy hay kết quả thử nghiệm với người học.

[Tài liệu dự án](docs/README.md) · [Tầm nhìn](docs/product/product-vision.md) · [Phạm vi MVP](docs/requirements/PRD.md) · [Kế hoạch 14 ngày](docs/planning/sprint-plan.md)

## Vì sao có WorkSim?

Một sinh viên có thể biết cách viết hàm tính tiền hoàn cho khách. Nhưng nếu yêu cầu chỉ ghi “Tính tỷ lệ hoàn tiền khi khách hủy phòng”, bạn ấy cần hỏi ai, làm rõ điều gì và kiểm tra cách hiểu của mình ra sao?

Để hoàn thành một nhiệm vụ trong nhóm, người học cần luyện nhiều kỹ năng bên cạnh chuyên môn.

- Tiếp nhận và phân tích yêu cầu chưa đầy đủ.
- Chủ động đặt câu hỏi và làm rõ thông tin.
- Giao tiếp, phối hợp với các thành viên trong nhóm.
- Quản lý tiến độ và xử lý các tình huống phát sinh.
- Giải thích, bảo vệ quyết định và tiếp nhận phản hồi.
- Điều chỉnh giải pháp khi yêu cầu thay đổi.

Không phải ai cũng có cơ hội luyện những kỹ năng này cùng một nhóm trước khi đi làm. Với WorkSim, người học có thể thử một cách làm, quan sát hệ quả và thử lại mà không ảnh hưởng đến khách hàng hay dự án thật.

## Tầm nhìn sản phẩm

WorkSim bắt đầu với một buổi thực tập Backend. Về lâu dài, mục tiêu là để người học có thể đảm nhiệm nhiều vai trò, theo sát một dự án qua nhiều nhiệm vụ và nhìn thấy kỹ năng của mình thay đổi theo thời gian.

### Mô phỏng môi trường doanh nghiệp

Người học tham gia các hoạt động của một nhóm dự án, từ trao đổi yêu cầu và phân chia công việc đến xử lý tình huống phát sinh, nhận xét bài làm và đánh giá kết quả.

### Xây dựng đội ngũ đồng nghiệp AI

Mỗi đồng nghiệp AI có trách nhiệm, kiến thức, mục tiêu và phạm vi thông tin riêng. Người học cần xác định ai có thể giúp mình giải quyết từng vấn đề.

### Mô phỏng tình huống động

Kịch bản có thể thay đổi theo yêu cầu mới hoặc quyết định của người học ở nhiệm vụ trước. Chẳng hạn, khi Tester báo lỗi ngay trước hạn bàn giao, người học phải cân nhắc lại thứ tự ưu tiên và trao đổi với nhóm về tiến độ.

### Đánh giá năng lực dựa trên quá trình

Phản hồi dựa trên cách người học tiếp cận vấn đề, trao đổi với nhóm, đưa ra quyết định và cải thiện sản phẩm. Mỗi nhận xét cần gắn với bằng chứng cụ thể như một câu hỏi, một đoạn code hoặc thay đổi giữa hai lần nộp.

### Cá nhân hóa quá trình phát triển kỹ năng

Khi người học đồng ý lưu lịch sử, WorkSim có thể tổng hợp bằng chứng từ nhiều nhiệm vụ để xây dựng hồ sơ năng lực, xác định kỹ năng cần cải thiện và đề xuất tình huống luyện tập phù hợp.

### Mở rộng sang nhiều vị trí nghề nghiệp

Từ vị trí Backend Developer, WorkSim hướng đến các vai trò như Frontend Developer, Tester, Business Analyst và Project Manager, sau đó có thể mở rộng sang những lĩnh vực nghề nghiệp khác.

### Hỗ trợ đào tạo và làm việc nhóm

Mentor, giảng viên và doanh nghiệp có thể xây dựng kịch bản, tổ chức dự án mô phỏng, phân vai và theo dõi sự tiến bộ của người học qua các báo cáo được chia sẻ.

## Đồng nghiệp AI và cách phối hợp

Trong [thiết kế đa tác tử AI (Multi-Agent System)](docs/ai/multi-agent-architecture.md), mỗi vai có nhiệm vụ và phạm vi thông tin riêng. Ví dụ, BA cần biết bạn đang hỏi về chính sách nào, còn Tech Lead cần đọc đúng phiên bản bài bạn vừa nộp.

| Vai trò | Trách nhiệm dự kiến | Phạm vi |
| --- | --- | --- |
| Quản lý dự án (PM) | Giao ticket theo mẫu cố định. Về sau có thể hỏi tiến độ và tiếp nhận vướng mắc. | Theo mẫu ở v0.1, dự kiến tương tác từ v0.2 |
| Chuyên viên phân tích nghiệp vụ (BA) | Làm rõ yêu cầu bằng tiếng Việt theo chính sách của kịch bản. | AI trong MVP |
| Tech Lead | Đọc bài, trích dẫn đoạn code liên quan và đặt câu hỏi để người học giải thích quyết định. | AI trong MVP |
| Tester | Mô tả cách tái hiện lỗi, kết quả mong đợi và sai lệch dựa trên bằng chứng đã xác nhận. | Dự kiến từ v0.2 |

## MVP v0.1 · Một buổi thực tập Backend

Phiên đầu tiên dành cho sinh viên CNTT và lập trình viên mới đi làm đã biết Java cơ bản. Trong **20–30 phút**, bạn xử lý một ticket duy nhất trong dự án đặt phòng giả lập.

### BE-101 · Khách hủy đặt phòng

> Khách muốn biết tỷ lệ hoàn tiền khi hủy. Hãy làm rõ chính sách với BA, nộp hàm Java nhận trạng thái đặt phòng và số phút nguyên còn lại trước giờ nhận phòng, kèm các ví dụ kiểm thử có kết quả kỳ vọng. Quy ước -1 nghĩa là không được hủy.

1. **Làm rõ yêu cầu.** Bạn chọn điều cần hỏi BA. Bạn cũng có thể nộp bài ngay nếu đã có đủ thông tin.
2. **Nộp bài.** Bạn gửi hàm Java cùng ít nhất một ví dụ kiểm thử có đầu vào và kết quả mong đợi.
3. **Phản biện.** Tech Lead có thể hỏi “Với điều kiện em vừa viết, hàm trả về bao nhiêu khi khách hủy đúng lúc chuyển mức hoàn tiền?”
4. **Hoàn thiện.** Nếu chỉ thiếu lời giải thích, bạn trả lời thêm trên cùng bản nộp. Nếu cần sửa code hoặc test, bạn nộp phiên bản mới. Bài đủ căn cứ có thể hoàn thành ngay lần đầu.
5. **Nhìn lại.** Báo cáo tách riêng điều bạn đã hỏi BA và điều bạn thể hiện trong bài làm. Nếu có sửa bài, bạn thấy thay đổi giữa bản đầu và bản cuối.

## Thiết kế kỹ thuật v0.1

Thiết kế đề xuất gồm giao diện **React và TypeScript**, một backend **Python và FastAPI** chia theo module, cùng **PostgreSQL** để lưu phiên học, hội thoại và các phiên bản bài nộp.

- BA và Tech Lead dùng chung nhà cung cấp mô hình với ngữ cảnh riêng. WorkSim chỉ đọc tĩnh bài làm, không biên dịch hay thực thi Java của người học.
- Chỉ backend quyết định trạng thái phiên sau khi kiểm tra quyền sở hữu, phiên bản và bằng chứng. Nếu AI gặp lỗi, người học có thể thử lại trên dữ liệu đã lưu mà không ảnh hưởng đến kết quả học tập.

## Lộ trình phát triển

| Mốc | Phạm vi | Trạng thái |
| --- | --- | --- |
| **v0.1 · Một ticket** | BE-101, hỏi BA, nộp bài, phản biện, sửa bài và báo cáo | Đang thiết kế |
| **v0.2 · Một sprint** | Chuỗi ticket, PM tương tác, AI Tester và thử nghiệm đọc thay đổi trên GitHub | Dự kiến |
| **v0.3 · Luyện tập cá nhân** | Hồ sơ kỹ năng, gợi ý bài mới và thử lại từ điểm đã lưu | Dự kiến |
| **v1.0 · Học theo nhóm** | Thư viện kịch bản, nhiều vai trò, cộng tác và phản hồi của mentor | Định hướng |

Chỉ v0.1 có kế hoạch 14 ngày. Các mốc sau phụ thuộc vào kết quả thử nghiệm và nguồn lực, chưa có lịch phát hành.

## Cách kiểm chứng

**Chức năng.** Bộ [21 tiêu chí nghiệm thu](docs/requirements/acceptance-criteria.md) bao gồm cả trường hợp đúng ngay và trường hợp phải sửa bài. [Kế hoạch kiểm thử](docs/testing/test-plan.md) dùng AI giả lập để chạy lại hai luồng, sau đó kiểm tra riêng khả năng hiểu tiếng Việt và chất lượng phản hồi với mô hình thật.

**Giá trị học tập.** Sau BE-101, liệu người học có chủ động hỏi rõ yêu cầu hơn khi gặp một bài mới? [Kế hoạch thử nghiệm](docs/research/worksim/04-validation.md) so sánh nhóm dùng WorkSim với nhóm dùng checklist qua câu hỏi, test biên và lời giải thích trên cùng một nhiệm vụ mới.

## Đọc tiếp

| Bạn muốn tìm hiểu | Tài liệu |
| --- | --- |
| Một phiên thực tập diễn ra thế nào? | [Kịch bản BE-101](docs/scenarios/scenario-design.md) · [Hành trình người học](docs/design/user-flow.md) |
| Khi nào một bài được hoàn thành? | [Quy tắc nghiệp vụ](docs/requirements/business-rules.md) · [Đánh giá theo bằng chứng](docs/scenarios/evaluation-rubric.md) |
| Hệ thống được thiết kế ra sao? | [Kiến trúc](docs/architecture/system-architecture.md) · [Vai trò AI](docs/ai/agent-design.md) · [API](docs/api/api-specification.md) · [Dữ liệu](docs/database/database-design.md) |
| Sau v0.1 sẽ phát triển gì? | [Lộ trình sản phẩm](docs/product/product-roadmap.md) · [Danh mục chức năng](docs/product/full-feature-list.md) · [Backlog](docs/planning/product-backlog.md) |
