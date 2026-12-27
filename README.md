# ARUN RESEARCH SKILL

A reusable research-skill library for algebraic coding theory, built by
systematically studying — and learning the *methods* of — the coding-theory
papers of **Professor Om Prakash** (Department of Mathematics, IIT Patna).

> **Purpose.** Not to copy or reproduce his papers. To formalize, in reusable
> and auditable form: how research problems are identified, how algebraic
> structures for coding theory are developed, how new code families are
> defined and studied, how generator structures, dimensions, distances,
> duals/hulls and Gray maps are established, how quantum and DNA codes are
> constructed from classical codes, how computational examples are verified,
> and how research papers are organized and written.

**Researcher:** Arun Kumar Yadav — PhD in Mathematics.
Research background: Algebraic Coding Theory and Quantum Error-Correcting Codes.
Interests include cyclic/constacyclic and skew cyclic codes, skew polynomial
rings, finite rings and modules (including non-chain rings), Euclidean,
Hermitian and Galois duality, hulls and LCD codes, quantum codes, DNA codes,
Gray maps, and computational verification (Python, and SageMath / Magma /
MATLAB where available).

**Study target:** Professor Om Prakash, IIT Patna, Department of Mathematics.

- Google Scholar (user-supplied): https://scholar.google.com/citations?user=s2wolIIAAAAAJ&hl=en
- Official faculty profile (user-supplied): https://www1.iitp.ac.in/people-dept-menu/faculty/258:view-profile-55
- See `01_PAPER_LIBRARY/PROFILE_INSPECTION_LOG.md` for the Phase-0 access audit
  (including a Scholar-ID transcription discrepancy to resolve in Phase 1).

---

## Status

| Item | State |
|---|---|
| Current phase | **Phase 0 complete** — system scaffold, catalog starter, protocols |
| Date of Phase 0 build | 2026-12-27 |
| Deep paper analysis | **Not started** (by design — Phase 2) |
| New research paper | **Not started** (by design — only after Phases 1–5 gates) |
| Local full text in repo | 1 paper (see Catalog `P-LOCAL-001`) — preserved unmodified at repo root |

## Folder map

```
ARUN-RESEARCH-SKILL/
├── README.md                              ← you are here
├── 00_MASTER_SYSTEM/                      ← plan, taxonomy, workflow, quality rules
│   ├── RESEARCH_SKILL_MASTER_PLAN.md
│   ├── RESEARCH_SKILL_TAXONOMY.md
│   └── SKILL_DEVELOPMENT_WORKFLOW.md
├── 01_PAPER_LIBRARY/                      ← catalog, provenance, originals (never modify)
│   ├── PROFESSOR_PAPER_CATALOG.md
│   ├── PROFILE_INSPECTION_LOG.md
│   ├── originals/                         ← place verified PDFs here (see README in folder)
│   └── quarantine/                        ← unvetted downloads land here first
├── 02_PAPER_ANALYSIS/                     ← one A–R analysis file per paper
│   ├── PAPER_ANALYSIS_TEMPLATE.md
│   └── P-LOCAL-001_…_ANALYSIS_STUB.md     ← bibliographic stub only (Phase 0)
├── 03_RESEARCH_SKILLS/                    ← extracted, reusable skill cards (Phase 3)
├── 04_MATHEMATICAL_TOOLS/                 ← prerequisite theory, formalized as needed
├── 05_COMPUTATIONAL_VERIFICATION/         ← protocol + scripts/ + outputs/
│   └── COMPUTATIONAL_VERIFICATION_PROTOCOL.md
├── 06_PAPER_WRITING/                      ← paper-architecture checklists (validated later)
├── 07_NEW_RESEARCH/                       ← original-research protocol + idea cards
│   └── ORIGINAL_RESEARCH_PROTOCOL.md
└── 08_ARENA_PROMPTS/                      ← ready-to-paste prompts for the next phases
```

## How to use this library

**Read in this order first:** (1) this README → (2)
`00_MASTER_SYSTEM/RESEARCH_SKILL_MASTER_PLAN.md` → (3)
`00_MASTER_SYSTEM/RESEARCH_SKILL_TAXONOMY.md` → (4) the quality-control rules
in the Master Plan §5 → (5) `01_PAPER_LIBRARY/PROFESSOR_PAPER_CATALOG.md`.

**Then, per phase (see Master Plan for gates):**

1. **Phase 1 — Verify the catalog.** Resolve every `V0/V1` bibliographic
   entry to a primary source (publisher page / arXiv / DOI), complete the
   truncated titles, and legally obtain or link full texts. Prompt:
   `08_ARENA_PROMPTS/P1_CATALOG_VERIFICATION_PROMPT.md`.
2. **Phase 2 — Analyze one paper at a time** with
   `02_PAPER_ANALYSIS/PAPER_ANALYSIS_TEMPLATE.md` (framework A–R). Start with
   the locally held `P-LOCAL-001`. Prompt:
   `08_ARENA_PROMPTS/P2_SINGLE_PAPER_ANALYSIS_PROMPT.md`.
3. **Phase 3 — Extract skills.** Convert repeated methods into skill cards in
   `03_RESEARCH_SKILLS/`; a skill is only "validated" after it works on a
   second, different paper. Prompt:
   `08_ARENA_PROMPTS/P3_SKILL_EXTRACTION_PROMPT.md`.
4. **Phase 4 — Verify computationally.** Reproduce claimed parameters/examples
   under `05_COMPUTATIONAL_VERIFICATION/` (scripts + outputs, versioned).
   Prompt: `08_ARENA_PROMPTS/P4_COMPUTATIONAL_VERIFICATION_PROMPT.md`.
5. **Phase 5 — Propose original research** only through
   `07_NEW_RESEARCH/ORIGINAL_RESEARCH_PROTOCOL.md` (documented literature
   search before any novelty claim). Prompt:
   `08_ARENA_PROMPTS/P5_NEW_RESEARCH_GAP_PROMPT.md`.
6. **Phase 6 — Write** using `06_PAPER_WRITING/` checklists, validated against
   the analyzed papers by then.

## Quality-control rules (non-negotiable)

- Never invent a theorem, reference, DOI, or result.
- Never present an unverified claim as a verified mathematical result.
- Always separate: **proved results** / **computational evidence** /
  **conjectures** / **standard background techniques**.
- Always separate a paper's **original contributions** from standard techniques.
- Every analyzed claim must trace to the paper's section / theorem number.
- Do not copy a published paper's text or proofs verbatim; paraphrase and
  attribute. Short formulas may be restated with a precise citation.
- Every extracted skill must be reusable on a *different* research paper.
- Never claim a research gap is novel without a dated literature-search log.
- Original PDFs are preserved byte-for-byte; record SHA-256 in the catalog.
  Never overwrite or edit an original.

Verification levels (`V0`–`V3`) and claim statuses are defined in
`00_MASTER_SYSTEM/RESEARCH_SKILL_MASTER_PLAN.md` §4.

## Adding a paper (standard intake)

1. Download only from a lawful source (publisher, arXiv, author page,
   institutional repository). Put it in `01_PAPER_LIBRARY/quarantine/`.
2. Check identity: authors, title, venue, year, DOI/arXiv ID — against a
   primary source, not a search snippet.
3. Compute SHA-256; assign the next catalog ID (`P-###`); record it in
   `PROFESSOR_PAPER_CATALOG.md`; move the file to `originals/` (note: the
   Phase-0 seed PDF remains at the repo root — see Catalog — and is *not*
   moved, to preserve it exactly as received).
4. Create its analysis file from the template in `02_PAPER_ANALYSIS/`,
   status `NOT_STARTED`, then work it in Phase 2 order.

## Missing resources / access limitations (Phase 0 audit)

Full details: `01_PAPER_LIBRARY/PROFILE_INSPECTION_LOG.md`.

- Google Scholar profile page: **blocked by sign-in redirect** in the build
  sandbox — citation counts were therefore *not* reproduced in the catalog.
- IIT Patna faculty-profile URL: **fetch failed** in the sandbox. Profile facts
  in the catalog come from search-indexed snippets (CV / Vidwan / arXiv) and
  are marked accordingly.
- Scholar user-ID: the user-supplied URL and the search-indexed URL differ by
  one `A` (`…AAAAAJ` vs `…AAAAJ`). **Resolve in Phase 1**; both are recorded.
- Catalog is a **starter set (~26 entries)**, not the complete publication
  list (CV snippet indicates ~96+ journal/conference items overall). Several
  titles were truncated in snippets and are flagged `INCOMPLETE_METADATA`.
- No SageMath / Magma / MATLAB detected in the sandbox; Python 3.11 available.
  Computational protocol is written tool-agnostically.
- Google Drive connector was connected but **turned off** for this
  conversation; nothing was read from or written to Drive. Turn it on in
  Arena if Drive copies of papers are to be used.

## Attribution

Study target: Prof. Om Prakash, IIT Patna (publications cited in full in the
catalog). This library paraphrases methods for learning; it does not reproduce
copyrighted text. All mathematical claims remain attributed to their original
papers and theorem numbers.

---

*Phase 0 scaffold — no deep analysis and no new research claims are made in
this phase. See `00_MASTER_SYSTEM/RESEARCH_SKILL_MASTER_PLAN.md` for the
full plan and phase gates.*
