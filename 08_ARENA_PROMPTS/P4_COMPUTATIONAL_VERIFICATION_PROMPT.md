# P4 — Computational verification prompt (Phase 4)

Prerequisites: a Phase-2 analysis with a fully-specified computable claim;
tools available: `<Python version / SageMath / Magma / MATLAB — state actual>`.

```text
Read first: 05_COMPUTATIONAL_VERIFICATION/COMPUTATIONAL_VERIFICATION_PROTOCOL.md
(follow it exactly, incl. §3 steps and §4 pitfalls) and the target analysis
<P-### file, §O + claim ledger>.

TASK — ONE verification question, one CV-### run:
Claim to check (computable form): <exact statement: ring with relations,
lengths, generator/unit/automorphism, metric, dual notion, expected result>.
Source location: <§/Thm/Table>. Expected: <values>.

1. If the claim cannot be made computable without guessing a missing
   hypothesis, STOP: write the ambiguity into outputs/CV-###_…_out.txt and
   report AMBIGUOUS. Do not tune parameters to force a match.
2. Write scripts/CV-###_<paper>_<purpose>.py: definitions first (assert the
   paper's hypotheses: gcd/length/order conditions), construct the code from
   the stated generator, then INDEPENDENTLY recompute size, minimum distance
   (within stated enumeration bounds), and dual/hull as applicable.
   Print inputs, environment (tool+version, date, seed), and results.
3. Run it; save raw output to outputs/CV-###_…_out.txt. Verdict:
   MATCH / MISMATCH / AMBIGUOUS at level C1 (note if a second-system C2
   cross-check is possible and needed).
4. Add the CV-### run-record (protocol §5 template) linking script+output,
   and state explicitly what this computation does NOT prove.
Update the analysis claim ledger: mark the claim OUR-CHECK (with CV-###)
only if MATCH; if MISMATCH, record our result neutrally ("under the stated
definitions, we obtain …") — never edit the paper's numbers.
```
