# Time, World Facts and the Off-Screen Simulation

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 8. Time and catch-up

- **Where the time, World Fact and save nodes are (the NPC Routine simulation):** they belong to the Game Instance
  subsystem `UHINRDSimulationSubsystem`. In a Blueprint graph, right-click and search for `HINRDSimulationSubsystem`,
  place **Get HINRDSimulationSubsystem** (listed under **GameInstance Subsystems**), then drag from its blue output pin
  and search for the node by name, for example **Advance Time**. These nodes are listed under **NPC Routine > Time**,
  **NPC Routine > World Facts** and **NPC Routine > Save**. In C++: `GetGameInstance()->GetSubsystem<UHINRDSimulationSubsystem>()`.
- Game clock: `Game Seconds Per Real Second` (default 60). On the simulation: **Advance Time (Seconds, bBlocking)**, **Set Game Time (Target, bBlocking)**
  (absolute, forward only: "sleep until Day 3 07:00"), **Get Game Time**, `Get Clock`, `Set Time Scale` (0 = paused).
  Console (development builds only): `hinrd.Time.Skip <seconds>` (refused while an external time source drives the
  clock).
- **Time model:** whole game seconds since **Day 0 00:00:00**; Day 0's weekday is the project setting **Day 0 Weekday**.
  Valid range Day 0 to Day 10,000. Time never runs backward: a target before the clock is refused and nothing changes.
- **Time helpers** (Blueprint, `NPC Routine|Time`): **Make Routine Game Time**, **Break Routine Game Time**, **Format
  Routine Game Time** ("Thu Day 3 07:30"), **Get Seconds Until Time Of Day**, **Game Time + Seconds**.
- **Your own day/night system (external time source):** implement the interface **NPC Routine Time Source**
  (`IHINRDTimeSource::GetRoutineGameSeconds`, game seconds since Day 0) on the object that owns your clock and call **Set
  External Time Source** on the simulation. The simulation then reads your clock once per tick instead of its own. Your
  value must never decrease: a smaller value is rejected and the clock waits (status **BehindClock**) until your clock
  passes it again. Ordinary progress of your clock (every frame, any step size) needs nothing else: the NPC clock follows
  and the records catch up within the frame budget. For an **intentional jump** of your clock (sleep, fast travel, "skip
  to morning") call **Apply External Time Jump** right after your clock jumped (see below). If the source
  object is destroyed (for example with its level) the clock waits (**SourceLost**): set a new source after map travel,
  or **Clear External Time Source** to return to the built-in clock.
  - Recommended: a source owned by the Game Instance (your GameInstance class or a Game Instance subsystem) keeps driving
    the clock through every map travel without any call. A source owned by a level actor is destroyed with that level;
    calling **Set External Time Source** again with the same object (for example from every level's BeginPlay) is safe.
  - Map travel never resets the simulation, the clock or the records (exception: the shipped demo map removes its own
    NPCs when it ends, section [18](12_Demo_Walkthrough.md#18-shipped-demo)). **Get Time Source Status** shows mode, state, last
    value and rejections. With an external source, skip time on your own clock (the Inspector's time buttons refuse).
  - The source is not saved: restore your clock from your save game before or after **Import State**; until it reaches
    the loaded time the NPC clock waits.
- **Intentional jumps of your own clock - Apply External Time Jump (bBlocking):** call it on the simulation **in the same
  frame, after** your clock has jumped forward:
  1. Advance your own clock (for example `GameSeconds = GameSeconds + 8 * 3600`).
  2. **Apply External Time Jump** (`bBlocking` false = catch-up within the frame budget, true = before the call returns,
     for example behind a loading screen).
  The simulation reads your clock once and treats the difference exactly like **Advance Time**: the records catch up
  exactly, and NPCs that have an actor are re-placed from their records instead of finishing their old walk (section [8b](#8b-how-current-is-an-npc-lazy-exact-simulation)).
  Your source stays set; nothing else changes. The node returns a result:
  | Result | Meaning (every result except Applied changes nothing) |
  |---|---|
  | `Applied` | the NPC clock now equals your clock; the jump is a time skip |
  | `NoChange` | your clock equals the NPC clock: advance your clock first, then call. If your clock jumped in an earlier frame, the NPC clock already followed it as ordinary progress (the jump can no longer be applied as a skip) |
  | `NoExternalSource` | no external time source is set: use **Advance Time** / **Set Game Time** |
  | `SourceUnavailable` | your time source object no longer exists (its level was unloaded): set it again |
  | `InvalidSourceValue` | your clock reports a value outside Day 0 to Day 10,000 |
  | `BackwardRejected` | your clock reports a time before the NPC clock (time never runs backward) |
  | `NotAuthoritative` | no simulation, or a network client (single-player only) |
  Every refusal is also listed as an `ExternalTimeJumpRefused` diagnostic; an applied jump as `ExternalTimeJumpApplied`.
  C++: `UHINRDSimulationSubsystem::ApplyExternalTimeJump(bool bBlocking)` returns `EHINRDExternalTimeJumpResult`.
- Catch-up is budgeted per frame (`Catch Up Frame Budget Ms`, default 2 ms).
- Approximation is off and needs two keys (project setting and per-profile opt-in); approximated records are marked.
- History retention: `History Retention Days` (default 14).

## 8a. World Facts and gameplay queries

- **World Facts** are integer values keyed by a Gameplay Tag, globally or per map ("World Scoped"). Schedule entries can
  require them (**Fact Conditions**, for example `Weather.Raining == 1`). Facts are journaled: NPCs that are unloaded or
  catch up after a time skip see every change at the time it happened.
  - **Set World Fact (Fact, Value, World Scoped)**: effective now. If NPCs were already evaluated at this exact game
    second, the change takes effect one game second later (`bDeferred`, see `EffectiveTime`) so no NPC's past is
    rewritten; a **Get World Fact** in the same frame still returns the previous value.
  - **Set World Fact At (Fact, Value, Effective Time, World Scoped)**: schedule a future change (a festival from Day 3
    08:00). Times before the clock are refused (`RejectedPast`); history is append-only.
  - **Get World Fact (Fact, World Scoped)** returns a status and the value: `Set`, `NotSet` (never set; conditions compare
    against 0), `HistoryUnavailable`, `InvalidFact`, `NoSimulation`.
  - Facts are part of **Export State** / **Import State**.
- **Readable NPC status** (`NPC Routine|Status`): **Get NPC Routine Status (NPC)** returns the current schedule entry and
  activity with readable names, the occurrence start and end, destination (and Routine Spot), position certainty,
  interruption, and the **next** activity with its start time. "Next" is a prediction: it uses the facts known now
  (including scheduled future changes), assumes no interruption and looks 24 game hours ahead. For Unresolved, Invalid or
  Dormant NPCs the status says so (`bHasProblem`, `ProblemReason`) and leaves activity and destination empty.
  **Explain NPC Routine** returns the resolver's explanation (candidate entries and why one was chosen).
  **Get NPC Id Of Actor** gives the id of an actor with an NPC Routine component.

## 8b. How current is an NPC? (lazy-exact simulation)

NPC Routine Director does **not** move every NPC to the current clock every frame. Every NPC record is **exact at its own
last evaluated time**. When a record is moved forward, every schedule boundary, World Fact change and arrival in between
is processed exactly and in order; the gap is never filled with a guess. This keeps thousands of off-screen NPCs cheap.

- **Current game clock** - **Get Game Time** / `Get Clock`.
- **Last evaluated NPC time** - the record's `Cursor` (**Get Record View**). State, activity, destination and position of
  the record are the exact values at this time. It is never later than the clock.
- **Virtual (off-screen) NPC** - a record without a pawn; its last evaluated time may be behind the clock.
- **Embodied NPC** - before a pawn is placed or resumes its routine, its record is brought exactly to the clock. If that
  cannot be proven (Unresolved record), the NPC is not placed (`MaterializationDeferred`); nothing is guessed.
- **Embodied NPC and a time skip** - after **Advance Time** / **Set Game Time** moves the clock forward, every embodied NPC
  is brought to its record before it acts again: its pre-skip movement is cancelled, it is re-placed where the record says
  (at a Routine Spot on its own slot; if that is not possible it is not shown until it is, `PlacementDeferred`), and its
  position from before the skip is never written back into the record. An NPC whose movement your game holds at that
  moment (control lease, a foreign move, an interruption that is still running) stays with its holder.
- **Jumps of your own clock (external time source)** - call **Apply External Time Jump** in the frame in which your clock
  jumped (section [8](#8-time-and-catch-up)): embodied NPCs then behave exactly as after **Set Game Time** (above). Without the call a forward
  jump counts as ordinary clock flow: the records catch up, but embodied NPCs are not re-placed; an NPC that still walks
  its earlier route keeps doing so, and if it is released or its cell unloads before it arrives, its actor's position
  becomes its recorded position again (it continues from there). There is no automatic jump detection (no threshold):
  only the call marks a jump.
- **Saved state** - **Export State** stores each record at its own last evaluated time, the clock, the history the
  records still need, and a running catch-up job. **Import State** restores exactly that.

| Trigger | What happens |
|---|---|
| A pawn is placed (player comes near, a cell loads, after Import State) or resumes | that NPC's record is brought exactly to the clock first |
| **Advance Time** / **Set Game Time** | a budgeted catch-up job brings all records to the new clock (`bBlocking` = true: before the call returns) |
| **Apply External Time Jump** | like Advance Time: a catch-up job brings all records to the new clock (`bBlocking` = true: before the call returns) |
| A forward jump of your external clock without Apply External Time Jump | ordinary clock flow: the background pass below (a jump of 1 game hour or more starts the job in the same frame) |
| Background pass | while no job runs, a job starts once the clock is at least 1 game hour past the last pass; a new game and every Import State reset the last pass |
| A save taken while a catch-up job was running | Import State resumes that job |
| Interrupt Virtual, Set World Fact | the record is advanced first, or the fact change is deferred by one game second; no past is rewritten |

So a virtual NPC is usually at most about one game hour behind the clock (longer only while a large catch-up job runs).

How to see it: **Get NPC Routine Status** reports `bCatchingUp` = true whenever the record is behind the clock; its
"current" fields then describe the NPC at its last evaluated time, while **NEXT** and **Explain NPC Routine** refer to
the current clock. The NPC Inspector and the in-world labels show "(catching up)".

When gameplay needs the exact state at the clock (a quest check, a dialogue line):
- Blueprint: **Advance Time (Seconds = 0, bBlocking = true)** brings every record to the clock without moving the clock.
- C++: `UHINRDSimulationSubsystem::EnsureCurrent(NpcId)` for one NPC, or `RequestPriority(NpcId)` so the next budgeted
  job evaluates that NPC first.
- **Get NPC Routine Status** only reads; it never advances a record.

What you can rely on: a save/load loses or invents no history; a record never moves backward; once a record is brought to
the clock its state is identical to an uninterrupted exact simulation, also after a save taken during a running catch-up
job; a record behind the clock is always reported as catching up. Not promised: that every NPC is at the current clock
every frame, or that NPCs which were behind when you saved are current right after Import State.

---

← [06 — World Manifest and World Partition](06_World_Manifest_And_World_Partition.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [08 — NPC Map, Events, Lifecycle and Save/Load](08_Save_Load_And_Runtime_API.md) →
