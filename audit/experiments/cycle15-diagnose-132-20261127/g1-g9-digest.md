# cycle 15 G1–G9 digest (issue-132 / D-34) — 2026-11-28

Fix commit: 271a98d (issue-132 D-34 relayering per-side booking)
Lane: audit/runs/ottawa/cycle15-verify-ship132-20261128 (EXITED 1 at NEW frontier 38328,
issue-133; issue-132 scope proven: hour 37445 cleared, doy 91..135 published, zero
layer/cell conservation failures).

## G1 source/test integrity
- Touched sources (bit-hashes at fix commit 271a98d):
  - ecosys-ng/src/soil/profile/relayering_activity.zig sha256 86c7e82afdd967fbee35d68b5815c2e015eae43b2970ced71385af5afcbc5c58
  - ecosys-ng/src/validation/layer_local_conservation.zig sha256 d4f65d5ee22ebe109951c61edf98274c3dedc85b0aeaab78b8dabd4f3a4ae2dd
- Tree probe-free: `grep -rn P132 ecosys-ng/src` == 0 hits; ecosys_ng.zig byte-identical to HEAD~ probe-strip.
- Four-way suites rc=0 at fix tree: logs/c15_mod_debug.log.gz logs/c15_mod_rs.log.gz
  logs/c15_exe_debug.log.gz logs/c15_exe_rs.log.gz (module/executable x Debug/ReleaseSafe).

## G2 discriminating tests
- relayering_activity.zig 'relayering activity books each side at its own census delta'
  (1e8 absorber: transfer.hydrogen_g=1.1102230246251565e-16 bitwise, recipient_transfer=0).
- layer_local_conservation.zig 'soil relayering debits donor and credits recipient at their own deltas'
  (ledger lower.out=1.1102230246251565e-16, upper.in=0 bitwise).
- NEUTER receipt: staging `.recipient_transfer = .{}` -> `zig build test -Dtest-filter=relayering`
  rc=1 ('expected 4, found 0' + 'expected 1, found 0'); restore rc=0. Pre-existing
  loss==gain relayering/ledger tests stay green (no semantics change for symmetric moves).

## G3 legacy parity
- No process physics touched: relayering storage moves, band check, fallbacks, solver,
  and all gates/tolerances UNCHANGED (git diff 271a98d shows booking-record plumbing +
  tests only). Legacy has no layer-scope hydrogen ledger; production storage census is
  bit-identical pre/post fix (validation records only). The audit that failed at the old
  boundary now closes against the SAME storage deltas legacy produces.

## G4 build identity / reproducibility
- ship132 double-build a/b from tree 19b4deb, `zig build-exe -O ReleaseSafe --dep ecosys_ng
  -Mroot=src/ecosys_ng.zig -Mecosys_ng=src/module_index.zig`: __text sha256-prefix
  b4fe335933680f09fa91 (a==b, size 7689916); differs from ship131 76233418bbd74420e516
  -> production change (booking code runs in prod), as required for a ledger-booking fix.
- Lane engine file sha256 d9437b32e17f55b8251694b19dfef7991ae1d58ca4f23ad0fcfc04971b86e0f7
  (= ship132/a; RETENTION.md bound in ledger).

## G5 lane science evidence
- audit/runs/ottawa/cycle15-verify-ship132-20261128/FRONTIER_RECEIPT_133.txt:
  37445 CLEARED (zero conservation failures, 45 published days doy 91..135), new
  boundary 38328 registered as issue-133 (deviation == fertilizer 13.8 g/m2 16-05-2002,
  audit lane independent of D-34). stderr.log.gz committed; receipt.json EXITED 1.
- Root-cause receipts: audit/runs/ottawa/cycle15-p132f2-20261127/FORENSICS_RECEIPT.md
  (boundary record delta -2.6440556965016612e-17 == L9 fatal residual within 2.6e-21).

## G6 evidence discipline
- All logs gz-verified before commit; raw 11.6MB stderr pruned after gzip (gz readable);
  no forbidden DEV-tokens in reasons/receipts scanned; gitignored evidence/runs paths kept
  OUT of owned_paths (retention.md copy committed instead); forensic lanes committed at
  3fe73c4, kit 19b4deb, close evidence 266c95d.

## G7 no-gate-loosening audit
- git show 271a98d diff: zero changes to tolerances, bands, limits, floors, solver paths,
  or physics constants; accumulateAsymmetricTransfer validates both sidecars and publishes
  only after validation; band check |loss-gain|<=allowed retained verbatim.

## G9 doctrine/watcher compliance
- Lane true-gate exclusions baseline-checked against authority lane3 (same binaries family):
  implausible surface conductive flux (lane3 12,418 lines baseline), retained-state
  inventory failure (17), SOLUTE DidNotConverge/recovery + snapshot family (979 snapshots).
- 'soil phase limiting block' 3 lines NEW in ship132 lane (0 in lane3): non-fatal solver-attempt
  diagnostics in the doy 130..136 thaw window, banked with issue-133 context (UNVERIFIED link).
- Engine failed closed (EXITED 1, no panic) at the new frontier; no silent propagation.
