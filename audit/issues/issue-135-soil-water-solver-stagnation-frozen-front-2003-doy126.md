# Issue 135 — soil water solver stagnation at the 2003 thaw-season frozen front (hour 46847)

Status: **FIXED (ca4c7d3) — verification lane live, acceptance pending year-end 47520.**
Filed 2026-11-30 by the cycle-17 acceptance lane (ship134). Authority:
[current protocol](../../.agent/protocol.md); one accountable leader, no reviewer gates.

## Symptom

Hour 46847 (2003 doy126 h23, scene 6): `SoilWaterSolverStagnated`, limiting
matrix cell 1, state 7.628277752215842e-3 m3, residual −3.2390154993885978e-9 m3
against a tolerance of ≈7.64e-11 m3 (absolute ≈7.6e-11-class + relative 1e-8)
= 42.4x. Substeps tf = 1.5625e-2, 3.125e-2, 5e-2 hours all failed at
iteration 14 (norm 42.40500 identical to the last digit over 85 further
iterations under 4x budget); the external hour-recovery ladder 20 → 32 → 64
substeps rejected the hour.

## Root cause (receipted)

The interval-averaged Kirchhoff face conductance is priced from the Newton
TRIAL heads each `residualAt` (solver_residual.zig PR-KIRCHHOFF-DESIGN). At
the thaw-season frozen front the conductivity curve is exponentially stiff,
so at the hour-46847 substeps:

- P135S: at the plateau every Newton candidate at every line fraction leaves
  the surface row worse (42.4x current); P135U: the direction optimum sits at
  zero step — the accept-map has a true local fixed point under trial pricing.
- P135T: the plateau state is NOT a map fixed point (eq 6/24; target−current
  equals the residual).
- P135W: the failing rows have no source or boundary term — pure face-network
  infeasibility: the implicit root does not exist inside the validity box at
  trial pricing (surface demand vs frozen-layer transmissibility).
- CF400: max_iterations 100 → 400 does not change the outcome (budget is not
  the mechanism) and shifts normal hours (chaotic sensitivity), confirming the
  plateau is structural.
- P135V/X: single-shot lagged (entry-frozen) pricing is worse (43.5x current,
  93.6x image) and one-shot Picard on the lagged map diverges — the lagged
  operator must be SOLVED, not iterated once.

The legacy producer never demands a root: WATSUB integrates fluxes explicitly
and freezes the conductance at the hour/substep entry state (HCND from the
hour-entry state, hour1.f:2245-2294; PSISM entry matric potential per substep,
watsub.f:4818). The stagnation is a port-only pricing artifact of the implicit
formulation — a port numerical defect, fixable without touching tolerances.

## Fix (ca4c7d3) — WATSUB entry-frozen conductance parity

At the unpriced-recovery exit (norm > bounded limit 4, Newton/Anderson have
proven the plateau), price the matrix-face conductance integral at the
substep-ENTRY state for the remainder of that substep (entry-state water
fractions and entry heads into `intervalAveragedConductivityAtKnownHead…`,
while the matric head difference continues to use the iterate), reset the
pricing-stale Anderson history and dense Jacobian, and continue the
UNCHANGED Newton/Anderson/line/trust/domain machinery to the UNCHANGED
gates: success norm ≤ 1, bounded publication norm ≤ 4, all tolerances,
validity and conservation screens identical. The flux cache is bypassed on
the lagged path (its keys carry only trial storages). Zero new thresholds.

Accepted hours never reach the recovery exit, so every hour that ever
published still produces identical bytes; the pricing state is null
everywhere else.

Evidence:

- Unit discriminator: "issue-135 WATSUB entry-frozen conductance pricing
  freezes the face conductance at the entry state" — null-state byte
  equality, K(entry) ≠ K(trial), conservation; green, sabotage red.
- Four-way suites rc=0: audit/runs/ottawa/cycle18-suites-20261201.
- Decision lane (engine = ship135 identity __text aac0a39583bbf1919161) on
  the frozen deck from checkpoint 46704: parity engaged exactly 2x (the two
  hour-46847 stalled substeps), hour recovered via the EXISTING external
  ladder, doy126 published; zero OutputReplayRecordMismatch across
  46704..46846 (all accepted hours byte-identical); zero hourly science
  failures; zero conservation rejects; implausible-flux family density
  within the ship133 baseline (513 vs 500/day, spring window).
- Forensics: audit/runs/ottawa/cycle18-p135{a..x}, cf400, d37* decision
  lanes (gzipped, committed c022ed9).

## Residual scientific note (v21 backlog)

The trial-head Kirchhoff pricing (PR-KIRCHHOFF-DESIGN) remains a documented
port-era deviation from the producer's entry-frozen conductance. This fix
adopts producer parity only where the port demonstrably cannot converge; a
from-scratch parity campaign (v21) will decide whether entry-frozen pricing
should become the primary pricing and rebase the authority day-lines.
