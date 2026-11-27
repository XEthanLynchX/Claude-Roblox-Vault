# Testing and Done

From SCRAPFORGE `docs/process/07-testing-and-qa.md`, `09-release-process.md` and `10-definition-of-done.md`, solo version. Part of [[Principles/Development Principles]].

## On every change
| Check | How | Required for |
| --- | --- | --- |
| Code checks | `bash scripts/check.sh` in the game repo (below). GitHub Actions runs the same on every push | Every change |
| Runs | Studio playtest with no new script errors | Every change |
| Unit tests and simulations | Lune tests in `tests/` | Logic with numbers or rules |
| Diff review | Self-review with the roblox-dev reviewer | Every code change |
| Playtest | The scenario from the plan, in Studio | Gameplay changes |
| Three input layouts | Device and Controller Emulator | UI changes |
| Colourblind filters | Studio's colourblind preview | New screens, monsters, VFX |
| Side-by-side at phone size | Screenshot beside the brief's main reference | Visual work |
| Grey and lowest quality | Scene in greyscale; Studio at the lowest graphics quality | New monsters, rooms, VFX, lighting |
| By ear on a phone speaker | Ethan | Sound |
| Seen on a phone | Ethan ([[#Testing on a phone]]) | Everything before it's called done |

A failing check means the task isn't done.

**`scripts/check.sh`** (set up 2026-11-27; tools pinned in `aftman.toml`, install once with `aftman install`):
1. **Tests:** `lune run tests/run` runs every `tests/*.spec.luau`. `tests/lib/loadModule.luau` loads a pure module from `src` outside Studio (Roblox datatypes like Color3 work; game services don't). First spec: `config.spec.luau` (numbers finite, chore counts, coin prices, coin-pack value ladder, unique shop keys).
2. **Format:** `stylua --check` on `tests/` and the Luau files changed since the last commit.
3. **Types:** `luau-lsp analyze` with a ratchet: no file may get more problems than `scripts/type-baseline.json` allows.
4. **Lint:** `selene src`, report only for now (its findings aren't counted yet). Run `selene generate-roblox-std` once per machine.

On Windows run it in Git Bash. It needs `python3` (already used by `tools/`).

## What gets a test
Anything with numbers or rules that can be wrong without anyone seeing it:
- random rolls: weights sum to 100%, the same seed gives the same result
- scaling formulas (difficulty per wing, timers per player count)
- economy income and costs: coins earned per run against prices
- time windows at exact boundaries, and claim idempotency (claiming twice gives once)
- every save migration, against a stored sample of the old format

## Playtest scenarios
Write a numbered scenario in the plan, run it, and write the report ([[Principles/Templates#Playtest report]]). Example:
1. Start a shift in wing 1, solo.
2. Hide in a locker; dev `closer_check`; fail the skill check on purpose.
3. Expect the take, the black screen, then the cams.
4. Check the output log for warnings.

## Weekly phone playtest
Every week, play the current build on a phone for 20 minutes and write down what felt wrong. Feel notes count most: a scare that works on paper but doesn't land is a finding. Anything that needs fixing becomes a GitHub issue.

Agents can't judge feel, can't watch video and can't hear. This playtest, and the phone check at the end of every task, are where those calls get made.

## Testing on a phone
Studio's Device Emulator checks layouts and input for every device type, but it runs at the PC's speed and uses mouse clicks for touches. Frame rate, memory, touch feel and mobile networks are only real on a phone.
1. **Put the build in a playable place** (publish to a private test place or the private game).
2. **Open it on the phone** in the Roblox app.
3. **Play and watch:**
   - feel: touch controls, whether thumbs cover what matters, touch targets of at least 44 × 44 points (Apple) / 48 × 48 dp (Android)
   - frame rate, memory and errors: the Developer Console (`/console` in chat)
   - once on mobile data as well as Wi-Fi
4. **Write it down** (the playtest report's Performance table for the phone's numbers; see [[Systems/Performance]]).

When: at the end of every task players see or feel, and on every device below at each gate. The low-end Android comes first: frame rate problems show there.

## Device matrix
One low-end Android, one mid-range Android, an older iPhone, a PC, and a controller on PC and on a console. Before every release.

## Smoke test (every release)
Join, the lobby to shift teleport, a full shift, a take, the cams after death, a revive, a purchase in test mode, leaving and rejoining (coins saved), dawn back to the lobby; plus a save-migration test if saves changed. Then one full run on a phone.

## Release checklist
Copy it into the release note and tick it off.
1. [ ] **Freeze.** Before a content drop, fixes only.
2. [ ] **Tag** the commit being shipped: `rel-YYYY-MM-DD`.
3. [ ] **Build.** Sync the tagged `src/` into the place with Rojo; save the place.
4. [ ] **Test place.** Publish to a private test place first.
5. [ ] **Smoke test** there (above); one full run on a phone.
6. [ ] **Live.** Publish the same build. New content stays behind its flag.
7. [ ] **Restart outdated servers** with a delay, so runs can finish.
8. [ ] **Flag on** at the announced time.
9. [ ] **Watch the first hour:** error rate, crashes, session length.
10. [ ] **Announce:** changelog, in-game notice. Tease drops a few days before.

**If something goes wrong**
| Problem | First move |
| --- | --- |
| New feature misbehaves | Turn its flag off. No restart needed |
| Bad build | Republish the previous tag and restart outdated servers |
| Exploit or duplication | Kill switch for that system; ban |
| Corrupted saves | Turn off the system that wrote them; restore affected profiles |

Hotfix: start from the release tag, fix, tag `rel-YYYY-MM-DD.1`, same checklist from step 3.

## Bugs
- A bug found in a playtest becomes a GitHub issue (label `bug`), linked to the playtest report.
- A duplication, currency or data-loss bug blocks the release and is fixed before new work.

## Definition of done
A task is done when all of these are true. Claude checks this list before calling a task done in the handoff.

**Spec**
- [ ] It does what the linked design note says, or a decision record explains the difference.
- [ ] Every tuning number is in Config and matches the design note.

**Safety**
- [ ] The server owns every value; remotes are validated, typed and rate-limited.
- [ ] Nothing random is reachable with Robux.
- [ ] It is behind a Config flag that is off by default.
- [ ] Save changes have a migration and a test.

**Checks**
- [ ] `bash scripts/check.sh` passes ([[#On every change]]).
- [ ] The self-review's findings are fixed or answered.
- [ ] Gameplay change: playtested, report written.
- [ ] UI change: the three-layout check passes, with screenshots in all three layouts (touch, gamepad, keyboard and mouse).
- [ ] Visual work: a screenshot at phone size next to the brief's main reference; inside the brief's budget; reads in grey from a distance.
- [ ] Sound: it plays in the game at the right moment and volume, not just in a file, and Ethan picked it by ear on a phone speaker.
- [ ] Seen on a phone by Ethan. Nothing is done until it has been.
- [ ] A playtest note is filed if it changes how the game plays.

**Docs**
- [ ] The system note in `Systems/` is current.
- [ ] Approved visual result: its screenshot is kept with a NOTES row.
- [ ] Every outside file has a row in the asset log, and nothing from another game is in it.
- [ ] Contracts changed (remotes, save fields, Config names) are listed in the handoff.
- [ ] Committed to `main` with `Closes #N` (Ethan pushes); [[Log]] entry written; the Redesign Plan tracker ticked if it was a phase.

A task that is committed but still behind an off flag is done as code. It ships when the release turns the flag on.
