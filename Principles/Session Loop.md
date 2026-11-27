# Session Loop

From SCRAPFORGE `docs/process/02-session-protocol.md`, `03-handoffs.md` and `04-git-workflow.md`, solo version. Part of [[Principles/Development Principles]].

Every Claude session on the game runs this loop, so it is the same every time without anyone repeating it.

```mermaid
flowchart TD
  A["1. Start<br/>read the index + handoff"] --> B["2. Orient<br/>one task, its design notes"]
  B --> C["3. Brief and plan<br/>plan in 15 lines"]
  C --> E["4. Build<br/>visual work: variants, then a pick"]
  E --> F["5. Verify<br/>checks, playtest, self-review,<br/>seen on a phone"]
  F -->|fails| E
  F --> G["6. Document<br/>system note, decision, playtest"]
  G --> H["7. Handoff<br/>commit + push"]
```

## 1. Start
- Read [[_Index]] → [[Handoff]] → the newest [[Log]] entry, then run the session-start checklist in [[Systems/Workflow]] (machine, folders, Studio, Rojo, git).
- First reply: summarize in 8 lines or fewer: what the last session did, its "Next" step, anything waiting on Ethan, open issues labelled `waiting-on-ethan`, and any uncommitted or unpushed work in the game repo.

## 2. Orient
Agree on **one task**: one GitHub issue. Usually it is the handoff's "Next" step or the next Redesign Plan phase in the suggested order ([[Design/Redesign Plan]]). Then:
- Name the design note(s) it implements (`Design/…`) and read them.
- Read the system note in `Systems/` if the system already exists.
- Read the principles note for the kind of work: [[Principles/Art Pipeline]], [[Principles/UI and Sound]]. Anything visual or audible also loads the game's look ([[Systems/UI]], [[Systems/Lighting]], [[Systems/Assets]]).
- Check the task fits the current phase ([[Principles/Build Process]]). Work from a later phase needs a reason in the plan. No polish before a gate.
- Claim it: comment on the issue that work started (and assign it to Ethan).

## 3. Brief and plan
**The brief** is the issue's body, written from [[Principles/Templates#Brief]]. A subagent starts with no memory: it knows only what the brief gives it, and a vague brief is the usual reason for a wrong result. If a line is missing, fill it with Ethan before building. For visual and audio work that means three to five references, one marked main, each with a take and an ignore line; the budget; and what to deliver.

**The plan.** 15 lines or fewer, in the chat:

```text
Goal:         what will be true when this is done
Design:       Design/Redesign Plan.md (Phase N), Systems/Chores.md
Files:        src/server/..., src/shared/Config.luau, ...
Contracts:    new remote Hiding_Enter(lockerId) → none / list them
Flag:         Config flag name (off by default)
Tests:        pure-logic tests; playtest: the scenario to run
Risks:        what could break (saves, purchases, other systems)
Out of scope: what's left for the next task
```

Anything that touches saves, Robux, purchases, coins or grants gets extra care: say so in the plan and test it twice.

## 4. Build
- The main session is the **lead**: it plans, splits the work and merges results. When it hands work to a subagent, it hands over the whole brief.
- **Visual work runs in stops** ([[Principles/Art Pipeline]]): 2–3 rough variants (silhouettes, wireframes, a sound shortlist), stop, Ethan picks one before any is finished. Models stop again at the blockout; UI at the mock-up. A pick Ethan can't make this session goes in the handoff with the file paths.
- **What agents can't judge:** feel (is the scare scary? does the chase feel fair?), video (they read frames, not clips) and sound (they can measure it, not hear it). Those calls are Ethan's, on a phone.
- Commit small and often. Push at every natural stopping point.
- If the work turns out bigger than planned: stop, re-plan, and split it into another task rather than letting it grow.

## 5. Verify
A failing check means the task is not done ([[Principles/Testing and Done]]):
1. The code checks: `bash scripts/check.sh` ([[Principles/Testing and Done#On every change]]).
2. Playtest the scenario from the plan in Studio.
3. UI changes: the three-layout check ([[Principles/UI and Sound#The three-layout check]]).
4. Visual work: a screenshot at phone size beside the brief's main reference, same size. Sound: it plays in the game at the right moment and volume, checked by ear on a phone speaker.
5. Self-review the diff (the roblox-dev reviewer agent); fix or answer each finding.
6. Ethan looks at it on a phone. Nothing is done until it has been seen on one.

## 6. Document
- Create or update the system note in `Systems/` ([[Principles/Templates#System note]]): what exists, where, which remotes, flags and tests.
- If the code differs from the design notes, write it down ([[Principles/Build Process#The code has to differ]]).
- Playtest reports: in the vault (see [[Principles/Testing and Done]]).
- An approved visual result: its screenshot is kept as "our own" reference ([[Principles/Art Pipeline#What is kept with approved work]]).
- Any file someone else made: a row in the asset log.

## 7. Handoff
- **Every session ends with a handoff**, including 10-minute sessions, review sessions and sessions where nothing worked ("tried X, it failed because Y" is the most useful handoff there is).
- **Studio and `src` match** before the last reply ([[Systems/Workflow]] → End of every chat).
- **Nothing stays uncommitted.** The device shell has no GitHub login, so Ethan pushes; the handoff says what's waiting to be pushed.
- Close or update the issue: `Closes #N` in the commit message closes it when Ethan pushes.

## Handoffs
A handoff is the note a session leaves for the next one. It is the only way a new Claude session knows what happened. In this vault it is [[Handoff]] → Now (current state) plus a [[Log]] entry (decision 2 in [[Principles/Development Principles#Decisions (2026-11-27)]]). Format: [[Principles/Templates#Handoff]]. Keep the session's part under about 60 lines.

**Good handoffs**
- "Next steps" step 1 is exactly where the next session starts: a file, a test, a command. "Continue the Closer" is not a step.
- "For Ethan" names what Claude needs from him (a pick, an upload, a playtest, a decision), or says "nothing".
- Visual or sound variants waiting for a pick are listed with their file paths. Stopping for a pick is not "blocked"; the pick is the next step.
- Failures are recorded: what was tried and why it didn't work.
- Contracts changed (remotes, save fields, Config names) are listed every time.
- Facts, not narration. The diff already shows the code.

## Other kinds of session
The same start and handoff apply; the middle differs.

| Session | Middle steps |
| --- | --- |
| **Design** | Change the `Design/` note first ([[Principles/Build Process#The design changes]]), then the code |
| **Playtest** | Run a numbered scenario list; write a report; bugs become GitHub issues (label `bug`) |
| **World building** | Build in Studio; set "map changed: yes" in the handoff; say what to save in the place file |
| **Release** | Follow [[Principles/Testing and Done#Release checklist]] |
| **References** | Capture, cut video into frame sheets, name files `game_subject_what-to-take`, a NOTES row per file ([[Principles/Art Pipeline#References]]) |
| **Style test** | One scene at final quality, 2–3 variants each, compared on a phone; Ethan signs off and the look is written down |
| **Phone playtest** | 20 minutes of the current build on a phone; one note with what felt wrong |

## Git
- Commits: Conventional Commits, `type(scope): summary`, imperative, 72 characters or fewer. Scope = the system (`closer`, `hiding`, `chores`, `shop`, `lobby`, `ui`, `audio`, `map`, `data`, `docs`...). Types: `feat fix data refactor test docs chore`.
- Reference the issue: `Refs #12` while working, `Closes #12` in the commit that finishes it.
- **Everything is committed to `main`** (solo, one feature at a time; decision 8). Commit small and often.
- `main` must always run: anything unfinished is behind a flag that is off.
- Keep a change reviewable: under about 400 changed lines of code (Config values don't count). Split bigger work.
- Releases are tagged commits: `rel-YYYY-MM-DD` (hotfixes `.1`, `.2`).
