# Quick Start

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 2. Quick start (about 10 minutes)

1. **Create the assets.** Content Browser > **Add** (or right-click) > **Artificial Intelligence > NPC Routine**:
   - **NPC Activity** (for example `Act_Work`). The optional **Display Name** ("Work") is what the Studio, the Inspector
     and the gameplay status show. Leave **Executor Template** empty for "stand and work", or choose a built-in executor
     (section [10](04_Activities_Calendars_Profiles.md#10-activities)).
   - **NPC Schedule** (`Sch_Villager`). It opens in the **Schedule Studio** (section [13](03_Schedule_Studio.md#13-schedule-studio)).
   - **NPC Routine Profile** (`Prof_Villager`): set **Schedule** to your schedule and **Spawn Class** to your NPC class.
     Set **Virtual Speed Cm Per Sec** (the speed of the NPC while it is not embodied, in cm per **game** second) to its
     walking speed: the pawn's **Max Walk Speed** divided by **Game Seconds Per Real Second** (600 / 60 = 10 for a
     default Character). 0 uses the project default of 150 cm per game second, which is about 15 times faster than a
     default Character walks (Validate World reports such differences as `HINRD.MAP.015`).
   - Optional: **NPC Calendar** for day types (market day, festival).
2. **Place a Routine Spot.** Add a **Routine Spot** component to an actor where the NPC should work (Add Component >
   Routine Spot) and set **Capacity**. The spot's stable id is assigned automatically; you never type it.
3. **Create a routine.** In the Schedule Studio drag on the **Mon** row of the timeline from 08:00 to 17:00 (a drag
   creates the entry for the weekday of its row; Day 0 is a Monday by default), or click **Add Entry** (it adds a
   one-hour Monday entry at 08:00) and set **Duration Minutes** to 540. To repeat the routine on other days, tick them in
   the entry's **Weekday Mask**. In **Details** set **Activity** = `Act_Work`, **Location > Kind** = **Spot**, and pick your spot in **Spot Id**: the
   picker lists the Routine Spots of the open level and of every built World Manifest by name. With the spot's actor
   selected in the level you can also click **use selected**. Save the schedule.
4. **Add the routine to a Character.** Add the **NPC Routine** component to your NPC (a Character with an AI controller,
   `Auto Possess AI` = Placed in World or Spawned) and set **Profile**. Or select the Character (or its Blueprint) and use
   **Make NPC...** (section [12c](11_Editor_Tools_And_NPC_Inspector.md#12c-make-npc-assistant)): it shows every needed change and applies only what you tick.
5. **Build the World Manifest.** Save the level, then use the **NPC Routine Director toolbar menu > Build World Manifest**
   (or **Tools > NPC Routine Director > Build World Manifest**). The dialog shows the exact target (the map's existing
   manifest, else `M_<YourMap>` next to the map) and afterwards the real result (spots, NPCs, issues). Rebuild after
   adding, moving or deleting spots or NPCs.
6. **Play.** The clock starts at Day 0 00:00 and runs 60 game seconds per real second, so 08:00 is 8 real minutes away:
   press **+1 h** in the NPC Inspector (step 7) or use the console command `hinrd.Time.Skip 28800` (development builds
   only) to get there at once.
   At 08:00 game time the NPC walks to the spot.
7. **Inspect the NPC.** Toolbar menu > **NPC Inspector** (also in the Tools and Window menus): select the NPC to see what
   it does now, where it goes, what comes next and why.
8. **Save/load and time skip.** Store **Export State** in your own SaveGame and call **Import State** after loading
   (section [9](08_Save_Load_And_Runtime_API.md#9-saveload)). Skip time with **Advance Time** / **Set Game Time** (section [8](07_Time_Simulation_And_External_Clocks.md#8-time-and-catch-up)) or the Inspector's **+1 h / +1 d**.
   Before packaging, run toolbar menu > **Check Packaging Readiness** once (section [6](06_World_Manifest_And_World_Partition.md#6-world-manifest-and-world-partition)).

---

← [01 — Installation and Requirements](01_Installation.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [03 — Schedules and the Schedule Studio](03_Schedule_Studio.md) →
