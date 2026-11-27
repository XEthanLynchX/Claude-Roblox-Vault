# Art Pipeline

From SCRAPFORGE `docs/process/13-art-pipeline.md`, `12-storing-references.md`, `docs/build/04-reference-pack.md`, `07-models.md`, `12-rules-for-references.md` and `.claude/rules/art-and-references.md`, solo version. Part of [[Principles/Development Principles]]. This game's own asset rules ([[Systems/Assets]]: never low-poly, Toolbox safety, `glb_colorize.py`) come first.

How every visual piece (rooms, props, monsters, effects) goes from an idea to an approved asset, built by agents and judged by a person. The goal is **high quality and consistency**: the fortieth asset must look like it belongs with the first.

The biggest risk with AI-built art is style drift: shapes, materials and detail slowly wander apart across a set of assets. The pipeline answers it in six layers.

| Layer | What holds it |
| --- | --- |
| Authority | Ethan makes the final call on the look. Agents never approve; approval is Ethan's words to the lead session |
| Rules | The style notes, with exact values ([[Systems/UI]], [[Systems/Lighting]], [[Systems/Assets]]) |
| Targets | One reference library, our own approved work first |
| Guardrails | Pictures of what not to do, each with the reason (an `avoid/` folder) |
| Building blocks | Kits on a grid, shared textures, one material library |
| Checks | The same checklist at every stop, for the agent and for Ethan |

## The pipeline
| Step | Who | Output | Stop |
| --- | --- | --- | --- |
| 1. References | Ethan | Files in a reference folder, one NOTES row each with a **take** and an **ignore** line | |
| 2. Concept | Ethan or the lead session (Claude Design) | 2–3 variants ([[#Concept rules]]) | **Pick one** |
| 3. Target | Lead session | Picked concept saved as `concepts/<topic>/concept_<subject>_<take>.png`, its prompt in NOTES | |
| 4. Brief | Lead session | Sizes, budget, the concept as main reference, 3–5 references (our own first), an `avoid:` line, the lighting to judge in, the start tool | |
| 5a. Model (meshes) | Agent (Blender MCP), or a Claude Design model as the start | Mesh exported | See [[#Stops for a model]] |
| 5b. Rooms and placement | Agent (Studio MCP) | 2–3 rough layouts, then a draft | **Pick a layout; approve the draft** |
| 6. Feedback | Ethan | A paintover ([[#Paintover feedback]]) | Repeat 5 until right |
| 7. Final check | Ethan | Phone screenshot beside the main reference and the closest approved piece, in the brief's lighting, checklist filled in | **Approve** |
| 8. Lock in | Lead session | Approved screenshot kept with its brief and prompt; mesh imported ([[#Importing into Studio]]) | |

## Concept rules
A concept image is the target for the build, never the shipped asset.
- **Clean and clear.** Painterly or moody concepts drift more when turned into 3D; clear shapes and readable silhouettes convert best.
- **2–3 variants**, same camera, same scale, plain background, a default character for scale.
- **Feed it the rules:** the style notes that apply, the main references and the closest approved pieces. Never another game's names, logos or exact shapes.
- **Save the prompt** with the picked concept, so the next concept starts from it.
- A concept that only works with lighting or effects the game can't show on a phone is rejected at step 2.
- Agents can't open Claude Design. Ethan or the lead session makes the concept and saves the files where agents can read them.

## Which tool starts the model
| Piece | Starts in | Why |
| --- | --- | --- |
| Anything rigged or animated: characters, monsters, anything with bones | **Blender** | Rigging, skinning and the skeleton are far easier to control there, and the rig has to meet Roblox's limits |
| Static, unrigged pieces: props, furniture, kit pieces, set dressing | **A Claude Design model**, finished in Blender when needed | Fast to iterate; VFX are added afterwards in Studio |
| Unsure | **Blender** | The default |

A Claude Design model is a starting mesh, not an approved one: bring it into Blender and check it like any other mesh (budget, one material and one UV set, closed geometry, the named parts the code needs, the import settings).

**Switching to Blender:** at any stop, when the Claude Design version doesn't look right after two rounds of feedback, or simply because Blender looks better. The picked concept stays the target.

**Deciding which is better:** for the first few pieces of each kind, make it both ways from the same concept, compare on a phone with the same checklist, and pick. Once one tool clearly wins for a kind of piece, it becomes that kind's default.

## Stops for a model
1. **Silhouettes.** Black shapes on white (2–3 when a concept is picked, 6–10 without one). Pick one. For a monster, check it beside every other monster at the same scale.
2. **Blockout.** Simple shapes only, rendered from the game's camera at phone size. Approve proportions here, while changes are cheap.
3. **Final mesh.** Clean shapes, inside the budget. Parts the code needs are separate and named.
4. **Texture.** Unwrap, one texture sized to the object.
5. **Rig and animate**, if it moves.
6. **Export and import.** .fbx or .glb into Studio through the 3D Importer.
7. **Check in the game.** In the game's lighting, at phone size, beside the approved pieces, near and far.
8. **Hand back.** Turnaround renders, an in-game screenshot beside the main reference, the triangle count and texture size.

Steps 1 and 2 are where you steer. A wrong silhouette caught at step 1 costs a minute; caught at step 7 it costs the whole asset.

With a Claude Design start, the concept pick replaces the silhouette pick, and the imported model (checked in Blender, rendered from the game's camera at phone size) replaces the blockout.

## Roblox's limits
| Limit | Value |
| --- | --- |
| Triangles per mesh | 20,000 at most |
| Bones affecting one vertex | 4 at most |
| Rig | Root bone at 0, 0, 0. Every bone at scale 1 and rotation 0 |
| Animations per exported file | One. Export each animation as its own file |
| Geometry | Closed, with no holes and no zero-thickness faces. Quads preferred |
| Texture size | Up to 4096 × 4096. Roblox suggests 256 for a 5-stud object, 512 for 10 studs, 1024 for 20 studs |
| Texture maps | Colour, normal (OpenGL), roughness, metalness, emissive mask |
| Materials and UVs | One material per mesh, one UV set, every UV inside 0–1 |
| Import formats | .fbx, .gltf, .obj (the first two carry rigs, animations, textures and vertex colours) |

Set a triangle and texture budget per kind of asset in the brief, and measure it on real phones: a phone has to draw every monster, player and room at once. (SCRAPFORGE's own numbers were for a low-poly style and were not copied: this game is realistic only, decision 5. Measured budgets go in [[Systems/Performance]].)

## Importing into Studio
Settings worth choosing on purpose:
- **Scale Unit:** match what Blender exported, then check the result against an avatar.
- **World Forward and World Up:** set once, write them down, never change them.
- **Anchored:** on for scenery, off for anything rigged.
- **Merge Meshes:** off, so named parts stay separate.
- **Upload to Roblox:** off while testing, so the inventory doesn't fill with rejects.

Read the warning and error marks in the import preview. A red mark for a missing texture is the common one.

## Rigs and animation
- Anything worn uses the standard R15 skeleton, so every animation is shared.
- Monsters get rigs of their own with as few bones as they need.
- Motion comes from: keyed by hand in Blender or Studio's Animation Editor; Mixamo (read Adobe's terms before shipping, expect work to fit R15); Quaternius's Universal Animation Library (CC0).
- The reference for every animation is a burst sheet at 15 frames a second with the frame rate in its name.

## Building blocks
Consistency is built into the pieces, not only checked afterwards.
- **Kits on one grid.** Rooms are assembled from a kit of pieces (wall, corner, floor, doorway, pillar...), connector piece first and never changed. A new shape becomes a kit piece first.
- **What the grid covers:** pieces that must snap together. Props sit on a smaller step of the same grid. Natural pieces are placed by eye.
- **Shared textures.** One texture per kit, so detail and texel density match.
- **One material library.** No asset brings its own material.
- **One palette.** Colours come from the style notes.
- **A variation layer.** Kits alone look repetitive and too clean. Wear, grime, decals and set dressing break it up, from the same approved set.

## Lighting
Lighting is part of the style: it changes how colours look, whether monsters and objectives stand out, and how shapes read. Decide it in layers.

| Layer | What it is |
| --- | --- |
| **Rules** | One strong light direction per room; monsters lighter or darker than the wall behind them; what the player must find is the brightest thing; one consistent colour for danger |
| **Colour script** | One rough sheet: each area's mood and main light colours |
| **Base light** | The overall Lighting, Atmosphere, Sky and post effects |
| **Area presets** | The exact lighting of one kind of area, as changes from the base light, kept as data and reused by every area of that kind |

Lighting is applied from data, not hand-saved per place. A new area uses an existing preset of its kind; only a new kind of area gets a new one.

**Judging art:** judge in the game's real lighting (here LightingStyle = Realistic, [[Systems/Lighting]]), and always also at Studio's lowest graphics quality.

## Review checklists
The agent fills in the checklist at every stop; Ethan approves against the same list. Each item is pass or fail with a screenshot or a number. Skip an item only when the thing it checks doesn't exist yet, and say so.

**Every visual piece**
- Silhouette reads in solid black at phone size.
- Colours only from the palette.
- Materials only from the material library.
- Matches the closest approved piece in detail density and finish.
- Nothing from the `avoid/` examples.
- Judged in the brief's lighting, at the lowest graphics quality as well as the highest.
- Inside its budget (part count, triangles, texture size).

**Rooms (add)**
- Built from kit pieces on the grid; any new shape is proposed as a kit piece.
- Scale checked against a default character and the movement numbers: doors, ledges, gaps, hiding spots.
- Readable from the player's camera: routes, hiding spots and the way out are clear.
- One strong light direction per room.

**Meshes (add)**: reads in grey at a distance on a phone; inside budget; imports with no warnings; every named part exists.

## Paintover feedback
Notes on a picture beat notes in words. When a draft is close but not right:
1. Take the screenshot.
2. Mark it up in any image tool: arrows, circles, short words ("taller", "too busy").
3. Save it in a local paintovers folder and give the path to the lead session, which hands it on with the next round. Paintovers are working notes; only the approved result is kept.

## What is kept with approved work
Each approved piece gets a row in an `ours/NOTES.md`: the screenshot, the brief, the concept and its prompt, the tool that made it, the stage (grey-box or final), the date. Briefs for the same kind of asset name it first. Rejected work is not logged; it is re-prompted.

## References
The reference library is a folder of every picture, frame sheet and sound clip agents build from, beside the design notes and style notes. Add to it whenever a result comes back wrong for lack of an example. (Not created for this game yet.)

| Input | Can an agent use it? | What to do |
| --- | --- | --- |
| Images | Yes, the best input | 1280–1920 px wide, cropped to the thing you mean |
| Video | No | Turn it into frames or a contact sheet first; write the timing in the notes |
| Audio | No, an agent can't hear | Keep clips for your own ear; give the agent a written description |
| Web links | Unreliable | Save the picture or frames; keep the link as the source |
| Design files | No | Export each screen as a PNG |
| 3D files | Yes, through Blender MCP | For anything else, screenshots from four sides |
| Text | Yes | How every picture gets its "what to take" line |

**Names and notes.** Name each file `game_subject_what-to-take.png`. Every folder has a `NOTES.md` with one row per file: File, Source, Take, Ignore. The Take and Ignore columns matter more than the picture.

**Handing references to an agent**
- Three to five per brief, one marked main. Given twenty, an agent blends them into mush.
- One line each on what to take and what to ignore. "Make it look like Doors" is a bad line; "take the door-number placard's readability, ignore the colours" is a good one.
- Add an avoid image when there is an obvious wrong answer.
- Ask for a side-by-side back: the result next to the main reference, at the same size.
- Feed approved work back in: our own approved pieces are the first reference in every brief of that kind.

**Making references cheap for Claude**
- Crop to the thing. One idea per image.
- Prefer a sheet to many stills.
- Optional: stitch a brief's 3–5 references into one labelled board.
- Text first: write the Take and Ignore lines before adding the file.
- Keep stills small (JPG or WebP, under about 500 KB). Raw video never goes in Git; keep it in a drive folder with its path in NOTES.

### Turning video into frames
With ffmpeg (on Windows, Git Bash; drop the `drawtext=…` part if it complains about fonts):

```bash
# Two frames a second, 1280 wide
mkdir frames
ffmpeg -i clip.mp4 -vf "fps=2,scale=1280:-2" frames/clip_%03d.png
# One still at 4.5 s
ffmpeg -ss 00:00:04.5 -i clip.mp4 -frames:v 1 -vf "scale=1920:-2" game_subject_take.png
# Contact sheet at 2 fps, 24 tiles with timestamps
ffmpeg -i clip.mp4 -vf "fps=2,scale=480:-2,drawtext=text='%{pts\:hms}':x=8:y=8:fontsize=24:fontcolor=white:box=1:boxcolor=black@0.6,tile=4x6:padding=4:margin=4" -frames:v 1 game_subject_sheet_2fps.png
# Burst at 15 fps: 2 s from 3 s in
ffmpeg -ss 00:00:03 -t 2 -i clip.mp4 -vf "fps=15,scale=320:-2,tile=6x5:padding=2" -frames:v 1 game_subject_burst_15fps.png
```

| Form | Use it for |
| --- | --- |
| Still | Look: colour, shape, layout |
| Contact sheet at 2 fps | Order: what happens, and after what |
| Burst at 15 fps | Motion and timing |

Put the frame rate in the file name, so an agent can count frames and work out timings.

## Rules for using references
References are for study.

**Fine**
- Taking a principle: proportions, timing, the logic of a layout, a loudness order, how a warning reads.
- Keeping screenshots and clips of other games privately to study.
- Building one asset from three or more references from different sources, none traced.
- Using an asset whose licence allows it, and logging it.

**Not fine**
- Putting anything taken from another game into ours: models, textures, icons, sounds, music, fonts, logos, names or text.
- Rebuilding a recognisable thing from another game (a monster, a screen, an icon), even rebuilt from scratch.
- Showing another game's screenshot, name or logo on the game page, a thumbnail or an ad.
- Real-world brands and logos on props.
- Uploading sound you don't hold the rights to.
- Assets under CC BY-NC (the game earns money), and anything marked editorial use only.
- For outside AI generators, read their terms on commercial use first.

**The asset log.** One row for every file in the game someone else made: File, Source, Licence, Credit needed, Date added. Anything that needs a credit gets a line on a credits screen. (Not created for this game yet.)
