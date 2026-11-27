# UI and Sound

From SCRAPFORGE `docs/build/08-ui.md`, `09-sound.md` and `.claude/rules/client-ui.md`, solo version. Part of [[Principles/Development Principles]]. This game's look: [[Systems/UI]]; its sounds: [[Systems/Music]], [[Systems/Voice]].

# UI
Agents are better at UI than at models: UI is layout and rules, and a screenshot shows exactly how far off they are. The risk is a screen that is correct and generic. References and a fixed component kit prevent that.

## Pipeline
1. **Rank the information.** Before any layout, list what the screen must tell the player, most important first. Objective at the top, the main thing at the centre of attention, the player's state at the sides, related items grouped, as few groups on screen as possible.
2. **Wireframe in grey, phone first.** Boxes and labels only. Draw Roblox's own UI into it too: the top bar, chat and player list open, and the default touch controls (thumbstick bottom left, jump bottom right).
3. **Mock up one screen at final look.** The HUD goes first; it settles the fonts, panels, icons and colours for every screen after it.
4. **Build the component kit.** Every repeated element is built once.
5. **Build screens from the kit.** A screen that needs a new piece adds it to the kit first.
6. **Check in three layouts** ([[#The three-layout check]]).

For steps 2 and 3, the quickest route is an HTML page drawn at exact device sizes and screenshotted; the picture becomes the reference for the Studio build. Hold the mock-up to what Roblox can draw: solid fills, borders, rounded corners, gradients, images, and fonts from Roblox's catalogue.

## Layout rules
- One UI, three layouts (touch, gamepad, keyboard and mouse). Pick the layout from `UserInputService.PreferredInput` and switch live when it changes.
- Size UI from `GuiService.ViewportDisplaySize` with breakpoints, not hand-tuned offsets. Gamepad prompts come from Roblox's input system. Stay inside the TV-safe area.
- Colour is never the only signal: also use an icon, shape or pattern.
- Store and menus are full-screen panels in the lobby or between runs; nothing pops up during play unless the design says so.

## Touch rules
- What the player presses sits under the thumbs, lower left and lower right.
- What the player only reads sits at the top and the edges.
- The middle of the screen stays empty.
- Buttons are big: at least 44 points (Apple) / 48 dp (Google), larger for the main actions.
- Nothing important under a notch, in a rounded corner or under Roblox's top bar.

## Component kit
Panel (plain, raised, modal), button (rest, pressed, disabled, gamepad focus), hold control, item tile, bars (progress, meters), action button (ready, cooling down, unavailable; cooldown as a sweep and a number), prompt (in-world icon, button glyph from Roblox's input system), tabs, list row, toggle, slider, toast and banner (queue them; never more than two at once), currency and timer chips.

- Gamepad focus is a clear outline, not only a colour change.
- Better and worse never rest on green and red alone (use arrows too).
- Keep colours, fonts, spacing and corner sizes in one place as named values (here `UiTheme`). A restyle is then one edit, not two hundred.

## Icons
One set, one line weight, one grid, exported white on transparent so the game can tint them. Vectors exported as 256 px PNGs.

## Text and motion
- Leave about a third of spare width in every label for translation.
- Numbers use a monospace face so they don't jitter as they change.
- Find the smallest text size that reads on the smallest phone, write it down, never go below it.
- Menu transitions take 0.1–0.2 s. Nothing during play blocks input while it animates.
- The reference for any animated element is a burst sheet at 15 fps.

## The three-layout check
Every screen passes all of these before it's done.
- [ ] Studio's Device Emulator at Actual Resolution: a small phone, a tablet, a desktop and a console.
- [ ] Touch: every action reachable with thumbs; nothing that must be read sits under them.
- [ ] Gamepad: every element reachable with the stick or D-pad, focus always visible, inside the TV-safe area.
- [ ] Keyboard and mouse: hover states and hotkeys work.
- [ ] Chat and the player list open without covering anything needed.
- [ ] Readable over the brightest and the darkest scene.
- [ ] All three colourblind filters.
- [ ] The longest translated string fits.

# Sound

## Who does what
An agent can't hear, so sound is the one craft where Ethan is the judge at every step. The agent still does most of the handling.

| The agent can | Only Ethan can |
| --- | --- |
| Search the Creator Store and shortlist 3–5 candidates per sound | Pick the one that sounds right |
| Trim, layer, fade and level files with ffmpeg | Say whether it's scary or has punch |
| Measure length and loudness, check a spectrogram for clipping or dead air | Hear that two sounds clash |
| Generate voice lines with text-to-speech | Choose the voice and the delivery |
| Wire each sound to its event and set volume, distance and variation | Balance the mix on a phone speaker |

So a sound reference comes in two parts: a clip for Ethan, and a written line for the agent with length, layers, character and loudness. "0.4 seconds, a low thump under a sharp metal scrape, short tail, louder than footsteps" is a line an agent can act on.

```bash
# Length in seconds
ffprobe -v error -show_entries format=duration -of csv=p=0 sound.wav
# Loudness (LUFS) and true peak
ffmpeg -hide_banner -nostats -i sound.wav -af ebur128=peak=true -f null - 2>&1 | sed -n '/Summary/,$p'
# Spectrogram picture
ffmpeg -i sound.wav -lavfi "showspectrumpic=s=1024x512:legend=1" sound_spectrogram.png
# Level to a target and convert for upload
ffmpeg -i sound.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" -ar 48000 sound_levelled.ogg
# A variation 4% higher
ffmpeg -i sound.wav -af "asetrate=48000*1.04,aresample=48000" sound_v2.ogg
```

## Sources
| Source | Terms |
| --- | --- |
| Roblox Creator Store | Cleared for Roblox games. The first stop |
| Own uploads | .mp3/.ogg/.wav/.flac, up to 20 MB and 7 minutes, 48 kHz or lower; must hold the rights; passes moderation |
| Roblox text-to-speech | Never pass it text a player typed |
| Sonniss GDC bundles | Free in a finished game, no credit; not CC0 (can't be redistributed or used to train AI) |
| Kenney audio | CC0 |
| Freesound | Licence per sound: CC0, or CC BY with a credit. Skip CC BY-NC |
| Your own recordings | No licence needed at all |

Read each licence at the source before shipping a sound.

## Rules
- A repeating sound is layers, and each layer has a job (body = weight, crack/front edge = loudness, mechanism = it's a thing, tail = room size).
- Make three to five versions of any sound that repeats (footsteps, hits, doors). Pick one at random each time and vary playback speed a few percent. One sample repeated over and over is the fastest way to sound cheap.
- Phone speakers have almost no bass, so the punch has to live in the middle of the range. Judge every sound on a phone speaker first and headphones second.
- Sort sounds into sound groups (music, effects, UI, voice) so each volume slider moves one group.

## Loudness order
When two sounds compete, the higher one wins. Write the order down and set volumes from it. SCRAPFORGE's order (top rewards, then enemy warnings, then your own actions, then voice, then others' actions, then music, then ambience), with the warning sounds near the top because players must react to threats they can't see. For this game, set the order with Ethan: the monster's warnings (footsteps, vents, the PA) belong near the top. Enemy footsteps louder than allied ones.

## The most important sound
Whatever sound matters most to the game gets its own rules:
- Short, and recognisable in its first quarter second.
- Unlike everything around it.
- Rare: no piece of it is reused anywhere else.
- Make three candidates and play each fifty times in a row. Keep the one that still isn't annoying.
