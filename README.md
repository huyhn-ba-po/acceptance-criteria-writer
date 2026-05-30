# Acceptance Criteria Writer

Skill cho AI agent hỗ trợ kỹ thuật **Acceptance and Evaluation Criteria** trong
BABOK v3 (§10.1): viết acceptance criteria (điều kiện pass/fail để một solution
được chấp nhận) và evaluation criteria (thang đo để xếp hạng nhiều solution), dựa
trên value attributes, ở dạng testable/measurable.

Tài liệu viết bằng tiếng Việt, giữ nguyên thuật ngữ BABOK tiếng Anh (acceptance/
evaluation criteria, value attribute, testability, measure, UAT…).

## Purpose

Theo BABOK §10.1.1, acceptance criteria định nghĩa điều kiện để một solution được
**chấp nhận**; evaluation criteria là thang đo để **chọn giữa nhiều solution**.
Skill viết các tiêu chí đó ở dạng đo được/kiểm thử được.

## Cách dùng

```text
Bạn: Viết acceptance criteria cho user story "đặt lại mật khẩu qua email"
AI:  [value attributes → tiêu chí testable pass/fail hoặc Given/When/Then]
```

Các cụm từ kích hoạt: "viết acceptance criteria", "viết tiêu chí chấp nhận", "AC
cho user story", "Given/When/Then", "tiêu chí đánh giá phương án".

## Cấu trúc

```text
acceptance-criteria-writer/
├── SKILL.md     ← kỹ thuật (Purpose / Description / Elements /
│                  Usage Considerations) + quy trình viết
└── README.md
```

`SKILL.md` được nạp vào context của agent.

## Cài đặt

Skill agent-agnostic (Claude, Antigravity/Gemini, Codex CLI, Cursor…). Clone repo
về đường dẫn skill của tool, hoặc cho agent đọc `SKILL.md` như context document:

```bash
git clone https://github.com/huyhn-ba-po/acceptance-criteria-writer.git
```

## Phạm vi (theo BABOK)

Acceptance criteria dùng cho **một** solution (pass/fail); evaluation criteria
dùng để **xếp hạng nhiều** solution. Tiêu chí phải dựa trên value attribute đã
thống nhất và đo/kiểm thử được. Kết hợp tốt với User Stories (§10.48) — acceptance
criteria xác định ranh giới của story.
