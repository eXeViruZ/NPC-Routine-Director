# NPC Routine Director

NPC Routine Director gives every NPC in your Unreal Engine game a persistent daily and weekly routine that keeps running while the NPC is far away, in an unloaded World Partition cell, or across save and load. A virtual simulation decides where each NPC is and what it does; when the player comes near, the NPC is embodied as a pawn that walks there and performs the activity. Time can be skipped by hours, days or weeks; when an NPC is evaluated, it is exactly where its schedule says, never at a guessed place.

Version: 1.0.1 · Unreal Engine: 5.7, 5.8 and 5.9 · Plugin Type: Editor + Runtime (C++ code plugin with full source) · Required Engine Plugins: StateTree, GameplayStateTree (enabled with the plugin) · Supported Platforms: Win64, Mac, Linux · Network: single-player (standalone)

**[Get NPC Routine Director on Fab](https://www.fab.com/listings/68a57665-b4bb-432e-bdb3-92860b4ded03)** · [Free playable demo (Windows)](https://github.com/eXeViruZ/NPC-Routine-Director/releases/tag/demo-1.0.0) · [Discord](https://discord.gg/vgpmnN6nCR)

## Key Features

- **Schedule Studio** – edit NPC Schedule assets on a timeline, with a searchable entries list, details, validation, schedule analysis and a seven-day preview. Every edit is one undo step.
- **Routines for any AI-controlled pawn** – the **NPC Routine** component, **Routine Spots** with capacity, automatic slots, facing and stable ids, **Start Spots** for placed NPCs and the **NPC Routine Spawner** for spawned NPCs.
- **Exact off-screen simulation** – every NPC record is exact at its own last evaluated time and is brought exactly to the clock when it is needed, with a per-frame catch-up budget.
- **Time control** – **Advance Time** and **Set Game Time** (forward only), time helper nodes, the built-in clock or your own clock as an external time source, and **Apply External Time Jump** for intentional jumps.
- **Go Inside** – NPCs walk to an entrance, go inside for the night or a shift and come out again, without building interiors.
- **NPC lifecycle** – **Retire NPC**, **Restore NPC**, **Set NPC Profile** (immediately or at the next schedule boundary), destruction policies and **Persistent Identity Keys** for NPCs your code spawns.
- **Queries and events** – **Get NPC Map Entries** for a minimap or quest list, **Get NPC Routine Status** and **Explain NPC Routine** for your own UI, and routine and lifecycle events.
- **Save and load** – **Export State** and **Import State** with a versioned save envelope that you store in your own `USaveGame`.
- **World Partition and packaging** – NPCs in unloaded cells continue virtually; one World Manifest per map, cooked automatically with its map; **Check Packaging Readiness** before you package.
- **AI integration** – native StateTree tasks, conditions, a property function and routine events; Behavior Tree task, service and decorator; a reservation provider interface for Smart Objects (implemented by the free **Smart Objects Kit**).
- **Editor tools** – **Routine Time Scrubber** in the level viewport, **Validate World** with schedule analysis, the **Make NPC** assistant, the **NPC Inspector**, and in development builds in-world labels, a Gameplay Debugger category and console commands.
- **Demo** – the playable **Routine Village**: a World Partition map with ten villagers, a farm district, Go Inside at night, a StateTree-hosted villager, retire/restore, a runtime profile change, save/load, a NOW / NEXT / WHY panel and an NPC map built on the public API.

## Requirements

- Unreal Engine 5.7, 5.8 or 5.9 (the same features on all three).
- The engine plugins **StateTree** and **GameplayStateTree** are enabled together with NPC Routine Director. StateTree in turn enables **PropertyBindingUtils**, which Epic marks **Beta** in Unreal Engine 5.7, 5.8 and 5.9.
- Single-player (standalone) games.
- A NavMesh where NPCs walk.
- Characters or pawns possessed by an AI controller.
- Install from Fab as an **Engine plugin**: Blueprint-only and C++ projects use the compiled binaries that Fab delivers. To rebuild the source, copy the plugin into a C++ project's `Plugins` folder ([Installation](NPC_Routine_Director_Docs/01_Installation.md)).

## Quick Start

1. Get [NPC Routine Director on Fab](https://www.fab.com/listings/68a57665-b4bb-432e-bdb3-92860b4ded03), then install the plugin from your Fab library for Unreal Engine 5.7, 5.8 or 5.9, enable it in **Edit → Plugins** and restart the editor.
2. In the Content Browser, create an **NPC Activity**, an **NPC Schedule** and an **NPC Routine Profile** (**Add → Artificial Intelligence → NPC Routine**).
3. Add a **Routine Spot** component to an actor and add a schedule entry for that spot in the **Schedule Studio**.
4. Add the **NPC Routine** component to an AI-controlled Character and set its **Profile** – or use **Make NPC...** on the Character.
5. Save the level, run **Build World Manifest** from the **NPC Routine Director** toolbar menu and press **Play**.

The full walkthrough is in [02 — Quick Start](NPC_Routine_Director_Docs/02_Quick_Start.md).

## Documentation

| Page | What you find there |
|---|---|
| [Documentation Index](NPC_Routine_Director_Docs/INDEX.md) | All pages and an "I need to..." table |
| [01 — Installation](NPC_Routine_Director_Docs/01_Installation.md) | Requirements, installing from Fab, Engine plugin and project plugin |
| [02 — Quick Start](NPC_Routine_Director_Docs/02_Quick_Start.md) | Your first NPC with a working routine in about 10 minutes |
| [14 — AI Integration](NPC_Routine_Director_Docs/14_AI_Integration_StateTree_And_Smart_Objects.md) | Interruptions, control lease, Behavior Tree, StateTree, Smart Objects |
| [09 — Troubleshooting and Known Limitations](NPC_Routine_Director_Docs/09_Troubleshooting_And_Limitations.md) | Symptoms and what to check; product boundaries of 1.0.1 |
| [10 — Changelog](NPC_Routine_Director_Docs/10_Changelog.md) | Version history |

The same documentation ships inside the plugin (`Docs` folder), with the same section numbers.

## Playable Demo and Smart Objects Kit

- **Playable demo (Windows):** a free packaged build of the Routine Village demo, to try the plugin without Unreal Engine: [Playable Demo 1.0.0](https://github.com/eXeViruZ/NPC-Routine-Director/releases/tag/demo-1.0.0) (Releases page of this repository; terms in the archive's `README.txt`).
- **Smart Objects Kit:** a separate, free Blueprint example project for NPC Routine Director customers that connects Routine Spots to Unreal Engine Smart Objects; available through the plugin's Fab page ([Smart Objects Kit 1.0.0](https://github.com/eXeViruZ/NPC-Routine-Director/releases/tag/smart-objects-kit-1.0.0) on the Releases page of this repository; terms in the kit's `LICENSE.md`). See [15 — Smart Objects Kit](NPC_Routine_Director_Docs/15_Smart_Objects_Kit.md).

## Good to Know

- **Single-player only:** multiplayer replication of NPC state is not part of 1.0.1.
- **Smart Objects** are connected through the reservation provider interface; NPC Routine Director itself has no Smart Objects dependency.
- **Navigation:** walking NPCs need a NavMesh covering every spot and route. NPCs have no local avoidance between each other.
- **Packaging:** World Manifests are cooked with their maps without any setup; the shipped demo can be kept out of your packaged game with **Directories to never cook**.
- **Development tools:** the in-world labels, the Gameplay Debugger category and the console commands are not available in Shipping builds; the NPC Inspector is an editor tool.

## Support

- **Discord (primary channel for support, bug reports and feature requests):** <https://discord.gg/vgpmnN6nCR>
- **Hanke Interactive on Fab:** <https://www.fab.com/sellers/Hanke%20Interactive>

When you report a problem, include the Unreal Engine version, the plugin version (1.0.1), the Output Log lines of `LogHINRD` and `LogHINRDStateTree` and, if possible, the NPC Inspector's diagnostics for the affected NPC.

## License and Copyright

This repository contains documentation only. NPC Routine Director itself is licensed through Fab under the Fab Standard License. The demo art in the plugin is by Kenney (www.kenney.nl) and released under CC0; see the [third-party notices](NPC_Routine_Director_Docs/12_Demo_Walkthrough.md#third-party-notices).

The playable demo and the Smart Objects Kit on the Releases page are free downloads with their own terms (`README.txt` of the demo, `LICENSE.md` of the kit).

Publisher: Tom Leon Vincent Hanke (Hanke Interactive). Business contact: see the seller page on Fab, <https://www.fab.com/sellers/Hanke%20Interactive/about>.

Copyright (c) 2026 Tom Leon Vincent Hanke (Hanke Interactive). All rights reserved.
