# Nhật ký quyết định — technical-audit v1.0

Ngày: 2026-12-07 · Dự án: skill thẩm định báo cáo / tài liệu kỹ thuật, song ngữ.

## Quyết định 1 — Hai lớp (maintainer, 2026-12-07)

Skill làm hai lớp: Lớp 1 hình thức (lấy sẵn từ wondelai
`technical-documentation`: chẩn đoán 10 điểm + cổng blocking) và Lớp 2 nội
dung (đóng gói từ skill nội bộ `scientific_report_review`: thực chất, logic,
tính lại số học, đơn vị, đối chiếu chéo, trích dẫn, kiểm tra miền dầu khí /
ăn mòn, đối chiếu bản gốc tiêu chuẩn). Chạy Lớp 2 trước, Lớp 1 sau, trả một
báo cáo gộp duy nhất. Skill không chứng nhận hay phê duyệt báo cáo.

## Quyết định 2 — Chép 1 skill, không fork nguyên repo (maintainer, 2026-12-07)

Repo wondelai/skills là monorepo chứa nhiều skill/plugin không liên quan; fork
nguyên repo sẽ mang theo tất cả. Quyết định: chép đúng thư mục
`technical-documentation` vào repo mới `datbi201/technical-audit`, giữ nguyên
nội dung (giấy phép MIT cho phép), ghi công tác giả gốc + commit nguồn vào
`technical-documentation/ATTRIBUTION.md`. Đồng bộ upstream về sau làm bằng tay
(chép lại thư mục, ghi commit mới, tăng rev).

## Nguồn gốc đã kiểm chứng (2026-12-07)

- Upstream: wondelai/skills, commit `6621b1f32cca2b9b17d7a18c076bf6e7da83f8a6`
  (2026-08-29), giấy phép MIT.
- Đã tải và kiểm đối chiếu: `SKILL.md` 21.757 byte / 231 dòng, md5
  `bfde69bceb2d52dd6731d794ee9e5dc5`; 7 file references khớp kích thước liệt kê
  trên GitHub API.
- Lớp 2 tiếng Anh chuyển thể từ skill nội bộ `scientific_report_review`
  (đường dẫn công cụ riêng của Lisa đã thay bằng hướng dẫn chung cho agent);
  lớp 2 tiếng Việt là bản dịch của cùng logic kiểm tra, kèm file kiểm tra theo
  lĩnh vực đã dịch.

## Cổng kiểm

- **G1 — Thiết kế:** file `Thiet-ke-skill-tham-dinh-ky-thuat_v1.0.md` (chat
  Academic Humanizer VN) + hai quyết định trên. Maintainer duyệt thì đóng.
- **G2 — Thử trên báo cáo thật:** chạy bộ hai lớp trên 2–3 báo cáo thật,
  maintainer đọc báo cáo findings và duyệt thì đóng.
- **G3 — Phát hành:** repo `datbi201/technical-audit` lên GitHub (maintainer tạo
  repo vì ứng dụng GitHub của Lisa không tạo được repo), đẩy bộ file này, cài thử
  bằng `npx skills add` trên Claude Code / Codex / Antigravity.
