# cycle 16 G1–G9 digest (issue-133 / D-35) — 2026-11-30

Fix commit: f5288a2 (issue-133 D-35 fertilizer booking sidecar carry across
bundle owner swaps).
Lane: audit/runs/ottawa/cycle16-verify-ship133-20261129 (EXITED 1 at NEW
frontier 43826 in scene 6, issue-134; issue-133 scope proven: old fatal 38328
crossed clean, 2002 full year published to natural scene-5 end 43824, every
day conservation-accepted).

## G1 source/test integrity
- Touched source (bit-hash at fix commit f5288a2, unchanged at close):
  - ecosys-ng/src/io/checkpoint/bundle_reader.zig sha256 0fe8970f64378f798547fe351428aad6edd67e323eb8e0e709a91b0713507bd1
- Tree probe-free: no P133* probes at fix commit (all probe work lived in
  `git checkout --`-stripped scratch builds; fix diff is +63 lines in one
  file: carry function + doc comment + one unit test).
- Unit test 'ISSUE-133 fertilizer booking sidecar survives the bundle owner
  swap' green; sabotage red ('expected 999, found 13.8'); extent-mismatch
  branch covered by expectError.
- Four-way suites RC=0: zig build test (/tmp/d35_full_mod.log),
  zig build test-executable (/tmp/d35_exe_debug.log),
  zig build test -Doptimize=ReleaseSafe (/tmp/d35_mod_rs.log),
  zig build test-executable -Doptimize=ReleaseSafe (/tmp/d35_exe_rs.log).

## G2 diagnosis evidence chain
Probe lanes audit/runs/ottawa/cycle15-p133{a,b,b2,c,d,e,f,g,h,i,j,k,l,m}-*
(stderr gz-verified in each dir): booking exact 0->13.8 at noon 38315
(p133b2); no legal writer after noon (p133f); zeroing localized to the
hour-38324 recovery-ladder window with slice-pointer swap (p133d/e/g/h/i/j/l);
same-shape scratch Fertilizer.init churn, scratch bufptr == post-swap main
ptr (p133k); caller stack names soil_biogeochemistry_checkpoint.zig:126
Fertilizer.init in the recovery read path at the swap hour (p133m).

## G3 fix minimality and parity
Producer parity for the recovery replay contract: recovery replays science
stages only, never management, so the in-day management booking sidecar must
survive owner exchanges. The fix copies live->bundle before the std.mem.swap
(both capture and rollback directions), fatal on extent mismatch before any
byte moves. Checkpoint byte formats, codec, tolerances, gates, physics and
recovery replay semantics UNCHANGED; old checkpoints remain byte-compatible
(the lane resumed from the pre-fix 38184 checkpoint written by ship132).

## G4 ship identity
ship133 double build a/b __text 8f1d216fb4f0a43512fb (a==b; differs from
ship132 b4fe335933680f09fa91 -> production change proven). Engine file sha
eadf4cb5c99b9f0735ea27b609785727babd1d59c4ec0489e247126a06603eb7
(.tmp/cycle161/ship133/{a,b}; hash-bound in retention manifest).

## G5 verification lane outcome
audit/runs/ottawa/cycle16-verify-ship133-20261129 (receipt.json
3a3754a97c211fbf6efb620bcb9bff3e7af45ae05a32a88fafb36d54e9f50de9, EXITED 1
at 43826; FRONTIER_RECEIPT_133.txt
e8438efcd12a50848fa0f23e809ff4cea4000bed11f2f9e6979ee151e6628552;
stderr.log.gz 45f766c24c56d534c2f8a67c30b54e8009e39d3d6924040c0f4fbd3bd9a0dfb5):
- day-136 old fatal 38328 CLEAN: 'daily conservation accepted: day=136
  year=2002', nitrogen deviation 2.996e-13 g/m2 (pre-fix +1.379999999995357e1).
- 2002 FULL YEAR published: day-lines cumulative to scene_weather_hours=8760
  = abs 43824 (natural scene-5 end); every day conservation-accepted.
- 438 recovery-accepted hours exercised the carry path; zero booking loss;
  zero non-doctrine errors until the scene-6 boundary.
- NEW BOUNDARY beyond the cycle target: scene=6 hour 2 (abs 43826) soil heat
  solver stagnation -> issue-134 registered with receipt evidence.

## G6 evidence custody
FORENSICS_RECEIPT.md 41235d78d1ee6ce94955ba7d11d73c988538fa1b88725a4d64840c06298fc0c2;
retention-manifest.json 0ed37219a803ccd9f87af3486fe0b6920eb3a7a2265467dd8d6bc2df84c690db
(16 artifacts: ship133/a engine, restart.manifest, 11x 43824 checkpoint bins,
lane receipt+frontier+stderr.gz). Deck retained at checkpoint 43824 for the
cycle-17 resume; all p133 forensics lanes gzipped in place.

## G7 cycle discipline
Root cause banked in decisions.md D-35 before fix implementation; issue docs
updated in-ledger (issue-133 REGISTERED -> ACCEPTED; issue-134 REGISTERED);
fix, tests, docs, evidence committed and pushed per step (f5288a2, 6b2e9ce,
64c1578 + kit commit); no gate/tolerance edits anywhere in the diff
base..HEAD for this cycle.

## G9 acceptance verdict
issue-133 ACCEPTED: root cause proven with receipts, fix shipped with
discriminating tests, verification lane satisfied its acceptance criterion
(cross 38328 clean toward scene-5 end) and PUBLISHED the natural scene-5 end
43824 from the resume. The subsequent scene-6 failure is a new, unrelated
boundary (issue-134) owned by cycle 17.
