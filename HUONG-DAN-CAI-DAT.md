# Hướng dẫn cài đặt — technical-audit

Skill thẩm định báo cáo / tài liệu kỹ thuật hai lớp, song ngữ Anh–Việt.

## Cài bằng dòng lệnh (khuyên dùng)

```bash
# Lớp 2 — nội dung, tiếng Việt
npx skills add datbi201/technical-audit --skill technical-audit-vi -a claude-code -g -y
# Lớp 2 — nội dung, tiếng Anh
npx skills add datbi201/technical-audit --skill technical-audit -a claude-code -g -y
# Lớp 1 — hình thức
npx skills add datbi201/technical-audit --skill technical-documentation -a claude-code -g -y
```

Thay `-a claude-code` bằng `-a codex` (Codex) hoặc `-a antigravity`
(Antigravity). **Lưu ý tên repo phải có `datbi201/` và đúng tên
`technical-audit`** — gõ sai tên repo GitHub thường báo lỗi xác thực giả
(`SKILLS_GIT_AUTH_FAILED`) dù không phải lỗi mật khẩu.

Sau khi cài, mở **phiên agent mới** rồi dùng skill như bình thường.

## Cài thủ công (không dùng npx)

Tải repo về dạng ZIP, giải nén, chép thư mục skill cần dùng vào thư mục skills
của agent:

| Agent | Thư mục skills (Windows) |
|---|---|
| Claude Code | `%USERPROFILE%\.claude\skills\` |
| Codex | `%USERPROFILE%\.codex\skills\` |
| Antigravity | `%USERPROFILE%\.gemini\antigravity\skills\` |

Chép nguyên thư mục, ví dụ `technical-audit-vi/`, giữ nguyên tên thư mục.

## Cập nhật

Skill được chép tĩnh lúc cài — **không tự đồng bộ**. Khi repo ra bản mới, chạy
lại lệnh `npx skills add …` (hoặc chép lại thư mục) rồi mở phiên agent mới.

## Dùng như thế nào

Đưa file báo cáo cho agent và nói rõ dạng đầu ra muốn nhận: danh sách lỗi,
bản chú thích, bản đã sửa, hay cả ba. Agent chạy Lớp 2 (nội dung) trước, rồi
Lớp 1 (hình thức), và trả một báo cáo gộp duy nhất xếp theo mức độ nghiêm
trọng. Khi gấp, chỉ chạy Lớp 2 trên tóm tắt, bảng và kết luận trước.
