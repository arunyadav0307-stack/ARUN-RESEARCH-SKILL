# P2 — Single-paper analysis prompt (Phase 2)

One paper per run. Prerequisites: paper at `V2` (full text in
`01_PAPER_LIBRARY/originals/` — or the locally held P-LOCAL-001), template read.

```text
Read first: 02_PAPER_ANALYSIS/PAPER_ANALYSIS_TEMPLATE.md (follow it exactly),
00_MASTER_SYSTEM/SKILL_DEVELOPMENT_WORKFLOW.md Steps 3-6, and the Master
Plan quality-control rules (§5). Paper to analyze: <P-###, exact title,
local file path>.

TASK:
1. Verify the bibliographic record (§0) against the publisher/arXiv page;
   compute/confirm SHA-256 of the local file. If anything mismatches the
   catalog, report it — do not silently overwrite catalog facts.
2. Create 02_PAPER_ANALYSIS/P-###_<slug>_ANALYSIS.md from the template.
   Complete prerequisites, notation, claim ledger, original-vs-standard
   split, then sections A-R in order.
3. PARAPHRASE throughout. Attribute every claim to section/theorem number.
   Reproduce no prose and no proofs; restate formulas only with citation.
4. In §G, account for EVERY numbered theorem/lemma/corollary. In the ledger,
   give each claim its status (PROVED/COMPUTATIONAL/CONJECTURE/STANDARD/
   UNVERIFIED) and its COMPLETE hypotheses — flag any hypothesis you could
   not pin down as UNVERIFIED with the exact ambiguity.
5. §O: inventory computational examples/tables precisely (what they evidence
   and what they do not). §Q: list limitations incl. your own observations,
   labeled as such. §R: directions as HYPOTHESES with required search/test.
Do NOT draft skill cards, do NOT run computations, and do NOT make novelty
claims in this task — end with: ledger coverage count, ambiguities found,
and candidate RS-## patterns noticed (names only).
```
