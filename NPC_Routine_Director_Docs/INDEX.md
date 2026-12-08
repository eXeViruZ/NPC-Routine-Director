# NPC Routine Director — Documentation Index

**Product:** NPC Routine Director · **Version:** 1.0.0 · **Unreal Engine:** 5.7 and 5.8 · **Plugin Type:** Editor + Runtime (C++ code plugin)

This documentation takes you from installing NPC Routine Director to your first NPC with a working routine, and then serves as the reference for schedules, Routine Spots, time and catch-up, save/load, the NPC lifecycle, World Partition, AI integration, the editor tools and the runtime API. It is the same text as the documentation inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`), split into pages; the section numbers are the same in both.

Back to the [README](../README.md).

## Documents

| No. | Page | Sections | Content |
|---|---|---|---|
| 01 | [Installation and Requirements](01_Installation.md) | 1 | Installing from Fab, Engine plugin or project plugin, Content Browser, requirements and engine plugin dependencies |
| 02 | [Quick Start](02_Quick_Start.md) | 2 | Create the assets, place a Routine Spot, author a routine, add it to a Character, build the World Manifest and play |
| 03 | [Schedules and the Schedule Studio](03_Schedule_Studio.md) | 3, 13 | Schedule entries, location kinds, fallback, layers and calendars, validation codes, the Schedule Studio window |
| 04 | [Characters, Profiles, Activities and Go Inside](04_Activities_Calendars_Profiles.md) | 4, 10, 10a | NPC Routine component, mobility, Start Spots, brain modes, activity executors, custom executors, Go Inside |
| 05 | [Routine Spots, Navigation and NPC Identity](05_NPC_Components_And_Routine_Spots.md) | 5, 7, 8e | Routine Spots, the spot picker, slots and facing, navigation and re-planning, Persistent Identity Keys |
| 06 | [World Manifest and World Partition](06_World_Manifest_And_World_Partition.md) | 6 | Building the World Manifest, automatic cooking, Check Packaging Readiness, unloaded cells, Level Instances, embodiment distance |
| 07 | [Time, World Facts and the Off-Screen Simulation](07_Time_Simulation_And_External_Clocks.md) | 8, 8a, 8b | Game clock and time nodes, your own clock as a time source, Apply External Time Jump, World Facts, status queries, how current an NPC is |
| 08 | [NPC Map, Events, Lifecycle and Save/Load](08_Save_Load_And_Runtime_API.md) | 8c, 8d, 9 | NPC map entries, events, integration hooks, Retire / Restore / Set NPC Profile, destruction policies, Export State / Import State |
| 09 | [Troubleshooting, Known Limitations and Support](09_Troubleshooting_And_Limitations.md) | 15, 17, 19 | Symptoms and checks, product limitations of 1.0.0, what to include in a bug report |
| 10 | [Changelog](10_Changelog.md) | – | Customer changelog of version 1.0.0 |
| 11 | [Editor Tools and NPC Inspector](11_Editor_Tools_And_NPC_Inspector.md) | 12, 12a, 12b, 12c, 14 | Toolbar entry and menus, Routine Time Scrubber, Validate World, Make NPC, NPC Inspector, development-build diagnostics |
| 12 | [Demo Walkthrough](12_Demo_Walkthrough.md) | 18 | The Routine Village demo: keys, the seventeen examples, demo limits, using the demo content, third-party notices |
| 13 | [Project Settings](13_Project_Settings_Reference.md) | 16 | Settings under **Project Settings → Plugins → NPC Routine Director** |
| 14 | [Interruptions and AI Integration](14_AI_Integration_StateTree_And_Smart_Objects.md) | 11 | Interruptions, control lease, Behavior Tree nodes, StateTree tasks, conditions and events, custom brains, Smart Objects |
| 15 | [Smart Objects Kit](15_Smart_Objects_Kit.md) | – | The free Blueprint example project that connects Routine Spots to Smart Objects |

## I need to...

| I need to... | Go to |
|---|---|
| Install and enable the plugin | [01 — Installation](01_Installation.md) |
| Package a Blueprint-only project | [01 — Installation](01_Installation.md#1-installation-and-requirements) (use the Engine plugin from Fab) |
| Get my first NPC walking to its workplace | [02 — Quick Start](02_Quick_Start.md) |
| Edit a schedule on the timeline | [03 — Schedule Studio](03_Schedule_Studio.md#13-schedule-studio) |
| Use day types such as a market day or a festival | [03 — Schedules](03_Schedule_Studio.md#3-schedules) |
| Decide between `RoutineDriven`, `BrainHosted` and `ObserveOnly` | [04 — Characters and profiles](04_Activities_Calendars_Profiles.md#4-characters-and-profiles) |
| Let an NPC start at a Routine Spot | [04 — Characters and profiles](04_Activities_Calendars_Profiles.md#4-characters-and-profiles) (Start Spot Id) |
| Choose or write an activity executor | [04 — Activities](04_Activities_Calendars_Profiles.md#10-activities) |
| Send NPCs home for the night without interiors | [04 — Go Inside](04_Activities_Calendars_Profiles.md#10a-go-inside) |
| Configure Routine Spots, capacity, slots and facing | [05 — Routine Spots](05_NPC_Components_And_Routine_Spots.md#5-routine-spots) |
| Keep the identity of NPCs my code spawns | [05 — Stable identity](05_NPC_Components_And_Routine_Spots.md#8e-npcs-spawned-at-runtime-stable-identity) |
| Build the World Manifest and prepare packaging | [06 — World Manifest and World Partition](06_World_Manifest_And_World_Partition.md) |
| Skip time or connect my own day/night system | [07 — Time and catch-up](07_Time_Simulation_And_External_Clocks.md#8-time-and-catch-up) |
| Let schedules react to weather or events (World Facts) | [07 — World Facts](07_Time_Simulation_And_External_Clocks.md#8a-world-facts-and-gameplay-queries) |
| Build a minimap or quest list of NPCs | [08 — NPC map and events](08_Save_Load_And_Runtime_API.md#8c-npc-map-events-and-integration-hooks) |
| Retire, restore or re-profile an NPC at runtime | [08 — NPC lifecycle](08_Save_Load_And_Runtime_API.md#8d-npc-lifecycle-retire-restore-change-profile) |
| Save and load NPC state | [08 — Save/load](08_Save_Load_And_Runtime_API.md#9-saveload) |
| Connect a Behavior Tree, StateTree or custom brain | [14 — AI integration](14_AI_Integration_StateTree_And_Smart_Objects.md) |
| Use Smart Objects at Routine Spots | [15 — Smart Objects Kit](15_Smart_Objects_Kit.md) |
| Preview routines in the editor without Play | [11 — Routine Time Scrubber](11_Editor_Tools_And_NPC_Inspector.md#12a-routine-time-scrubber) |
| Check a world for schedule problems | [11 — Validate World](11_Editor_Tools_And_NPC_Inspector.md#12b-validate-world-and-schedule-analysis) |
| Inspect NPCs while playing | [11 — NPC Inspector](11_Editor_Tools_And_NPC_Inspector.md#14-npc-inspector-and-diagnostics) |
| Fix a problem | [09 — Troubleshooting](09_Troubleshooting_And_Limitations.md#15-troubleshooting) |
| Understand product boundaries | [09 — Known limitations](09_Troubleshooting_And_Limitations.md#17-known-limitations) |
| Review version changes | [10 — Changelog](10_Changelog.md) |
| Try the demo village | [12 — Demo Walkthrough](12_Demo_Walkthrough.md) |

## Product and Compatibility Overview

| Item | Value |
|---|---|
| Product | NPC Routine Director by Hanke Interactive |
| Version | 1.0.0 |
| Unreal Engine | 5.7 and 5.8 (the same features on both) |
| Plugin type | Editor + Runtime C++ code plugin with full source: `HINRDCore` (runtime), `HINRDStateTree` (runtime), `HINRDEditor` (editor) |
| Required engine plugins | StateTree and GameplayStateTree, enabled with the plugin (StateTree enables PropertyBindingUtils, marked Beta by Epic) |
| Supported platforms | Win64, Mac, Linux |
| Network | Single-player (standalone) |
| Plugin folder | `HINPCRoutineDirector` (asset paths start with `/HINPCRoutineDirector/`) |
| Blueprint and C++ | Blueprint nodes, StateTree nodes, Behavior Tree nodes and a C++ API |
| Navigation | A NavMesh where NPCs walk |
| Included demo | Routine Village, a World Partition map with ten villagers |

## Support

- **Discord (primary channel for support, bug reports and feature requests):** <https://discord.gg/vgpmnN6nCR>
- **Email:** [Tom.Hanke.Official@web.de](mailto:Tom.Hanke.Official@web.de)
- **Hanke Interactive on Fab:** <https://www.fab.com/sellers/Hanke%20Interactive>

What to include in a report is listed in [09 — Support](09_Troubleshooting_And_Limitations.md#19-support).

---

[README](../README.md) · Next: [01 — Installation and Requirements](01_Installation.md) →
