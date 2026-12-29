# Transcription guide for Commission base-text extracts

Internal standard for every file in `extracts/commission/`: a faithful, diffable transcription of the Commission proposal
**COM(2026) 1184 final** (CELEX 52026PC1184), so that
`git diff --no-index ../commission/COM-2026-1184_<slice>.md ../council/ST-<nnnn>-<yyyy>_<slice>.md`
shows what a compromise text changes.

## Source of truth
- Proposal: `../../sources/commission/COM-2026-1184_proposal_2026-12-10.pdf` (memorandum, recitals, Arts 1–161, financial statement).
- Annexes I–XIV: `../../sources/commission/COM-2026-1184_annexes-1-14_2026-12-10.pdf`.

Both are the English versions published by the Commission. Work from the files on disk, never from memory or a web summary.

## How these files were made
A script read the text, the paragraph positions and the footnotes from the two PDFs and wrote the Markdown. No text was retyped.
Checks: every article 1–161, recital 1–103 and annex I–XIV is present once and in order; the words of the extracts match the words of
the PDF, page headers and footers left out. **Not transcribed:** the legislative financial and digital statement at the end of the
proposal PDF (PDF pages 250–298).

## Faithfulness rules
- Keep the proposal's own article, paragraph and point numbering, also where it skips or repeats a number.
- **Amending articles (Arts 140–153) stay amending instructions**, verbatim ("in Article 3, the following points are added …").
  They are not consolidated into the amended act.
- Keep placeholders exactly: `[date]` (Art 159), `31 December 20XX` (Art 160), `[Publications Office: please, insert …]` (Art 161),
  `[the proposal for a revised Standardisation Regulation]` (Art 3).
- Typos in the source stay as printed. They are listed in
  [`../../docs/commission-proposal.md`](../../docs/commission-proposal.md#drafting-quirks-in-the-source).

## Structure and anchors
- One file per slice in [`../../tracker.yaml`](../../tracker.yaml) `extract_slices`, named `COM-2026-1184_<slice>.md`.
- Anchors: `article-N`, `recital-N`, `annex-N`; in Annex III also `module-a`, `module-a-r`, … Council versions reuse them.
- Footnotes: `[fn N]` in the text, the footnote text at the end of the slice.
- Each file opens with a blockquote: source, date, file number, "working transcription, not an official text", link to `NOTICE`.

## Links
Relative links only. Run `python3 .claude/skills/transcribe-council-extract/linkcheck.py .` from the repo root before committing.
