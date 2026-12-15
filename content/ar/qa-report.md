# Source QA — al-tawhid (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 73 |
| blocks | 3547 |
| source → extracted chars | 989,692 → 989,868 (0.0% lost) |
| print page markers | 460 |
| footnote refs / bodies | 1372 / 1369 |

## Blocking (0)

- none

## Warnings (6)

- 49 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- 7 chapter title(s) repeated as the chapter's first paragraph
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 9 footnote reference(s) with no body (first: ch-007: ['4'])
- 6 orphan footnote body(ies) (first: ch-014: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
