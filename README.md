# technical-audit

A bilingual (English / Vietnamese) skill for auditing technical reports and
documents, in two layers. Built for technical reviewers in oil, gas and
corrosion — but the content checks apply to any technical report.

## Origin

This skill was assembled from two sources, both recorded here so any reviewer
can trace where each rule comes from:

- **Layer 1 — form** comes from the public skill `technical-documentation`
  (wondelai/skills, MIT), itself based on **Google's Developer Documentation
  Style Guide**. The skill folder is copied **verbatim** from upstream commit
  `6621b1f32cca2b9b17d7a18c076bf6e7da83f8a6` (2026-08-29) — no rule was
  changed, no line was edited. The only addition is
  `technical-documentation/ATTRIBUTION.md`, which records the upstream commit,
  the file checksums at copy time, and why the skill was copied instead of
  forked (the upstream repository is a monorepo holding many unrelated skills
  and plugins; copying one folder keeps this repo dedicated to technical
  audit). A later upstream sync is done by hand: re-copy the folder, record
  the new commit, bump the revision.

- **Layer 2 — content** is packaged from a review skill the author had already
  used on real technical reports (appraisals of the PM3–Ca Mau and PVEP–Cuu
  Long corrosion studies, 2026). It was written for this repo as
  `technical-audit` (English) and translated, with the same check logic, as
  `technical-audit-vi` (Vietnamese). Nothing in Layer 2 is copied from a
  third party: the arithmetic, unit, cross-check and domain rules are the
  author's own review practice, and the domain checks
  (`references/domain_checks.md`) were written from the standards and
  handbooks the reports themselves cite.

## How the skill works

The agent audits in the language of the document (English documents use
`technical-audit`, Vietnamese documents use `technical-audit-vi`) and works in
four steps:

1. **Scope first.** The agent asks what the finished review should be — an
   error list, an annotated copy, a corrected version, or all three — and works
   from the editable source file when one exists. The original is kept
   unchanged until the author approves edits.
2. **Map, then judge.** Before any verdict, the agent extracts the text with
   source locations and maps the sections, tables, figures, equations and
   references, recording what each section claims, what evidence it rests on,
   and which numbers it uses. A long report is split into section-sized pieces
   so coverage stays even.
3. **Two layers, in order.**
   - **Layer 2 (content) runs first**, because content decides right vs
     wrong. It runs one separate pass per error kind: substance, logic,
     **arithmetic recomputed from scratch** (totals, percentages, averages,
     conversions, values quoted from tables — never trusted), units and
     dimensional balance, the same number compared across text, table and
     figure, language and terminology, structure and numbering, reference
     verification (Crossref / Google Scholar), **oil, gas and corrosion
     domain checks** (reaction balance, anode/cathode, Faraday conversion,
     mm/year ↔ mpy at 0.0254, sour service, steel grade vs cited standard,
     PREN, remaining life, cathodic-protection criteria, MAOP vs design
     pressure, inspection detection thresholds), and values checked against
     the **original edition of the cited standard**.
   - **Layer 1 (form) runs second**, on the content-corrected draft, because
     form decides clear vs confusing: reader and task fit, structure,
     procedures that can actually be followed, voice and consistent
     terminology. It ends in a **10-point diagnostic score** (9–10 usable as
     is, 7–8 wording fixes, 5–6 restructure first, ≤4 rewrite from the
     outline), and any **blocking** finding (wrong fact, unworkable
     procedure, content that only exists in an image) fails the document at
     any score. Rules tagged `[EN]` apply to English text only and are
     skipped for Vietnamese documents.
4. **One combined report.** Content findings are ordered by severity —
   errors that change a conclusion first, then errors that weaken one, then
   language and formatting. Every finding carries its location, the exact
   words or values, why it is wrong, and a suggested fix the author can
   accept or reject. Confirmed errors, questions for the author and style
   suggestions are kept separate — a suspicion is never presented as a
   confirmed error. The report opens with the count of findings per category
   and the few that matter most, so the author can triage before reading the
   detail; the Layer 1 score closes it. When time is short, Layer 2 runs on
   the abstract, tables and conclusions first, because errors there reach the
   most readers.

## What it does not do

- It does not rerun experiments or simulations, and it does not re-measure data.
- It does not certify or approve a report. It supports the reviewer; the final
  decision belongs to the author or approver.
- It does not fetch paywalled full texts. When a full text is needed, the
  agent checks the public abstract and asks the user for the original.
- It does not edit silently: every correction is applied only after the author
  approves it.

## Install

```bash
# Layer 2, English
npx skills add datbi201/technical-audit --skill technical-audit -a claude-code -g -y
# Layer 2, Vietnamese
npx skills add datbi201/technical-audit --skill technical-audit-vi -a claude-code -g -y
# Layer 1, form (same repo)
npx skills add datbi201/technical-audit --skill technical-documentation -a claude-code -g -y
```

Replace `-a claude-code` with `-a codex` for Codex or `-a antigravity` for
Antigravity. For a manual install, copy the skill folder into your agent's
skills directory (e.g. `%USERPROFILE%\.claude\skills\` on Windows).

Vietnamese install guide: `HUONG-DAN-CAI-DAT.md`.

## Bản tiếng Việt

Skill song ngữ (tiếng Anh / tiếng Việt) thẩm định báo cáo và tài liệu kỹ thuật,
theo hai lớp. Làm ra cho người thẩm định kỹ thuật trong dầu khí và ăn mòn —
nhưng các kiểm tra nội dung áp dụng được cho mọi báo cáo kỹ thuật.

### Nguồn gốc

Skill này được lắp từ hai nguồn, cả hai đều ghi rõ ở đây để người thẩm định nào
cũng truy được từng quy tắc từ đâu ra:

- **Lớp 1 — hình thức** lấy từ skill công khai `technical-documentation`
  (wondelai/skills, MIT), vốn dựa trên **Google Developer Documentation Style
  Guide**. Thư mục skill được chép **nguyên văn** từ commit upstream
  `6621b1f32cca2b9b17d7a18c076bf6e7da83f8a6` (2026-08-29) — không đổi quy tắc
  nào, không sửa dòng nào. Phần thêm duy nhất là
  `technical-documentation/ATTRIBUTION.md`, ghi commit nguồn, checksum của file
  lúc chép, và lý do chép thay vì fork (repo upstream là monorepo chứa nhiều
  skill và plugin không liên quan; chép một thư mục giữ cho repo này chỉ phục
  vụ thẩm định kỹ thuật). Đồng bộ upstream về sau làm bằng tay: chép lại thư
  mục, ghi commit mới, tăng rev.

- **Lớp 2 — nội dung** được đóng gói từ một skill thẩm định mà tác giả đã dùng
  trên báo cáo thật (thẩm định các nghiên cứu ăn mòn PM3–Ca Mau và PVEP–Cửu
  Long, 2026). Skill viết cho repo này là `technical-audit` (tiếng Anh) và bản
  dịch cùng logic kiểm tra là `technical-audit-vi` (tiếng Việt). Không có gì
  trong Lớp 2 sao chép từ bên thứ ba: các quy tắc số học, đơn vị, đối chiếu
  chéo và kiểm tra theo lĩnh vực là kinh nghiệm thẩm định của chính tác giả, và
  file kiểm tra theo lĩnh vực (`references/domain_checks.md`) được viết từ các
  tiêu chuẩn và sổ tay mà chính các báo cáo trích dẫn.

### Cách skill làm việc

Agent thẩm định bằng ngôn ngữ của tài liệu (tài liệu tiếng Anh dùng
`technical-audit`, tài liệu tiếng Việt dùng `technical-audit-vi`) và làm theo
bốn bước:

1. **Đặt phạm vi trước.** Agent hỏi dạng đầu ra muốn nhận — danh sách lỗi, bản
   chú thích, bản đã sửa, hay cả ba — và làm việc trên file nguồn chỉnh sửa
   được khi có. Giữ nguyên bản gốc cho tới khi tác giả duyệt các sửa đổi.
2. **Lập bản đồ rồi mới phán xét.** Trước mọi kết luận, agent trích xuất văn bản
   kèm vị trí nguồn và lập bản đồ các mục, bảng, hình, phương trình và tài liệu
   tham khảo, ghi lại từng mục khẳng định gì, bằng chứng nào chống lưng, và
   dùng những con số nào. Báo cáo dài được chia thành từng đoạn cỡ một mục để
   độ phủ đều nhau.
3. **Hai lớp, theo thứ tự.**
   - **Lớp 2 (nội dung) chạy trước**, vì nội dung quyết định đúng/sai. Mỗi loại
     lỗi một lượt kiểm riêng: thực chất, logic, **số học tính lại từ đầu**
     (tổng, phần trăm, trung bình, chuyển đổi, giá trị trích từ bảng — không
     tin số có sẵn), đơn vị và cân bằng thứ nguyên, cùng một con số đối chiếu
     qua văn, bảng và biểu đồ, ngôn ngữ và thuật ngữ, cấu trúc và đánh số, kiểm
     tra trích dẫn (Crossref / Google Scholar), **kiểm tra theo lĩnh vực dầu
     khí và ăn mòn** (cân bằng phản ứng, cực dương/cực âm, đổi Faraday,
     mm/năm ↔ mpy hệ số 0,0254, sour service, mác thép đối chiếu tiêu chuẩn,
     PREN, tuổi thọ còn lại, tiêu chí bảo vệ cathodic, MAOP ≠ áp suất thiết kế,
     ngưỡng phát hiện thiết bị kiểm tra), và giá trị đối chiếu với **bản gốc
     của đúng ấn bản tiêu chuẩn được trích**.
   - **Lớp 1 (hình thức) chạy sau**, trên bản đã sửa nội dung, vì hình thức
     quyết định rõ ràng/dễ dùng: người đọc và việc của tài liệu, cấu trúc, thủ
     tục làm được thật, giọng văn và thuật ngữ nhất quán. Kết thúc bằng **điểm
     chẩn đoán 10 điểm** (9–10 dùng được ngay, 7–8 sửa từ/ngữ, 5–6 cơ cấu lại
     mục rồi sửa, ≤4 viết lại từ khung), và bất kỳ lỗi **blocking** nào (sai sự
     kiện, thủ tục không làm được, nội dung chỉ có trong hình) cũng làm tài
     liệu **không đạt ở mọi mức điểm**. Quy tắc gắn nhãn `[EN]` chỉ áp cho văn
     tiếng Anh, bỏ qua khi thẩm định tài liệu tiếng Việt.
4. **Một báo cáo gộp duy nhất.** Findings nội dung xếp theo mức độ nghiêm trọng
   — lỗi làm đổi kết luận trước, rồi lỗi làm yếu kết luận, rồi lỗi ngôn ngữ và
   định dạng. Mỗi finding có vị trí, đúng chữ/số gốc, lý do sai, và cách sửa đề
   xuất mà tác giả có thể chấp nhận hoặc từ chối. Lỗi đã xác nhận, câu hỏi cho
   tác giả và gợi ý văn phong tách riêng — nghi ngờ không bao giờ trình như lỗi
   đã xác nhận. Báo cáo mở đầu bằng số lượng findings từng loại và vài finding
   quan trọng nhất, để tác giả xử lý trước khi đọc chi tiết; điểm chẩn đoán
   Lớp 1 khép lại báo cáo. Khi gấp, Lớp 2 chạy trên tóm tắt, bảng và kết luận
   trước, vì lỗi ở đó lan xa nhất.

### Skill này không làm

- Không chạy lại thí nghiệm hay mô phỏng, không tự đo lại dữ liệu.
- Không chứng nhận hay phê duyệt báo cáo. Skill hỗ trợ người thẩm định; quyết
  định cuối cùng thuộc về tác giả hoặc người duyệt.
- Không lấy toàn văn trả phí. Khi cần toàn văn, agent kiểm tóm tắt công khai và
  hỏi người dùng xin bản gốc.
- Không sửa âm thầm: mọi sửa đổi chỉ áp sau khi tác giả duyệt.

### Cài đặt

```bash
# Lớp 2 — nội dung, tiếng Việt
npx skills add datbi201/technical-audit --skill technical-audit-vi -a claude-code -g -y
# Lớp 2 — nội dung, tiếng Anh
npx skills add datbi201/technical-audit --skill technical-audit -a claude-code -g -y
# Lớp 1 — hình thức (cùng repo)
npx skills add datbi201/technical-audit --skill technical-documentation -a claude-code -g -y
```

Thay `-a claude-code` bằng `-a codex` (Codex) hoặc `-a antigravity`
(Antigravity). Cài thủ công: chép thư mục skill vào thư mục skills của agent
(ví dụ `%USERPROFILE%\.claude\skills\` trên Windows). Hướng dẫn cài đặt đầy đủ
bằng tiếng Việt: `HUONG-DAN-CAI-DAT.md`.

## License

- `technical-documentation`: MIT, © wondelai/skills contributors (see
  `technical-documentation/ATTRIBUTION.md`).
- `technical-audit` / `technical-audit-vi`: MIT.
