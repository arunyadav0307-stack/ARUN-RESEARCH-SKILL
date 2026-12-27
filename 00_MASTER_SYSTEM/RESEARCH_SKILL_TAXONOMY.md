# RESEARCH SKILL TAXONOMY — ARUN RESEARCH SKILL

**Status: Phase-0 candidate taxonomy.** The `RS-##` categories below are a
*hypothesis* about the reusable methods visible in the *topics* of Prof. Om
Prakash's coding-theory corpus (catalog v0.1). They are **not yet extracted
skills**: no `RS` entry may be called “validated” until Phase 2 (paper
analyses) and Phase 3 (cross-paper reuse test) are done. See
`SKILL_DEVELOPMENT_WORKFLOW.md` for the promotion rules.

Each category lists: purpose · typical inputs · expected output artefacts ·
evidence required before promotion.

---

## RS-01 · Research-problem identification & literature-gap mapping
- **Purpose:** turn a literature landscape into a precise, checkable research problem.
- **Inputs:** prior code families, known parameter limits, the stated gap in a paper's introduction (paraphrased).
- **Output:** problem statement; gap claim with dated search log; scope exclusions.
- **Promotion evidence:** gap statement traced to a specific paper's introduction/related-work (section recorded); search log archived. *Never* a novelty claim from memory.

## RS-02 · Finite-ring / module construction & decomposition
- **Purpose:** choose or build the alphabet ring (chain, non-chain, mixed) and decompose codes/modules via its idempotents or ideals into field components.
- **Typical objects:** `F_q[u]/(u²)`, `F_q[u,v]/⟨u²−1, v²−1, uv−vu⟩`-type rings, non-chain rings `R_{e,q}`, `R_{ℓ,m}`, `ℤ_pR`, `F_qR` mixed alphabets. *(Object names as indexed in the catalog; exact definitions must be taken from each paper in Phase 2.)*
- **Output:** decomposition theorem; component-code correspondence; cardinality of the ring.
- **Promotion evidence:** decomposition used identically in ≥2 papers, with hypotheses (characteristic, nilpotency/idempotence relations, unit conditions) recorded.

## RS-03 · Skew polynomial ring & automorphism setup
- **Purpose:** set up `R[x; θ]` (or `F_q[x; θ]`) with an explicit automorphism `θ` (e.g. Frobenius-type), its order, and the skew shift operation defining skew codes.
- **Output:** skew polynomial conventions (multiplication rule, right-divisor notions), `θ`-order conditions on length, equivalence lemmas (skew cyclic vs cyclic/QC/QT forms) where proved.
- **Promotion evidence:** conventions table per paper; conditions on `|⟨θ⟩|` vs length explicitly traced.

## RS-04 · Code-family definition & structural characterization
- **Purpose:** define a family (cyclic, `λ`-constacyclic, skew constacyclic, quasi-twisted, additive over mixed alphabet, …) as submodules/ideals in a quotient ring, then characterize membership.
- **Output:** definition; ideal/module description; necessary-and-sufficient structural criterion.
- **Promotion evidence:** definition + characterization theorem numbers recorded per paper; hypotheses (e.g. `gcd(n,q)=1`, `n ≡ 1 mod ord(λ)`) listed, not assumed.

## RS-05 · Generator structure determination
- **Purpose:** find generator polynomials (divisor chains over chain rings), idempotent generators, minimal generating sets, or generator matrices (including additive/mixed cases).
- **Output:** generator theorem; minimal-generating-set result; worked generator example.
- **Promotion evidence:** generator form + divisibility chain + minimality argument type (proof technique paraphrased, not copied).

## RS-06 · Cardinality & dimension (type) enumeration
- **Purpose:** count codes / compute `|C|`, dimension or type `(k₁,k₂,…)` from the generator/divisor data over the ring (including cases where `C` is only an additive/`ℤ_p`-module).
- **Output:** cardinality formula; type formula; counting corollaries (e.g. number of codes with given hull dimension, where applicable).
- **Promotion evidence:** formula conditions (length vs characteristic/unit order) recorded verbatim-in-substance with citation.

## RS-07 · Minimum distance & weight analysis
- **Purpose:** bound or determine Hamming/Lee minimum distance of the family and of Gray images; use weight enumerators / MacWilliams identities where developed.
- **Output:** distance bound/theorem; weight-enumerator results; comparison conditions.
- **Promotion evidence:** weight notion per alphabet stated (Hamming vs Lee vs homogeneous/symmetrized); bound type (exact vs lower bound) not blurred.

## RS-08 · Duality: Euclidean, Hermitian, Galois — hulls & LCD codes
- **Purpose:** determine duals of structured codes; compute hull `C ∩ C^{⊥_σ}` dimensions (Euclidean/Hermitian/`l`-Galois); characterize self-orthogonal/self-dual/LCD cases.
- **Output:** dual generator theorem; hull-dimension formula; LCD necessary-and-sufficient criteria; matrix constructions (e.g. via `A·σ(A)^t = I`-type conditions) where proved.
- **Promotion evidence:** inner product defined explicitly per paper (`_E`, `_H`, `_{l}`); hull formula hypotheses recorded; LCD ⇔ hull = {0} usage traced.

## RS-09 · Gray maps & image characterization
- **Purpose:** define distance-preserving Gray maps from ring codes to field codes; characterize images (QC/QT/generalized QC, skew variants) and transfer parameters.
- **Output:** Gray-map definition; linearity/distance-preservation theorem; image-family theorem; parameter-transfer rules.
- **Promotion evidence:** map components and the exact image family (index, block lengths) recorded per paper; “image is QC” claims never generalized beyond proved cases.

## RS-10 · Quantum code construction from classical codes
- **Purpose:** from dual-containing (or self-orthogonal, incl. Galois) classical codes, build quantum codes (CSS-type `[[n,k,d]]`; EAQECC `[[n,k,d;c]]` where applicable) and translate parameters correctly.
- **Output:** construction theorem with parameter translation; table of obtained parameters vs. best-known/bounds.
- **Promotion evidence:** dual-containment hypothesis per construction recorded; parameter translation re-derived in our own words; “better than best-known” claims flagged `COMPUTATIONAL`/table-based, with the comparison source cited — never repeated uncritically.

## RS-11 · DNA codes from algebraic codes
- **Purpose:** impose reversibility and reverse-complement constraints on algebraic codes (e.g. over `F_q+uF_q` with `u²=0`) to obtain DNA code families.
- **Output:** reversibility criteria in terms of generators (e.g. self-reciprocal-type conditions where proved); DNA-code examples.
- **Promotion evidence:** constraint definitions (reverse, complement, reverse-complement, GC-content if used) traced per paper; existence examples labeled `COMPUTATIONAL`.

## RS-12 · Computational search, examples & optimality comparison
- **Purpose:** search parameter spaces (ring, length, generator divisor, unit/automorphism) for codes meeting targets; verify examples; compare with tables/bounds (e.g. best-known tables, Singleton-type bounds) under strict sourcing.
- **Output:** reproducible scripts + outputs (Phase-4 protocol); example tables with provenance.
- **Promotion evidence:** every “new/optimal” parameter tied to a `CV-###` run or to the paper's own computation, labeled `COMPUTATIONAL` or `OUR-CHECK` accordingly.

## RS-13 · Paper architecture & theorem-proof presentation
- **Purpose:** learn how a coding-theory paper is organized: introduction & gap → preliminaries (ring, notation, known lemmas) → construction → structure theorems → parameters → duality/Gray/quantum/DNA applications → examples/tables → conclusions & future scope.
- **Status caveat:** this ordering is the *generic* hypothesis at Phase 0. Phase 2 must record each analyzed paper's actual section map; only recurrent moves become skills.
- **Promotion evidence:** section maps of ≥3 analyzed papers showing the same move in the same role.

## RS-14 · Verification, audit & reproducibility
- **Purpose:** independent checking discipline: claim ledgers, hypothesis lists, second-system recomputation, hash/version provenance, “downgrade, don't guess” sourcing.
- **Output:** checklists (this library's protocols); audit notes per paper.
- **Promotion evidence:** applied in every Phase-2/4 artefact; checklist version recorded.

---

## Taxonomy maintenance rules

1. New `RS-##` IDs are appended; never renumber or silently redefine.
2. A category with no traced paper evidence after Phase 2 is **retired with a
   dated note**, not quietly deleted.
3. Splitting/merging categories requires a dated change-log entry here and in
   the Master Plan.
4. Every skill card in `03_RESEARCH_SKILLS/` must cite the `RS-##` category,
   the paper IDs + theorem numbers it came from, and its promotion status
   (`candidate` → `supported` → `validated`).
