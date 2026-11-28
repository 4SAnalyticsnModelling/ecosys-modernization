# cycle 15 — issue-132 diagnosis kit (2026-11-27/28)

Logs live beside the run lanes: `audit/runs/ottawa/cycle15-p132{a,b,c,d,e,f,f2}-20261127/`
(gzipped stderr, receipt.json; the decisive receipt is
`cycle15-p132f2-20261127/FORENSICS_RECEIPT.md`).

## Procedure (chronological)
1. p132a — minimal driver probe (engine, hour-37445-gated): per-scope hydrogen
   ledger dump. Found L9 residual +2.6438e-17 (fatal, limit 2.5935e-17),
   L10 +9.28e-17, L11 +3.55e-17; L9.in == L10.out bitwise -> face legs symmetric,
   defect enters via the storage side.
2. p132b — pools + gas faces: L10 gas pocket 0.2783 g (ulp 5.55e-17) vs L9 pool
   2.11e-6 g; no 9<->10/10<->11 gas faces (deep legs are dissolved).
3. p132c/d — dissolved face 10<->11 hourly total -2.3310216702309302e-7; ledger
   legs carry a second ~4.116e-11 leg (= L10 dissolved pool) differing 5.156e-17
   between sides: booking-time snapshot asymmetry cue.
4. p132e — relayering (REDIST) record dump at the accumulate adapter: active
   EVERY thaw hour, cell0 upper=5..10 .lower_to_upper.
5. p132f/f2 — per-record (raw_loss, raw_gain) at the accept site: deltas are
   last-ulp of the larger pool every hour; at the fatal hour the donor=10->recv=9
   record delta = -2.6440557e-17 -> L9 residual = gain-loss within 2.6e-21.

## Conclusion
Donor-loss/recipient-gain last-ulp asymmetry of one relayering move was booked
on both ledger sides; recipient layer scopes carried per-record gain-minus-loss
residuals, fatal where the recipient pool is tiny. Fix D-34 (271a98d) books
each side at its own census delta (exact closure by construction; band,
tolerances and physics unchanged). Verification lane:
`cycle15-verify-ship132-20261128` (ship132, __text b4fe335933680f09fa91).

Probe-tree artifact: all p132 engines panic 'index 69 len 63' AFTER printing
all evidence at 37445; probe-free ships fail closed cleanly, so the panic is
confined to the probe tree (frame competition_history.zig:338 = suspected
ReleaseSafe inline misattribution; sizing math there is self-consistent).
