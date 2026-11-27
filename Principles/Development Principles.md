# Development Principles

Copied from the SCRAPFORGE vault (`Github/Scrapforge`: `CLAUDE.md`, `docs/process/`, `docs/build/`, `.claude/rules/`, `docs/templates/`) on 2026-11-27, and changed to fit this game. **This is a solo project**, so everything about a second developer was left out: lanes and ownership, the other dev's reviews and approvals, risk levels that decide who reviews, the shared Team Create place, Discord, the Monday sync, release roles, and the "For <other dev>" parts of handoffs. Ethan's calls on where SCRAPFORGE and this vault disagreed are in [[#Decisions (2026-11-27)]].

How to run a session day to day stays in [[Systems/Workflow]]; these notes are the principles behind it.

## The notes
| Note | Read it when |
| --- | --- |
| [[Principles/Session Loop]] | Every session. The loop Claude follows, and how to write the handoff |
| [[Principles/Build Process]] | Deciding what to build next, prototyping a new feature, writing a brief, changing the design, the first five minutes |
| [[Principles/Coding Standards]] | Writing Luau: layout, server authority, Config, saves, performance |
| [[Principles/Testing and Done]] | The code checks, phone playtests, and before calling anything finished |
| [[Principles/Art Pipeline]] | Anything visual: references, concepts, models, rooms, lighting, review |
| [[Principles/UI and Sound]] | Building screens or adding sounds |
| [[Principles/Templates]] | Issue briefs, plans, handoffs, playtest reports, system notes, decision records |

## The five rules that matter most
1. **The vault and the repo are the memory.** Code, tuning, decisions and handoffs live in Git and in this vault. Anything that only exists in a chat or only in Studio is lost.
2. **Every session starts from the handoff and ends with one.** See [[Principles/Session Loop]].
3. **One feature at a time, one GitHub issue at a time.** Name what it implements, plan it in 15 lines or fewer, finish or hand it off cleanly.
4. **Files are the source of truth for code; Studio is for the world.** Code is written in `src` and Rojo syncs it into Studio.
5. **Nothing is done until it has been seen on a phone** (and on the other devices the game supports).

## Rules every session follows
1. **Server authority.** The client never sends results: takes, chore completion, coins, items or purchases. It sends intent. Every remote is validated and rate-limited.
2. **Nothing random is ever reachable with Robux,** directly or through a currency bought with Robux.
3. **Gameplay numbers live in `src/shared/Config.luau`** (this game's data table), never hard-coded in a script.
4. **Rojo first.** Code is written to `src` and Rojo syncs it into Studio. Editing a script directly in Studio through the MCP is allowed only when it's necessary (Rojo isn't running and can't be), and then the change is exported back to `src` before the chat ends ([[Systems/Workflow]] → Fallback).
5. **Run the code checks before handing work back:** `bash scripts/check.sh` in the game repo ([[Principles/Testing and Done#On every change]]).
6. **The design notes are the spec** ([[Design/Redesign Plan]], [[Design/Decisions]] and the `Design/` notes). If the code has to differ, write the reason down ([[Principles/Build Process#The code has to differ]]) and say so in the handoff.
7. **Every new system and every content drop ships behind a Config flag, off by default.**
8. **Save data changes are additive** and come with a migration and its test.
9. **Robux prices are read from Roblox at runtime** (`MarketplaceService:GetProductInfo`); a number in Config is only a fallback for display.
10. **References are for study.** Take the principle named in the brief's take line and nothing else. Never reproduce a reference's exact shapes, textures, logos, text or audio, and never use a name from another game. Every file someone else made gets a row in the asset log.
11. **Realistic only.** Detailed, realistic models (never low-poly) and LightingStyle = Realistic, always ([[_Index]]).
12. **New features are proven before they're polished:** built inside the real game with stand-ins, then felt in a playtest, then given new art ([[Principles/Build Process#Prototyping new features]]).
13. **Work on `main`, one feature at a time.** Small commits; `main` must always run, so anything unfinished is behind an off flag.

## Decisions (2026-11-27)
Where the SCRAPFORGE principles and this vault disagreed, Ethan picked:

| # | Question | SCRAPFORGE | Decision for this game |
| --- | --- | --- | --- |
| 1 | Editing scripts in Studio | Never; a hook blocks it | **Rojo first:** write to `src`, Rojo syncs. Studio MCP script edits only when necessary, exported to `src` afterwards |
| 2 | Handoffs | One new file per session | **Keep [[Handoff]] (Now) + [[Log]]** |
| 3 | Task board | GitHub Issues | **GitHub Issues** in `XEthanLynchX/5-Wings-Til-Dawn`. [[Tasks]] now only points there; the open items were moved |
| 4 | Grey boxes before art | No art before the prototype gate | **Researched; see [[Principles/Build Process#Prototyping new features]]:** prove a feature in the real game with existing art and stand-ins; grey parts only for layout and logic |
| 5 | Asset style and budgets | Low-poly budgets | **Realistic.** Only Roblox's own limits copied; budgets come from phone measurements ([[Systems/Performance]]) |
| 6 | Lighting to judge art in | A grey-box preset, Technology Future | **Realistic:** judge in the game's own lighting |
| 7 | Code checks | StyLua, Selene, luau-lsp, Lune | **Set up** in the game repo (`scripts/check.sh`, GitHub Actions CI); see [[Principles/Testing and Done#On every change]] |
| 8 | Branches | Never commit to `main` | **Stay on `main`**: solo, one feature at a time |
