# Handoff

Where things stand right now. Update the **Now** section at the end of every session. How to work: [[Systems/Workflow]].

## Now (2026-11-27)
- **2026-11-27 (no game code changed):** SCRAPFORGE's development principles copied into [[Principles/Development Principles]] (solo version, Ethan's decisions applied). Tasks moved to GitHub Issues ([[Tasks]] points there). Code checks set up in the repo: `bash scripts/check.sh` + GitHub Actions CI (Lune tests, StyLua on touched files, luau-lsp type ratchet, Selene report-only). Work stays on `main`.
- **Working through [[Design/Redesign Plan]].** Done: Phase 2 (shared chores; 2-player test still to do), Phase 12 (batteries, `eda1c02` + shake bar `7d97542`; charger hand-out untested), Phase 14 (tool area, grounded tools, trash bag mesh, highlights; `037f6b4`), Phase 3 (eye height, taller Closer with door duck + loom; `880b609`). **Next: Phase 13 (first-person gloved hands)**, then 1 → 6 → 4 → 5 → 7 → 8 → 9 → 15 → 16 → 10 → 11 → 17 → 18.
- **Git (2026-11-12):** on the PC, the merge of the Mac's export with the PC's own 74 unpushed commits is resolved (`3807a9f`): `src` matches Studio byte for byte (digest 61113605). **Ethan must push** (the PC is 75 commits ahead of GitHub), and `git pull` on the Mac before working there. From now on code is written in `src` with Rojo syncing (Rojo first).
- **Before starting a phase:** game repo folder connected, `rojo serve` running with the Studio plugin connected, Studio open (Edit mode).
- **Before ending any chat:** Studio and `src` must match, and the result is committed ([[Systems/Workflow]] → End of every chat).

## Waiting on Ethan
(Each item below is also a GitHub issue, label `waiting-on-ethan`.)
- On each machine: `aftman install` in the repo (adds stylua, selene, luau-lsp, lune), then try `bash scripts/check.sh` (Git Bash on Windows).
- **Save / publish the place:** `ReplicatedStorage.Assets.TrashBag` (Phase 14) exists only in the place file.
- Push to GitHub: everything since `3807a9f` (latest `880b609`).
- Feel test of Phase 3 with a friend: does the standing view feel like a normal height (Config `Characters.EyeLift`), and does the Closer still tower?
- `README.md` shows as modified in the PC repo: line endings only (not Claude's change, left uncommitted).
- A 4-player look at the tool area (all four clips / bays filled); solo only shows one copy.
- A 2-player playtest of shared chores (extra tool copies, list shrinking when someone is taken or leaves).
- New voice lines when phases produce them (uploads are Ethan's).
- Thumbnails: Ethan picks them at launch.

## Where things live
- **Repo:** `8-Wings-Til-Dawn` (GitHub `XEthanLynchX/8-Wings-Til-Dawn`), paths per machine in [[Systems/Workflow]] → Machines. Rojo maps `src/shared`, `src/server`, `src/client` (and `src/lobby/*` via `lobby.project.json`).
- **The map is built at runtime** by `WingBuilder`; nothing in Workspace is the map.
- **Only in the place file (save/publish to keep):** `ReplicatedStorage.Assets` (3D models, incl. `TrashBag` since Phase 14), `ServerStorage.Closer` and other models, `ServerStorage.AssetBackups`, `ServerStorage.__Phase2Backup` (pre-Phase-2 sources; delete after the 2-player test), Lighting properties, MaterialService `School*` variants.

## Known issues (not yet in a phase)
- None beyond the Redesign Plan. Put new ones under the plan's "Found while building" or here.

Older handoff (2026-10-21): [[Archive/Handoff 2026-10-21]].
