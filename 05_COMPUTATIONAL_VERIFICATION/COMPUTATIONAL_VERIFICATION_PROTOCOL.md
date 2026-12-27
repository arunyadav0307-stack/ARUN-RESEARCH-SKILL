# COMPUTATIONAL VERIFICATION PROTOCOL

For reproducing/checking computational claims from analyzed papers
(parameter tables, code examples, distance/cardinality checks) — and for
testing new-research ideas before they are believed. Companion:
`00_MASTER_SYSTEM/SKILL_DEVELOPMENT_WORKFLOW.md` Step 9.

## 0. Tooling reality (Phase-0 audit)
- Sandbox: **Python 3.11 available; SageMath/Magma/MATLAB not on PATH.**
- This protocol is tool-agnostic: Python (default, versioned), SageMath /
  Magma / MATLAB **where available** on the researcher's own machine.
- Record tool + exact version + libraries in every run. A result without an
  environment record is an anecdote, not evidence.

## 1. Verification levels
| Level | Meaning |
|---|---|
| `C0` | Claim restated in computable form (inputs fully specified) — not yet run |
| `C1` | Single run reproduces the claimed parameter/example |
| `C2` | Independent re-implementation (different code path or second system, e.g. Python ↔ SageMath) agrees |
| `C3` | C2 + exhaustive/bounded-search argument documented (search space + bounds explicit) |

Claims in analyses: `C1` ⇒ `OUR-CHECK` (weak) · `C2/C3` ⇒ `OUR-CHECK` (strong,
state level). **No level upgrades a computation into a proof.**

## 2. Folder & naming conventions
```
05_COMPUTATIONAL_VERIFICATION/
├── COMPUTATIONAL_VERIFICATION_PROTOCOL.md   ← this file
├── README.md
├── scripts/     CV-###_<paperID>_<purpose>.py   (never edit originals; scripts are ours)
└── outputs/     CV-###_<paperID>_<purpose>_out.txt (+ run log)
```
- One `CV-###` ID per distinct verification question; IDs never reused.
- Scripts must be self-contained: parameters at top, fixed seeds, no reliance
  on mutable external state; print inputs *and* outputs.
- Outputs: raw stdout + environment header (date, tool/version, OS/machine
  note). Keep failing runs too — log them in the output file, don't delete.

## 3. Protocol per run
1. **State the claim computably.** Exact ring definition (relations!),
   length(s), generator/unit/automorphism choices, weight metric, dual notion.
   If the paper's claim cannot be made computable without guessing a missing
   hypothesis, STOP: record the ambiguity in the paper's analysis (§Q) and
   mark the claim `UNVERIFIED` — do not guess parameters to force agreement.
2. **Implement from definitions**, ideally independently of the paper's own
   claimed generator form where feasible (e.g. enumerate the claimed code,
   then independently compute its size/distance/dual from the enumeration).
3. **Cross-check internal consistency:** `|C|` vs dimension/type formula;
   distance recomputed by enumeration for small lengths; dual/hull computed
   directly and compared with the paper's criterion; Gray-image parameters
   recomputed from the image code, not assumed.
4. **Bounds discipline:** exhaustive enumeration only within stated bounds
   (alphabet size^length grows brutally) — state the bound and what lies
   outside it. For larger searches, record search strategy and coverage.
5. **Comparison discipline:** “new/optimal/better-than-best-known” checks
   require a cited comparison source (table/bound with reference + date
   accessed). If the comparison table itself is unverified, the comparison
   claim stays `UNVERIFIED` even if our code's parameters check out.
6. **Report honestly:** match / mismatch / ambiguous — with the script +
   output linked (`CV-###`). A mismatch is a finding: record it in the
   analysis claim ledger and, if it suggests a paper error, phrase it as
   “our computation under stated definitions gives …” — never accuse, never
   silently “fix” the paper's parameters.

## 4. Common pitfalls (coding-theory specific)
- **Ring relations guessed wrong:** `u²=0` vs `u²=u` vs `u²=1` produce
  entirely different rings. Copy relations from the paper's definitions (§D/E
  of the analysis), not from memory.
- **Length conditions dropped:** `gcd(n,q)=1`, `n ≡ 1 (mod ord(θ/λ))`-type
  hypotheses change generator theory. Encode them as asserts.
- **Weight mismatch:** Hamming vs Lee vs symmetrized/homogeneous weights over
  `ℤ_p`/mixed alphabets are different metrics — state which, compute that one.
- **Dual notion mismatch:** Euclidean/Hermitian/`l`-Galois duals differ;
  verify the inner product implementation against the paper's definition.
- **Additive ≠ linear:** over mixed alphabets the code may be only
  `ℤ_p`-linear; cardinality arguments must use module rank/type, not field
  dimension.
- **Quantum parameter translation errors:** `[[n,k,d]]` (CSS) vs
  `[[n,k,d;c]]` (EAQ) bookkeeping — derivation shown in script comments.

## 5. Run-record template
```markdown
## CV-### — <paper P-###, claim>
- Claim (computable form): …
- Source: P-### §/Thm/Table … (status in paper: COMPUTATIONAL/PROVED/…)
- Environment: tool+version, libraries, date, seed(s)
- Inputs: ring relations, lengths, generators, metric, dual notion
- Script: scripts/CV-###_….py · Output: outputs/CV-###_…_out.txt
- Result: MATCH|MISMATCH|AMBIGUOUS (level C1/C2/C3) — one-line evidence
- Interpretation limits: (what this does NOT prove)
```

## 6. Phase-0 starter status
No `CV-###` runs exist yet (Phase 0 = protocol only). First candidate:
`P-LOCAL-001` examples — only after its Phase-2 analysis §O inventory.
Do **not** start by re-deriving a paper's headline table; start by verifying
one small, fully-specified example end-to-end (definitions → code → size →
distance → dual), then scale.
