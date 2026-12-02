# Issue 136 — scheduled repeat-2 replay of 1998 doy136: soil litter colonization state exceeds structural carbon (fatal)

Status: OPEN (cycle 19). Registered by the accountable leader from lane evidence on 2026-12-02.

## First failure (exact)

- Engine: ship135 identity, `__text` `aac0a39583bbf1919161` (deck engine, == `.tmp/cycle181/ship135/{a,b}`).
- Lane: `audit/runs/ottawa/cycle18-d37v7decide-20261201` (issue-135 acceptance lane, continued running after the cycle-18 close).
- `total_hour=55837`, `execution=1 scenario=1 scenario_repeat=2 scene=1 scene_hour=3253`, year 1998 day_of_year=136 (May 16) hour 13.
- Error: `InvalidSoilLitterColonizationStateUpdate` raised at
  `ecosys-ng/src/soil/nutrients/nitrogen_state_update.zig:743`
  (`colonized.* > pool.carbon_g_c` after the non-negative clamp of :738-742),
  escalated fatal by the driver at `ecosys-ng/src/ecosys_ng.zig:8021`
  (`hourly science failed`), process exit code 1.
- Exactly ONE `hourly science failed` exists in the whole run (verified by
  bucketing the last 80 MB of the deck-authoritative
  `runottawa_output_files/logs/run.log`: 29×46847 SoilWaterSolverStagnated and
  4×43826 SoilPhaseSolverStagnated entries belong to SUPERSEDED pre-fix engine
  runs appended in the same log; the ship135 segment contains only 55837).

## Context — what the lane had already proven before dying

- issue-135 frontier hour 46847 crossed (parity engaged exactly 2×, cycle-18
  FRONTIER_RECEIPT_135.txt closed).
- Full 2003 scene-6 leg published: 365 day rows (+ header) in every 2003
  `f25cd1/ch1/ed1` feature file (rep1), ending `2003 365 12 31`.
- Continued through 2004 (rep1): checkpoint `55704` (year boundary 2004-12-31T23)
  written — `restart.manifest` pointer + all `.bin` state — then the scheduled
  scenario_repeat=2 replay of scene 1 (1998) began.
- rep2 1998 replayed 3252 hours clean (daily conservation accepted through
  day=135; zero `output replay row mismatch` anywhere in the log; 161 bounded
  recovery-accepted hours; parity engaged 0× on all post-frontier hours —
  surgical, as designed).
- Death day = the legacy issue-133 frontier day (1998 doy136) replayed from the
  authoritative rep2 state carried through the 55704 checkpoint (the
  issue-133 nitrogen deviation family: +2.996e-13 accepted in rep1).

## Scientific gate semantics (unchanged, must stay unchanged)

`nitrogen_state_update.zig` soil organic nitrogen state update: for each soil
layer, colonized litter carbon must satisfy `0 <= colonized <= structural
carbon` after the update; a negative candidate is rejected by
`nonnegativeCandidate` (:738) and a colonized pool exceeding its structural
host pool is rejected at :743. These are finiteness/domain gates — publication
of `colonized > carbon` would be a physically impossible litter state. Fix must
remove the cause of the overshoot, not the check.

## Hypotheses (UNVERIFIED — cycle 19 diagnosis owns these)

- H1 (replay-accumulation): rep2 state (advanced through 2002→2003→2004→55704)
  carries a colonized/carbon margin that doy136 tillage/turnover events
  (issue-133 family: this is the same calendar event that produced the
  nitrogen deviation 2.996e-13 in rep1) push over 1.0. Under this hypothesis
  rep1 survived because its 55704-analogue state differed at rounding level
  (v7 parity hours differ from pre-v7 only at 46847-class substeps).
- H2 (event coupling): the doy136 event here is not tillage (1998 maize
  schedule) but a colonization flux pulse from the manure/turnover module at
  hour 13; the hourly nitrogen solver advances colonized growth before C
  transfer into the structural pool for that layer ordering.
- H3 (port deviation): legacy `SOILN` state_update clamps colonized to
  VOLW2·... host carbon each substep (producer cannot exceed); port applies
  the check only post-update — a documented `soil organic` port-deviation
  candidate to trace with f77query against the litter colonization terms.

## Diagnosis plan (cycle 19, deck-fork lanes; canonical deck frozen)

1. Fork `.tmp/cycle121/v19-deck` at checkpoint 55704 into a scratch deck
   (isolated TMPDIR, journal replay guards intact); rerun 55704→55837 to
   reproduce the exact state dump (colonized, structural carbon, flux
   increments per layer, before/after; the failing layer is cell-local).
2. Trace the hour-55837 colonization flux chain in the port (who writes
   `colonized_after`, what raises it above the host pool).
3. f77query parity for the producer update order of colonized vs structural
   litter carbon at state_update time (`nitrogen_state_update` port note
   references `sum_completion.zig` receipt cycle11-fixsmoke — pre-existing
   related receipt).
4. Producer-parity fix candidate only after the state table is in hand;
   discriminating unit test + sabotage; four-way suites; fork-decision lane
   55704→past 55837; then continue the year.

## Contract note for cycle 19

The 2003 scene-6 annual leg (cycle-18 acceptance lane continuation) is
SCIENTIFICALLY COMPLETE as recorded above; the completion receipt is banked in
this issue doc + lane `run.log` (the `stderr.log` run artifact lost its fd
during the cycle-18 close stash and freezes at the stash moment;
`logs/run.log` is the engine-owned authoritative log).
