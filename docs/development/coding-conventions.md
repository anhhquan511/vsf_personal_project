# Quy ước triển khai và review

Đây là cấu trúc mục tiêu. Chỉ thêm thư mục khi có code cần sử dụng. Tên thật của script và lệnh kiểm tra phải được đối chiếu với manifest sau khi khởi tạo.

| Khu vực dự kiến | Nội dung | Không đặt tại đây |
|---|---|---|
| backend/app/domain | Policy, chuyển trạng thái và giá trị bất biến | HTTP, ORM, SDK mô hình |
| backend/app/application | Ca sử dụng, giao dịch và giao diện cổng | Route hoặc chi tiết prompt riêng nhà cung cấp |
| backend/app/infrastructure | PostgreSQL, adapter AI, fixture giả | Logic quyết định hoàn thành |
| backend/app/presentation | FastAPI, schema công khai, ánh xạ lỗi | Quy tắc chấm hoặc bảng đáp án trả khách |
| backend/tests | unit, integration, ai, fixtures | Khóa thật, dữ liệu sinh viên |
| frontend/src/features | auth, sessions, workspace, report | Chính sách ẩn hoặc API key |
| frontend/src/components | Form, thông báo và thành phần dùng lại | Logic nghiệp vụ riêng một task |
| scenarios | Phiên bản kịch bản phía server và dữ liệu mẫu | Source code nội bộ doanh nghiệp |

## Tên và hợp đồng

Python dùng snake_case cho hàm, PascalCase cho kiểu, enum trạng thái theo BR-03. Khai báo kiểu đầu vào và đầu ra cho các cổng. Dùng số nguyên cho phút và phần trăm. TypeScript dùng camelCase cục bộ, chuyển đổi ở một lớp API duy nhất. Không đổi tên trường JSON tùy từng màn hình.

Tên test nên mô tả điều kiện và kết quả, ví dụ `test_confirmed_exactly_1440_returns_100`. Mỗi bản sửa lỗi đi cùng một test tái hiện. Dùng đồng hồ giả và adapter giả cho timeout. Tách test cần mạng ra khỏi bộ mặc định.

## Từ task tới commit

1. Chọn một ID công việc trong [kế hoạch](../planning/sprint-plan.md). Kiểm tra thay đổi chưa commit trước khi sửa.
2. Dùng nhánh ngắn như `feat/be101-review`. Thống nhất ví dụ payload nếu đổi giao diện giữa hai thành phần.
3. Chạy test gần nhất, xem diff, đối chiếu BR và AC. Ghi điều chưa chạy và nguyên nhân. Không commit khóa, nhật ký người dùng, thư mục build hoặc môi trường ảo.
4. Ví dụ commit `feat(review): validate evidence before defense`. Mô tả PR cần có mục tiêu, AC, cách thử lại, tác động dữ liệu và cách quay lui.

## Tiêu chí duyệt

- Logic đổi trạng thái có đúng một nơi sở hữu, có test cạnh cấm và cạnh được phép.
- Mỗi đường đọc dữ liệu có test với chủ sở hữu khác. Lỗi kỹ thuật không chứa code người dùng.
- Thay đổi schema có migration, thử trên database dùng một lần, nêu phương án giữ dữ liệu cũ.
- Thay đổi prompt có phiên bản, test diễn đạt tương đương và kiểm tra trích dẫn.
- Chỉ thêm thư viện khi có ca sử dụng hiện tại, ghi lý do khi có thay đổi kiến trúc.

## Lệnh kiểm tra dự kiến khi đã có source

Sau khi cài dependencies vào môi trường riêng và cấu hình database test, chạy từ gốc repo trong Git Bash. Các lệnh giả định backend dùng Ruff, Pytest với marker real_llm và frontend khai báo hai script lint, build. Kiểm tra manifest trước khi chạy. Nếu thiếu script, ghi chưa có thay vì báo đạt.

```bash
(cd backend && python -m ruff check . && python -m pytest -m "not real_llm" -q)
(cd frontend && npm run lint && npm run build)
git diff --check
git diff --cached --check
```

Khi có CI, chạy cùng các bước trên trong PR với fake và PostgreSQL tách biệt. Chạy lượt mô hình thật theo yêu cầu riêng, không trao khóa cho job xử lý mã chưa được duyệt. Trước khi phát hành, kiểm tra thủ công luồng demo trên trình duyệt và ghi commit vào biên bản.
