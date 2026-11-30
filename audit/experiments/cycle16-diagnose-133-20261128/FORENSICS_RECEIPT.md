# cycle-16 issue-133 forensics receipt (2026-11-30)

Root cause: fertilizer day-end booking sidecar
`soil_fertilizer_inventory.daily_nitrogen_input_g_n` is absent from the
checkpoint byte stream; the fixed-hour recovery workspace rehydrates the
bundle (soil_biogeochemistry_checkpoint.zig:126 Fertilizer.init, fresh zeroed
buffer) and the owner swap (bundle_reader.swapValidatedIntoLive via
outer_hour_transaction rollback) exchanges it into live, silently discarding
the day's 13.8 g/m2 urea booking (f25fr02 16-05-2002). Midnight audit then
books 0: NitrogenMassBalanceLost +1.379999999995357e1 at hour 38328.

Probe lanes (all audit/runs/ottawa/, stderr gz-verified):
- p133b2  booking exact 0->13.8 at noon hour 38315; buffer 0 + swapped ptr at
          hour-38324 mgas probes.
- p133c   resetDaily / schedule-snapshot restore never fired.
- p133d/e bisect: zeroing inside postScience of hour 38324 (same hour whose
          recovery ladder accepted@20).
- p133f   no legal writer touches the buffer after noon.
- p133g/h/i/j swap localized between after_prepisci (13.8, old ptr) and mgas
          harvest probes (0, new ptr) of hour 38324.
- p133k   same-shape (cell=1 layers=12) scratch Fertilizer.init churn; scratch
          bufptr == post-swap main ptr exactly.
- p133l   init line immediately precedes the SoilPhaseSolverStagnated ladder.
- p133m   immediate-caller stack: soil_biogeochemistry_checkpoint.zig:126
          Fertilizer.init in the recovery read path at the swap hour.

Fix f5288a2: bundle_reader.carryFertilizerDailyBookingSidecar copies the live
buffer into the bundle State before every fertilizer owner swap (both
directions; extent mismatch fatal first). No codec/tolerance/physics change.
Test green + sabotage red; four-way suites RC=0
(/tmp/d35_{full_mod,exe_debug,mod_rs,exe_rs}.log).

Verification lane cycle16-verify-ship133-20261129 (ship133/a __text
8f1d216fb4f0a43512fb): day-136 clean (nitrogen deviation 2.996e-13), 2002
full year published (scene_weather_hours=8760 = abs 43824 natural scene-5
end), 438 recovery-accepted hours on the carry path, zero booking loss.
EXITED 1 two hours into scene 6 on unrelated heat stagnation -> issue-134.
Deck checkpoint 43824 hash-bound in retention-manifest.json (16 artifacts).
