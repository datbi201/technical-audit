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

## License

- `technical-documentation`: MIT, © wondelai/skills contributors (see
  `technical-documentation/ATTRIBUTION.md`).
- `technical-audit` / `technical-audit-vi`: MIT.
