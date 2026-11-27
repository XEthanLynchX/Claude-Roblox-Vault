# Coding Standards

From SCRAPFORGE `docs/process/06-coding-standards.md`, `05-studio-rojo-and-team-create.md` and `.claude/rules/` (server, client-ui, data-tables, profile-and-migrations), solo version. Part of [[Principles/Development Principles]]. This game's own layout and gotchas stay in [[Systems/Conventions]] and [[Handoff]].

SCRAPFORGE's defaults: plain ModuleScripts with strict Luau typing, and few framework layers, so agents and reviewers have less to learn.

## Modules
- `--!strict` at the top of every file. Fix type errors; don't silence them.
- A service or controller is a ModuleScript returning a table with `init()` (wire up, no yielding) and `start()` (begin work). The entry script calls every `init`, then every `start`, in a fixed order.
- No `_G`, no `shared`, no circular requires. Pass dependencies explicitly.
- Pure logic (rolls, scaling, timers, week math) lives in its own shared modules and never touches Roblox services, so it can be unit-tested outside Studio (Lune). Services call into it.
- Names: `PascalCase` modules and types, `camelCase` functions and locals, `UPPER_SNAKE_CASE` constants, `snake_case` data row ids and analytics events.

## Networking and server authority
- The server owns everything with value: takes and damage, chore progress, the wing key, items, coins and purchases. The client owns feel only: input, camera, VFX, sounds.
- The client sends intent ("hide in this locker", "use this gadget here"), never results. Server state is pushed to clients, not polled.
- All remotes are declared in one registry and created by the server. Name them `System_Action` (`Shop_Buy`, `Hiding_Enter`).
- Every handler: check argument types and ranges first, then the rate limit, then the game rule. Log violations; repeat offenders are kicked. Pickups and interactions are distance-checked.
- Never trust teleport data from the client; read server-to-server data from MemoryStore keyed by the reserved server.
- Release the profile session lock before a teleport; retry a failed teleport 3 times, then send the player back to the lobby.
- Purchases are granted only in `ProcessReceipt`, which records the PurchaseId before granting, so a retried receipt never grants twice.
- Time windows use server UTC (`os.time()`), never the client clock.

## Studio and Rojo
- Files are the source of truth for code; Studio is for testing and building the world.
- **Rojo first** (decision 1): write code in `src` and let Rojo sync it. Edit a script in Studio through the MCP only when it's necessary (Rojo isn't running and can't be), then export it back to `src` and check the hashes before the chat ends ([[Systems/Workflow]] → Fallback).
- A script edited only in Studio is overwritten on the next Rojo sync and never reaches Git.
- Use `execute_luau` to set up test state and inspect the game tree, not to change code.
- No scripts inside world pieces: behaviour lives in `src/` and finds pieces by tag (CollectionService).
- Creator Store and Toolbox models get every script stripped before use ([[Systems/Assets]]).
- Any session that edits the place's world says "map changed: yes" in the handoff, and lists what lives only in the place file so it gets saved.

## UI and sound in code
- UI is built as plain Luau that creates instances, not in Studio, so it travels through Rojo and shows up in diffs. No UI framework.
- Screens are built from one component kit only. A screen that needs a new piece adds it to the kit first.
- Colours, fonts, spacing and corner sizes are read from one style module (here `UiTheme`, [[Systems/UI]]). Never type a hex value or font into a screen.
- Sounds play through sound groups (music, effects, UI, voice), pick one of their variations at random and vary playback speed a few percent ([[Principles/UI and Sound#Sound]]).
- Asset IDs live in one module (or Config), never typed into a script.

## Data and flags
- "Updates are data, not code": new items, gadgets, monsters and tuning are rows or fields in Config. Tables hold data only, no functions.
- Every tuning number is a value in `src/shared/Config.luau`. The code reads it.
- Every number matches its design note, unless a decision record says otherwise.
- Row ids are stable, lowercase `snake_case`, and never reused after removal.
- One row per item, sorted by id, trailing commas.
- After changing drop rates, prices or earn rates, run the numbers (a simulation if there is one) and write the before and after in the log.
- Every new system and content drop checks a flag from Config, off by default.
- Robux prices come from `MarketplaceService:GetProductInfo` at runtime.

## Persistence
- Session-locked DataStores (ProfileStore or the game's PlayerData module).
- Every profile stores `schemaVersion`. On load, migrations run in order (v1→v2→v3…) before anything reads the data. Never skipped, never run backwards.
- Changes are additive. Rename or remove a field only through a migration.
- Each migration ships with a test that loads a saved sample of the old format.
- Items are stored as small ids and indexes, never as full stats.
- One profile change per player action: a debit and its grant are written together or not at all.
- Test DataStores can be wiped; live saves never are.

## Performance
- No allocation in per-frame loops; reuse tables and vectors.
- Pool particle emitters and repeated models.
- Every connection has an owner that disconnects it on cleanup.
- Cap active monsters and effects; queue the rest.
- Budgets are checked on real phones, not in Studio ([[Systems/Performance]]).

## Formatting and lint
StyLua formats, Selene lints, luau-lsp type-checks, Lune runs the tests. Set up 2026-11-27 (decision 7): configs in the game repo (`stylua.toml`, `selene.toml`, tools pinned in `aftman.toml`), run with `bash scripts/check.sh`. Details: [[Principles/Testing and Done#On every change]].
- **Format the files you touch.** The old code isn't formatted yet (StyLua would change about 90 of 133 files), so the check only covers `tests/` and Luau files changed in the commit. Touching a file means running `stylua <file>` on it.
- **Types only get better.** luau-lsp reported about 550 problems at setup. `scripts/type-baseline.json` holds the count per file; the check fails if a file gets more. After fixing some, lower the baseline (`python3 scripts/type_ratchet.py .luau-lsp.txt --update`).
