# Issue-132 forensics receipt (cycle 15, 2026-11-27/28)

Failure: hour 37445 (2002-12-11 05:00) HourlyLayerConservationFailure,
hydrogen layer_scope=9 cell0: before=2.1141187599272815e-6 after=2.0917866954878356e-6,
residual +2.6438128362738157e-17 g vs effective limit 2.5935499041613834e-17 (1.9% over).
Numerics bit-identical across 4 probe engines and ship131 (determinism receipt).

## Lane chain (all on frozen deck .tmp/cycle121/v19-deck, resume 37224)
- p132a: P132A hour-37445 scope dump (engine minimal probe, EXITED 1 clean) —
  L9 residual +2.64e-17, L10 +9.28e-17, L11 +3.55e-17; L9.in == L10.out bitwise
  (face legs symmetric).
- p132b: pools + gas faces — L10 gas pocket 0.2783 g (ulp 5.5e-17), L11 dissolved
  0.0467 g; no 9<->10/10<->11 gas faces.
- p132c/d: dissolved face 10<->11 hourly total -2.3310216702309302e-7; ledger legs
  carry a second ~d(L10 dissolved)=4.116e-11 leg differing 5.156e-17 between sides
  (booking-time snapshot asymmetry cue).
- p132e: relayering (REDIST) active every thaw hour, cell0 upper=5..10
  .lower_to_upper; upper=9 h2 ~2.3e-10, upper=10 ~4.0e-11.
- p132f: per-record donor loss vs recipient gain (day-1 deltas last-ulp of the
  larger pool) — mechanism class.
- p132f2 (this lane, engine_g sha 5d3df58744a47365): boundary-hour receipt, last
  donor=10->recv=9 record before the fatal:
  loss=2.4273955068210284e-10 gain=2.427395771226598e-10
  delta(loss-gain)=-2.6440556965016612e-17.
  L9 ledger residual gain-loss = +2.6438e-17: match within 2.6e-21
  (add-order noise of the other booked legs). MECHANISM PROVEN.

## Root cause
One applied relayering move has donor census loss != recipient census gain by
last-unit rounding at the larger pool's scale (inside the silent allowed band);
the ledger booked the single donor value on both sides, so the recipient layer
carried gain-minus-loss per record. Silent every thaw hour; fatal when the
recipient pool is tiny (L9: 2.11e-6 g -> tight limit).

## Fix D-34 (commit 271a98d)
Record.recipient_transfer (gain-side material deltas, runtime sidecar only;
checkpoint formats unchanged) + Ledger.accumulateAsymmetricTransfer: each scope
booked at its own census delta -> both closures exact by construction. Band
check, fallbacks, tolerances, physics unchanged. Heat stays donor-magnitude
(follow-up banked). Discriminating tests both files; neuter rc=1.
Four-way suites (module/executable x Debug/ReleaseSafe) rc=0.
ship132 double-build __text b4fe335933680f09fa91 (a==b; differs from ship131
76233418bbd74420e516 -> production change).

Note: probe engines panic 'index 69 len 63' AFTER all evidence at 37445
(probe-tree artifact only; ship131/ship132 trees have no probe code — see
audit/issues/issue-132 note; ship131 fail-closed cleanly at this hour).
