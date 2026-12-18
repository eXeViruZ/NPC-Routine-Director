# Characters, Profiles, Activities and Go Inside

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 4. Characters and profiles

- Any `APawn` works; an `ACharacter` with `CharacterMovement` and an `AIController` is the recommended setup.
- Add **NPC Routine** (`UHINRDRoutineComponent`). Properties: **Profile**, **Mobility** (`HomeBound` = the placed actor is
  the embodiment; `DirectorManaged` = the placed actor is only an authoring proxy and the director spawns the embodiment
  wherever the NPC is - required for NPCs that travel across World Partition cells), **Start Spot Id** (optional
  Routine Spot where a new NPC begins; leave it empty to start where the actor is placed). Start Spot rules:
  - It is used only when the NPC's record is created (new game, first registration). A loaded save or an existing
    record keeps its state; changing the Start Spot later does not move the NPC.
  - NPCs listed in the map's World Manifest take the Start Spot Id from the manifest: after setting or changing it,
    run **Build World Manifest** again.
  - The spot must be a Routine Spot of the same map. An unknown spot or a spot of another map is ignored (the NPC
    starts where it is placed) and reported as `StartSpotUnknown` or `StartSpotOtherWorld`; the manifest builder
    lists unknown Start Spots as build issues.
  - A full spot does not change the start: the NPC starts there virtually; when it is embodied it uses a free slot of
    the spot (section [5](05_NPC_Components_And_Routine_Spots.md#5-routine-spots)).
  - A `HomeBound` NPC whose Start Spot lies outside its own World Partition cell stays parked until its logical position
    is inside the loaded area again (section [6](06_World_Manifest_And_World_Partition.md#6-world-manifest-and-world-partition)); use `DirectorManaged` for NPCs that start far away from where they are
    placed.
- Brain modes (profile **Brain Mode**): `RoutineDriven` (the routine moves the pawn and pauses your behavior tree while it
  does), `BrainHosted` (your Behavior Tree or StateTree runs and calls the routine through nodes, section [11](14_AI_Integration_StateTree_And_Smart_Objects.md#11-interruptions-and-ai-integration)),
  `ObserveOnly` (simulation only, no movement).
- Director-spawned embodiments (`DirectorManaged`, spawner NPCs) are always possessed by the spawn class's **AI
  Controller Class** (the director spawns them with Auto Possess AI = Placed in World or Spawned).
- Animation: the routine moves the pawn through path following. Animation Blueprints that read acceleration need
  `CharacterMovement > Use Acceleration For Paths = true` (for example the template `ABP_Unarmed`).
- Spawned NPCs: the **NPC Routine Spawner** actor (`AHINRDSpawner`: Profile, Count, Spawn Class, Radius) gives each spawned
  NPC a stable identity. NPCs that your own code spawns need a **Persistent Identity Key** (section [8e](05_NPC_Components_And_Routine_Spots.md#8e-npcs-spawned-at-runtime-stable-identity)).
- **NPC Display Name** (component): the readable name in map entries and lists (section [8c](08_Save_Load_And_Runtime_API.md#8c-npc-map-events-and-integration-hooks)); empty = the actor's label.

## 10. Activities

- Built-in executors (Executor Template): **Wait**, **Move To**, **Play Montage**, **Patrol**, **Wander**, **Interact**,
  **Run Behavior Tree**, **Sequence**.
- Custom: subclass `UHINRDActivityExecutor` (Blueprint or C++). Events: `CanStart`, `OnStart`, `OnTick` (only when the
  executor's **Wants Tick** is on; it is off by default), `OnPause`, `OnResume`, `OnCancel`, `OnMoveFinished`; call `Finish(Result)`; move with `MoveTo(Goal, AcceptanceRadius)` /
  `StopMove`. Progress: `GetProgressCapability`, `CaptureProgress`, `RestoreProgress`, `RequestCheckpoint`.
- Activity settings: **Timeout Sec** (embodied timeout in world - real - seconds, independent of the game clock; 0 =
  none; Blueprint executors without a timeout use **Default Blueprint Activity Timeout Sec**, 600 s), **On Failure**
  (`SkipToNextEntry`, `RetryOnce`, `UseFallback`), **Resume Policy** (`Restart`, `Replan`, `Skip`, `Unresolved`),
  **Virtual** (how the virtual simulation treats it).
- **Run Behavior Tree** runs the tree on the NPC's AI controller while the activity runs and restores the previous tree
  afterwards. It needs profile Brain Mode `Routine Driven` and an AI controller whose brain is a Behavior Tree (or none);
  otherwise the activity cannot start (`BehaviorTreeRefused`) and its On Failure setting applies.
- **Interact** needs an actor that implements **HINRD Interactable** within **Search Radius** (default 400 cm) of the
  activity's location (optionally only actors with **Target Actor Tag**). **HINRD Begin Interaction** returns the
  duration in seconds (a value below 0 refuses). Without such an actor the activity fails and **On Failure** applies.

## 10a. Go Inside

- NPC Activity setting **Go Inside (Absent While Performing)**: the NPC walks to the activity's location and then goes
  **inside**; it has no pawn until the activity ends. Use it for "at home", "asleep" or "working in the shop" without
  building interiors: put the entry's Routine Spot (or Fixed Transform) at the building's entrance.
- On arrival (**On Arrived**, routine signal `GoInside`) a director-spawned pawn is despawned and a placed actor stays in
  its level, hidden and inert (parked `Absent`; a Routine Driven NPC's AI brain is paused - a Brain Hosted brain keeps
  running and receives the routine events - and the actor's own tick settings are restored when it comes out). The routine continues virtually at the entrance: map entry and status
  report **Absent** and the entrance as position. The director does not place or spawn the NPC while the activity
  runs, also not after streaming, a time skip or a load.
- When the activity ends (schedule, **Set NPC Profile**), the NPC comes out at the entrance and continues its routine.
  After a time skip it appears where its routine is at the new time; a skip that ends during the activity takes an
  embodied NPC inside at once.
- **An interruption calls it out:** **Interrupt NPC** with **Duration Sec** greater than 0 on an NPC that is inside brings
  it out at its entrance, where it stays for the duration; afterwards it goes back in if the activity still applies.
  Without a duration the call is refused (`NotEmbodied`, diagnostic `InterruptAbsentNeedsDuration`).
- **Retire NPC** while inside retires the NPC at the entrance; **Restore NPC** during the activity puts it inside again.
- **On NPC Absence Changed (Npc, Absent)** reports what the player can see: `true` when an embodied NPC goes inside,
  `false` when an NPC that went inside in this session comes out again (also after its area was unloaded and loaded
  again). It does not fire for NPCs that were already inside when their actor streamed in or when a save was loaded:
  read **Absent** in the map entry or status for the current state; those NPCs report **On NPC Embodied** when they
  come out.
- No executor runs while the NPC is inside (validation info `HINRD.ACT.010` if one is set). The setting affects only
  embodiment; the simulation and saves are the same with or without it. Door animations and sounds are yours: bind
  On NPC Absence Changed.

---

← [03 — Schedules and the Schedule Studio](03_Schedule_Studio.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [05 — Routine Spots, Navigation and NPC Identity](05_NPC_Components_And_Routine_Spots.md) →
