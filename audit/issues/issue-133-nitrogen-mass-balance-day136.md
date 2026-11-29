# issue-133 — landscape nitrogen mass balance lost at first fertilized day after resume (2002 day 136)

Status: REGISTERED (cycle 15 close-out; fix scope = cycle 16)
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
