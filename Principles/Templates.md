# Templates

From SCRAPFORGE `docs/templates/`, solo version (no lane, reviewer or "For <other dev>" fields). Part of [[Principles/Development Principles]]. Copy the block you need into a task, a note or the handoff.

## Brief
The body of a GitHub issue. The agent that gets this starts with no memory. It knows only its own instructions and this brief. Fill every line; "n/a" is allowed.

```text
Goal: one sentence on what this is for.
Spec: Design/... note(s) and the lines that define it.
References: paths to reference files, each with one line on what to take from it.
  For visual work: 3–5, our own approved pieces of the same stage first, if any.
  main: ... | take: ... | ignore: ...
  avoid: ... | why: ...   (required for visual work)
Style: Systems/UI, Systems/Lighting, Systems/Assets (always, for anything visual or audible), or n/a.
Pipeline: Principles/Art Pipeline for anything visual, or n/a.
In scope: what to build.
Out of scope: what to leave alone.
Budget: triangles, texture size, file length, or screen size limits, or n/a.
Flag: Config flag that gates it, off by default.
Contracts: remotes, save fields or Config names it adds or changes, or none.
Done when: checks Ethan or a playtest can run, one per line.
Deliver: files, a screenshot at phone size, and a side-by-side with the main reference.
```

## Model brief
```text
Model: <name>
Role: what it is in play and how the player sees it (distance, angle, size on screen).
Spec: design note, and the line that describes it.
Silhouette: one sentence. Must not be confused with: <other asset>.
References (3–5; our own approved pieces of the same kind first, if any):
  main:    concepts/<topic>/concept_<subject>_<take>.png | take: ...
  ours:    ... | take: ...   (or "none yet")
  shape:   ... | take: ... | ignore: ...
  surface: ... | take: ...
  avoid:   ... | why: ...   (required)
Style and pipeline: Systems/Assets, Principles/Art Pipeline.
Start tool: Blender | Claude Design model (static, unrigged only) | both, to compare.
Judge in lighting: the game's lighting (LightingStyle Realistic); always also at the lowest graphics quality.
Budget: <triangles> triangles; one <size> texture; one material.
Separate named parts: <Part>, <Part>.
Rig: none | R15 | own rig with <n> bones. Animations: <list>.
Scale: <studs>, shown next to a default avatar.
Steps: Blender: 2–3 silhouettes following the concept, stop for a pick; blockout render,
  stop for approval; then finish. Claude Design: the imported model, checked in Blender and
  rendered from the game's camera at phone size, stop for approval; then finish.
Deliver: turnaround (front, side, back, three-quarter), an in-game phone screenshot beside
  the main reference, triangle count, texture size, the .blend and the export.
Done when: reads in grey at a distance on a phone; inside budget; imports with no warnings;
  every named part exists; the review checklist passes at the lowest graphics quality as
  well as the highest; Ethan approved it beside the main reference on a phone.
```

## UI brief
```text
Job: what the player needs from this screen, in one sentence.
Spec: design note section.
Information, most important first:
  1. ...
  2. ...
Actions: what the player can do here, and how on touch, gamepad and keyboard.
References:
  main:   ... | take: ...
  layout: ... | take: ... | ignore: ...
  avoid:  ... | why: ...
Style: Systems/UI (UiTheme). Kit components only; name any new one this needs.
States: empty, loading, full, error, locked.
Steps: grey wireframe at phone size, then stop for approval. Mock-up, then stop. Then build.
Deliver: screenshots in all three layouts at phone, tablet, desktop and TV sizes, and a
  side-by-side with the main reference.
Done when: the three-layout check passes.
```

## Sound brief
```text
Event: what triggers it, and how often (once a run, or ten times a second).
Spec: design note section.
Job: what the player should know or feel on hearing it.
Reference clip: ... (for Ethan's ear)
Description for the agent: length, layers, character, place in the loudness order.
Source: Creator Store search terms | layers to combine | made for the game.
Variations: how many, and the range of playback speed.
Playback: 2D or 3D; if 3D, how far it carries; which sound group.
Steps: shortlist three to five candidates, then stop for a pick. Then cut, layer, level and wire it in.
Deliver: the file, its length and loudness, a spectrogram, and the event it is wired to.
Done when: Ethan picked it by ear on a phone speaker, and it plays on the right event at the
  right level against the sounds around it.
```

## Plan
```text
Goal:         what will be true when this is done
Issue:        #N
Design:       Design/... notes (section)
Files:        src/...
Contracts:    remotes / save fields / Config names added or changed, or none
Flag:         Config flag (off by default)
Tests:        logic tests; playtest scenario
Risks:        ...
Out of scope: ...
```

## Handoff
For [[Handoff]] → Now and the [[Log]] entry.

```markdown
## YYYY-MM-DD (what this session worked on)
status: done | in-progress | blocked    map changed: yes/no    commits: abc1234

### Summary
Two or three sentences: what the session set out to do and where it ended.

### Done
-

### Not finished
-

### Next steps
1. (start here next session: a file, a test or a command)
2.

### For Ethan
- Picks, uploads, playtests or decisions needed, with file paths. Or "nothing".

### Contracts changed
- Remotes, save fields, Config names. Or "none".

### Checks
compiles ?  playtest ?  self-review ?  phone ?

### Notes
Gotchas, dead ends, questions for the design.
```

## Playtest report
```markdown
# Playtest: topic (YYYY-MM-DD)
kind: scenario | weekly | gate | style-test
tester: Claude | Ethan    place: Studio | test place | live
device: ...    layouts: touch, gamepad, keyboard    result: pass | fail | partial

## Scenario
1.

## Results
| Step | Expected | Actual | Pass |
| --- | --- | --- | --- |
| 1 | | | |

## Performance (when asked)
Studio on a PC: compare with the last run on the same machine, not with phones.
| Measure | Start / idle | Full load or after 5 min | Last run | Change |
| --- | --- | --- | --- | --- |
| Load to character ready (s) | | | | |
| Total memory (MB) | | | | |
| Largest memory tags (MB) | | | | |
| Server heartbeat (ms) | | | | |
| Client frame (ms) | | | | |
| Instances / BaseParts in Workspace | | | | |
| Network send / receive (KB/s) | | | | |
Flags: anything more than 20% worse, memory that keeps climbing, per-frame traffic.

## Bugs
- Severity (blocker / major / minor): description, steps to reproduce, screenshot.

## Output log
Warnings and errors worth keeping.

## Feel notes
Anything that worked but felt wrong: timing, readability on a phone, audio. Agents can't
judge feel, so on a weekly playtest this is the main section.

## Screenshots
Phone-size screenshots, and side-by-sides with the brief's main reference for visual work.
```

## System note
For notes in `Systems/`.

```markdown
# System name
status: planned | building | behind-flag | live    flag: ...    design: [[Design/...]]

One paragraph: what this system does in the game and which design notes it implements.

## Where it lives
| Part | Path |
| --- | --- |
| Server | `src/server/...` |
| Client | `src/client/...` |
| Config | `Config.<Block>` |
| Tests | ... |

## Contracts
- Remotes: `System_Action(args) → result`
- Save fields:
- Config flags and blocks:
- Analytics events:

## How it works
The flow in a few steps. Only what the code doesn't make obvious.

## Differences from the design
None, or links to decision records.

## Tests
What's covered by tests and which playtest scenarios exist.

## Open issues
Links to GitHub issues.
```

## Decision record
For when the code has to differ from the design, or a big process or architecture call.

```markdown
## Decision NNNN: Title (YYYY-MM-DD)
status: proposed | accepted | superseded | folded-into-design

### Context
What forced a decision: the design text, the constraint or problem found, the numbers.

### Decision
What we do instead, stated so someone can check the code against it.

### Consequences
What gets easier, what gets harder, what must change elsewhere.

### Follow-up
- [ ] Update the design note (then status: folded-into-design), or
- [ ] Change the code back when ___
```

## Release note
```markdown
# Release rel-YYYY-MM-DD
## What ships
Player-facing changelog, in plain words.
## Flags turned on
| Flag | When |
| --- | --- |
## Checklist
(the release checklist from Principles/Testing and Done)
## First-hour notes
Numbers and anything odd.
## Rollback
Not needed, or what was rolled back and why.
```
