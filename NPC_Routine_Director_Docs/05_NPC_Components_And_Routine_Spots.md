# Routine Spots, Navigation and NPC Identity

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 5. Routine Spots

- **Routine Spot** component: **Spot Tags**, **Capacity**, **Slot Spacing Override** (0 = project setting).
- **Referencing a spot** (schedule entry Location, profile slots, NPC Routine **Start Spot Id**, Move To **Spot Id**,
  Patrol **Patrol Spots**): use the **Routine Spot picker**. It lists the spots of the open level (actor names) and of
  every built World Manifest (other maps, unloaded World Partition cells); equal names are shown with map and short id
  (`#a1b2c3`). Buttons: **use selected** (the Routine Spot of the actor selected in the level) and **browse** (select and
  frame the spot in the open level). A reference that is in neither source shows a warning (**Unknown spot #...**) with
  the fix; the stored id is never changed silently. Only the stable id is stored, so renaming the spot's actor does not
  break references; deleting the spot does (the warning shows it). **Move Selected Actors to Level** and **Create Level
  Instance** from already placed actors give the moved actors new ids (the engine moves them as copy and paste): pick the
  spots again afterwards, rebuild the manifests, and give NPCs that must keep their saved state a Persistent Identity Key.
- Capacity > 1 creates slots in rings of six around the spot. Ring spacing = **Spot Slot Spacing** (Project Settings,
  default **180 cm**) or the spot's override. 180 cm suits capsule radii up to about 42 cm. NPCs have no local avoidance,
  so wide characters can block each other at multi-slot spots: for them use smaller capacities, a larger spacing or
  separate spots, and check the level as below.
- Check a level in Play In Editor: console `hinrd.Spots.Validate <agent radius cm>` (Blueprint: **Validate Routine Spot
  Slots** on the NPC Routine world director). It reports slots off the navmesh, slots without a complete path from the
  spot, and spacing below two capsule diameters (`SpotSlotOffNavigation`, `SpotSlotUnreachable`, `SpotSlotSpacingTight`).
- Spot ids must be unique; duplicated actors get new ids. A Spot Id on a Blueprint class default is reported as an error.
- An NPC that resumes at a spot (after a load or when its cell streams in) uses its own reserved slot. If that slot
  cannot be used (off the navmesh, or another pawn stands on it) the NPC is not placed yet and the diagnostic
  `PlacementDeferred` is reported; placement is retried, nothing is moved to a random place.
- **Facing:** the spot's rotation (its forward direction, yaw only) is the direction NPCs face while they perform at the
  spot. An NPC that arrives turns to it (**Arrival Turn Rate**, section [16](13_Project_Settings_Reference.md#16-performance-settings)); an NPC that is spawned, placed at
  stream-in, after a load or after a time skip at the spot is placed facing it. The facing is stored in the World
  Manifest: rotate the spot's actor and run **Build World Manifest** again. Slots of a multi-capacity spot keep their
  world-axis ring layout; tick **Align Slots To Spot Rotation** on the spot to turn the ring with the spot (rebuild the
  manifest; changing it while a game is running moves the slots). Executors that move the NPC themselves (Patrol,
  Wander) decide the facing while they run. With **Project Settings > Apply Routine Facing** off, NPCs keep their
  current rotation and spawned NPCs start with yaw 0.

## 7. Navigation

- A NavMesh (NavMeshBoundsVolume + RecastNavMesh) covering every spot and route. Static or dynamic generation.
- Path failures: `Navigation Attempts` retries, then the schedule's fallback location, then **Blocked** (no teleport).
  Optional straight-line kinematic fallback (`Allow Kinematic Fallback`, off by default).
- Temporary obstructions: if a route failed only because something blocked the way (other pawns, a cart), the NPC
  re-plans after `Obstruction Replan Delay Sec` (default 3 s, doubling up to `Obstruction Replan Max Delay Sec`, 30 s), at
  most `Max Obstruction Replans` times (default 6) per schedule entry occurrence. Then it stays Blocked with the
  diagnostic `ObstructionReplanExhausted`. Goals without any path never re-plan. 0 disables it.

## 8e. NPCs spawned at runtime: stable identity

An NPC's record (and your save) continues only if its id is the same in every session. Placed actors, Level Instances,
the NPC Routine Spawner and director-spawned NPCs get stable ids automatically. For NPCs that **your own code spawns**,
give the NPC Routine component an identity before the actor begins play (class default, deferred spawn, construction
script):
- **Persistent Identity Key** (`NPC Routine|Identity`; or **Set Persistent Identity Key**): a text key that is unique in
  your game, for example `Merchant.Anna` (exactly the same text each time; at most 256 characters, not empty). Spawning
  an actor with the key of an existing NPC embodies that NPC again: its record continues, no new record is created,
  also after a load. **Make NPC Id From Key** gives the id without an actor (for example to retire an NPC that is not
  spawned).
- **Assign NPC Id**: alternatively give the actor an id you stored earlier (for example **Get NPC Id Of Actor** of an NPC
  you spawned before). An id takes precedence over a key.
- After the NPC registered (Begin Play), both return false and the identity stays as it is.
- Two actors with the same key at the same time: the first embodies the NPC, the second is a suppressed duplicate
  (`DuplicateEmbodiment`), never merged. A key whose NPC belongs to another map is refused: the actor stays unmanaged
  (`IdentityConflict`). An actor with the key of a retired NPC is parked; the NPC stays retired until **Restore NPC**.
- Without a key or id, a component created at runtime gets a generated id: a **new NPC every time** such an actor is
  spawned (diagnostic `RuntimeIdentityGenerated`; C++ `IsRuntimeGeneratedIdentity()`). Use that only for short-lived NPCs
  that need no continuity.
- Placed actors can use a key as well; **Build World Manifest** writes the key's id into the manifest.

---

← [04 — Characters, Profiles, Activities and Go Inside](04_Activities_Calendars_Profiles.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [06 — World Manifest and World Partition](06_World_Manifest_And_World_Partition.md) →
