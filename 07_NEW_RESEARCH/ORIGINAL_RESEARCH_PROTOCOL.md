# ORIGINAL RESEARCH PROTOCOL

How a research *idea* earns the right to be called a problem — and eventually
a paper — inside ARUN RESEARCH SKILL. **Nothing in `07_NEW_RESEARCH/` is a
research claim until it passes §2–§4.** Companion files:
`00_MASTER_SYSTEM/RESEARCH_SKILL_MASTER_PLAN.md` (Phase 5 gate),
`02_PAPER_ANALYSIS/PAPER_ANALYSIS_TEMPLATE.md` §R.

## 1. Idea cards
Every idea lives in `07_NEW_RESEARCH/ideas/IDEA-###_<short-name>.md` with the
template in §5. One idea per card. Cards are hypotheses, clearly labeled
`STATUS: IDEA` until promoted. Never edit a card's history away — append
dated notes.

## 2. Literature-search requirement (before any “gap/novel” language)
Before an idea may use words like *new, first, unexplored, gap*:
1. **Search log** (dated, in the card): databases/sources searched
   (e.g. publisher sites, arXiv, MathSciNet/Zentralblatt if accessible,
   Google Scholar via a normal browser), exact search strings, date, and
   number of hits screened.
2. **Inclusion/exclusion record:** which near-miss papers were found and why
   each does/does not already contain the idea.
3. **Equivalence check:** could the proposed family be *equivalent* to a known
   family (e.g. a skew family that decomposes into plain constacyclic/QC
   components, a Gray image that is just a known QC code)? If the equivalence
   is the paper's own theorem in disguise, the idea is dead — record why.
4. **Baseline statement:** “As of <date>, searched <sources> with <strings>;
   closest prior work: <refs>; remaining distinction: <…>.” Anything stronger
   (“no one has studied…”) requires the log to actually support it.

> Sandbox note (Phase 0): Scholar/IITP pages were unreachable from the build
> sandbox. Searches for Phase-5 cards must be done/logged where they can
> actually be performed (researcher's browser, library access) — a sandbox
> snippet search is a scoping aid, never the novelty log itself.

## 3. Mathematical sanity checks (before writing any theorem statement)
- [ ] Objects definable without contradiction (ring relations consistent;
      automorphism genuine; length conditions satisfiable — exhibit one
      concrete parameter set).
- [ ] Non-triviality: the family is not a relabeling of a studied family
      (decomposition/equivalence test attempted, §2.3).
- [ ] Computable test case exists: one small instance fully constructible
      (generator, cardinality, distance, dual — Phase-4 protocol).
- [ ] Parameter payoff is plausible: distances/dimensions could beat or
      complement known constructions, or the structure theorem itself is the
      contribution (say which; don't claim both by default).
- [ ] Quantum/DNA payoff, if claimed, has its hypothesis ready (dual-
      containment criterion, DNA constraints) — not hand-waved.

## 4. Kill criteria (any one kills or re-scopes the card — record the outcome)
- Prior work found containing the construction/results (cite it; card →
  `STATUS: DUPLICATE`, keep as a learning note).
- Proposed family provably equivalent to a known family under the paper's own
  decomposition/Gray-image theorems.
- Key hypothesis unsatisfiable (no length/unit/automorphism choices meet the
  required `gcd`/order conditions) except trivial cases.
- Computational test contradicts the hoped-for parameters (e.g. distance
  collapses, hull dimension wrong) — a `CV-###` mismatch kills the *claim*,
  and the card must say so.
- Cardinality/dimension formula fails on the small test instance.

## 5. Idea-card template
```markdown
# IDEA-### — <name>
- STATUS: IDEA|SEARCHED|TESTED|PROMOTED-TO-PROJECT|KILLED · Created: <date> · Card version: …
## Idea (own words, precise objects & conditions)
## Motivation (which analyzed papers RS-##/P-### suggest it — traceability required)
## Literature-search log (date, sources, strings, hits, near-misses + why excluded)
## Equivalence / triviality check
## Concrete test instance (parameters; expected generator/cardinality/distance/dual)
## Computational plan (CV-### link when run; tool versions)
## Intended contribution type (structure theorem / parameters / duality criterion / DNA / computation) — pick honestly
## Kill criteria & current verdict
## Risks & open prerequisites (MT-##)
## Change log (dated)
```

## 6. Promotion path
`IDEA` (card) → `SEARCHED` (log passes audit) → `TESTED` (≥1 `CV-###` sanity
run, no kill triggered) → `PROMOTED-TO-PROJECT` (Phase-5 gate in Master Plan;
only then may drafting begin via `06_PAPER_WRITING/`) → paper draft with full
attribution. Skipping steps is not allowed; a brilliant-seeming idea with no
search log stays an `IDEA`.

## 7. Integrity rules specific to this folder
- Build only on paraphrased, attributed understanding (Phase-2 analyses).
  Never lift a paper's proof text into a "new" proof; standard techniques are
  credited as standard.
- Comparisons to best-known parameters require cited tables/bounds accessed
  and dated — see Computational Protocol §3.5.
- If in doubt whether something is already known, the honest status is
  `UNVERIFIED`, and the next action is a better search, not a paragraph.
