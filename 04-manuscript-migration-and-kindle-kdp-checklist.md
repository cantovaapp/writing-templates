# Manuscript Migration & Amazon Kindle KDP EPUB 3 Checklist

> Full 11-format migration matrix: https://cantova.app/scrivener-final-draft-kdp-epub-migration-guide.html

---

## Part A · Migrating Existing Novels & Screenplays Into Cantova
Supported native import extensions (`11` formats): `.docx`, `.doc`, `.wps`, `.rtf`, `.epub`, `.pdf`, `.md`, `.markdown`, `.txt`, `.fdx`, `.fountain`.

- [ ] **Scrivener 3 (macOS / Windows)**: Use *File -> Export -> Files…* as `.docx`, `.rtf`, or `.md` with Binder folders enabled, then drop the exported parent folder directly to preserve your Act / Chapter hierarchy.
- [ ] **Final Draft / WriterDuet / Fade In**: Export as Final Draft `.fdx` or `.fountain` to preserve Title Page metadata, locked scene numbers (`#24A#`), Dual Dialogue (`^`), and character cues.
- [ ] **Single-File `.txt` / `.docx` Web Serials**: Enable automatic chapter splitting on `Chapter N` / `Prologue` / `Act I` / `Epilogue` headings.
- [ ] **Large Reference PDFs**: Keep heavy research `.pdf` volumes in local browser vault mode if you want zero impact on cloud storage quota.
- [ ] **Story Bible Lock-In Check**: Pin protagonist/antagonist sheets, set the current **Story Now** timeline cursor, and mark unrevealed secrets under **Viewpoint Anti-Spoiler** before drafting new chapters.

---

## Part B · Pre-Flight Export for Kindle KDP (EPUB 3) & Studio Delivery
- [ ] **Western Smart Typography**: Verify inline double-hyphens (`word--word`) converted cleanly to em-dashes (`—`), straight quotes converted to curly quotes, and scene breaks use centered `* * *`.
- [ ] **Amazon Kindle KDP EPUB 3 (`.epub`)**: Export standalone EPUB 3 — verify uncompressed first-entry `mimetype`, matching `<dc:language>` metadata, dual `nav.xhtml` + `toc.ncx` navigation, and book-style paragraph indentation.
- [ ] **Screenplay Submission (`.pdf` / `.fdx` / `.fountain`)**: Confirm **US Letter** (`8.5 × 11 in`, `1.5 in` left margin, Courier 12pt) with automatic `(MORE)` and `CHARACTER (CONT'D)` across page breaks.
