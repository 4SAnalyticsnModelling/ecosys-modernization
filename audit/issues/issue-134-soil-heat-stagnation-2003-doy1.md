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
