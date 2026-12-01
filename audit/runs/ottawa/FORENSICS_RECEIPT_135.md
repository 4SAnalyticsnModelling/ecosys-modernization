# Forensics receipt — issue 135 (cycle 18)

All lanes below are committed (c022ed9) with gzipped stderr/stdout; engines are
budget-guarded probe builds of the deck at checkpoint 46704 (live deck journals
untouched; probe forks ran under .tmp/cycle181/cfdeck with isolated TMPDIR).

| lane | question | decisive receipt |
|---|---|---|
| cycle18-p135a..e | fatal substep inventory, per-row residual tables, bottom-boundary target defect | row-9 deficit constant -8.729413868424629e-7 from non-face boundary stage; row9 converges mid-ladder |
| cycle18-p135f..k | full-step norms in non-fatal substeps (3.63e-7), budget crawl 9.6e3->1.003@iter65 on OTHER substeps | fatal plateau state frozen to all digits for 85 iterations |
| cycle18-p135m..o | exit-slot counter state | stagn=0 insuf=0 osc=0 at the fatal exit: the unpriced-recovery exit needs no counters |
| cycle18-p135p/q | row identity at fatal | limiting row = ROW 1 surface, state 7.628277752215842e-3, res -3.2390154993885978e-9 = 42.4x tol ~7.64e-11 |
| cycle18-p135r | map-image publication defect (v5 screen) | image defect 30.2x > bounded limit 4 -> v5 rejected by the UNCHANGED screen |
| cycle18-p135s | per-row candidate table at plateau | EVERY Newton candidate at EVERY line fraction leaves surface rows worse (43-133x) -> true accept-map fixed point |
| cycle18-p135t | map fixed point test | exact_eq 6/24; target-current == residual (d1=-3.28e-9): not a fixed point |
| cycle18-p135u | Newton-direction 64-fraction sweep | best candidate 42.405 at lf=2^-31: direction optimum at zero step, direction dead |
| cycle18-p135v | lagged single-shot pricing | lag_current 43.5x, lag_image 93.6x: lagged operator must be SOLVED, not iterated once |
| cycle18-p135w | fatal-row source decomposition | row0/row1 have zero source and zero boundary terms: pure face-network infeasibility |
| cycle18-p135x | lagged Picard at exit | diverges to 4.6e3 by iter23: confirms "solve the lagged operator" design |
| cycle18-cf400 | max_iterations 100->400 counterfactual (forked deck) | still dies at 46847, diverges earlier: budget is not the mechanism |
| cycle18-d37decide..v6decide | fix candidates v1..v6 decision lanes | each rejected by evidence: v1 changed normal-hour bytes (replay mismatch), v2 mathematically insufficient, v3/v4 history inert on plateau, v5 image 30.2x, v6 direction dead |
| cycle18-d37v7decide | SHIP candidate: entry-frozen conductance parity | frontier receipt: hour 46847 crossed, parity 2x, zero replay/science/conservation failures |

Conclusion banked in audit/issues/issue-135-soil-water-solver-stagnation-frozen-front-2003-doy126.md.
