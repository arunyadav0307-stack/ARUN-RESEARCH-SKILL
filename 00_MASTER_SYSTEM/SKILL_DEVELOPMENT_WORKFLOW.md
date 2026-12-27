# SKILL DEVELOPMENT WORKFLOW

How a single paper becomes a reusable research skill — auditable, in small
steps. Companion to `RESEARCH_SKILL_MASTER_PLAN.md` (phases/gates) and
`RESEARCH_SKILL_TAXONOMY.md` (`RS-##` categories).

## Pipeline (per paper)

```
INTAKE → BIBLIOGRAPHIC VERIFICATION → PREREQUISITE MAP → A–R ANALYSIS
  → CLAIM LEDGER → ORIGINAL-vs-STANDARD SPLIT → SKILL CANDIDATE(S)
  → REUSE TEST (different paper/problem) → COMPUTATIONAL CHECK (if applicable)
  → AUDIT → PROMOTE / REVISE / RETIRE
```

### Step 1 — Intake
Lawful full text → `01_PAPER_LIBRARY/quarantine/`; identity check vs primary
source; SHA-256; catalog ID (`P-###`); move to `originals/`; level → `V2`.
*Exit evidence:* catalog entry complete; hash recorded.

### Step 2 — Bibliographic verification
Raise to `V1` minimum before any deep reading is cited: publisher/arXiv page,
DOI, exact title/authors, preprint↔journal relationship. Truncated metadata
is completed from the primary source or stays flagged.
*Exit evidence:* catalog row passes the Phase-1 checklist.

### Step 3 — Prerequisite map
Before/while reading, list what is needed: ring/module theory, skew
polynomials, finite fields, duality, weights, CSS quantum construction, DNA
constraints (as applicable). Create or update `MT-##` notes in
`04_MATHEMATICAL_TOOLS/`. Mark each prerequisite: *known / refresh / learn*.
*Exit evidence:* prerequisite table in the analysis file (§“Prerequisites”).

### Step 4 — A–R analysis
Use `02_PAPER_ANALYSIS/PAPER_ANALYSIS_TEMPLATE.md` exactly (sections A–R).
Paraphrase; attribute. Record theorem/lemma numbers for *every* main result.
*Exit evidence:* template complete; no section left as silent blank
(write “Not present in paper” where true).

### Step 5 — Claim ledger
One row per material claim: statement (own words) · location in paper ·
status (`PROVED`/`COMPUTATIONAL`/`CONJECTURE`/`STANDARD`/`UNVERIFIED`) ·
hypotheses · our verification (`OUR-CHECK` link or “not checked”).
*Exit evidence:* ledger covers the abstract's claims + all numbered theorems.

### Step 6 — Original-vs-standard split
Tag each technique: paper's contribution vs standard background. Skills may
only claim the *method-pattern*, with standard parts credited as standard.
*Exit evidence:* split table in the analysis; no standard lemma presented as
the paper's novelty (or as ours).

### Step 7 — Skill candidate extraction
Draft `RS-##` card(s) in `03_RESEARCH_SKILLS/` using the card template below.
Status: `candidate`. A candidate drawn from one paper is a *hypothesis*.
*Exit evidence:* card cites paper ID + theorem numbers; input/output and
failure modes written.

### Step 8 — Reuse test (the decisive step)
Apply the candidate skill to a *different* paper or a fresh problem:
- Same method pattern appears with same role/hypotheses → `supported`.
- We successfully execute it ourselves (e.g. derive a generator/cardinality
  for a new instance, correctly) → `validated`.
- It collapses (hidden hypotheses, equivalence to known family, contradicted
  by a computational counterexample) → revise or retire with dated note.
*Exit evidence:* reuse record linked from the card (paper ID or `CV-###` run).

### Step 9 — Computational check (where applicable)
Follow `05_COMPUTATIONAL_VERIFICATION/COMPUTATIONAL_VERIFICATION_PROTOCOL.md`.
A computation can support (`COMPUTATIONAL`/`OUR-CHECK`) or kill a candidate;
it never becomes `PROVED`.
*Exit evidence:* `CV-###` script + output + environment note.

### Step 10 — Audit & promotion
Second-pass checklist: template completeness · ledger coverage · hypotheses
not dropped · paraphrase (no copied prose/proofs) · IDs/hashes consistent ·
status labels honest. Then promote/revise/retire and log in the Master Plan
change log.
*Exit evidence:* audit initials/date line in the analysis file.

## Skill card template (copy into `03_RESEARCH_SKILLS/`)

```markdown
# RS-## — <Skill name>
- Category: RS-## (taxonomy) · Status: candidate|supported|validated · Version/date:
## Purpose (one paragraph, own words)
## When to use / When NOT to use
## Inputs required (objects, hypotheses — complete list)
## Procedure (numbered, own words; standard steps marked STANDARD)
## Output produced (theorem form / parameters / code family / table)
## Worked traceability
  - Source paper(s): P-### §/Thm … | Reuse test: P-### … or CV-### …
## Failure modes & counter-checks (hidden hypotheses, trivial equivalences, bounds)
## Prerequisites (MT-## links)
## Verification status of claims used (PROVED/COMPUTATIONAL/…) 
## Change log
```

## Cadence & batching rules

- **One paper at a time** through Steps 1–6. Batching papers is how hypotheses
  get silently dropped.
- Skill extraction (Step 7) only **after** ≥2 papers analyzed with overlapping
  patterns; otherwise the “skill” is just a summary.
- Re-audit the taxonomy after every 3 papers; record changes with dates.
- If a step cannot be completed (paywall, missing lemma, unclear notation),
  stop and log the blocker in the analysis file — do not fill gaps by guesswork.
