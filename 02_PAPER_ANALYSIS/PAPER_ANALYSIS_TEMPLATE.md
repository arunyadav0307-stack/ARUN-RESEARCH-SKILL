# PAPER ANALYSIS TEMPLATE (A–R framework)

**How to use:** copy this file per paper →
`02_PAPER_ANALYSIS/P-###_<ShortTitle>_ANALYSIS.md`. Fill *every* section; where
a section does not apply, write “Not present in this paper” (that itself is a
finding). **Paraphrase everything.** Short formulas may be restated only with
a precise citation (section/theorem number). Never paste the paper's prose or
proofs. Every claim gets a status: `PROVED` · `COMPUTATIONAL` · `CONJECTURE` ·
`STANDARD` · `UNVERIFIED` · `OUR-CHECK`.

---

## 0. Bibliographic record
| Field | Value |
|---|---|
| Catalog ID | P-### |
| Title (exact, from primary source) | |
| Authors | |
| Venue / year / volume / pages | |
| DOI / arXiv ID | |
| Preprint ↔ journal relationship | |
| Local file + SHA-256 (if held) | |
| Verification level | V0 / V1 / V2 / V3 |
| Analysis status | NOT_STARTED / IN_PROGRESS / COMPLETE / AUDITED |
| Analyst + date(s) | |

## Prerequisites required to understand this paper
| # | Prerequisite (topic, MT-## if any) | Needed for (§/Thm) | My status: known / refresh / learn |
|---|---|---|---|

## Notation used in this paper (as defined there)
| Symbol | Meaning (paraphrased) | Defined in |
|---|---|---|

## Claim ledger (complete before writing A–R prose)
| # | Claim (own words) | Location (§, Thm/Lem/Cor no.) | Status | Hypotheses (complete) | Our check (CV-### or none) |
|---|---|---|---|---|---|

## Original vs standard separation
| Element | Original to this paper / STANDARD background | Evidence (location) |
|---|---|---|

---

## A. Research problem
What exactly is being studied/proved? State the problem in our own words, including the precise objects and conditions. *(Status: …)*

## B. Literature gap (as claimed by the authors)
Paraphrase the gap the introduction/wrelated-work identifies. Record which prior works they cite for it. **Do not assert the gap is real/novel** — that requires our own dated search log (Phase 5 protocol). *(§/page ref: …)*

## C. Main motivation
Why this ring/family/duality/application? Separate stated motivation from the techniques actually used.

## D. Algebraic structures
Rings, modules, ideals, skew polynomial rings, automorphisms, quotient structures — with defining relations and hypotheses (characteristic, nilpotency, unit/`gcd` conditions). Note anything assumed without proof (cite where established).

## E. Definitions and notation
Core definitions in our words: code family, shift operators, inner products, weights, Gray map, hull, DNA constraints — whichever appear. Flag any definition that differs from standard usage.

## F. Research methodology
The step-pattern: e.g. decompose ring → characterize components → assemble generators → count → distance → dual/hull → Gray image → quantum/DNA application → examples. Record the actual sequence for *this* paper; mark which steps are the paper's own vs standard.

## G. Main lemmas and theorems
Numbered list mirroring the claim ledger: each result paraphrased with its exact location and hypotheses. *(This section must cover every numbered theorem/lemma in the paper — audit against the table of contents.)*

## H. Proof techniques
For each main result: the proof *strategy* in our words (decomposition, generator-divisor argument, counting, matrix criterion, …). Identify the reusable moves → feed `RS-##` candidates. **Do not reproduce proofs.**

## I. Generator structure
Generator polynomials / idempotents / minimal generating sets / matrices: exact form, divisibility conditions, minimality claims, and where proved.

## J. Cardinality and dimension
`|C|`, dimension/type formulas, counting corollaries; conditions on length/characteristic/unit order. State whether `C` is ring-linear or only additive/module-linear.

## K. Minimum distance
Hamming/Lee/other notions; exact distance vs bounds; BCH-type or other bound arguments if used; distance of Gray images.

## L. Dual codes and hulls
Euclidean/Hermitian/Galois duals: generator descriptions, hull-dimension formulas, self-orthogonal/self-dual/LCD criteria. Which inner product, exactly?

## M. Gray maps and classical codes
Gray map definition(s), linearity/distance-preservation statements, image family (QC/QT/generalized, indices/block lengths), parameter transfer.

## N. Quantum or DNA applications
Quantum: construction used (CSS-type/EAQ/other), dual-containment hypothesis, parameter translation `[[n,k,d]]`-form, “new/better” claims + comparison basis. DNA: reversibility / reverse-complement criteria and examples. Label every parameter claim `COMPUTATIONAL` unless proved.

## O. Computational examples
Examples/tables actually present: parameters, ring/length/generator choices, search method if stated, software if stated. What exactly do they evidence — and what do they *not* prove?

## P. Comparison with existing literature
The paper's own comparisons (families generalized, parameters vs best-known/bounds). Record the comparison source cited there; flag any comparison we have not independently verified as `UNVERIFIED`.

## Q. Limitations
Scope limits stated or implied by hypotheses (length conditions, `gcd` conditions, small parameters, missing distance results, decomposition-only cases, …). Include gaps *we* noticed, labeled as our observations.

## R. Possible new research directions (hypotheses only)
Directions suggested by the paper + our observations. Each item: idea · why it might be new · what literature search would be required · what computation would test it · kill criteria. **None of these is a novelty claim yet** (see Original Research Protocol).

---

## Cross-links
- Skill candidates fed: RS-## … · Mathematical tools needed: MT-## …
- Computational checks planned/done: CV-### …
- Open questions for the author/literature: …

## Audit sign-off
- [ ] Every numbered theorem/lemma accounted for in §G + claim ledger
- [ ] Hypotheses complete (no dropped `gcd`/length/unit conditions)
- [ ] Original-vs-standard split done; no copied prose/proofs
- [ ] Statuses honest (`COMPUTATIONAL` ≠ `PROVED`; `UNVERIFIED` where unsure)
- [ ] Catalog entry updated (level → V3 only now); IDs/hashes consistent
- Auditor/date: …
