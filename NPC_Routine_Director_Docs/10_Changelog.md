# Changelog

## 1.0.1

### Added
- Unreal Engine 5.9 support (tested with Unreal Engine 5.9.0).

### Fixed
- The built-in routine clock kept running while the game was paused.
- With External Move Policy set to "Warn", a patrol could stop for good after another system took over the NPC's move. The routine now issues its move again after the navigation retry delay.
- Build World Manifest could crash the editor when an unsaved asset of another type already used the manifest's path. It now reports the conflict and stops.

### Changed
- Clearer wording for two settings tooltips and the SCH.013 schedule warning.
- Documentation: added notes on moving or instancing levels, streaming sublevels, World Partition with Level Instances, and resetting routines for a new game.

### Compatibility
- Unreal Engine 5.7, 5.8 and 5.9 (the same features on all three).
- Platforms: Win64, Mac, Linux.

## 1.0.0 – Initial release

NPC Routine Director gives NPCs weekly routines that keep running while they are off-screen, catch up exactly after time skips and continue after a save is loaded, with World Partition support, runtime lifecycle control, native StateTree integration and editor tools to author, preview and validate routines. For single-player games in Unreal Engine 5.7 and 5.8.

### Added

**Authoring**
- Schedule Studio for NPC Schedule assets: timeline editing, searchable entries list, details, validation, schedule analysis and a seven-day preview; every edit is one undo step.
- NPC Activity, NPC Schedule, NPC Routine Profile and NPC Calendar assets: weekday masks, priorities, entries that pass midnight, fallback activity and location, day-type layers and World Fact conditions.
- Routine Spots with capacity, automatic slots, facing direction and stable ids; Start Spots for placed NPCs.

**Runtime**
- NPC Routine component for any AI-controlled pawn (HomeBound and DirectorManaged mobility; Routine Driven, Brain Hosted and Observe Only brain modes); NPC Routine Spawner.
- Virtual simulation of off-screen NPCs, evaluated exactly on demand, with a configurable per-frame catch-up budget.
- Time control: Advance Time, Set Game Time, the built-in clock or your own clock as an external time source, Apply External Time Jump.
- World Facts with recorded history and scheduled changes.
- World Manifest per map for World Partition, built from the toolbar and cooked with its map.
- Go Inside: NPCs walk to an entrance, go inside and come out again later.
- NPC lifecycle: Retire NPC, Restore NPC, Set NPC Profile (immediately or at the next schedule boundary), destruction policies, Persistent Identity Keys for NPCs spawned by your code.
- Queries and events: Get NPC Map Entries, Get NPC Routine Status, Explain NPC Routine, routine and lifecycle events.
- Save and load: Export State and Import State with a versioned save envelope for your own SaveGame.
- Built-in activity executors (Wait, Move To, Play Montage, Patrol, Wander, Interact, Run Behavior Tree, Sequence); custom executors in Blueprint or C++.
- Interruptions with resume policies and a control lease.

**AI integration**
- Native StateTree module: tasks Execute Daily Routine, Take Control, Interrupt Routine, Listen For Routine Events; conditions Routine State, Activity Matches, At Intent Spot; property function Get Routine Intent; routine events.
- Behavior Tree task, service and decorator.
- Reservation provider interface for Smart Objects and other reservation systems (the separate, free Smart Objects Kit example project implements it).

**Editor tools**
- Routine Time Scrubber in the level viewport (the first two weeks of a new game, without Play).
- Validate World and schedule analysis with findings in the Message Log.
- Make NPC assistant for Pawns and Characters, one undoable step.
- NPC Inspector for Play In Editor; in-world labels, Gameplay Debugger category and console commands in development builds.
- Level Editor toolbar entry, Build World Manifest, Check Packaging Readiness.

**Demo**
- Routine Village: a World Partition map with ten villagers, a farm district, Go Inside at night, a StateTree-hosted villager, retire/restore, a runtime profile change, a spawned visitor with a stable identity, save/load, a NOW / NEXT / WHY panel and an NPC map built on the public API (demo art by Kenney, CC0).

### Compatibility
- Unreal Engine 5.7 and 5.8 (the same features on both).
- C++ code plugin with full source: HINRDCore (Runtime), HINRDStateTree (Runtime), HINRDEditor (Editor).
- Requires the engine plugins StateTree and GameplayStateTree (enabled with the plugin); StateTree enables PropertyBindingUtils, marked Beta by Epic.
- Platforms: Win64, Mac, Linux.
- Single-player (standalone) games.

---

← [09 — Troubleshooting, Known Limitations and Support](09_Troubleshooting_And_Limitations.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [11 — Editor Tools and NPC Inspector](11_Editor_Tools_And_NPC_Inspector.md) →
