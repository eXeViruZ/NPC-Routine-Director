# Editor Tools and NPC Inspector

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 12. Editor tools and toolbar

The Level Editor toolbar has one **NPC Routine Director** entry (icon: a figure with a route to a target marker) next to
the Play controls:
- **Main button:** opens the Schedule Studio. If a Schedule Studio is already open, the most recently used one is
  brought to the front; no second window is opened. If none is open, the menu below opens so you can pick a schedule.
- **Arrow (menu):**
  - **Schedule Studio** - your NPC Schedule assets (up to 20, by name; "(open)" marks schedules already open). With no
    schedule in the project the menu says so and how to create one.
  - **NPC Inspector** - opens or focuses the Inspector tab.
  - **Routine Time Scrubber** - switches the routine preview of the open level on or off (section [12a](#12a-routine-time-scrubber)).
  - **Make NPC...** - sets up the selected Character / Pawn or Pawn Blueprint (section [12c](#12c-make-npc-assistant)).
  - **Build World Manifest** - as in section [6](06_World_Manifest_And_World_Partition.md#6-world-manifest-and-world-partition); disabled while Play In Editor runs.
  - **Validate World** - the read-only world validation (section [12b](#12b-validate-world-and-schedule-analysis)).
  - **Check Packaging Readiness** - the read-only packaging check of section [6](06_World_Manifest_And_World_Partition.md#6-world-manifest-and-world-partition).
Main menu entries (same actions as in the toolbar menu):
- **Tools > NPC Routine Director:** **NPC Inspector**, **Build World Manifest**, **Routine Time Scrubber**, **Make NPC...**
  and **Validate World**.
- Right-click a Character or Pawn in the level (or a Pawn Blueprint in the Content Browser): **Make NPC (NPC Routine
  Director)...**.
- **Window > NPC Routine Director:** **NPC Inspector**.
- The NPC Inspector is also listed under **Tools > Debug**.

The Schedule Studio opens from the toolbar or by double-clicking an NPC Schedule; **Check Packaging Readiness** is in the
toolbar menu (console `HINRD.CheckPackaging`). Asset creation is in the Content Browser (**Add > Artificial
Intelligence > NPC Routine**).

## 12a. Routine Time Scrubber

Toolbar menu or **Tools > NPC Routine Director > Routine Time Scrubber** shows a bar at the bottom of the level viewport.
Pick a **day** (Day 0 to Day 13: two weeks, so you see every weekday and the week boundary) and drag the **time** slider
(or use the one-hour arrows); the viewport shows where every NPC of the level is at that moment, without Play In Editor:
- a marker per NPC (filled: outside, hollow: inside a building through Go Inside, red: not exact - for example a profile
  without a schedule), a label with name, activity and state, and for travelling NPCs a line to the destination;
- choose an NPC in the bar (or select its actor in the level) to highlight it with its entry, destination and arrival;
  with an NPC chosen in the bar, **Only** hides the others (an NPC that is only selected in the level is highlighted but
  not isolated); **Markers / Labels / Routes** switch the layers;
- **Reset** returns to Day 0 00:00; **Refresh** reads the World Manifests, assets and the level again.

What you see is the **virtual routine of a new game**: every NPC starts at Day 0 00:00 where the World Manifest places it
(Start Spot rules of section [4](04_Activities_Calendars_Profiles.md#4-characters-and-profiles)), no interruptions, no gameplay calls. **Facts** in the bar sets global World Facts from
Day 0 (for example `Festival=1`); empty = no fact set, as in a new game. The lines are **straight virtual travel, not
NavMesh paths**: a loaded NPC walks along the navigation mesh at its own speed and can arrive later (Validate World
compares both speeds).

The preview uses the **saved World Manifest**, like the game: NPCs and spots in World Partition cells that are not loaded
are shown from the manifest, nothing is loaded. The status line says when the manifest is missing, outdated or does not
match the loaded level (moved, added, deleted or changed NPCs and spots) and offers **Build World Manifest...** (asks
first) and **Validate World**. The preview never changes the level or any asset, never saves, and stops while Play In
Editor runs; close it with the **x** in the bar.

## 12b. Validate World and schedule analysis

**Validate World** (toolbar menu, **Tools > NPC Routine Director**, the Time Scrubber bar, console `HINRD.ValidateWorld`)
checks the open level read-only and lists the results in the **Message Log** (category NPC Routine Director; asset links
open the asset):

| Code | Meaning |
|---|---|
| `HINRD.MAP.001` / `002` / `003` / `004` | level not saved / no World Manifest / several manifests / manifest outdated |
| `HINRD.MAP.005` | the manifest does not match the loaded level (what changed: position, facing, profile, Start Spot, Mobility, name, capacity, tags, slot spacing, slot alignment) - rebuild it |
| `HINRD.MAP.006` / `007` | objects in unloaded World Partition cells (from the manifest) / unsaved level changes |
| `HINRD.MAP.008` / `009` | NPC without profile / profile without schedule |
| `HINRD.MAP.010` | Start Spot unknown or of another map |
| `HINRD.MAP.011` / `012` | content errors in the schedules of this map / an NPC is not exact in the new-game run |
| `HINRD.MAP.013` | an entry uses a Routine Spot of another map |
| `HINRD.MAP.014` | travel does not fit the entry: the NPC never arrives (warning), or only a loaded NPC walking the straight line would arrive too late (info). Both are **minimum** times: the real path is at least as long |
| `HINRD.MAP.015` | the profile's virtual speed differs strongly from the pawn's walking speed (Max Walk Speed in cm per real second divided by Game Seconds Per Real Second); nothing is changed |
| `HINRD.MAP.016` | more NPCs perform at a Routine Spot at the same time than its Capacity (the routine's demand; NPCs inside a building and NPCs that only wait there after their entry ended are not counted; Smart Object reservations are not part of this check) |
| `HINRD.MAP.017` / `018` | manifest build issue / an actor with more than one NPC Routine component |

The **schedule analysis** runs the schedule's own resolver for every combination of weekday and day types that the
schedule's calendar produces (with the previous day, for entries that pass midnight, and Day 0, which has no previous day),
with and without the entries' Fact Conditions:

| Code | Meaning |
|---|---|
| `HINRD.SCH.018` (warning) | the entry can never be selected: higher-ranked entries without Fact Conditions always cover it |
| `HINRD.SCH.019` (info) | never selected on the listed days / day types, although it is scheduled there |
| `HINRD.SCH.020` (info) | selected only while fact-conditioned entries above it are not eligible (a conditional override - often intended) |
| `HINRD.SCH.021` (info) | selected only for part of its time (an entry above it overlaps) |

The analysis appears in the Schedule Studio's Validation tab (double-click selects the entry) and in Data Validation
(only `SCH.018` there, as a warning). It never changes data.

## 12c. Make NPC assistant

Select a Character or Pawn in the level - or a Pawn Blueprint in the Content Browser - and choose **Make NPC...**
(toolbar menu, **Tools > NPC Routine Director**, or right-click > **Make NPC (NPC Routine Director)...**). The assistant
shows what is there and what it would change; only ticked changes are applied, in one undo step:
- add the **NPC Routine** component (never a second one),
- **AI Controller Class** = AIController when none is set (a custom AI controller is always kept; a class that is not an
  AI controller is replaced only with an explicit option),
- **Auto Possess AI** = Placed in World or Spawned, **Use Acceleration For Paths** on (Characters),
- **Profile**: an existing one or a new profile (with a new empty schedule unless you untick it; a profile without a
  schedule leaves the NPC Dormant, and the result says so). A profile that is already set is replaced only with an
  explicit option. For a new profile the result also gives the **Virtual Speed Cm Per Sec** that matches the pawn's
  walking speed.
For a placed actor of a Blueprint class you choose **the Blueprint class** (every placed and spawned NPC of it) or **this
actor only**. Blueprint changes are compiled, never saved. Placed actors keep values they override. Each placed NPC gets
its own identity from the component; for a Blueprint class the assistant can mark the placed actors of the open level as
modified so that saving the level stores their identities. Then save, and rebuild the World Manifest (the result offers
**Build World Manifest...**).

Undo / Redo (Ctrl+Z / Ctrl+Y) reverts or repeats the setup, including the Blueprint's component list and class defaults
(the Blueprint is recompiled); it touches only what the assistant changed. New profile and schedule assets are not removed
by Undo; delete them if you do not want them. Child Blueprints that inherit a changed class default follow it (a child that
sets its own value keeps it). If a placed actor, a child Blueprint or a construction script already has its own NPC Routine
component, the Blueprint class gets none (never a second component). Not supported (refused, nothing changed): actors that
are not Pawns, player pawns, Blueprints with compile errors, and running it while another editor operation is still open.
Mobility, Brain Mode, Behavior Trees and StateTrees are never changed. With a custom AI controller that runs its own
Behavior Tree or StateTree, set the profile's Brain Mode to `Brain Hosted` and host the routine with the Behavior Tree task
**Run Routine Activity** or the StateTree task **Execute Daily Routine** (section [11](14_AI_Integration_StateTree_And_Smart_Objects.md#11-interruptions-and-ai-integration)); the assistant's note says the same.

## 14. NPC Inspector and diagnostics

**NPC Inspector** (toolbar menu, **Tools > NPC Routine Director**, **Window > NPC Routine Director** or **Tools >
Debug**). Works while Play In Editor
runs: a world line (game time, NPC count, problems), an NPC list (NPC / State / Activity / Status; filters Embodied /
Virtual / Problems only; search by name, `#tag` or activity; Esc clears the search), a readable **summary** of the selected NPC (profile, state,
now, the record's destination and logical position with its certainty, for an embodied NPC also **Pawn** - where its pawn
stands, which can differ from the record by a slot offset, a fallback spot when the spot is full or a walk in progress -
and next) and developer detail (the resolver's **Why**, the next 24 h, trace,
execution log, diagnostics), health and catch-up figures, and time buttons +1 h / +1 d. NPCs are shown as
`<Profile> #a1b2c3` (stable short tag of the id). Positions that are not exact are labelled as such; unresolved records
show no current location.

Also (development builds, not Shipping): Gameplay Debugger category **HINRD**; in-world labels `hinrd.Labels 1` (full) /
`2` (compact), `hinrd.Labels.MaxDistance` (default 3000 cm), `hinrd.Labels.Max` (default 16), `hinrd.Labels.Stack`;
console `hinrd.Dump`, `hinrd.Inspect <#tag or id prefix>`, `hinrd.Health`, `hinrd.Spots.Validate`, `hinrd.Time.Skip`.

---

← [10 — Changelog](10_Changelog.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [12 — Demo Walkthrough](12_Demo_Walkthrough.md) →
