# issue-132 — hydrogen layer-scope ledger deficit after bounded-recovery publication (2002 day 100)

Status: ACCEPTED (cycle 15, 2026-11-28; fix D-34 commit 271a98d)
Owner: leader. Depends on: D-33 v3 (0e11350) lane passing issue-131 frontier 35283.

## Boundary receipt
(unchanged from REGISTERED version: hour 37445 hydrogen layer_scope=9 residual
+2.6438128362738157e-17 g vs effective limit 2.5935499041613834e-17; numerics
bit-identical across probe engines and ship131.)

## Root cause (VERIFIED, cycle 15)
H1/H2 REJECTED by forensics (probe lanes p132a-f2, audit/runs/ottawa/cycle15-p132*):
the defect is NOT the recovery route. Every thaw hour, one applied SOIL RELAYERING
(REDIST) move has donor census loss != recipient census gain by last-unit rounding
at the larger pool's scale (inside the silent representation band); the layer-scope
ledger booked the single donor value on BOTH sides, so each recipient layer carried
a per-record gain-minus-loss residual. At hour 37445 the donor=10->recipient=9
record delta = -2.6440556965016612e-17 reproduces the L9 fatal residual +2.6438e-17
within 2.6e-21 (add-order noise of the other booked legs) - receipt
audit/runs/ottawa/cycle15-p132f2-20261127/FORENSICS_RECEIPT.md.
Legacy parity note: legacy has no layer-scope hydrogen ledger; production STORAGE
was (and remains) conserving within band - the defect was purely that the port-only
validation ledger misbooked an existing legal asymmetry. Fix touches no physics.

## Fix D-34 (commit 271a98d)
Record.recipient_transfer carries the recipient's own census delta (material fields;
runtime sidecar only - checkpoint formats unchanged). Ledger.accumulateAsymmetric-
Transfer books donor=own loss, recipient=own gain: both layer closures are exact by
construction. Band check, fallbacks, tolerances, bounds, physics UNCHANGED (the
ledger bound was never loosened - residuals became zero structurally). Heat stays
donor-magnitude both sides (pre-existing; follow-up registered, issues.md D-34(b)).
Discriminating tests in relayering_activity.zig + layer_local_conservation.zig
(bitwise per-side values; neuter rc=1). Four-way suites (module/executable x
Debug/ReleaseSafe) rc=0 (audit/experiments/cycle15-diagnose-132-20261127/logs).
ship132 double-build a==b, __text b4fe335933680f09fa91 (differs from ship131
76233418bbd74420e516 -> production change, as required).

## Verification lane (FINAL, 2026-11-28)
audit/runs/ottawa/cycle15-verify-ship132-20261128 (ship132/a, frozen v19 deck,
resume 37224): hour 37445 (doy 99 hour 5) CLEARED with ZERO layer/cell
conservation failures over the following published days (doy 91..135, 45
day-lines total) - the hydrogen layer-scope ledger
closure that this issue is about now holds at every relayering hour including
the trip hour. True gates zero apart from documented warning families
baseline-checked vs authority lane3 (implausible-flux 12,418-line family,
retained-state inventory family, SOLUTE recovery family incl. snapshot writes).
The lane then fail-closed at a NEW, unrelated frontier (landscape nitrogen
mass balance at the first fertilized day after resume, hour 38328) which is
registered as issue-133 with its own receipt
(FRONTIER_RECEIPT_133.txt). The failing audit is census/cumulative-based and
not fed by the D-34 lane; issue-132's own scope is proven fixed and this issue
is ACCEPTED for that scope.
