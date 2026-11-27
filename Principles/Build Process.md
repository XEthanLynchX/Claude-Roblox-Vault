# Build Process

From SCRAPFORGE `docs/build/01-build-process.md`, `03-how-a-task-runs.md`, `10-first-five-minutes.md` and `docs/process/08-design-changes-and-adrs.md`, solo version. Part of [[Principles/Development Principles]].

Build the smallest playable thing, test it on a phone, and widen only when it passes its gate. The design notes are the spec; this is the order of work.

## Phases and gates
Every phase ends at a gate, and the next phase doesn't start until the gate passes. SCRAPFORGE's phases (adapt them to whatever is being built next, a whole new mode or a big redesign):

| Phase | What gets built | Gate before the next phase |
| --- | --- | --- |
| 1. Prototype | The core of it in grey boxes, with touch controls | It feels good on real phones |
| 2. Vertical slice | One complete stretch at real quality: first real art, UI and sound | Half of testers start a second run unasked; first sessions run long enough |
| 3. Content | The rest of the content, then the shop, then the other input layouts | All of it works and no exploit is open |
| 4. Closed test | Fixes from a group of testers | Testers come back the next day; no data-loss bug |
| 5. Open release | Tuning from real traffic; icon, thumbnails and trailer | The launch numbers hold for a week |

Estimates are guesses. Re-plan after the prototype, which is the first real measure of speed. If a phase runs long, cut scope and add the rest later in updates.

## Style track
Grey boxes first on purpose: art made before the gameplay feels right is art you may throw away. But the look can be settled in parallel, because it doesn't touch the build.

| Step | What happens | Output |
| --- | --- | --- |
| 1. Collect | Gather the references ([[Principles/Art Pipeline#References]]) | Reference folders filled and indexed |
| 2. Style test | Build one of each thing at final quality (for SCRAPFORGE: a gun, an enemy, a room corner, a HUD mock-up, a loot drop with its sound) | One test scene in Studio |
| 3. Pick | Compare 2–3 variants of each on a phone and choose | Decisions written into the style notes |
| 4. Lock | The style notes become the rules every art and UI task loads | [[Systems/UI]], [[Systems/Lighting]], [[Systems/Assets]] |

Game studios call step 2 a **beautiful corner**: a tiny piece of the game finished to shipping quality, so every later asset has something to match. It is the cheapest point to change the look. Later, a style change means redoing everything.

## Weekly rhythm
- **Start of the week:** pick the week's issues from the current phase and make sure each one's body is a full brief.
- **During the week:** build, check, commit.
- **End of the week:** play the build on a phone for 20 minutes. Write down what felt wrong.
- **When a number changes:** change it in Config and in the design note the same day, so the note stays the spec.

## Rules that keep it honest
- No new art for a feature before its prototype gate passes ([[#Prototyping new features]]).
- No polish before a gate. A phase is done when its gate passes, not when it looks finished.
- Every number lives in Config. Every system has an off switch.
- Nothing is "done" until it has been seen on a phone.

## How one task runs
1. **Brief.** Ethan, or the lead session, writes a short brief ([[Principles/Templates#Brief]]).
2. **Plan.** The lead session replies with a plan. Ethan approves anything bigger than one system.
3. **Build.** For anything visual, 2–3 rough variants first; Ethan picks one before any is finished.
4. **Check.** Play it in Studio and take screenshots. Self-review the diff against these principles.
5. **Ship.** Ethan looks at it on a phone, then it's committed to `main` with `Closes #N`, and logged.

## Prototyping new features
Decision 4 ([[Principles/Development Principles#Decisions (2026-11-27)]]). SCRAPFORGE bans art until a prototype gate because it started from nothing. This game already has realistic art, lighting and sound, so the rule was researched (2026-11-27) and adapted.

**What the research says**
- Grey boxes are the right tool for questions of logic and layout: does the mechanic work, routes, distances, line of sight, timings. Fine for Claude's and Ethan's own tests. ([Unity, 2026](https://unity.com/blog/placeholder-asset-problem); [Video Game Workshop](https://videogameworkshop.substack.com/p/greybox-your-game))
- Placeholder art skews feel feedback: playtesters can't always separate how it looks from how it plays, so a stiff-looking prototype gets called stiff even when the code is the same. The fix is a "visual minimum": recognisable silhouettes, contrast between threats and the background, and basic material differences. ([Unity, 2026](https://unity.com/blog/placeholder-asset-problem))
- Horror depends on atmosphere: developers report the scares only came alive once audio, lighting and animation went in. A scare can't be judged in grey. ([Game Developer](https://www.gamedeveloper.com/design/exploiting-fear-to-create-good-horror-games))
- Still: gameplay first, no polish before the fun is proven. ([Wayline](https://www.wayline.io/blog/shiny-art-unfinished-gameplay))
- Roblox Configs change live values without republishing; Experiments (A/B tests) need a real audience: Roblox suggests games under about 500 daily players grow first and gather written feedback instead. ([Roblox DevForum](https://devforum.roblox.com/t/live-now-use-configs-and-experiments-to-grow-your-game-faster/4051385))

**The rule for this game**
1. **Build it inside the real game:** the real wing, LightingStyle Realistic, the real sounds. No separate grey test place for anything judged by feel.
2. **Stand-ins come from what already exists:** an existing approved model, the closest existing sound, an existing animation clip. A stand-in still meets the visual minimum (reads as what it is, stands out from the wall behind it). Plain grey parts only for things nobody judges by feel: trigger zones, route and layout blockouts, debug markers.
3. **The gate:** the feature feels good in a playtest (solo first; with a friend when it's co-op) and Ethan says so. Only then is new bespoke art, sound or animation made for it, through [[Principles/Art Pipeline]] (realistic, never low-poly).
4. **Behind a Config flag, off by default,** so a half-proven feature can sit in `main` safely.
5. **Tune numbers live** where it helps (Roblox Configs); **A/B Experiments** only once the game has around 500+ daily players.
6. **No polish before the gate:** no VFX passes, no custom meshes, no final voice lines until it plays well.

## The brief
An agent starts with no memory of earlier conversations. It knows only its own instructions and what the brief gives it. A vague brief is the usual reason for a wrong result.

## What agents can't judge
- **Feel.** An agent can match a number, a layout or a picture. It can't tell you whether a scare lands or a chase is fun. Ethan decides that on a phone.
- **Video.** Agents read images, not video. Every video reference is turned into frames first ([[Principles/Art Pipeline#Turning video into frames]]).
- **Taste.** Given no reference, an agent makes the average of everything it has seen. Given three good references and one sentence each, it makes something specific.

## The design changes
The design notes in `Design/` (with [[Design/Decisions]] as the list of settled calls) are the spec.
1. **Propose** the change in a chat or a note. Any closed decision can be reopened.
2. **Decide** it (Ethan).
3. **Write it down first** in the design note and [[Design/Decisions]], with the date. Then change the code.
4. List the systems that no longer match the design in the handoff, so they become tasks.

A design note that drifts from what was decided is worse than no note.

## A number changes in playtesting
Change it in `Config.luau` and in the design note the same day. Several numbers from one playtest can be written down together.

## The code has to differ
Sometimes the design can't be built as written: an engine limit, a performance budget, a contradiction found while building. Then:
1. Build what works, and write a decision record ([[Principles/Templates#Decision record]]): in [[Design/Decisions]] or as its own note.
2. Say so in the handoff ("Differs from the design: see …").
3. Either the design note is updated to match, or the code changes back later. A decision record is never the permanent home of a design decision.

Decision records also hold big process or architecture decisions the design notes don't cover.

## Known issues and open questions
Contradictions found in the design are fixed through a design change, not in code. Unresolved questions stay in the design notes; when one blocks a task, say so in the handoff.

## The first five minutes
No other five minutes matter as much, because Roblox counts players who leave in the first 60 seconds against the game. SCRAPFORGE's rules for its opening:

**Before the player has control**
- Replace Roblox's loading screen (a screen in ReplicatedFirst plus `RemoveDefaultLoadingScreen()`). It shows the game's premise, not tips or lore.
- It lasts as long as loading takes and no longer: leave the moment the first area is ready.
- Load only what the first ten seconds need first; everything else loads while the player is already playing.

**Rules for the opening**
- Nothing to read and nothing to dismiss before the first action.
- No cutscene before the player has control. Anything cinematic comes later, can be skipped, and stays short.
- No store, pass, currency counters, daily rewards or pop-ups in the first session; unlock them over time.
- The HUD starts almost empty. Each element appears when its lesson arrives.
- Every lesson is a thing in the world (a gap teaches the jump). Half-Life 2's invisible tutorial is the classic study.
- Show the whole premise in the first seconds with no text, and build that one moment once and well.
- Keep the first area cheap to load.

**The five frames that have to be right.** Mock the key moments of the opening as stills before building the rest. Take a screenshot of each in the grey box and mark up what will be there. Later, rebuild them as finished frames; they double as the icon and thumbnails.

**Measure it.** Funnel events for every step of the first session, plus two timings on the weakest phone: join to control, and control to first meaningful action.
