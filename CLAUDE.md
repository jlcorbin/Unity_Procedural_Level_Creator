# LevelGen: project rules

The short rules page. The full record of every milestone, decision, lesson and validator is in
[Documentation/Project_History.md](Documentation/Project_History.md). It is very long, so search it
for a script, milestone or menu name and read only that part.

If the two disagree, this page wins. New milestone notes go in the history file. Here, only change
a rule or the current state.

## What this is

A Unity 6.4 (6000.4.1f1) mobile game in pure C#: a procedural level generator plus a third-person
action game. URP. Targets Android (IL2CPP, ARM64) and iOS. No visual scripting.

**V2 is the only active level generator.** V1 was retired on 2026-04-26.

## Read first

1. `Documentation/Session_Handoff.md`: where the last session stopped, and what not to undo
2. The design doc for the area you work on, in `Documentation/`
3. `README.md` in `Documentation/` for the map of the docs

## Do not touch

- **`Assets/Scripts/Editor/LVL_Configurator.cs`** is complete. Do not change its logic. Updating its
  folder path constants after a folder move is the only allowed edit.
- **`EnemyBaseControllerBuilder`, `PlayerCombatHitboxBuilder`, `TestDoorBuilder` and the M2-B animator
  and runtime validators** are protected. Keep the files and their menus.
- **The whitebox pipeline** (`WhiteboxPackFactory.cs`) is complete. Keep its `Diagnose Step 3` menu.
- **`Assets/Scripts/Experimental/`** is retired code behind `#if FALSE`. Read its README before using it. Active V2 code never refers to it.
- **Asset pack prefabs** stay as they came. Change the project's own wrapper prefabs instead.
- **`EnemyBaseController.controller`** is shared by the Grunt and the Dummy, so a change hits both.
- **`StanceDevCycler` and the Q key** stay for now by decision. They are for testing: remove them before shipping.
- When a task has its own "Do not touch" list, that list wins over any other part of the task.

## Level generator rules

- Use `System.Random`, never `UnityEngine.Random`. The same seed must give the same level.
- Every wall decision goes through `CellMap.HasWallOnEdge(x, z, edge)`. No per-side branching in
  placement code. Loop over categories, rotations and exits.
- Two exits connect only when their directions are opposite after rotation.
- Overlap is an AABB check that swaps X and Z on 90 and 270 degree turns, not physics.
- Placement is editor-only, through `PrefabUtility.InstantiatePrefab`. Call `RoomPiece.RefreshExits()`
  after each one, because `Awake` does not run in edit mode.
- Use only `_M_` (PivotMiddle) pieces from the Fantastic Dungeon Pack.
- `PROPS/` is never auto-catalogued. Props are placed by hand.
- `PieceType.None = 99` is a staging slot. The generator never uses it.
- Sizes: small, med and large snap at 2, 4 and 6 units. Walls are 6 high. Floor tiles pivot at a corner.
  The measured values and the placement offset are under "Ground truth" in the history file.

## Player, combat and UI rules

- `PlayerAnimator` is the only script that writes the player's Animator parameters.
- `StanceController` sets the stance number (`WeaponType`, 0 to 7). Blend trees use the float `StanceBlend`.
- **Input:** there is no generated `InputSystem_Actions` class. Actions are `OnX` methods on
  `PlayerInputReader`, wired in the PlayerInput Inspector. The matching C# event ends in `Performed`.
  LockOn and SwitchStance are the exception: they subscribe to the action directly. Do not undo that.
  Read `PlayerInputReader.cs` before writing any input code.
- **Weapon prefabs** need a trigger collider that starts disabled, a kinematic Rigidbody and a
  `HitboxRelay` whose combat reference is empty.
- Melee damage needs the `OnHitboxOpen` and `OnHitboxClose` clip events. Run "Add Hitbox Events to
  Stance Attack Clips" again after reimporting a clip.
- After a clean rebuild of `Enemy_Grunt`, run "Set Up Placeholder Loot (Grunt)" again.
- Never call `DestroyImmediate` in a physics or animation callback.
- `WorldItem._autoEquipOnPickup` stays off. Equipping will be done in the UI.
- Dependencies go one way: `PlayerInventory` never reaches into combat or UI scripts.
- A panel that opens and closes keeps its script object active and toggles a child.
- Unsubscribe from static events when the object is disabled.

## Unity traps

- Renaming a `[SerializeField]` field on a shipped prefab needs `[FormerlySerializedAs]`, or a written
  note to enter the value again.
- Do not change the namespace of a MonoBehaviour that a prefab uses.
- Change assets with an editor script, not by editing the YAML by hand.
- A new C# default does not change a value already saved on a prefab.
- Shaders found with `Shader.Find` must be in Always Included Shaders, or Android builds break.
- When a clip plays with a wrong pose, first check that its FBX rig is Humanoid.
- Cinemachine 3.x uses the namespace `Unity.Cinemachine`.

## Coding conventions

- Namespace `LevelGen`, or a part of it such as `LevelGen.Player` or `LevelGen.Items`
- XML doc comments on public members, `[Tooltip]` on inspector fields
- No magic numbers: named constants or inspector fields
- `#if UNITY_EDITOR` around editor-only code, gizmos for spatial debugging
- Before writing a validator check or naming an event or method, read the real `.cs` file. Do not infer it.

## Where things are

| What | Where |
|---|---|
| Level generator | `Assets/Scripts/LevelGen/V2/`, menu `LevelGen > V2 Level Generator` |
| Rooms and walls | `Assets/Scripts/LevelEditor/`, `Assets/Scripts/Generation/` |
| Player, combat, items, UI | `Assets/Scripts/Player/`, `Combat/`, `Items/`, `UI/`, `Interaction/` |
| Room and hall prefabs | `Assets/Prefabs/Level Prefabs/` |
| Player prefab | `Player_Hero.prefab`, built by `LevelGen > Player > Build Player_Hero Prefab` |
| Saved levels | `Assets/Scenes/Levels/Generated/` |
| Validators | The `Validate` items in the `LevelGen` menus |

## Current state (last written 2026-07-19)

- **V2 generator:** stable, not in active development. It places rooms and halls and saves scenes.
- **UE5 player port (M22)** and the **loot pickup loop:** done and tested in Play mode.
- **Inventory screen:** built on real data. **Forge screen:** layout only, with stub data, by decision.
- **Next:** choose how the hero preview works, put the new inventory screen in the test scene and
  remove the old M18 panel, then real Forge data, which needs weapon instances.
- **Level side, in order:** doorways, tier stacking, room connections. The full list is under
  "Next CC task" in the history file.

## How work runs here

- Jason decides. Every task goes: question, options, decision, draft, approval.
- Subagents ask "May I write this to [filepath]?" before they write or edit a file, and show a draft
  or summary first. A change to several files needs approval for the whole set.
- No commits unless Jason asks.
- The studio agents, skills and rule docs are in `.claude/`. Its hooks are not active, and
  `.claude/settings.json` is the project's own. Details: `Documentation/CCGS/`.
