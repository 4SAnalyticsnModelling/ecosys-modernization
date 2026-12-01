# Cycle-17 issue-134 forensics receipt (2026-11-30)

Probe/forensics lanes (gzipped stderr retained in each lane dir):
- cycle17-p134a/b: escape dump at image_water_ok reject (cell0 water rows;
  rows layout later corrected) -> single fatal cell, P134A reject measured
  against the unchanged production gate.
- cycle17-p134c: budget probe -> reject at iteration 92/100, limiting
  residual 8.153207249964045e-10 m3, limiting block T=264.42 K receipt.
- cycle17-p134d: per-iteration rows trail -> bit-identical fixed point
  (iters 64..92), R0 == R2 == +8.153207249964045e-10.
- cycle17-p134e/e2: legacy vhcp/hflf1 quantities -> bulk legacy relaxation
  overshoots closure 1e3x (SEAM-A bulk REJECTED by receipt).
- cycle17-p134f: Anderson accelerated_norm 8442.8 vs norm 8118.5 (4% worse,
  flat across seeds) -> true fixed point, not a 2-cycle.
- cycle17-p134g / p134ha: S3 escape-closure experiments (closeT and no-closeT
  variants) -> re-screen residual [7.278419903478735e-5, 0,
  -7.240053187031106e-5, 2.1366604077187414e-7, -2.1366604077187467e-7]
  identical -> S3 closed by measurement (deep-dive impossibility proof
  p138t_table.txt).
- cycle17-d36smoke1/2: S1 smoke attempt vs ship133 journal ->
  OutputReplayRecordMismatch receipts quantifying the known-parity-drift
  (soil_or_eco carbon 2.4e-4 rel at hour 43825).
- cycle17-d36s3smoke: S3 v1 engine on deck (43825 replay green, escape fatal
  preserved at 43826).
- cycle17-d36s1smoke3: first S1 production attempt (UntrackedExistingOutputFile
  guard, scene-06 partial outputs archived to
  .tmp/cycle171/scene06-ship133-outputs/, see decisions D-36 LANE HYGIENE).

Acceptance lane (NOT forensics; retained live):
- cycle17-d36s1smoke4-20261130: ship134/a-identical engine resumed at 43824,
  crossed 43826 clean, 125 scene-6 day-lines, frontier 46847 -> issue-135.

Engines: .tmp/cycle171/ship134/{a,b} (__text 5b4ad757e4c6253ee992 == lane
engine /tmp/d36s1_final).
