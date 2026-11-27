# Hotbar inventory

Built 2026-10-19. Server-authoritative 3-slot hotbar.

## How it plays
- **1 / 2 / 3** (or the mouse wheel, gamepad D-pad left/right) pick a slot. **G** (D-pad down) drops what you hold.
- Items lying in the world have a **Pick up** prompt. Picking up puts it in the first free slot and in your hand.
- **The flashlight takes a slot** and starts in slot 1. It only shines while it's the selected item. **F** with something else in hand takes the flashlight out (switched on).
- One of each "Unique" item (flashlight, wing key). Full hands: "Drop something first [G]".
- Trash bags and the wing key are hotbar items (no more Carry in hand).
- New wing: everyone is reset to just the flashlight. Taken/left: items go home (bag back in its can, key back on the shelf, tools to their spot in the custodian room).

## Code
- `src/shared/Items.luau`: item definitions (name, how it's held: `Hold` relative to RightHand, `View` relative to the camera at `ViewScale`, `Floor` when dropped). `Items.make(kind)` builds the model (from `ReplicatedStorage.Assets`, except the light tube, which is built in code).
- `src/server/Services/InventoryService.luau`: slots, Give/Take/Has/Equipped, `Spawn` (world item with pickup prompt; `data.Ground = true` stands it on the floor spot whatever its pivot, 2026-11-12), `Drop`, `OnLost(kind, fn)`, `OnChanged(fn)`, `LoseItems`, `NewWing`, remote `Inventory`.
- Replicates through player attributes: `Inv1..Inv3`, `Equipped`, `EquippedKind`.
- `src/client/Controllers/HotbarController.luau`: the UI (3D previews in ViewportFrames), input, the first-person view model of the held item, and tool hold times on prompts tagged `ToolHold` (vacuum fast, broom slow).
- `FlashlightService` hides the hand flashlight and kills its beam unless `EquippedKind == "Flashlight"`.
- Dev command: `give <Kind>` (Broom, Vacuum, Plunger, Bulb, BatteryBox, Flashlight).

## Item kinds
Flashlight, Broom, Vacuum, Plunger, Mop, Bulb (fluorescent tube), BatteryBox, TrashBag, WingKey (+ keys/book items added by the parallel session).

## Not verified yet
- How the held items look in third person and in your own view (View/Hold offsets are first guesses; Studio screenshots don't work during a playtest). Tune in `Items.Defs`.

## 2026-10-20
- **Pivot gotcha:** `Items.make` gives models without a PrimaryPart their biggest part as PrimaryPart, which replaces the asset's own pivot. Broom, Mop and Plunger set `KeepPivot = true` so the pivot stays at the top of the handle (head along +Y); their Hold/View turn them head-down (`Angles(pi + lean)`).
- Drops: floor ray respects CanCollide, then the model is lifted/lowered so its lowest point sits on the floor.
- ToolAnim.luau: other players' right shoulder/elbow get an extra turn each frame (layered on the animator) for `ToolAction` Broom/Vacuum/Mop and `ToolStroke` plunges; your own view model gets `ToolAnim.ViewOffset(kind)`.
- Tool spots in the custodian room lean the long tools against the wall (WingBuilder `leaning`).

## Flashlight batteries (Redesign Phase 12, 2026-11-12)
- The charge lives on the client (`Flashlight.luau`, attribute `Battery`); spares are the server attribute `SpareBatteries` (max `Config.Flashlight.MaxSpareBatteries` = 3), used with R (remote `Reload`).
- **Every new wing:** the client refills the flashlight when `ReplicatedStorage.BuildId` changes; the server adds `StartSpares` (1) in `WingService.buildWing`. Coming back after being taken: full flashlight (client, `diedWith`) and +1 spare (the revive respawn in WingService).
- **Pickups:** `BatteriesPerWing` 3 + `BatteriesPerExtraPlayer` 1 per extra player, in classrooms; about half on the teacher's desk (raycast onto `room.Desk`). Each has a sparkle ParticleEmitter "Glint" and a quiet looping "Hum" (sped up, linear roll-off to `BatteryHumRange` 15).
- **Charger** (optional chore): once stocked, `ChargerBatteries` (1) × players present; each player takes one (`took` per UserId).
- **Dead flashlight:** F shakes it: `ShakeSeconds` 3 of light at `ShakeBrightness` 0.3 with extra stutter, then `ShakeCooldown` 6. Fires remote `FlashShake`: the server emits noise `Menace.FlashShake` (1) and a click, rate-limited. Only the shaker sees the light.
- **Shake bar (HUD):** under the battery icon, only with a dead battery: full amber + "[F] SHAKE" ("[RB] SHAKE" / "TAP LIGHT") when ready, draining while shaking, refilling with a "6s…1s" countdown during the cooldown, a short flash when ready again. `HudController` reads player attributes `ShakeUntil` / `ShakeReadyAt` (client `os.clock`) set by `Flashlight`. "[R] SWAP BATTERY" sits one row lower.
- **Dead battery eyes:** `EyesAdjustDead*` (0.35 brightness, 12 studs, over 5 s) instead of the normal 0.25 / 9 / 3.
