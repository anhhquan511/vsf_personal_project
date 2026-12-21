# WorkSim · Chỉ mục tài liệu

**v0.1 · 21/12/2026** — Mục tiêu 14 ngày. Các đặc tả và ADR mới là thiết kế đề xuất. Chưa có bằng chứng nghiệm thu hoặc phỏng vấn.

## Hai phạm vi sử dụng

**Nộp trong 14 ngày.** Bắt đầu với [PRD v0.1](requirements/PRD.md), [luật](requirements/business-rules.md), [21 tiêu chí](requirements/acceptance-criteria.md) và [sprint hiện tại](planning/sprint-plan.md). Đây là cơ sở triển khai BE-101.

**Phát triển sau MVP.** Tám tài liệu dưới đây mô tả phạm vi đích. Các mốc chưa có lịch chốt. Không triển khai trước các mục WS-13 trở đi chỉ vì chúng đã được đặc tả.

- [WorkSim · Kiến trúc đa tác tử](ai/multi-agent-architecture.md)
- [Chiến lược nâng cấp và quay lui](architecture/evolution-strategy.md)
- [Kiến trúc đích WorkSim · v1.0](architecture/target-architecture.md)
- [Mô hình dữ liệu đích · WorkSim](database/conceptual-erd.md)
- [WorkSim · Backlog theo phụ thuộc](planning/product-backlog.md)
- [WorkSim · Đặc tả sản phẩm từ v0.1 đến v1.0](requirements/full-product-prd.md)
- [WorkSim · Ca sử dụng toàn sản phẩm](requirements/full-use-cases.md)
- [Bộ máy kịch bản · Từ BE-101 đến chuỗi nhiệm vụ](scenarios/scenario-engine.md)

## Bắt đầu trong 15 phút

1. Đọc [phạm vi](requirements/PRD.md) và [kịch bản](scenarios/scenario-design.md).
2. Thử giải thích kết quả tại đúng 1.440 phút bằng [rubric](scenarios/evaluation-rubric.md).
3. Chọn D01 trong [sprint](planning/sprint-plan.md) và đối chiếu [biên bản](testing/test-report.md).

## Quy ước sử dụng

PRD và BR chốt hành vi v0.1. AC xác định cách kiểm chứng. Tài liệu product mô tả cả tương lai. Khi phát hiện mâu thuẫn, cập nhật yêu cầu và ca kiểm thử cùng nhau trước khi thay đổi hợp đồng. Tất cả mốc sau v0.1 còn phụ thuộc kết quả thử.

[README gốc](../README.md) · [Codex và quy tắc chung](../AGENTS.md) · [Antigravity](../GEMINI.md)

## Nghiên cứu

- [WorkSim · Hồ sơ nghiên cứu và lựa chọn đề tài](research/README.md)
- [VinInsight](research/vininsight/VinInsight-Research.md)
- [01 · Lập trình viên mới gặp khó ở đâu?](research/worksim/01-problem.md)
- [02 · Đối chiếu thị trường và giả thuyết khác biệt](research/worksim/02-market.md)
- [03 · Một phiên thực tập Backend](research/worksim/03-scenario.md)
- [04 · Kiểm chứng nhu cầu và giá trị của AI](research/worksim/04-validation.md)

## Lựa chọn và ADR

- [001 · Lựa chọn giữa VinInsight và WorkSim](decisions/001-project-selection.md)
- [ADR 002 · Một backend chia module](decisions/002-modular-monolith.md)
- [ADR 003 · Cách ly quy tắc khỏi hạ tầng](decisions/003-clean-architecture.md)
- [ADR 004 · Tách hợp đồng AI khỏi SDK](decisions/004-llm-provider-abstraction.md)
- [ADR 005 · Điều phối theo kịch bản có phiên bản](decisions/005-scenario-driven-simulation.md)
- [ADR 006 · Đánh giá theo từng bằng chứng](decisions/006-evidence-based-evaluation.md)

## Sản phẩm

- [WorkSim · Danh mục chức năng toàn sản phẩm](product/full-feature-list.md)
- [WorkSim · Tổng quan sản phẩm](product/product-overview.md)
- [WorkSim · Lộ trình phát triển sản phẩm](product/product-roadmap.md)
- [WorkSim · Tầm nhìn sản phẩm](product/product-vision.md)

## Yêu cầu MVP

- [WorkSim · Yêu cầu sản phẩm](requirements/PRD.md)
- [WorkSim · Tiêu chí nghiệm thu MVP](requirements/acceptance-criteria.md)
- [WorkSim · Quy tắc nghiệp vụ](requirements/business-rules.md)
- [WorkSim · Phạm vi MVP 14 ngày](requirements/mvp-scope.md)
- [WorkSim · Ca sử dụng MVP](requirements/use-cases.md)

## Kịch bản

- [Đánh giá theo bằng chứng](scenarios/evaluation-rubric.md)
- [BE-101 · Kịch bản thực tập Backend](scenarios/scenario-design.md)
- [Vòng đời phiên và tác vụ AI](scenarios/simulation-flow.md)

## Kiến trúc

- [Clean Architecture và lựa chọn mẫu thiết kế](architecture/design-patterns.md)
- [Kiến trúc WorkSim v0.1](architecture/system-architecture.md)

## Hệ thống AI

- [Hai vai AI và PM giao việc theo mẫu](ai/agent-design.md)
- [Điều phối Agent, bộ nhớ và kiểm tra đầu ra](ai/agent-workflow.md)

## Dữ liệu

- [Lưu trữ và nhất quán dữ liệu](database/database-design.md)

## Giao tiếp HTTP

- [Hợp đồng API dự kiến · v0.1](api/api-specification.md)

## Giao diện

- [Bố cục và hành trình người học](design/user-flow.md)

## Phát triển

- [Làm việc với Codex và Antigravity](development/agent-workflow.md)
- [Quy ước triển khai và review](development/coding-conventions.md)

## Kế hoạch

- [Sprint v0.1 · 14 ngày, một người](planning/sprint-plan.md)

## Kiểm thử

- [Kế hoạch kiểm thử WorkSim v0.1](testing/test-plan.md)
- [Biên bản kiểm thử WorkSim](testing/test-report.md)

## Môi trường

- [Hướng dẫn dựng môi trường demo đề xuất](deployment/deployment-guide.md)

## Báo cáo

- [Kịch bản trình bày 5 phút](reports/demo-script.md)
- [Nhật ký quyết định sau MVP](reports/lessons-learned.md)
- [Phiếu kiểm chứng người dùng](reports/user-feedback.md)
