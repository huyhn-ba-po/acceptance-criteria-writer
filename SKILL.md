---
name: acceptance-criteria-writer
description: |
  Hiện thực kỹ thuật Acceptance and Evaluation Criteria (BABOK v3 §10.1): viết
  acceptance criteria (điều kiện pass/fail để một solution được chấp nhận) và
  evaluation criteria (thang đo để xếp hạng, so sánh nhiều solution), dựa trên
  value attributes, ở dạng testable/measurable. Dùng khi user nói "viết acceptance
  criteria", "viết tiêu chí chấp nhận", "AC cho user story", "Given/When/Then",
  "tiêu chí đánh giá phương án", "evaluation criteria". KHÔNG dùng cho: viết user
  story (user-story-writer) hay đặc tả NFR (nfr-analyzer).
---

# Acceptance Criteria Writer

Skill này hiện thực kỹ thuật **Acceptance and Evaluation Criteria** trong BABOK v3
(§10.1). Thuật ngữ kỹ thuật giữ nguyên tiếng Anh theo BABOK.

## Purpose (Mục đích)

> *"Acceptance criteria are used to define the requirements, outcomes, or
> conditions that must be met in order for a solution to be considered acceptable
> to key stakeholders. Evaluation criteria are the measures used to assess a set of
> requirements in order to choose between multiple solutions."* — BABOK v3, §10.1.1

## Description (Mô tả)

Theo BABOK §10.1.2:

- Acceptance và evaluation criteria định nghĩa **measures of value attributes** để
  đánh giá và so sánh solution/design. Tiêu chí **measurable & testable** cho phép
  đánh giá khách quan, nhất quán. Áp dụng được ở mọi mức (high-level → chi tiết).
- **Acceptance criteria**: tập **tối thiểu** requirement phải thoả để một solution
  đáng triển khai; dùng khi đánh giá **một** solution; thường biểu diễn dạng
  **pass/fail**.
- **Evaluation criteria**: tập measurement cho phép **xếp hạng** nhiều solution/
  design theo giá trị cho stakeholder; mỗi tiêu chí là một thang đo (liên tục/rời
  rạc) cho một attribute (cost, performance, usability, mức đáp ứng nhu cầu…).
- Cả hai có thể dùng cùng bộ value attribute. Acceptance thường viết bằng
  **minimum performance** và **maximum cost** (trong hợp đồng, UAT).

## Elements (Các thành phần)

Theo §10.1.3:

### .1 Value Attributes
Là các đặc tính của solution quyết định/ảnh hưởng lớn tới **giá trị** cho
stakeholder — phân rã value proposition thành các phần cấu thành (qualities
solution nên có hoặc nên tránh). Ví dụ: khả năng cung cấp thông tin cụ thể; khả
năng thực hiện thao tác; performance/responsiveness; tính áp dụng theo ngữ cảnh;
availability của feature; usability, security, scalability, reliability. Tiêu chí
**phải dựa trên value attribute** để hợp lệ và đúng nhu cầu stakeholder.

### .2 Assessment
- **Testability** — acceptance criteria viết ở dạng **testable**: phát biểu có
  thể verify true/false; có thể phải phân rã requirement về **atomic** để viết
  test case; thường qua **UAT**.
- **Measures** — evaluation criteria là **parameter đo được** trên một thang
  (liên tục/rời rạc); đo bằng benchmarking, expert judgment…

## Quy trình tạo

1. **Xác định value attributes** liên quan (đồng thuận với stakeholder).
2. **Chọn loại tiêu chí**: acceptance (một solution, pass/fail) hay evaluation
   (nhiều solution, xếp hạng).
3. **Viết acceptance criteria** ở dạng testable — phát biểu verify true/false;
   với user story dùng `Given… When… Then…` hoặc checklist pass/fail.
4. **Viết evaluation criteria** ở dạng thang đo cho từng value attribute (kèm cách
   đo và thang điểm) nếu cần so sánh phương án.
5. **Phân rã** requirement về atomic khi cần để viết được test case.

## Usage Considerations

- Tiêu chí **measurable & testable** → đánh giá **khách quan, nhất quán**; là cơ
  sở cho UAT (acceptance) và cho việc chọn giữa các phương án (evaluation).
- Value attribute **không đo trực tiếp được** thì đánh giá bằng **expert judgment**
  / scoring — cần nêu rõ phương pháp.
- Acceptance dùng cho **một** solution (pass/fail); evaluation dùng cho **nhiều**
  solution (ranking) — chọn đúng loại theo bối cảnh.

## Ràng buộc khi viết

- Mọi acceptance criterion phải **verify được true/false** (không mơ hồ).
- Mọi evaluation criterion phải gắn **thang đo** + cách đo.
- Tiêu chí phải **dựa trên value attribute** đã thống nhất, không bịa.
- Không trộn pass/fail (acceptance) với ranking-scale (evaluation) trong cùng một
  mục.
