# v21 scoping decision — entry-frozen face conductance: recovery-scoped (as shipped) vs PRIMARY pricing

Date: 2026-12-02 (cycle 19). Decision owner: accountable leader. Status: DECIDED (deferred campaign).

## Question

issue-135 v7 shipped the WATSUB entry-frozen conductance parity as a
recovery-scoped switch: matrix-face interval conductance is priced at the
substep-entry state ONLY on substeps that already reached the unpriced-
recovery exit (acceptance plateau, scaled norm > 4). Should the entry-frozen
(price-at-entry, legacy HCND-style) pricing become the PRIMARY face
conductance pricing for every substep?

## Evidence (receipted)

- v7 parity is surgical: engaged exactly 2× in the whole 2003 scene-6 lane
  (the two stalled hour-46847 substeps); every accepted hour is byte-identical
  (zero OutputReplayRecordMismatch, journals 46704..46846) —
  audit/runs/ottawa/cycle18-d37v7decide-20261201/FRONTIER_RECEIPT_135.txt.
- Primary entry-frozen pricing would change the linearization of EVERY hour
  of every run: all banked years (1998..2004 rep1 + rep2 replay state) are
  produced with trial-priced conductance on non-plateau substeps. The legacy
  producer IS entry-frozen (HCND hour1.f:2245-2294), so PRIMARY pricing is
  the stronger parity position — but it is a from-scratch parity campaign:
  every hour must be regenerated and re-adjudicated against the legacy oracle
  (full-year outputs, conservation, families), i.e. multi-day lanes for each
  of 5 scenario repeats, before any banked evidence could be superseded.
- No open scientific failure currently requires primary pricing: both frozen-
  front plateaus found so far (issue-135 water, the heat issue-134 class) are
  crossed with shipped mechanisms and unchanged gates.

## Decision

KEEP recovery-scoped parity as the production behavior for F1–F7 qualification.
The PRIMARY-pricing v21 campaign is a DECIDED-BUT-DEFERRED scientific campaign:
it is the right way to retire the documented port deviation
(PR-KIRCHHOFF-DESIGN, trial-head interval Kirchhoff), and it must be executed
as a full from-scratch parity regeneration (fresh checkpoint chain, full
oracle re-adjudication per repeat), never as an in-place relinearization of
banked runs. Re-open trigger: any future plateau whose recovery ladder fails
even with the entry-frozen switch (i.e. parity no longer surgical), or
post-F7 scheduling capacity.

Consequence: issue-135's residual deviation note stays in
audit/issues/issue-135-soil-water-solver-stagnation-frozen-front-2003-doy126.md
as the campaign charter; nothing else changes.
