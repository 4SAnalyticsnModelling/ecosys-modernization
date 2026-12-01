# issue-135: soil WATER solver stagnation at 2003 doy 126 h 23 (abs hour 46847)

- Registered: 2026-11-30, discovered by the cycle-17 S1 scene-6 lane
  (cycle17-d36s1smoke4-20261130, resume deck checkpoint 43824, engine
  ship134/a __text 5b4ad757e4c6253ee992).
- First failure after issue-134 fix crossed 43826 clean and published 125
  scene-6 (2003) day-lines: execution=1 scenario=1 scene=6 scene_hour=3023
  total_hour=46847 year=2003 doy=126 hour=23 error=SoilWaterSolverStagnated.
- Mechanism signature (distinct from issue-134, which was the PHASE/enthalpy
  solver at the freezing Clapeyron kink): the WATER solver matrix domain,
  limiting_cell=1 (layer 1, NOT the dry-end layer 0), iteration=14,
  scaled_residual=4.2405049992440624e1, residual_m3=-3.2390154993885978e-9,
  state_m3=7.628277752215842e-3; base_matrix=7.6282763572836695e-3 vs
  target_matrix=7.628274471262398e-3 (current-target ~ +3.28e-9).
  Substep failure at rung 20 substep 16 (time_step_hours=5e-2) and
  'bounded fixed external hour recovery rejected: exact_substep_count=20'.
- Scale: residual 3.24e-9 m3 against a 7.63e-3 m3 pool = 4.2e-7 relative -
  stall/booking class, same family shape as the phase fixed point; the
  limiting cell is a wet layer (theta ~ 0.74 of pore) during spring thaw /
  green-up, NOT the dry-end kink. Hypotheses UNVERIFIED:
  H1 hydraulic-function kink (conductivity saturation exponent) pinning the
     Richards iterate analogous to the Clapeyron coupling;
  H2 vapor/pore-exchange source coupling evaluated at the trial head with a
     steep dry-to-wet transition in layer 1 during snowmelt infiltration;
  H3 external forcing step (23:00 radiation/temperature discontinuity within
     scene 6) driving an infiltrability front across layer 1.
- Environment notes: three TEMP_DIAGNOSTIC water-face flux lines precede the
  stagnation (micro_flux 2.24e-7 face0->1); no OutputReplayRecordMismatch
  before 46847 (all 125 fresh 2003 hours published clean).
- Acceptance target: root-cause with receipts, producer-parity fix (no
  tolerance/gate/physics loosening), lane resume from the next checkpoint
  past 46847 toward natural scene-6 end (hour 47520, 2003 doy 365).
