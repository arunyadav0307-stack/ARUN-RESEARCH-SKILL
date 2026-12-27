# RESEARCH SKILL MASTER PLAN — ARUN RESEARCH SKILL

**Project:** ARUN RESEARCH SKILL — a reusable research-skill library built by
systematically studying the algebraic coding theory papers of
Professor Om Prakash, IIT Patna (Department of Mathematics).

**Researcher:** Arun Kumar Yadav, PhD (Mathematics).
**Phase-0 build date:** 2026-12-27. **Branch:** `arena/7171eb71-arun-research-skill`.

---

## 1. Objective

Learn and formalize — as reusable skills, not as copied text:

1. How mathematical research problems are identified in coding theory.
2. How algebraic structures are developed for coding theory (finite rings,
   modules, skew polynomial rings, automorphisms).
3. How new code families are defined and studied (cyclic, constacyclic, skew,
   quasi-twisted, additive, mixed-alphabet, …).
4. How generator structures (polynomial, idempotent, minimal generating sets,
   matrices) and mathematical properties are established.
5. How theorems are proved and dimensions/cardinalities and distances derived.
6. How duality (Euclidean, Hermitian, Galois), hulls and LCD codes are used.
7. How quantum codes are constructed from classical codes.
8. How DNA codes are developed from algebraic codes.
9. How computational examples are verified (Python, SageMath, Magma, MATLAB).
10. How research papers are organized, written and presented.

## 2. Governing principles

- **Methods, not text.** Paraphrase everything; attribute every claim to its
  paper and theorem/section number. Never copy published prose or proofs.
- **Auditable phases.** Small steps, explicit gates. A later phase may not
  start until its gate checklist passes ( §6 ).
- **Evidence labels everywhere.** Every entry carries a verification level
  (§4.1) and every mathematical claim a status (§4.2).
- **Reuse test.** A "skill" counts only when it demonstrably works on a
  *different* paper/problem than the one it was extracted from.
- **Originals are sacred.** PDFs are preserved byte-for-byte with SHA-256
  provenance; analysis never edits them.
- **No novelty without a search log.** A "gap" is a hypothesis until a dated,
  reproducible literature search supports it.

## 3. Scope boundaries

**In scope (coding theory):** cyclic / constacyclic / skew cyclic and skew
constacyclic codes; quasi-twisted codes; additive and mixed-alphabet codes;
finite chain and non-chain rings; skew polynomial rings; Euclidean/Hermitian/
Galois duality; hulls and LCD codes; Gray maps and images (QC/QT codes);
quantum code constructions (CSS-type and others, incl. EAQECC applications
where present); DNA codes (reversibility / reverse-complement constraints);
computational parameter verification.

**Out of scope for this library:** reproducing any paper's full text; claiming
authorship of Prof. Prakash's results; publishing new theorems before the
Phase-5 protocol and independent verification are satisfied.

## 4. Identification & evidence schemes

### 4.1 Bibliographic verification levels (catalog)

| Level | Meaning |
|---|---|
| `V0` | Seen only in a search-result snippet; not yet checked against a primary source |
| `V1` | Checked against a primary landing page (publisher / arXiv / DOI) |
| `V2` | Full text lawfully held locally (record SHA-256 + file path) |
| `V3` | Full text read and analyzed (A–R file exists) |

Phase 0 target: seed paper `V2`; everything else `V0`/`V1`, flagged honestly.
**Phase 1 gate:** every retained entry ≥ `V1`; every analyzed entry `V2`→`V3`.

### 4.2 Claim status (paper analyses & skills)

| Status | Meaning |
|---|---|
| `PROVED` | Proved in the cited paper (theorem/lemma number recorded) |
| `COMPUTATIONAL` | Supported by computation in the paper (parameters/code/table recorded) |
| `CONJECTURE` | Stated as open/conjectural by the authors |
| `STANDARD` | Standard textbook technique, not original to the paper |
| `UNVERIFIED` | Asserted somewhere but not checked by us — never upgraded silently |
| `OUR-CHECK` | Independently reproduced by a script in `05_COMPUTATIONAL_VERIFICATION/` |

### 4.3 ID schemes

| Prefix | Object | Home |
|---|---|---|
| `P-###` / `P-LOCAL-001` | Papers in the catalog | `01_PAPER_LIBRARY/` |
| `RS-##` | Research skills (candidate → validated) | `03_RESEARCH_SKILLS/` |
| `MT-##` | Mathematical tools / prerequisites | `04_MATHEMATICAL_TOOLS/` |
| `CV-###` | Computational verification runs | `05_COMPUTATIONAL_VERIFICATION/` |
| `IDEA-###` | Original-research idea cards | `07_NEW_RESEARCH/ideas/` |

An ID, once assigned, is never reused or renumbered. Corrections are appended
as dated notes, not silent edits.

## 5. Quality-control rules (binding on all phases)

1. Never invent a theorem, reference, DOI, volume/page, or result.
2. Never treat an unverified claim (snippet, secondary citation) as verified.
3. Separate original contributions from standard techniques in every analysis.
4. Distinguish proved results, computational evidence, and conjectures.
5. Record prerequisites needed to understand each paper.
6. Do not copy published text/proofs without attribution; paraphrase.
7. Maintain traceability: every skill/claim → paper ID + section/theorem no.
8. No novelty/gap claim without a dated literature-search log (§7 of
   `07_NEW_RESEARCH/ORIGINAL_RESEARCH_PROTOCOL.md`).
9. Computational examples never substitute for proofs; label them
   `COMPUTATIONAL` until independently reproduced (`OUR-CHECK`).
10. If a source is truncated, paywalled, or ambiguous, record exactly that —
    do not guess the missing metadata.

## 6. Phases and gates

### Phase 0 — Build the system *(this phase; gate = this scaffold)*
Deliverables: folder structure; README; Master Plan (this file); starter
Catalog; Taxonomy; A–R Template; Skill-Development Workflow; Computational
Verification Protocol; Original Research Protocol; Arena prompts; local seed
paper preserved & cataloged with hash.

### Phase 1 — Verify & complete the catalog
- Resolve Scholar-ID discrepancy; re-inspect faculty profile outside the
  sandbox limits; complete `INCOMPLETE_METADATA` titles (ring notations).
- Raise all retained entries to ≥ `V1` (primary source: DOI/publisher/arXiv).
- Decide the target corpus (e.g. ~12–20 deeply-studyable papers) and order:
  foundations → skew/decomposition → duality/hulls → Gray maps → quantum/DNA.
- Lawfully obtain full texts into `01_PAPER_LIBRARY/originals/` with hashes,
  or record lawful access links. **Gate:** catalog frozen v1.0; corpus list
  signed off; no `V0`-only entry scheduled for deep analysis.

### Phase 2 — Single-paper analyses (A–R framework)
One paper at a time, starting with `P-LOCAL-001`. Each analysis:
metadata → A–R sections → claim ledger → prerequisites → notation table →
original-vs-standard separation → open questions. **Gate per paper:**
template complete; every theorem in the paper accounted for in the ledger;
second-pass audit by re-reading the template checklist.

### Phase 3 — Skill extraction & validation
Convert repeated methods across papers into `RS-##` skill cards. Promotion
rule: `candidate` (seen once) → `supported` (seen in ≥2 papers) → `validated`
(successfully applied by us to a new problem/paper, with a worked record).
**Gate:** each validated skill has input/output, prerequisites, failure modes,
and ≥2 traceable paper sources.

### Phase 4 — Computational verification
Reproduce key examples/parameters under the Computational Verification
Protocol (versioned scripts, fixed seeds, saved outputs). Cross-check with a
second system (Python ↔ SageMath/Magma) where available. **Gate:** every
`OUR-CHECK` claim linked to a `CV-###` run with script + output + environment.

### Phase 5 — Original research proposals
Idea cards (`IDEA-###`) only via the Original Research Protocol: documented
search log, equivalence/triviality checks, computable test cases, kill
criteria. **Gate:** a proposal proceeds only if the search log survives audit
and a Phase-4-style computational sanity check does not kill it.

### Phase 6 — Paper writing
Draft only after Phases 2–5 artifacts exist; use `06_PAPER_WRITING/`
checklists (by then validated against analyzed papers). Standard scholarly
integrity: full attribution, no copied text.

## 7. Risk register (Phase-0 view)

| Risk | Mitigation |
|---|---|
| Scholar/faculty pages unreachable from sandbox | Phase-1 manual/browser verification; log both URLs verbatim |
| Truncated titles from snippets become "facts" | `INCOMPLETE_METADATA` flags; `V0` ≠ citable |
| Copying drift (paraphrase → near-copy) | Template rules; short-formula-only quotation with citation |
| Skill = one paper's trick, not reusable | Promotion rule requires second-paper reuse |
| "Novel" gap already in literature | Mandatory dated search log + kill criteria |
| Example mistaken for proof | Claim-status labels; `COMPUTATIONAL` ≠ `PROVED` |
| PDF corruption/overwrite | SHA-256 at intake; originals read-only by convention |

## 8. Versioning

- Catalog versions: `CATALOG v0.1` (this Phase-0 starter) → `v1.0` at Phase-1 gate.
- This plan: amend only via dated entries in §9.

## 9. Change log

- **2026-12-27 — v1.0 (Phase 0).** Initial plan created with the scaffold.
  Catalog starter, taxonomy, template, workflow, and both protocols created
  in the same commit set. No deep analysis performed in Phase 0.
