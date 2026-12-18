# Schedules and the Schedule Studio

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 3. Schedules

- **Entries**: weekday mask (Mon..Sun), **Start Minute** (0-1439), **Duration Minutes** (1-1440, may pass midnight),
  **Priority** (higher wins when entries overlap), **Activity**, **Location**, optional **Fact Conditions** (World
  Facts, section [8a](07_Time_Simulation_And_External_Clocks.md#8a-world-facts-and-gameplay-queries)), **Display Name**.
- **Live Conditions** are not supported in 1.0.1 and are not shown in the editor. An entry that still carries live
  conditions (data created by code) is never selected; Data Validation and the Studio report it as the error
  `HINRD.SCH.017`. Use Fact Conditions for conditions that depend on the game.
- **Location kinds**: **Spot** (one Routine Spot), **Spot Tag Query** (any Routine Spot whose tags match; the choice is
  fixed per NPC), **Slot** (a named location of the NPC's profile, **Location Slots**: Home, Work, ...), **Fixed
  Transform** and **In Place** (wherever the NPC is).
- **Fallback Activity / Fallback Location**: used when no entry applies or an entry cannot be performed.
- **Layers** (optional): extra entry sets with **Active Day Types** and **Priority Bias**; day types come from an optional
  **NPC Calendar** (rules: weekdays, periodic, ranges, explicit days). Schedules without their own calendar use the
  project setting **Default Calendar** (empty = no day types).
- Validation runs in the Studio and on save (codes `HINRD.SCH.0xx`, `HINRD.CAL.0xx`, `HINRD.PRF.0xx`). Invalid data is
  shown, never repaired silently. The Studio also lists entries that are hidden by others (`HINRD.SCH.018`-`021`,
  section [12b](11_Editor_Tools_And_NPC_Inspector.md#12b-validate-world-and-schedule-analysis)). A **Spot Tag Query** is checked against the Routine Spots of a world (Validate World), not in the
  asset alone.

## 13. Schedule Studio

Opens on double-click of an NPC Schedule, from the toolbar, or after creating a schedule in the Content Browser. Tabs:
**Timeline** (drag empty space = create, drag block = move, drag edge = resize, Shift+drag = marquee, Ctrl+wheel = zoom),
**Entries** (sortable, searchable list; Ctrl+F focuses the search, Esc clears it), **Details**, **Validation**, **Preview** (7-day
preview with the production resolver; pick a profile for slot locations). Keys: Del, Ctrl+C/V/D, arrows nudge,
Shift+arrows resize, F focus. The Entries search and the timeline highlight use the same rule (entry name or "(unnamed
#N)", activity display name, activity asset name). Moving or duplicating (Ctrl+D, **Duplicate**) an entry whose timing is
invalid (shown red) is refused until the timing is fixed; the timeline's right-click **Duplicate to all other days**
copies it with its invalid timing (the copies are shown red too). Studio toolbar: Validate, Add Entry, Duplicate and Delete (with a selection), Day/Week,
Next Day (day view), Zoom In/Out, Snap. An empty schedule shows how to start. Every edit is one undo step. Very large
schedules (around 1,000 entries) take noticeably longer per edit.

---

← [02 — Quick Start](02_Quick_Start.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [04 — Characters, Profiles, Activities and Go Inside](04_Activities_Calendars_Profiles.md) →
