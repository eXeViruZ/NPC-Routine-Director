# Troubleshooting, Known Limitations and Support

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 15. Troubleshooting

| Symptom | Check |
|---|---|
| NPC never moves | World Manifest built for this map? `hinrd.Health`; the profile has a schedule; an AI controller possesses the pawn (diagnostic `NoAIController`) |
| NPC slides without walking animation | `Use Acceleration For Paths` (CharacterMovement > Nav Movement) |
| NPC stands "Blocked" | Inspector diagnostics: `NavigationFailed` (no path: fix the navmesh or spot), `ObstructionReplanExhausted` (blocked route) |
| Some spot slots never used | `hinrd.Spots.Validate <radius>`; raise Slot Spacing Override or lower Capacity |
| NPC not shown at its spot, `PlacementDeferred` | its slot is blocked or off the navmesh; it is placed when the slot can be used |
| NPC appears at another place after its cell loads | expected: it is placed at its current record position |
| Record "Unresolved" | Inspector reason; exact catch-up could not prove the state (approximation is off by default) |
| Status shows an earlier activity / "(catching up)" | expected for off-screen NPCs (section [8b](07_Time_Simulation_And_External_Clocks.md#8b-how-current-is-an-npc-lazy-exact-simulation)); call **Advance Time (0, bBlocking = true)** if you need it at the clock |
| NPCs do nothing in a packaged game | log `no World Manifest was found`: build and save the map's manifest, run **Check Packaging Readiness**, package again |
| Packaged Blueprint-only game stops at startup: `Unable to load plugin 'HINPCRoutineDirector'` (for example "missing dependency is GameplayStateTree") | the plugin was copied into `<YourProject>/Plugins/`; use the Engine plugin from Fab or make the project a C++ project (section [1](01_Installation.md#1-installation-and-requirements), step 5) - enabling the named dependency does not help |
| NPC clock stands still | **Get Time Source Status**: `SourceLost` (your clock object was destroyed with its level: set it again) or `BehindClock` (your clock is earlier than the NPC clock) |
| Whole-state save/load refused in the demo | the demo map was opened from a game that already has its own NPCs; start the demo as its own Play session |
| NPC ignores its Start Spot | `StartSpotUnknown` / `StartSpotOtherWorld` (the spot is not a Routine Spot of this map) or `ManifestOutdated` (rebuild the World Manifest); a loaded save keeps the saved position (section [4](04_Activities_Calendars_Profiles.md#4-characters-and-profiles)) |
| NPC faces the wrong way at a spot | rotate the spot's actor and run **Build World Manifest**; `ManifestOutdated` means the manifest must be built again (sections [5](05_NPC_Components_And_Routine_Spots.md#5-routine-spots) and [6](06_World_Manifest_And_World_Partition.md#6-world-manifest-and-world-partition)) |
| NPC never appears again | **Is NPC Retired**: Retire NPC or Destruction Policy `Retire` (section [8d](08_Save_Load_And_Runtime_API.md#8d-npc-lifecycle-retire-restore-change-profile)); **Restore NPC** brings it back |
| NPC disappears at a door | its activity uses **Go Inside** (section [10a](04_Activities_Calendars_Profiles.md#10a-go-inside)); it comes out when the activity ends |
| An NPC spawned by your code starts its routine from scratch every time | no Persistent Identity Key (diagnostic `RuntimeIdentityGenerated`, section [8e](05_NPC_Components_And_Routine_Spots.md#8e-npcs-spawned-at-runtime-stable-identity)) |
| Actor with a Persistent Identity Key stays inactive, `IdentityConflict` | the key belongs to an NPC of another map; keys must be unique in your game |
| Validation error `HINRD.SCH.017` | the entry carries Live Conditions, which 1.0.1 does not support; delete the entry and create it again (section [3](03_Schedule_Studio.md#3-schedules)) |
| StateTree task **Execute Daily Routine** fails at once | the NPC's profile must use Brain Mode `Brain Hosted`; the tree's Actor context must be the NPC pawn or its AI controller |
| Behavior Tree task **Run Routine Activity** fails at once, `HostRefused` | the NPC's profile must use Brain Mode `Brain Hosted` |
| An activity with **Run Behavior Tree** fails at once, `BehaviorTreeRefused` | the profile must use Brain Mode `Routine Driven` and the AI controller's brain must be a Behavior Tree (or none) |
| `ManifestStale` for NPCs inside a Level Instance | expected: Level Instance NPCs register when they stream in and are never listed in the manifest (section [6](06_World_Manifest_And_World_Partition.md#6-world-manifest-and-world-partition)) |
| `SpotContended` "fallback spot ... full" | the schedule's fallback spot has no free slot: the fallback runs where the NPC stands |
| `IdentityConflict` "manifest NPC ..." | the same NPC id (Persistent Identity Key) is used by NPCs of two maps; ids must be unique in your game |
| An NPC's StateTree does nothing while the NPC walks its routine | Brain Mode `Routine Driven` pauses the AI controller's brain while the routine owns movement (section [11](14_AI_Integration_StateTree_And_Smart_Objects.md#11-interruptions-and-ai-integration)) |
| **Listen For Routine Events** warns "no registered NPC Routine component" | the Actor context is not an NPC: use the pawn with the NPC Routine component or its AI controller |
| Smart Objects Kit actor logs "not registered as reservation provider" | build the World Manifest after placing or moving kit actors |
| An NPC does not take a Smart Object seat that became free again | expected: an NPC that lost its seat re-plans once; it takes a free seat the next time it plans at that spot |
| Time Scrubber shows NPCs elsewhere than placed | it shows the saved World Manifest: `MAP.005` lists what changed; save the level and rebuild the manifest |
| Time Scrubber shows no NPC | `MAP.002` (no World Manifest) or `MAP.001` (level never saved) in the bar's status |
| Validate World: `MAP.014` | the NPC cannot reach the entry's spot in time: move the entry, the spot, or raise Virtual Speed |
| Validate World: `MAP.016` | too many NPCs at one spot at the same time: raise Capacity, add a spot or stagger the schedules |
| Make NPC refuses a target | only Pawns / Characters (not player pawns) and Blueprints without compile errors are supported |

## 17. Known limitations

- Single-player only: multiplayer replication of NPC state is not part of 1.0.1.
- No native Smart Objects module: Smart Objects are connected through the reservation provider (the Smart Objects Kit
  is a Blueprint implementation, section [11](14_AI_Integration_StateTree_And_Smart_Objects.md#11-interruptions-and-ai-integration)). Smart Object claims exist only for embodied NPCs and are never saved.
- StateTree: routine events reach a tree on its next tick. When gameplay destroys a pawn whose AI controller runs a
  StateTree, the engine logs "Context Requirements in UStateTreeComponent::StopLogic failed" (engine behaviour; the
  plugin's own despawns stop the brain first).
- StateTree requires the engine plugin PropertyBindingUtils, which Epic marks Beta in Unreal Engine 5.7, 5.8 and 5.9.
- In World Partition maps, Routine Spots inside Level Instances are not collected by **Build World Manifest**: place the
  spots directly in the map.
- There is no call that resets a running simulation for a new game within the same game session.
- No local avoidance between routine NPCs: wide characters can block each other at multi-slot spots (section [5](05_NPC_Components_And_Routine_Spots.md#5-routine-spots)).
- No Live Conditions (present-time-only conditions such as "player is nearby"): use Fact Conditions (section [3](03_Schedule_Studio.md#3-schedules)).
- World-partitioned (dynamic) navmesh and Data Layer driven NPC setups are not covered by our tests; the recommended
  layout is in section [6](06_World_Manifest_And_World_Partition.md#6-world-manifest-and-world-partition).
- Off-screen NPCs are exact at their last evaluated time, not necessarily at the clock; right after Import State they are
  as current as when they were saved (section [8b](07_Time_Simulation_And_External_Clocks.md#8b-how-current-is-an-npc-lazy-exact-simulation)). The Gameplay Debugger category shows the record state without a
  "catching up" marker (the NPC Inspector and `hinrd.Labels` show it).
- An external time source is not saved; a source owned by a level must be set again after map travel.
- Go Inside has no interiors: the NPC is hidden or despawned while inside (section [10a](04_Activities_Calendars_Profiles.md#10a-go-inside)). Absence events report NPCs
  that went inside in the current session.
- Destruction Policy `Respawn` brings an NPC back within the running session; a save loaded in place clears a waiting
  delay and keeps a placed NPC whose actor was destroyed director-spawned; in a new session it is embodied the usual way
  (section [8d](08_Save_Load_And_Runtime_API.md#8d-npc-lifecycle-retire-restore-change-profile)).
- Persistent Identity Keys are global: the same key in two maps would be one NPC; the second map's actor is refused.
- A forward jump of an external time source is recognised only through **Apply External Time Jump** in the same frame
  (section [8](07_Time_Simulation_And_External_Clocks.md#8-time-and-catch-up)); without the call NPCs that have an actor are not re-placed. There is no automatic jump detection.
- The demo's time keys use Advance Time. If you open the demo from your own game while your external clock drives the
  NPC clock, those keys move the NPC clock ahead of your clock, which then waits (`BehindClock`). Open the demo in its
  own Play session.
- The Routine Time Scrubber shows the virtual routine of a new game (Day 0 00:00, no interruptions, preview facts only),
  not a prediction of a running game; its lines are straight, not NavMesh paths. It covers two weeks.
- Validate World estimates travel along straight lines (minimum times) and spot demand of the virtual routine; it does
  not predict navigation paths, embodied queueing or Smart Object contention.
- Make NPC on a Blueprint class in a World Partition level: placed instances in unloaded cells get their NPC identity
  when they are loaded and saved; load and save them (or set up the placed actors) before Build World Manifest.
- Build World Manifest reads the level as it is in the editor: save the level first (Make NPC changes to placed actors are
  stored only when the level is saved). After Make NPC on a Blueprint the Blueprint shows "needs compile" until its
  next compile.
- Set NPC Profile while an NPC performs a fixed-duration activity restarts that activity's duration, also when the new
  profile's schedule has the same entry.
- NPC records are never removed: NPCs with generated identities (no Persistent Identity Key) and NPCs you remove from your
  content keep their records, which are simulated and saved. Use **Retire NPC** for NPCs that leave the game and give
  NPCs your code spawns a Persistent Identity Key (section [8e](05_NPC_Components_And_Routine_Spots.md#8e-npcs-spawned-at-runtime-stable-identity)).
- An NPC Routine Spawner inside a Level Instance that is placed several times gives every instance the same NPC ids (one
  set of NPCs); a spawner spawned at runtime creates new NPCs in every session.
- A profile assigned at runtime that is missing when a save is loaded keeps its NPCs Dormant; if a scheduled change to
  such a profile comes due, the NPC becomes Unresolved for the rest of the session even if the profile is registered
  later.
- At a Smart Objects Kit spot, NPCs that are placed there after a load or a time skip while all seats are taken are not
  placed (`PlacementDeferred` SpotFull) and are retried; they take a seat that becomes free, but they do
  not switch to the schedule's fallback spot before they plan their routine again.
- Validate World compares walking speeds (`HINRD.MAP.015`) for Character Movement and Floating Pawn Movement only, and on
  maps with thousands of NPCs it can take long (it is cancellable).

## 19. Support

- Discord (community and support): <https://discord.gg/vgpmnN6nCR>
- Hanke Interactive on Fab: <https://www.fab.com/sellers/Hanke%20Interactive>
When you report a problem, include the Unreal Engine version, the plugin version (1.0.1), the Output Log lines of
`LogHINRD` and `LogHINRDStateTree` and, if possible, the NPC Inspector's diagnostics for the affected NPC.

---

← [08 — NPC Map, Events, Lifecycle and Save/Load](08_Save_Load_And_Runtime_API.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [10 — Changelog](10_Changelog.md) →
