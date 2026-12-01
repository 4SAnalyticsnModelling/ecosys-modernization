# issue-134 — soil heat solver stagnation at scene-6 entry (2003 doy 1 hour 2)

Status: REGISTERED (cycle 16 close-out; fix scope = cycle 17)
Owner: leader. Depends on: D-35 (f5288a2) lane completing scene 5.

## Boundary receipt
Lane: audit/runs/ottawa/cycle16-verify-ship133-20261129 (ship133, __text
8f1d216fb4f0a43512fb, frozen v19 deck, resume 38184 = 2002 doy 131).
- issue-133 boundary 38328 PASSED clean; 2002 FULL YEAR published
  (day-lines cumulative to scene_weather_hours=8760 = abs 43824 = natural
  scene-5 end; every day 'daily conservation accepted'; 438 recovery-accepted
  hours exercised the D-35 carry path with zero booking loss).
- NEW BOUNDARY two hours into scene 6:
  error: hourly science failed: scene=6 scene_hour=2 total_hour=43826
         year=2003 day_of_year=1 hour=2 error=SoilPhaseSolverStagnated
  (EXITED 1 fail-closed; FRONTIER_RECEIPT_133.txt in the run dir)
- Solver evidence (stderr): soil heat Newton-Raphson/Anderson stagnated after
  best-state physical audit: iteration=16 final_scaled_residual=4.357e0
  best_scaled_residual=...; worst conservation component cell=6
  scaled_norm=1.2578563948359104e1 defect_mj=2.62367905179417e-12
  tolerance_mj=2.0858335359788296e-13 (12.6x over limit);
  worst terms cell=6 base_enthalpy_mj=6.799112714051305 trial 6.805880654806848
  (delta 6.77e-3 MJ) target 6.8058806...; candidate range
  min_temperature_k=2.730348537944282e2 max 2.796174134058027e2; direct
  constitutive probe current 2.7313007567791686e2 -> candidate
  2.731300756779169e2 (frozen at the freezing point); adjacent conservation
  probe endpoint_aware=true cell=1 2.7351817725602393e2 -> 2.735181772560239e2.
- Recovery ladder exhausted: bounded fixed external hour recovery rejected
  after exact_substep_count=64 with the same SoilPhaseSolverStagnated.
- Same day earlier hours ran the 'soil phase temperature filter recovery
  accepted at the freezing-front kink' family (3 accepted kinks just before
  the fatal) — deep-winter freezing-front state entering 2003.

## Framing (hypotheses, all UNVERIFIED until probed)
- H1: freezing-front latent-heat kink at cell=6 makes the phase-change
  constitutive derivative discontinuous; Newton/Anderson stalls between the
  two branches (frozen candidate T exactly 273.13K while target enthalpy
  demands 6.77e-3 MJ more = latent demand the kink cannot deliver at the
  substep size). Family of D-30 (phase-enthalpy stagnation) and the accepted
  'freezing-front kink' recovery — but this hour the SAME recovery rejects at
  64 substeps, so either the kink recovery predicate misses this shape or the
  heat leg (not the phase filter) is the stalling stage.
- H2: cell=6 is the same chronic cell as the 2002 recovery families
  (DidNotConverge/inventory histories) — a thin soil column / snow-insulated
  profile whose heat capacity sliver re-triggers D-30/D-33-adjacent geometry.
- H3: scene-6 first hours use 2003 boundary weather from the next scene file;
  a time-support discontinuity at the scene join could impose a step the
  solver cannot resolve in hour 2.
- Scale: defect 2.62e-12 MJ vs pool 6.8 MJ = 3.9e-13 relative — a booking/
  stall-limit problem, NOT a physical energy error; fix must be solver-path
  or recovery-route producer parity, never a tolerance loosening.

## Acceptance for cycle 17
- Root-cause with probe receipts (no gate/tolerance/physics loosening).
- Resume deck at checkpoint 43824 (already written: 11 module bins + manifest
  pointer) must pass 43826 clean and continue scene 6 (2003) onward.
- Deck .tmp/cycle121/v19-deck retained; engine currently ship133/a; journals
  rotated; do NOT delete.

## Evidence map
audit/runs/ottawa/cycle16-verify-ship133-20261129/{stderr.log,stdout.log,
receipt.json (EXITED 1),FRONTIER_RECEIPT_133.txt}; deck checkpoint 43824.

## ROOT CAUSE CLOSED + FIX ACCEPTED (2026-11-30, commit 4ea9e8e)

**Trigger (confirmed):** scene 6 binds `weather_grid_2003` -> `gbf97h` replay;
`gbf02h` last row (31-Dec-2002 h24, TAIR +1.782 C) joins `gbf97h`
01-Jan-2003 h0-2 = -23.8/-25.1/-25.2 C: a 25.6 K cliff onto a still-warm
near-freezing profile. No historical campaign ever crossed this join
(v19 authority ends 2002) - virgin territory, first lane ever.

**Mechanism (receipts P134A-F, lanes cycle17-p134*-20261130):** `residualAt`
re-derived the matric potential from the Newton TRIAL liquid, feeding VLE and
matrix freeze/thaw. At the layer-0 van Genuchten dry end (theta 0.148719,
2.6e-4 above the residual, psi -7.456 MPa) the Clapeyron curve
Tfrz = -9.0959e4/(psi-333) acquires dTfrz/dliq ~ 3.3e6 K/m3; the enthalpy row
closes onto that moving curve. The map then holds a TRUE fixed point: rows
pinned bit-identical at R0 == R2 == +8.153207249964045e-10 m3 across 30+
iterations (P134D), Anderson acceleration flat 4% worse for every seed
(P134F), no discrete branch flip (gap +9.93e-4 K constant). Every external
substep rung (ladder 1..64) reproduces the same point - subdivision cannot
move a fixed point.

**Legacy:** WATSUB computes PSISM1/PSISV1 ONCE per substep call from the
entry water content clamped to [THETZ, POROS] (watsub.f:203/:1657-1662/:6359)
and TFREEZ from PSISV1 (:6399); no updated-state psi exists anywhere in
f77src (deep-dive 00276fef: PSISV2/PSISV3/PSISV4/PSISW1 do not exist). The
producer map is Lipschitz; the trial-fed potential is a port-only defect.

**Escape-only alternatives CLOSED by measurement + proof:** one-pass
entry-psi closure images overshoot the unchanged production re-screen by
three orders (7.28e-5 vs gate 6.414e-8, lanes cycle17-d36s3smoke/p134g/
p134ha); structurally, boundFreezeThawWaterEquivalent pins dIce = -dLiquid
(one DOF) and the capacity-clamped asymmetry floors |R0|+|R2| at 3.87e-7 for
EVERY psi/T/order/time_fraction choice (deep-dive p138t_table.txt) - no
closure image can self-screen under production psi semantics at this state.
Bulk legacy relaxation overshoots the closure residual 1e3x (P134E2).

**Fix (producer parity):** `residualAt` evaluates the source-chain potential
from the substep-entry (base) matrix water. Trial liquid remains the applied
donor; trial temperature remains the driver. Accepted hours change only where
the port previously deviated from the producer (freeze/thaw-active hours);
quantified known-parity-drift recorded in decisions D-36 (hour 43825
soil_or_eco carbon 2.4e-4 relative).

**Verification:**
- Discriminating tests (phase_solver.zig): mechanism invariant at
  `matrixFreezeThaw` (freezing curve constant across the trial; counterexample
  shows the trial-fed curve moves >1e-4 K for one stuck shortfall) and the
  fix-site bound at `residualAt` (enthalpy-row response to one stuck shortfall
  at a near-Sr dry-end state bounded by 4x the linear donor-cap term;
  sabotage psi->trial goes RED, fix GREEN).
- Four-way suites rc=0: /tmp/c17_mod_debug.log, c17_exe_debug.log,
  c17_mod_rs.log, c17_exe_rs.log.
- Production identity: ship134 a/b __text 5b4ad757e4c6253ee992 (a == b,
  differs from ship133 8f1d216f -> production change confirmed).
- Frozen-deck lane cycle17-d36s1smoke4-20261130 (resume 43824, engine
  __text-identical to ship134/a): CROSSED the fatal hour 43826 clean,
  published 125 scene-6 day-lines (2003 doy 1..125), zero replay
  mismatches, zero conservation failures. The old stall signature is gone.

**FRONTIER (new boundary, new issue):** lane stopped at hour 46847
(2003 doy 126 h 23) with `SoilWaterSolverStagnated` - the WATER solver, a
different mechanism (spring 2003), registered as issue-135. issue-134's
acceptance target (cross 43826 with producer parity, fail-closed behavior
unchanged elsewhere) is MET; issue-134 = ACCEPTED.
