deck retained in place: .tmp/cycle121/v19-deck (gitignored working state, do not delete)
engine: ship132/a file sha256 d9437b32e17f55b8251694b19dfef7991ae1d58ca4f23ad0fcfc04971b86e0f7 (build repro: tree 19b4deb, zig build-exe -O ReleaseSafe --dep ecosys_ng -Mroot=src/ecosys_ng.zig -Mecosys_ng=src/module_index.zig, __text b4fe335933680f09fa91)
checkpoint target: restart.manifest -> 38184 (9 bins at .tmp/cycle121/v19-deck/*.bin)
journals: 143 rotated .ecosys-output-hour-*.bin in runottawa_output_files/
resume recipe: project.sh exec --cwd .tmp/cycle121/v19-deck --out audit/runs/ottawa/<UNIQUE> ./ecosys_ng runottawa
failure frontier: 38328 (issue-133)
recorded: 2026-11-28 (cycle 15 close)
