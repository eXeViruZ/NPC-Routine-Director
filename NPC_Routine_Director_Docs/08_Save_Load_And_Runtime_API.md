# NPC Map, Events, Lifecycle and Save/Load

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 8c. NPC map, events and integration hooks

- **Get NPC Ids In World** and **Get NPC Map Entries** (`NPC Routine|Queries`, callable from any Blueprint) list the NPCs
  of the current map, embodied and virtual, for a minimap, a quest list or a debug overlay; **Get NPC Map Entry (NPC)**
  returns one. Retired NPCs (section [8d](#8d-npc-lifecycle-retire-restore-change-profile)) are listed only with **Include Retired**. The queries only read: they never
  advance a record, never change one and never spawn an NPC, so you can call them every frame.
- Each map entry has **Npc**, **Display Name** (the component's **NPC Display Name**, else the actor's label; stored in the
  World Manifest so unloaded NPCs keep their name: run **Build World Manifest** after changing it), **World Key**,
  **Embodied**, **Embodiment State**, **Absent** (inside a building, section [10a](04_Activities_Calendars_Profiles.md#10a-go-inside)), **Retired**, **State**, **Has Problem**,
  **Intent Kind**, **Activity** / **Activity Name** / **Activity Tag**, **Traveling**, **Has Destination** /
  **Destination** / **Destination Spot Id**, **Evaluated At** (the record's last evaluated time, section [8b](07_Time_Simulation_And_External_Clocks.md#8b-how-current-is-an-npc-lazy-exact-simulation)), **Query
  Time** (the clock) and **Position** with **Position Source**:

  | Position Source | Position |
  |---|---|
  | `Embodiment` | the pawn's position |
  | `Simulation` | the record at the query time (exact unless **Record Position Certainty** says otherwise) |
  | `Estimated` | the record is behind the clock and a schedule boundary lies in between: the position continues the record's known route; **Approximate Position** is true. The query does not advance the record |
  | `LastKnown` | the NPC is retired or its record cannot advance: where it was last |
- **Events** (Blueprint: drag from the subsystem or component and use **Bind Event to ...**). Each fires once per actual
  change; repeated registrations, streaming, a load and the end of play never produce duplicates, and nothing fires
  while the world is torn down (end of play, map travel).

  | Event | On | Fires when |
  |---|---|---|
  | **On NPC Registered (Npc, World Key)** | simulation | a new NPC record was created (not for loaded records or repeated registrations) |
  | **On NPC Retired (Npc, Reason)**, **On NPC Restored (Npc)** | simulation | section [8d](#8d-npc-lifecycle-retire-restore-change-profile) |
  | **On NPC Profile Change (Npc, New Profile, Result, Effective Time)** | simulation | Set NPC Profile applied, scheduled or cancelled a change |
  | **On Time Skipped (From, To)** | simulation | Advance Time, Set Game Time or Apply External Time Jump moved the clock forward |
  | **On State Imported** | simulation | Import State replaced the state |
  | **On NPC Embodied (Npc, Routine)**, **On NPC Virtualized (Npc, Reason)** | director | an actor became, or stopped being, the NPC's active embodiment (cell loaded or unloaded, spawn or despawn, parked) |
  | **On NPC Absence Changed (Npc, Absent)** | director | Go Inside (section [10a](04_Activities_Calendars_Profiles.md#10a-go-inside)) |
  | **On External Claim Invalidated (Spot Id, Npc, Reason)**, **On Reservation Provider Lost (Spot Id)** | director | a claim held through your reservation provider ended (your provider invalidated it, the provider was unregistered or destroyed) |
  | **On Arrived (Context)** | NPC Routine component | the embodied NPC reached the location of its current activity (also the routine signal `Arrived`) |
  | **On Intent Changed**, **On Activity Started**, **On Activity Finished**, **On Interrupted**, **On Hold Ended**, **On Control Lease Revoked**, **On Movement Owner Changed**, **On Routine Signal**, **On Embodiment Changed** | NPC Routine component | the named change of this NPC's embodied routine |
  | **On Record Unresolved**, **On Diagnostic** | simulation | a record cannot be evaluated exactly; a diagnostic was reported (section [14](11_Editor_Tools_And_NPC_Inspector.md#14-npc-inspector-and-diagnostics)) |

  "Simulation" is **Get HINRDSimulationSubsystem** (section [8](07_Time_Simulation_And_External_Clocks.md#8-time-and-catch-up)); "director" is the world subsystem **Get
  HINRDDirectorSubsystem** (listed under **World Subsystems**).
- **Integration hooks** for your own brains and Smart Object setups (section [11](14_AI_Integration_StateTree_And_Smart_Objects.md#11-interruptions-and-ai-integration)): **Get External Claim (Spot Id, Npc)**
  (director) returns the claim an NPC holds through your **HINRD Reservation Provider** (location, handle and the
  rotation your provider gave, if any). **Get Routine Activity Context (Pawn)** and **Get Routine Activity Facing (Pawn)**
  (`NPC Routine|Integration`) return what an embodied NPC performs now: activity, occurrence, location with slot or
  claim, and facing.

## 8d. NPC lifecycle: retire, restore, change profile

On the simulation (`NPC Routine|Lifecycle`):
- **Retire NPC (Npc, Reason)** takes an NPC out of the world for good: it died, moved away, left the story. Its record
  stays as a tombstone (identity, profile, last position) and is saved with the game. A retired NPC is never simulated,
  never embodied and never created again by the World Manifest, streaming, a time skip or a load. Its embodiment is
  released: a director-spawned pawn is despawned; a placed actor stays in its level, hidden and inert (parked
  `Retired`; a Routine Driven NPC's AI brain is paused, a Brain Hosted brain keeps running and receives the routine events);
  execution, spot reservations, control leases and activity progress are cleared. Results: `Done` (**On NPC
  Retired** once), `NoChange` (already retired, no event), `UnknownNpc`, `NotAuthoritative`.
- **Restore NPC (Npc)** brings a retired NPC back with the same id: its routine starts again at the current clock from
  its last position, with its current profile, and it is embodied by the usual rules. `Done` (**On NPC Restored** once)
  or `NoChange` (not retired).
- **Is NPC Retired (Npc)**. **Get NPC Routine Status** reports `bRetired` (no current or next activity; Position = where
  it left).
- **Set NPC Profile (Npc, New Profile, Timing)** gives an NPC another routine profile while the game runs (a new job, a
  story change):
  - `Immediate`: effective at the clock; an embodied NPC follows at once.
  - `Next Boundary`: effective at the next boundary of its current schedule (the next start or end of any of its
    entries after now - also of an entry that is outranked or whose Fact Conditions do not hold, so it can come before the
    current entry ends; a schedule without entries changes at once); until then the NPC keeps its routine. **Get Scheduled Profile Change** shows the pending change; it is saved with the game.
    A new Set NPC Profile replaces it; setting the NPC's current profile again cancels it (`PendingCancelled`). A
    scheduled change whose boundary has already passed is applied first - also for an NPC that is not evaluated at the
    clock (section [8b](07_Time_Simulation_And_External_Clocks.md#8b-how-current-is-an-npc-lazy-exact-simulation)) - so the result is always the one at the current game time.
  - The result (`Result`, `Effective Time`): `Applied`, `Scheduled`, `NoChange`, `PendingCancelled`, `UnknownNpc`,
    `InvalidProfile` (no profile, or one without a stable id), `ProfileUnavailable` (the profile or its schedule cannot
    be used), `RecordUnavailable` (the NPC's record is Unresolved or Dormant; an Invalid record - no usable schedule -
    takes the new profile, which repairs it), `NotAuthoritative`. Every result
    except `Applied`, `Scheduled` and `PendingCancelled` changes nothing. **On NPC Profile Change** fires for those
    three. A retired NPC takes the new profile at once (used when it is restored).
  - The profile is saved with the game by its asset path and loaded again with **Import State**, also when no placed
    actor or World Manifest names it. In a packaged game the asset must be cooked: it is when a Blueprint or C++
    reference names it; for profiles you pick at runtime by path, add them to your cook rules. A profile asset that is
    missing when a save is loaded is reported (`RuntimeProfileMissing`); NPCs that use it wait (Dormant) until it is
    registered again.
- **Destruction Policy** (NPC Routine component, `NPC Routine|Lifecycle`) decides what happens when your gameplay destroys
  the NPC's actor (**Destroy Actor**). Streaming, the director's own despawn, map travel and the end of play never apply
  it.

  | Policy | Effect |
  |---|---|
  | `Continue Simulation` (default) | the record continues virtually from the actor's last position |
  | `Retire` | the NPC is retired (reason `ActorDestroyed`) |
  | `Respawn` | the record continues; after **Respawn Delay Sec** game seconds the director embodies the NPC again as a director-spawned pawn where its record is, once that place is ready (the destroyed actor's class unless the profile names a Spawn Class). For the running session: a save loaded in place clears a waiting delay (the loaded state is embodied as soon as its place is ready), and a placed NPC whose actor was destroyed stays director-spawned; a new session embodies the NPC the usual way |

## 9. Save/load

- **Export State (Envelope)** / **Import State (Envelope, Report)** on the NPC Routine simulation (section [8](07_Time_Simulation_And_External_Clocks.md#8-time-and-catch-up): **Get HINRDSimulationSubsystem**). Store the `NPC Routine
  Save Envelope` struct in your own `USaveGame`. An incompatible envelope is refused with a report: the NPC state, the
  clock and a running catch-up are unchanged (profiles assigned at runtime that the save names and that exist in your
  project are registered before the check and stay registered).
- A save carries the routine content of every profile as it was at the save time, so a save of an earlier version of
  your game loads after you changed schedules: NPCs created right after the load start with it, and the new content
  applies from the load on.
- A placed NPC that has no record in the loaded save (for example one added after the save was made) is registered again
  from its NPC Routine component (diagnostic `RecordRecreated`).
- Optional A/B slot helper in C++ (`HINRD::SaveSlots::Save/Load`, torn-write safe).
- After a load, embodied NPCs are re-placed from the loaded records; activity progress is restored where the executor
  supports it (resume policy, section [10](04_Activities_Calendars_Profiles.md#10-activities)). Their facing is derived again from the loaded records (section [5](05_NPC_Components_And_Routine_Spots.md#5-routine-spots)); it is not
  stored in the save.
- The envelope records the plugin version that wrote it (informational; it never decides whether a save loads).
- Retired NPCs (section [8d](#8d-npc-lifecycle-retire-restore-change-profile)), profiles assigned with Set NPC Profile and scheduled profile changes (Next Boundary) are part
  of the saved state.
  A load never brings a retired NPC back; an NPC that is inside a building (section [10a](04_Activities_Calendars_Profiles.md#10a-go-inside)) is inside after the load.
- Write your save only after **Export State** succeeded (the demo's Save Demo graph, key F6, shows the order).
- A load restores each record at the time it was last evaluated before the save (section [8b](07_Time_Simulation_And_External_Clocks.md#8b-how-current-is-an-npc-lazy-exact-simulation)). If your code needs NPC
  state at the clock right after Import State, call **Advance Time (0, bBlocking = true)** first.

---

← [07 — Time, World Facts and the Off-Screen Simulation](07_Time_Simulation_And_External_Clocks.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [09 — Troubleshooting, Known Limitations and Support](09_Troubleshooting_And_Limitations.md) →
