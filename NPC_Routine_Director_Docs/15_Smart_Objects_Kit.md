# Smart Objects Kit

> NPC Routine Director 1.0.0 · Unreal Engine 5.7 and 5.8 · This page is part of the documentation that also ships inside the plugin (`README.md` of the Smart Objects Kit example project).

A Blueprint-only integration kit that connects **NPC Routine Director** Routine Spots to Unreal Engine **Smart Objects**.
NPCs that perform a scheduled activity at a kit actor claim a real Smart Object slot, walk to it, face it, occupy it while
the activity runs and release it when they leave. The kit needs no C++ and no code in your project. NPC Routine Director
itself has no Smart Objects dependency: you only enable Smart Objects in projects that use this kit.

The kit is a free example project for customers of NPC Routine Director. It contains no part of NPC Routine Director:
install the plugin from Fab first (see *Installing*). See `LICENSE.md` for the terms of use.

## Requirements

| Requirement | Notes |
|---|---|
| Unreal Engine 5.7 or 5.8 | Use the kit download for your engine version. The kit assets are saved with Unreal Engine 5.7 so that both versions can open them; if you resave them in 5.8, they no longer open in 5.7. |
| NPC Routine Director 1.0.0 (from Fab) | Installed as an **Engine plugin** by the Epic Games Launcher (see [Installation](01_Installation.md#1-installation-and-requirements)). It enables StateTree and GameplayStateTree itself; StateTree enables PropertyBindingUtils (marked **Beta** by Epic in 5.7 and 5.8). |
| Engine plugin **SmartObjects** | Not marked Beta or Experimental itself. It enables the engine plugins **WorldConditions** (marked **Experimental** by Epic in Unreal Engine 5.7 and 5.8; the example definitions use its types), **TargetingSystem** (Beta), **GameplayAbilities** (which enables **DataRegistry**, Beta), **PropertyAccessEditor** and **PropertyBindingUtils** (Beta). |
| Engine plugin **GameplayBehaviorSmartObjects** | Marked **Experimental** by Epic. Enables **GameplayBehaviors** (Beta) and GameplayAbilities. Required by the kit as shipped: `BP_NRDSOK_SmartObjectSpot` uses its Gameplay Behavior *behavior definition* class as its default *Behavior Definition Class*, and the example definitions use it to mark a slot occupied (see *Customizing* for using another class). |

## Installing

1. Install **NPC Routine Director 1.0.0** for your engine version from your Fab library (Epic Games Launcher). It is
   installed into the engine as an Engine plugin. A Blueprint-only project needs the Engine plugin: a copy in the
   project's `Plugins` folder works in the editor, but the packaged game cannot load it ([Installation](01_Installation.md#1-installation-and-requirements)).
2. **Open the example project:** unzip the kit and open `NRD_SmartObjectsKit_Example.uproject`. The project enables
   NPC Routine Director, SmartObjects and GameplayBehaviorSmartObjects and opens the example map
   `NRDSmartObjectsKit/Example/L_NRDSOK_Example` (see *Example*). If the editor asks to convert the project to your
   engine version, choose your installed 5.7 or 5.8 version.
3. **Use the kit in your own project:** enable **NPC Routine Director**, **SmartObjects** and
   **GameplayBehaviorSmartObjects** in *Edit > Plugins* and restart the editor. Then, in the example project, right-click
   the `NRDSmartObjectsKit` folder in the Content Browser and choose *Migrate...*, and select your project's `Content`
   folder (or close both editors and copy the folder `Content/NRDSmartObjectsKit` into your project's `Content` folder).
   Keep the folder name: the assets reference each other under `/Game/NRDSmartObjectsKit/...`.

## What is in the kit

| Asset | Purpose |
|---|---|
| `Blueprints/BP_NRDSOK_SmartObjectSpot` | The actor you place: Smart Object component + Routine Spot + marker mesh. It is the Routine Spot's **reservation provider** (implements *HINRD Reservation Provider*). |
| `Blueprints/BP_NRDSOK_SmartObjectSpot_Chair` | Child Blueprint example: same logic, one-seat definition, capacity 1. Make one child per furniture type. |
| `Blueprints/BP_NRDSOK_UseSmartObject` | Activity executor: marks the NPC's claimed slot *occupied* while the activity is performed. |
| `Definitions/SOD_NRDSOK_Bench`, `SOD_NRDSOK_Chair` | Example Smart Object definitions (2 seats / 1 seat). |
| `Example/Act_NRDSOK_Sit`, `Act_NRDSOK_Idle` | Example activities (Sit uses the kit executor; Idle uses the plugin's Wait executor). |
| `Example/Sch_NRDSOK_*`, `Prof_NRDSOK_*` | Example schedules and profiles. |
| `Example/BP_NRDSOK_ExampleNpc` | Example NPC (Character with AI controller and a visible body). |
| `Example/L_NRDSOK_Example`, `M_NRDSOK_Example` | Example map and its World Manifest. The map brings its own sky, sun, sky light, fog and post-process settings (Lumen, exposure bias), so it does not depend on a sky or lighting setup of your project. |
| `Example/MI_NRDSOK_Example_Ground`, `_Furniture`, `_Npc` | Plain colours of the example map (floor, furniture markers, NPC bodies). The kit Blueprints themselves keep the engine's default material on their marker mesh - replace the marker mesh with your furniture (see *Customizing*). |

## Setting up your level

1. **Place** a `BP_NRDSOK_SmartObjectSpot` (or a child Blueprint) where the furniture is. Each placed actor gets its own
   Routine Spot id automatically.
2. **Schedule**: in your NPC Schedule, give the entry `Location = Spot` and pick the kit actor's Routine Spot.
3. **Activity**: use an activity whose *Executor* is `BP_NRDSOK_UseSmartObject` (or duplicate `Act_NRDSOK_Sit`).
4. **Fallback**: set the schedule's *Fallback Location* to another Routine Spot. NPCs that find no free slot go there.
5. **Build the World Manifest** (NPC Routine Director toolbar menu) after placing or moving kit actors. A kit actor whose
   Routine Spot is not in the manifest cannot register as provider and logs a message. The Routine Spot is then unknown
   to NPC Routine Director: schedule entries that use it are excluded at runtime (diagnostic `ContentIssues`: "unknown
   or missing Routine Spot"), so NPCs do not go there until you build the manifest. The last sentence of that log
   message ("NPCs use the Routine Spot's built-in slots") is inaccurate; the behaviour described here is correct.

## How it works

* **Claim** – when an **embodied** NPC starts an intent at the spot, NPC Routine Director asks the kit actor (*HINRD
  Claim*). The kit runs a Smart Objects query on its own object for that pawn (free, enabled slots that pass *Claim
  Filter* and the slot conditions), takes the slot nearest to the NPC and claims it natively. The plugin receives the slot
  location and facing. If no slot is free or the claim is refused, the answer is *not granted* – never a fake success.
* **Walk and face** – the NPC walks to the slot and turns to the slot's rotation.
* **Occupy** – when the activity starts, `BP_NRDSOK_UseSmartObject` marks the slot occupied (once; holds and resumes do not
  occupy twice).
* **Release** – the reservation is released when the schedule moves on, on a profile change, Retire, dematerialization
  (out of range, World Partition stream-out), destruction of the NPC, interrupts with *Replan*/*Skip* and save loads. The
  kit frees exactly that NPC's claim – never another NPC's.
* **Smart Object side changes** – a disabled slot or object frees the claims on it; a claim freed by other code or a Smart
  Object component that leaves the simulation ends the claim record. In all cases the NPC re-plans.
* **Provider gone** – when the kit actor is destroyed or streamed out it releases every claim first; NPCs then use the
  Routine Spot's built-in slots. When it loads again it registers again and NPCs claim anew.
* **Never saved** – claims live only in memory. After a load, World Partition stream-in or Restore, embodied NPCs claim
  again.

## Example

`L_NRDSOK_Example`: a bench (2 seats), a chair (1 seat), a square (plain Routine Spot) and four NPCs. From 08:00 to 12:00 two
NPCs sit on the bench and two want the chair: one sits, the other performs at the square (the schedule's fallback). At
12:00 they release their seats and walk back. Press Play and, within the first half minute, advance the clock to 07:30
with the console command `hinrd.Time.Skip 27000` (available in the editor and in development builds; the clock starts at
00:00 and runs 60 game seconds per real second). At 08:00 the NPCs walk to the furniture and sit down.

A time skip or a load that lands between 08:00 and 12:00 places the NPCs directly where their records are (a skip is
reconciled, the walk is not replayed): each NPC is placed on the seat the kit actor grants it - both bench NPCs on the
bench, one NPC on the chair. The NPC for which the chair has no free seat is not shown (`PlacementDeferred`, SpotFull, in
the Output Log); it retries and is placed when a seat becomes free, but it does not go to the square (see *Limitations*).

## Customizing

* **One Blueprint per furniture type**: create a child of `BP_NRDSOK_SmartObjectSpot`, select its *SmartObject* component
  and set your Smart Object definition; set the *RoutineSpot* capacity to the number of seats (used only while no provider
  is registered); replace the marker mesh.
* **Claim Filter** (per instance): Smart Objects request filter, e.g. activity requirements or behavior definition classes.
* **Behavior Definition Class** (class default): the behavior definition class used to mark a slot occupied. The slot (or
  the definition's defaults) must contain a behavior definition of this class.
* **Duration Sec** on the executor: finish the activity after N seconds (0 = until the schedule moves on). The slot stays
  occupied until the reservation is released.

## Limitations

* Contention is resolved only for **embodied** NPCs: virtual NPCs never hold Smart Object claims.
* An NPC that lost its seat (disabled slot or object, claim freed elsewhere) re-plans once; it does not return by itself when
  the slot is enabled again – it takes it the next time it plans at that spot.
* Interrupts and control leases with *Resume* keep the claim while the NPC is held (it keeps its seat).
* After a time skip or a load into an occupied window, embodied NPCs are placed on the seats the kit actor grants. An NPC
  for which no seat is free is not placed (`PlacementDeferred`, SpotFull) and retries with a growing interval; it takes a
  seat that becomes free but does not switch to the schedule's fallback spot before it plans its routine again. Walking
  into the window (as in the example) sends such an NPC to the fallback.
* Single-player only (like NPC Routine Director 1.0.0); multiplayer replication of claims is not supported.
* Tested on Win64 with Unreal Engine 5.7 and 5.8 in the editor and in packaged Development and Shipping builds; not tested
  on Mac or Linux.
* GameplayBehaviorSmartObjects (Experimental) is required as shipped: the base Blueprint `BP_NRDSOK_SmartObjectSpot`
  references its behavior definition class (class default and default definition). To work without it, change *Behavior
  Definition Class* and the Smart Object definition in the base Blueprint itself (a child Blueprint alone is not enough).
  Give every child Blueprint that sets its own definition, including the shipped `BP_NRDSOK_SmartObjectSpot_Chair`
  (`SOD_NRDSOK_Chair`), a definition without Gameplay Behavior behavior definitions, and stop using the example
  definitions `SOD_NRDSOK_Bench` and `SOD_NRDSOK_Chair` (both contain them). Then disable the plugin.

## Version and support

Smart Objects Kit 1.0.0 – see `CHANGELOG.md`. Requires NPC Routine Director 1.0.0 (*Get Reservation Provider* on the
NPC Routine director).

Support: Discord <https://discord.gg/vgpmnN6nCR> · Hanke Interactive on Fab: <https://www.fab.com/sellers/Hanke%20Interactive>

---

← [14 — Interruptions and AI Integration (Behavior Tree, StateTree, Smart Objects)](14_AI_Integration_StateTree_And_Smart_Objects.md) · [Documentation Index](INDEX.md) · [README](../README.md)
