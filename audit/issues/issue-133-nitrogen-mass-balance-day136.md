# issue-133 — landscape nitrogen mass balance lost at first fertilized day after resume (2002 day 136)

Status: ACCEPTED (cycle 16, 2026-11-30: ship133 lane crossed 38328 clean and
published the natural scene-5 end; see Verification lane outcome below)
Owner: leader. Depends on: D-34 (271a98d) lane passing issue-132 frontier 37445.

## Boundary receipt
Lane: audit/runs/ottawa/cycle15-verify-ship132-20261128 (ship132, __text
b4fe335933680f09fa91, frozen v19 deck, resume 37224 = 2002 doy 90).
- PASSED issue-132 frontier 37445 CLEAN: doy 90..135 published (45 day-lines),
  zero conservation failures, true gates zero (documented warning-family
  exclusions baseline-checked vs authority lane3).
- NEW BOUNDARY at hour 38328 (= 35064 + 24*136, publishing doy 136 = 2002-05-16):
  error: nitrogen mass balance lost: day=136 year=2002
         deviation_per_m2=1.379999999995357e1 tolerance_per_m2=1.4120709228964566e-7
  error: NitrogenMassBalanceLost   (EXITED 1 fail-closed; FRONTIER_RECEIPT_133.txt)
- Deviation is bit-equal to the whole scheduled fertilizer N application of that
  date: runottawa_input_files/management/soil/fertilizer/f25fr02 row 1
  `16052002 ... 13.8 ...` (inorganic N 13.8 g/m2). 8 orders above tolerance.
- Audit site: ecosys-ng/src/validation/mass_balance_audit.zig:697, day-end audit
  (shouldAudit), fed by landscape_mass_balance census + cumulative flux totals
  (driver ecosys_ng.zig:8313-8329) - NOT fed by the layer-local ledger touched
  by D-34 (D-34 cannot inject this; it books validation records only).
- 3 'soil phase limiting block' error lines (thaw-period solver attempts) appear
  in the same final-day window (first occurrence in the whole log) - possibly
  coincidental to the N audit failure, UNVERIFIED link.

## Prior-pass context (why this is new)
Authority v19 (cycle 12, single unbroken from-scratch run 1998-2001) passed the
day-136 fertilized days of 1998..2001 (its monitor baseline is process-start).
No RESUMED lane ever reached a fertilized day before: v20 died doy 9 (35283),
v21 lane3 died doy 99 (37445). 2002 day 136 is the FIRST fertilizer application
after any resume. The defect is therefore a strong candidate for resume-path
baseline/cumulative restoration, not a fresh-run booking bug.

## Hypotheses (UNVERIFIED)
H1 (leading): on resume, the Monitor baseline is re-init from restored cumulative
    totals, but the fertilizer application path increments the census (storage)
    through a lane whose cumulative_nitrogen_input_g increment is applied to a
    ledger restored separately -> audit expects old cumulative, census moved:
    deviation = +application exactly (matches sign and magnitude).
H2: fertilizer applied twice to storage on the post-resume first-event path
    (event ledger vs direct bump), with the audit seeing one.
H3: the 13.8 g went into a storage pool NOT included in the nitrogen census
    (e.g. residue/organic N pool classification on resume), making census appear
    short by exactly one pool - would also fire on fresh runs, contradicted by
    v19, hence least likely.

## Acceptance (cycle 16)
- Root cause pinned with source receipts; legacy parity check of the fertilizer
  application booking (starts.f/management readers: which N pools receive the
  inorganic column and which cumulative the legacy audit would see).
- Fix must not loosen mass_balance tolerances or census definitions: the missing
  (or doubled) booking is emitted/removed, or the resume restoration of audit
  cumulative totals is made exact with receipt.
- Discriminating tests: fresh-run vs resumed-run monitor state at a fertilized
  day (unit-level Monitor baseline + application booking; deviation must be 0
  both ways).
- Lane resume from checkpoint 38184 (deck manifest already points there, 9 bins,
  journals rotated 143) must pass 38328 clean and continue toward natural
  scene-5 end 43824.

## Evidence map
audit/runs/ottawa/cycle15-verify-ship132-20261128/FRONTIER_RECEIPT_133.txt;
stderr.log.gz (gz-verified, raw pruned); receipt.json (EXITED 1); deck
.tmp/cycle121/v19-deck (retained state: checkpoint 38184 + journals; relocate to
evidence/runs with retention manifest at cycle 16 close).

## ROOT CAUSE — CLOSED (cycle 16, 2026-11-29, D-35)
The fertilizer day-end audit books the day's application from the per-cell
booking sidecar `soil_fertilizer_inventory.daily_nitrogen_input_g_n`. That
sidecar is deliberately NOT serialized in the checkpoint byte stream
(soil_biogeochemistry_checkpoint.zig writes urease/formulation pools only;
contrast the mineral sibling which DOES persist daily_phosphorus_input_g_p).
The fixed-hour recovery workspace rehydrates the checkpoint bundle —
soil_biogeochemistry_checkpoint.read() allocates a FRESH fertilizer State
(:126 Fertilizer.init) whose daily buffer is zeroed — and the owner-swap
recovery route (outer_hour_transaction rollback -> bundle_reader
swapIntoLiveForRollback -> swapValidatedIntoLive, std.mem.swap of the
fertilizer State) exchanges that zeroed State into the live drivers. When
recovery accepts the hour, live now points at the zero buffer: the day's
13.8 g urea booking is silently discarded, the midnight audit books 0, and
the landscape nitrogen identity breaks by exactly +13.8 g.
Hour 38324 (16-05-2002, the application day) took the SoilPhaseSolverStagnated
recovery route (accepted@20) between the noon booking hour 38315 and the
day-end audit at 38328 — hence the fatal at exactly 38328. Fresh runs never
hit it unless a recovery hour lands on the same day; 1998-05-16 (same urea +
same-day tillage, v19 authority) had no recovery hour and passed.

Evidence lanes (audit/runs/ottawa/cycle15-p133*, stderr logs gzipped):
- P133B/B2: noon dispatch books buf 0->13.8 exactly; buffer 0 with a SWAPPED
  slice pointer at the hour-38324 mgas probes.
- P133C: resetDaily and schedule-snapshot restore never fired (exonerated).
- P133F: no legal writer touches the buffer after noon (no zero-writer).
- P133D/E/G/H/I/J/L: swap localized to the hour-38324 recovery window
  between after_prepisci (13.8, old ptr) and the mgas harvest probes
  (0, new ptr == scratch buffer).
- P133K: same-shape (cell=1 layers=12) scratch Fertilizer.init churn; the
  post-swap main ptr equals a scratch init buffer exactly.
- P133M: immediate-caller stack trace at the swap-hour init names
  soil_biogeochemistry_checkpoint.zig:126 Fertilizer.init (recovery read
  path) — final caller receipt.

## FIX — shipped (commit f5288a2)
bundle_reader.carryFertilizerDailyBookingSidecar copies the LIVE buffer into
the bundle State before every fertilizer owner swap (both capture and
rollback directions; extent mismatch fatal before any bytes move), so the
live sidecar keeps the current day's booking across every owner exchange.
Recovery replays only science stages, never management, so the sidecar must
survive unchanged; checkpoint byte formats, tolerances, gates and physics are
UNCHANGED (old checkpoints remain readable byte-for-byte).
Tests: bundle_reader "ISSUE-133 fertilizer booking sidecar survives the
bundle owner swap" (green; sabotage 'expected 999, found 13.8' red; extent-
mismatch branch covered). Suites zig build test / test-executable x Debug /
ReleaseSafe all RC=0 (receipts /tmp/d35_{full_mod,exe_debug,mod_rs,exe_rs}.log).

## Verification lane
ship133 (a/b __text 8f1d216fb4f0a43512fb, != ship132 b4fe335933680f09fa91 ->
production change), engines .tmp/cycle161/ship133/{a,b}; frozen v19 deck
resume 38184; run audit/runs/ottawa/cycle16-verify-ship133-20261129.
Acceptance: pass 38328 (old fatal, day-136 audit) clean and continue to
natural scene-5 end 43824 (EXITED 0, day-lines 1826).

## Verification lane outcome — ACCEPTED (2026-11-30)
- day-136 audit CLEAN: 'daily conservation accepted: day=136 year=2002',
  nitrogen deviation 2.996e-13 g/m2 (pre-fix fatal deviation +1.38e1).
- 2002 FULL YEAR published: day-lines cumulative to scene_weather_hours=8760
  (= abs 43824, natural scene-5 end); every day carries 'daily conservation
  accepted'; deck checkpoint advanced to 43824 (11 bins + manifest).
- 438 recovery-accepted hours across the lane exercised the D-35 carry path
  with zero booking loss and zero mass-balance deviations (the exact load
  shape that destroyed the booking before: recovery-accepted hour on a
  fertilized day).
- The run then EXITED 1 two hours later INSIDE scene 6 (2003 doy 1 hour 2) on
  an unrelated soil heat stagnation, registered as issue-134 with the boundary
  receipt in audit/issues/issue-134-soil-heat-stagnation-2003-doy1.md.
