# Source QA — al-tawhid (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 73 |
| blocks | 3532 |
| source → extracted chars | 989,692 → 989,868 (0.0% lost) |
| print page markers | 460 |
| footnote refs / bodies | 1354 / 1345 |

## Blocking (0)

- none

## Warnings (4)

- 49 paragraph(s) shorter than 12 chars — check for fragments
- 5 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 9 footnote reference(s) with no body (first: ch-007: ['4'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
