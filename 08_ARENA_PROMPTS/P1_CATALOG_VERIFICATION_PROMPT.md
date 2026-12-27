# P1 — Catalog verification prompt (Phase 1)

Paste the block below into Arena with the repo open. Prerequisites: Phase 0
scaffold present. You (the researcher) must supply anything only a normal
browser/library can do (Scholar/IITP pages) — the prompt says where.

```text
Read first: 00_MASTER_SYSTEM/RESEARCH_SKILL_MASTER_PLAN.md (§4.1, §6 Phase 1),
01_PAPER_LIBRARY/PROFESSOR_PAPER_CATALOG.md, and
01_PAPER_LIBRARY/PROFILE_INSPECTION_LOG.md. Obey all quality-control rules there.

TASK (Phase 1 only — no deep paper analysis, no new research):
1. Resolve the Scholar-ID discrepancy (…AAAAAJ vs …AAAAJ) and the faculty-profile
   facts. If you cannot open those pages, list them as MANUAL steps for me with
   the exact URLs — do not guess.
2. For every catalog entry at V0, verify title/authors/venue/year/pages/DOI
   against a primary source (publisher or arXiv) and raise it to V1, or mark
   precisely why it remains V0. Complete the INCOMPLETE_METADATA rows
   (P-006, P-017) and the venue of P-026 from primary sources only.
3. Record preprint<->journal relationships (arXiv ID + journal DOI) where they exist.
4. Propose the frozen Phase-1 corpus (suggest ~12-20 papers, ordered:
   foundations -> skew/decomposition -> duality/hulls -> Gray maps ->
   quantum/DNA) with a one-line rationale per paper. Do not delete any entry;
   excluded items go to an appendix with reasons.
5. Update PROFESSOR_PAPER_CATALOG.md to v1.0-draft: dated change log, each row's
   evidence source named. Do NOT invent citation counts; if you take a Scholar
   snapshot, date it and name the exact profile URL used.
6. Update PROFILE_INSPECTION_LOG.md with what you actually accessed.

STOP at the Phase-1 gate: report (a) rows raised to V1, (b) rows still blocked
and why, (c) the proposed corpus, (d) manual browser steps left for me.
Do not analyze any paper's mathematics in this phase.
```
