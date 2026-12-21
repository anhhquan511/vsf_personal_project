# ADR 005 · Điều phối theo kịch bản có phiên bản

**Đề xuất cho v0.1 · 21/12/2026** · [Thiết kế liên quan](../scenarios/simulation-flow.md)

## Bối cảnh

Hai người học cần được đánh giá theo cùng chính sách, kể cả sau khi cập nhật đề.

## Lựa chọn đề xuất

Dùng BE-101@1 cố định trong phiên, backend kiểm tra bảng chuyển bước.

## Phương án đã cân nhắc

Trao quyền tạo quy tắc và điều khiển phiên cho mô hình làm giảm tính tái hiện.

## Chi phí và mốc xem lại

Tốn công biên soạn, đổi chính sách cần phiên bản mới. Khi có nhiều task phụ thuộc hoặc cần nhánh thử lại từ checkpoint. Khi đổi lựa chọn, ghi ADR mới và liên kết về bản này.
