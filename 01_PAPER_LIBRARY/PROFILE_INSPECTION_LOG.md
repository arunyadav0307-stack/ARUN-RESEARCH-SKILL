# PROFILE INSPECTION LOG — Phase 0 access audit

**Date:** 2026-12-27 · **Purpose:** record exactly what could and could not be
inspected when building the Phase-0 catalog, so nothing in this repository
overstates its sourcing. Phase 1 must update this log, not erase it.

## Sources attempted

| # | Source | URL / identifier | Result in sandbox | How used |
|---|---|---|---|---|
| 1 | Google Scholar profile (user-supplied) | `https://scholar.google.com/citations?user=s2wolIIAAAAAJ&hl=en` | Sign-in redirect; profile content unreachable | URL recorded verbatim in README/catalog. **No citation counts taken.** |
| 2 | Google Scholar (search-indexed) | `https://scholar.google.com/citations?user=s2wolIIAAAAJ&hl=en` | Same service; snippets surface via web search | Snippets used as `[Scholar-snippet]`, level `V0` only |
| 3 | IIT Patna faculty profile (user-supplied) | `https://www1.iitp.ac.in/people-dept-menu/faculty/258:view-profile-55` | Fetch failed | URL recorded; no facts asserted from it |
| 4 | arXiv author/title pages | e.g. arXiv:1710.07785, 1710.07789, 1905.06686, 2212.13169, 2305.10404 | Accessible | Level `V1` for those entries |
| 5 | Publisher pages/snippets | Springer, AIMS, ACM-indexed pages | Accessible as snippets | Level `V1` where landing-page data seen |
| 6 | CV PDF snippet (imsaindia.org) | “BRIEF CURRICULUM VITAE — Om Prakash” | Snippet only | Profile facts marked `[V0]` in catalog |
| 7 | Vidwan profile snippet | vidwan.inflibnet.ac.in/profile/62493 | Snippet only | Corroboration of role only; counts NOT used (conflicting) |
| 8 | Local PDF (repo root) | `Quasi-twisted codes and their Galois duals over finite chain rings.pdf` | Present; metadata extracted from PDF XMP/Info | Level `V2`; SHA-256 recorded in catalog |

## Discrepancies & open items (Phase 1 must resolve)

1. **Scholar ID mismatch.** User-supplied: `s2wolIIAAAAAJ` (five `A`s).
   Search-indexed: `s2wolIIAAAAJ` (four `A`s). One of these transcriptions is
   wrong, or indexes a different profile. Resolve by opening both URLs in a
   normal browser; record which resolves to Prof. Om Prakash, IIT Patna.
2. **Publication counts conflict** across secondary snippets (e.g. CV lists
   91+5 journal items + 11 proceedings; Vidwan shows different totals/dates).
   Do not quote any total until the primary faculty/Scholar page is read.
3. **Truncated titles** (catalog P-006, P-017): ring notations were cut off in
   snippets. Complete only from publisher/arXiv pages.
4. **Preprint ↔ journal relationships** unverified for arXiv entries
   (P-002, P-020, P-023, P-024, P-026): Phase 1 to record journal DOI if/when
   published, or mark “preprint only, as of <date>”.
5. **Local PDF page count** unverified (sandbox lacked `pdfinfo`/`pdftotext`).

## Environment audit (Phase 0 sandbox)

- `python3` available (3.11.2). `sage`, `magma`, `matlab`: **not found** on PATH.
- `pdftotext`/`pdfinfo`: not available; PDF metadata read via raw XMP/Info parsing.
- Outbound network in sandbox is restricted to an allowlist (incl. github,
  arXiv via fetch tools, pypi/npm). Direct browser access to Scholar/IITP was
  not available — hence the snippet-based Phase-0 catalog.
- Google Drive connector: listed as connected but **off** for this
  conversation. Nothing was taken from Drive. If Drive holds paper copies,
  turn the connector on in Arena and re-audit in Phase 1.

## Rule arising from this log

Any catalog/analysis statement whose only source is a snippet stays `V0` and
is labeled as such forever until a primary source is actually opened. When in
doubt, downgrade the claim — never upgrade the evidence.
