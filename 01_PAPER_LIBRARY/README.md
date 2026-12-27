# 01_PAPER_LIBRARY — how papers are stored

**Golden rules**

1. **Never modify, overwrite, or annotate an original PDF.** Analysis lives in
   `02_PAPER_ANALYSIS/`, never inside the PDF.
2. Every paper gets a catalog ID (`P-###` / `P-LOCAL-001`) and a SHA-256 hash
   recorded in `PROFESSOR_PAPER_CATALOG.md` *before* deep analysis begins.
3. Downloads enter via `quarantine/` → identity-checked against a primary
   source → moved to `originals/` with a catalog entry. Unchecked files stay
   in quarantine and are not citable.
4. Only lawfully obtained copies (publisher, arXiv, author/institutional page,
   or the researcher's own lawful holdings) enter this folder. Record the
   lawful source URL in the catalog entry.
5. Preprints and journal versions are distinct files; never "replace" one with
   the other silently — catalog both, link them, note differences.

**Current holdings (Phase 0)**

| ID | File | Location | SHA-256 |
|---|---|---|---|
| P-LOCAL-001 | Quasi-twisted codes and their Galois duals over finite chain rings.pdf (Chatterjee, Islam, Prakash; *Finite Fields Appl.* 120 (2027) 102955; DOI 10.1016/j.ffa.2026.102955) | **Repo root** (preserved exactly as received — do not move in Phase 0) | `a36848a91ab8f9736ffed5c5d0f67710ebb27035edf35c5e04d696e2b7297c69` |

`originals/` and `quarantine/` start empty by design (see `.gitignore`
comments). Phase 1 fills them under the intake steps in the root `README.md`.

**Naming for new acquisitions:** `P-###_ShortAuthor_Year_ShortTitle.pdf`
(lowercase, hyphens) — the catalog ID is the primary key; the filename is
convenience only.
