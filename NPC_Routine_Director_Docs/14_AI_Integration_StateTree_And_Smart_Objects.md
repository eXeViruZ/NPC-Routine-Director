# Interruptions and AI Integration (Behavior Tree, StateTree, Smart Objects)

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 11. Interruptions and AI integration

- Interrupt: **Interrupt NPC** (by id; virtual NPCs need a duration) or the component's **Interrupt**; release with
  **Release NPC Interrupt**. Request: **Reason**, **Priority**, **Policy** (`Resume`, `Restart`, `Skip`, `Replan`),
  **Duration Sec**, **Persist When Virtual**. Overlapping interruptions: the most disruptive policy wins. An NPC holds at
  most **Max Interrupt Depth** interruptions (project setting, default 4); one more rejects the weakest
  (`RejectedOverflow`).
- Control lease (another system takes the pawn): **Acquire NPC Control** / **Release NPC Control** (higher priority
  preempts, `On Control Lease Revoked`). Exactly one movement owner at any time (**Get NPC Movement Owner**).
- Foreign moves while the routine owns movement: `External Move Policy` (`Yield` default, `Warn`).
- Behavior Tree: **Run Routine Activity (NPC Routine)** task, **Publish Routine Intent (NPC Routine)** service,
  **Routine State (NPC Routine)** decorator. The decorator checks the routine when its branch starts; it offers no
  observer aborts. **Run Routine Activity** needs profile Brain Mode `Brain Hosted`: on another profile it fails and the
  diagnostic `HostRefused` is reported once.
- StateTree (module `HINRDStateTree`; category **NPC Routine** in the StateTree editor; the Actor context is the NPC pawn
  or its AI controller):
  - Tasks: **Execute Daily Routine** (the tree hosts the routine's current activity; profile Brain Mode `Brain Hosted`),
    **Take Control** (a control lease while the state is active), **Interrupt Routine** (interrupts the NPC of the
    context or a Target NPC by id - also one that is not embodied or inside a building, then with Duration Sec > 0),
    **Listen For Routine Events** (sends routine changes as StateTree events; its **Events** filter selects what it
    sends, and each event reaches a tree once, also when several Listen tasks of that tree accept it). A transition
    that selects the running state again (from one of its child states) keeps the hosting, the lease and the
    interruption of these tasks. Interrupt Routine without a **Reason** compiles with a warning (bind it, or set one);
    at runtime a request without a reason is refused.
  - Conditions: **Routine State** (Is Embodied, Has Intent, Is Traveling, Is Performing, Is Activity Running, Is
    Activity Finished, Is Blocked, Is Waiting For Spot, Is Held, Is Interrupted, Is Control Leased, Routine Owns
    Movement, Is Brain Hosted Profile, Is Hosted), **Activity Matches** (activity tag), **At Intent Spot**.
  - Property function: **Get Routine Intent** (activity, location, spot, facing, phase, movement owner).
  - Events (gameplay tags `NPCRoutine.Event.*`): IntentChanged, ActivityStarted, Arrived, ActivityFinished, Blocked,
    Interrupted, HoldEnded, LeaseRevoked, ReservationInvalidated, Embodied, Virtualized, WentInside, CameOutside,
    TimeSkipped, StateImported, Retired, Restored, ProfileChanged. Each change is sent once; the tree processes it on its
    next tick.
  - Brain Mode `Routine Driven` pauses the AI controller's brain - also a StateTree AI component - while the routine owns
    movement. Use `Brain Hosted` for NPCs whose StateTree runs the routine.
- Other brains: **Begin Hosted Routine Activity**, **End Hosted Routine Activity**, **Is Hosted Routine Activity Done**,
  **Get Routine Intent**; custom brains implement `HINRD Brain Adapter`.
- Smart Objects: the routine reserves places at a Routine Spot through a reservation provider. Implement
  `HINRD Reservation Provider` in your own actor and register it with **Register Reservation Provider** (**Get
  Reservation Provider** returns it), or use the **Smart Objects Kit**: a Blueprint-only implementation (native claim of
  the nearest free slot, facing, occupancy while the activity runs, release, invalidation, World Partition stream-out)
  with an example map, distributed as a separate free example project (available through the plugin's Fab page; it
  requires NPC Routine Director); see the kit's README. Claim access, claim events and the activity context for external executors
  are listed in section [8c](08_Save_Load_And_Runtime_API.md#8c-npc-map-events-and-integration-hooks).
- The Location kind **Smart Object** is reserved (there is no native Smart Objects module): it is hidden from new
  authoring; content created by code that uses it loads, is performed where the NPC stands, and is reported by validation
  (`HINRD.SCH.015` / `HINRD.PRF.005` warnings). Use Location `Spot` with the Routine Spot of a kit actor instead.

---

← [13 — Project Settings](13_Project_Settings_Reference.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [15 — Smart Objects Kit](15_Smart_Objects_Kit.md) →
