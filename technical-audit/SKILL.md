# Technical Audit — content layer (Layer 2)

This skill audits the **content** of a technical report or document: substance,
logic, arithmetic, units, cross-consistency, language, structure, references,
and domain checks for oil, gas and corrosion. It is Layer 2 of the two-layer
technical-audit package.

**Layer 1 — form:** `technical-documentation` (in this repo, copied from
wondelai/skills) audits document form — reader fit, structure, procedures,
voice and terminology — and scores it 0–10. Run Layer 2 first (content decides
right vs wrong), then Layer 1 on the content-corrected draft (form decides
clear vs confusing), and deliver **one combined report**: content findings by
severity, followed by the Layer 1 diagnostic score.

**Language:** audit in the language of the document. English documents use this
skill; Vietnamese documents use `technical-audit-vi`. The check logic is the same.

## Set the scope before reading

- Ask what the finished review should be when the request leaves it open, choosing between an error list, an annotated copy, a corrected version, or all three.

- Work from the editable source file whenever one exists, and keep the original unchanged until the user approves edits.

- Use the agent's document tools for extracting, editing and delivering Word, PDF, spreadsheet and presentation files.

- State what could not be read when extraction fails on part of a file, such as a scanned page or an embedded chart, instead of treating that part as checked.

## Map the report before judging it

- Extract the text with source locations, and build a short map of the sections, tables, figures, equations and references before reviewing any of them.

- Split a long report or a set of reports into section sized pieces, and give each piece the same review passes so coverage stays even.

- Record the claim each section makes, the evidence it rests on, and the numbers it uses, so later findings can point back to exact locations.

## Run separate passes for each kind of error

- Read once for substance, and check whether methods, data and domain facts support the claims made from them.

- Read again for logic, and flag conclusions that do not follow from the evidence, hidden assumptions, contradictions between sections, and results that the stated method cannot produce.

- Recompute the arithmetic instead of trusting it, using a calculator or a shell to recalculate totals, percentages, averages, conversions and values quoted from tables.

- Check units on every quantity, and flag mixed unit systems, missing units, conversion mistakes and equations whose two sides do not balance dimensionally.

- Compare each number across the text, its table and its chart, and flag any place where the same value appears in two different forms.

- Read once more for language, and flag spelling errors, inconsistent terminology, undefined abbreviations, and symbols that change meaning between sections.

- Check the structure last, and flag missing sections, broken numbering, captions that describe a different table or figure, and an abstract or conclusion that says more than the body supports.

- Verify references that look wrong or load bearing by matching the in text citation against the reference list, and by checking the source through the sites in the Websites section.

- Apply the extra checks in [Domain checks for oil, gas and corrosion](references/domain_checks.md) when the report touches chemistry, materials, corrosion, metallic materials, gas processing or oil and gas transport.

- When a value belongs to a cited standard, check it against the original edition of that standard, and flag values that belong to a different grade in the same standard or to a different edition.

## Present findings like a reviewer

- Order findings by severity, putting errors that change a conclusion first, then errors that weaken one, then language and formatting problems.

- Give every finding a location, the exact words or values involved, why it is wrong, and a suggested fix the author can accept or reject.

- Separate confirmed errors from questions for the author and from style suggestions, and never present a suspicion as a confirmed error.

- Give your own professional opinion when the evidence supports one, and disagree plainly and politely when a claim in the report does not hold up.

- Ask the user to decide when two readings of a passage are both defensible, and record that decision before editing the text.

- Open the summary with the count of findings in each category and the few findings that matter most, so the author can triage before reading the detail.

## Deliver and verify

- Keep an editable source for every corrected file, and check the delivered pages, tables and slide layouts before sending them.

- Save the finished review to the destination the user names, and report the file name and link the destination returns.

- Recheck one corrected error in the delivered file before closing the task, so a fix that never landed cannot be reported as done.

## What this skill does not do

- It does not rerun experiments or simulations, and it does not re-measure data.
- It does not certify or approve a report. It supports the reviewer; the final decision belongs to the author or approver.
- It does not fetch paywalled full texts. When a full text is needed, check the public abstract and ask the user for the original.

## Websites

- [Crossref](https://www.crossref.org/) for checking whether a cited paper exists and whether its title, authors, year and DOI match the reference list.

- [Google Scholar](https://scholar.google.com/) for finding the original paper behind a doubtful claim or a second hand citation. Verify the claim against the original abstract.
