# Demo Walkthrough

> NPC Routine Director 1.0.0 · Unreal Engine 5.7 and 5.8 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 18. Shipped demo

Open `/HINPCRoutineDirector/Demo/Maps/L_NRD_RoutineVillage` (Content Browser: enable **Engine Content** and **Plugin
Content**; **Engine > Plugins > NPC Routine Director > Demo > Maps**, section [1](01_Installation.md#1-installation-and-requirements)) and press Play. Keys, the
seventeen examples and the demo's limits are described in `Demo_Walkthrough.md`: besides the daily routines it shows
Start Spots and spot facing, Go Inside, Retire / Restore, a runtime profile change, a spawned NPC with a Persistent
Identity Key, a StateTree-hosted villager and an NPC map built on Get NPC Map Entries. The demo is example content:
its HUD, minimap, keys and Blueprints use only the plugin's public API (the StateTree example also uses the StateTree
plugins the plugin itself requires; no Smart Objects). To keep it out of your packaged game, add
`/HINPCRoutineDirector/Demo` to **Project Settings > Packaging > Directories to never cook**.

## Routine Village demo

Content of the plugin: the **Demo** folder (`/HINPCRoutineDirector/Demo`). With the plugin installed as an Engine plugin it is
under **Engine > Plugins > NPC Routine Director > Demo** in the Content Browser.
Everything in this folder is **example content**. The demo HUD, the minimap, the keys and the villager Blueprints are
samples that show how a game can use the plugin; the plugin itself provides no game UI.

### Open and play

1. Enable the plugin (**Edit > Plugins**), restart the editor, enable **Engine Content** and **Plugin Content** in the
   Content Browser settings.
2. Open `Demo/Maps/L_NRD_RoutineVillage` (**Engine > Plugins > NPC Routine Director > Demo > Maps**) and press **Play**
   (Selected Viewport or Standalone).
3. The demo starts on Day 0 00:00 (a Monday with the default **Day 0 Weekday** setting) and immediately catches every
   villager up to **Monday 07:00** (exact, nothing invented).

| Key | Action |
|---|---|
| 1 / 2 / 3 / 4 | skip 1 h / 3 h / 1 day / 5 days |
| T | next camera: village overview, market and plaza, tavern street, farm district, workshop (the top panel names the last T camera; after flying with WASD or pressing F the camera is elsewhere) |
| Tab | select the next villager that currently has an actor ("embodied") |
| N | select the next NPC of the map by its id - also NPCs that are virtual, inside a building or retired |
| F | move the camera behind the selected NPC, looking where it faces (its actor; its simulated position when it has none, viewed from the east); a wall or building between the NPC and that point pulls the camera in front of it |
| I | interrupt the selected NPC for one game hour (it resumes afterwards); an NPC inside a building comes out |
| R | retire / restore the selected NPC |
| J | switch the Apprentice between his own profile and the Journeyman profile (at the next schedule boundary; before it, J cancels the change) |
| V | spawn / remove a visitor at the gate (an NPC your own code spawns, with a stable identity) |
| F6 / F7 | save / load (the plugin's save envelope inside a normal `USaveGame`). Not F5 / F9: in the editor and in Development builds Unreal Engine itself uses F5 (Shader Complexity view) and F9 (screenshot) |
| L | in-world debug labels off / full / compact (development builds only) |
| P | pause / resume the game clock |
| H | hide the key list |
| WASD + mouse | fly (spectator pawn) |

### What you are looking at

Ten villagers live in the village: Smith, Apprentice, Baker, Merchant, Innkeeper, Guard, Elder and Child live in the village
core; the Farmer and the Farm hand commute to the farm district, about **640 m east** (spot to spot), which is a separate World Partition area.
Every villager is an ordinary `Character` with the **NPC Routine** component. The plugin owns the villager's logical
state (where, what, until when) as a record; the actor only shows it. A villager far away from the camera has no actor at
all and is still simulated exactly. At night the villagers sleep **inside** their houses (Go Inside): they walk to their
front door, go in and have no visible actor until they come out in the morning. The Elder's routine runs inside a **StateTree**.

The farm road leads east to the farm district. A commuter you watch from close by walks it at walking speed, which takes
game hours at this clock speed; the HUD then says "on the way to the farm district, *N* m left". Once it is out of the
camera's range it continues off-screen as a simulated record (see the NPC map).

The HUD shows the game clock (top right), a **NOW / NEXT / PROFILE / WHY** panel for the selected NPC and, at the bottom
right, an **NPC map** of every NPC of the map.

### The examples

| # | Topic | Where to look |
|---|---|---|
| 1 | Create a weekly routine | `Demo/Schedules/Sch_NRD_*`: entries with start time, duration, weekday mask (weekdays, weekend, Monday-Saturday, daily), activity and location (a Routine Spot). Open one in the Schedule Studio. |
| 2 | Assign a schedule / profile | `Demo/Profiles/Prof_NRD_*`: a profile points to a schedule, a spawn class and a virtual travel speed. The villager's NPC Routine component references its profile. |
| 3 | Set up a Routine Spot | The `Spot_*` actors in the map: a Routine Spot component with a stable id, a capacity (tavern 6, fountain 8, market 4, workshop 3, bench 2) and a **forward direction**: villagers face the workbench, the stall or their front door when they arrive (**Apply Routine Facing**, project settings). Schedules reference spots, not coordinates. |
| 4 | Connect an existing Character | `Demo/Blueprints/BP_NRD_DemoCharacter`: a plain Character Blueprint with no routine logic; the NPC Routine component on each placed villager drives it through an AI controller and the navigation mesh. Each placed villager names its home as its **Start Spot** and has a **display name**; both are written into the world manifest. Two child Blueprints (`_Farmer`, `_FarmHand`) are the spawn classes of the director-managed commuters. |
| 5 | Execute a custom activity | `Demo/Blueprints/BP_NRD_DemoActivity_PlayLoop`: a Blueprint subclass of the plugin's Activity Executor. On Start / On Resume it shows a looping animation and a label on the villager, On Pause / On Cancel clears them; it reports its progress as Time Derived. Used by `Act_NRD_Work`, `Act_NRD_Trade`, `Act_NRD_FieldWork`, `Act_NRD_Sit`, `Act_NRD_Lunch`, `Act_NRD_Tavern`, `Act_NRD_SitBench`, `Act_NRD_LunchBench` (each with an explicit Timeout Sec of 36,000 - world seconds, so 10 real hours -, so pausing the clock (P) does not end it). Its **Seat Height** raises the villager onto a seat while the activity runs (the two bench activities: 48 cm; 0 = on the ground). `Act_NRD_Patrol` and `Act_NRD_Stroll` use the built-in Patrol and Wander executors. |
| 6 | Interruption / replanning | `BP_NRD_DemoPlayerController`, event `InterruptSelected`: `Interrupt NPC` by NPC id with reason, priority 10, policy Resume and a duration of 3600 game seconds. Afterwards the NPC continues with whatever its schedule says at that time. |
| 7 | Advance simulation time | Events `StartDemoClock` (blocking `Advance Time` from midnight to 07:00) and `SkipHours` (non-blocking `Advance Time`; the catch-up is spread over frames). |
| 8 | World Partition unload / reload | Press T until "Farm district": the village cells unload (its villagers lose their actors but keep being simulated - the NPC map keeps showing them), the district cells load and the commuters appear where their records are. Press T again to return. |
| 9 | Save and load NPC state | Events `SaveDemo` / `LoadDemo`: `Export State` writes one opaque, versioned envelope into `BP_NRD_DemoSaveGame`; `Import State` restores every record (an incompatible envelope is refused with a report and changes nothing). Retired NPCs, profile changes and the visitor's record are part of it. |
| 10 | Why does an NPC do this? | Press L for the plugin's in-world labels (current and next activity, reason; development builds), open the **NPC Inspector** in the editor (toolbar menu, Tools or Window menu), or use the Gameplay Debugger category **HINRD**. The HUD's **NOW / NEXT / PROFILE / WHY** panel (Tab or N) shows the current entry, the next predicted activity with its start time, the profile and which rule is in effect, from the public Blueprint API (Get NPC Routine Status); an NPC that streams out stays explained as virtual. A travelling NPC shows where it goes and how far it still is ("on the way to the farm district, 520 m left"); right after a time skip the panel says that the records are catching up. |
| 11 | Go Inside | `Act_NRD_Sleep` has **Go Inside (Absent While Performing)**: the villager walks to its home spot at its front door, goes in and has no visible actor until the entry ends. Select a sleeping villager with N and press I: the interruption calls it out at its door for one game hour, then it goes back in. The map shows it with a roof. |
| 12 | Retire and restore | Select any NPC (Tab or N) and press R: `Retire NPC` keeps its record (position, profile, identity) but stops simulating it - its actor is parked (placed villagers) or despawned (the director-managed commuters), nothing brings it back; R again calls `Restore NPC` and the routine continues from the current time. The map shows a retired NPC as a grey x, never as active. |
| 13 | Change a profile at runtime | Press J: `Set NPC Profile` (Next Boundary) gives the Apprentice the Journeyman profile (`Prof_NRD_Apprentice_Journeyman`: forge hours, evenings at the tavern) at his next schedule boundary; J again switches back (pressed before the boundary, it cancels the scheduled change instead: `Pending Cancelled`). J decides from the Apprentice's real state (`Get Scheduled Profile Change`, else his current profile), so it stays correct after a load. The PROFILE line shows the scheduled change. |
| 14 | NPCs your own code spawns | Press V: the player controller spawns `BP_NRD_DemoCharacter_Visitor` at the gate. Its NPC Routine component has the **Persistent Identity Key** `NRD.Demo.Visitor` in its class defaults, so every spawned visitor is the same NPC (`Make NPC Id From Key` gives its id). V again destroys the actor: the record continues off-screen (Destruction Policy Continue Simulation); V spawns it again where its routine is. The plugin does not stream out actors your own code spawns (the visitor keeps its actor while the camera is at the farm): remove them yourself (V) or set **Mobility** to `DirectorManaged` on their NPC Routine component (the actor you spawn is then only a hidden authoring proxy; the director spawns and releases the NPC's embodiment by distance). |
| 15 | StateTree | The Elder uses `Demo/Blueprints/BP_NRD_DemoAIController_StateTree` (a StateTree AI component that runs `Demo/StateTree/ST_NRD_DemoVillager`, started on possess) and his profile is **Brain Hosted**. The tree has two states: **Run Daily Routine** (task *Execute Daily Routine*, only while the NPC is embodied) and **Wait For Routine** (task *Listen For Routine Events*; On Event transitions with the `NPCRoutine.Event.*` tags bring it back). Only the plugin's StateTree nodes are used. |
| 16 | NPC map (queries) | `BP_NRD_DemoHUD`, function `RefreshMinimap`: one `Get NPC Map Entries` call (retired included) at most 5 times per real second, or right after an NPC event (`On NPC Retired` / `Restored` / `Registered` / `Profile Change`, `On Time Skipped`, `On State Imported`, `On NPC Embodied` / `Virtualized` / `Absence Changed`, bound on Begin Play and removed on End Play). Every frame only draws the cached entries. Filled square = embodied (actor position), outline = virtual (simulated position; dimmed when the position is approximate), roof = inside a building, x = retired, line = travel to the destination, red ring = a problem (the routine cannot be resolved; see WHY), yellow ring = the selected NPC with its name and current activity. Landmarks (homes, market, fountain, bench, workshop, tavern, gate) are labelled in the village area. The HUD scales down below 1080p (never below 60 %). The road to the farm district (495 m of the 640 m commute) is drawn shortened. |
| 17 | Editor tools on the demo | With the demo map open in the editor: **Routine Time Scrubber** (toolbar menu) shows every villager's virtual routine for any day and time without Play; **Validate World** checks the map (see the limits below for its expected findings); **Make NPC** (toolbar menu or right-click a Pawn) sets up your own characters like the demo's. |

### Honest limits of this demo

- **Animation coverage:** walking, idle, working (interact loop), trading (interact loop), field work (pick-up loop) and
  sitting (sit loop). Sleeping happens inside the houses (Go Inside); there are no interiors, doors that open or props in
  hands. The character set has only a floor-sitting pose: on the bench the villagers sit on the seat (the sit loop raised
  to the seat height, legs over its front edge); at the tavern, the market, the farm house and the gate (the visitor) they sit on the ground.
- **Full spots:** a spot's slots are its centre plus rings of six around it (180 cm, world-aligned by default; see the
  Routine Spot's Slot Spacing Override and Align Slots To Spot Rotation). The first two arrivals at the market stand at
  the middle counter; a third (from 08:00 on weekdays: the Child sits) and a fourth (from 10:00: the Innkeeper buys) take
  the second row behind them. The workshop spot faces its workbench so that the smith and the apprentice stand side by side at it.
- **Travel speed:** the village villagers travel off-screen exactly as fast as they walk on screen (2.67 cm per game
  second = 160 cm/s at 60 game seconds per real second). The two farm commuters are a deliberate shortcut: off-screen they
  cover the 640 m farm road in about 7 game minutes, while walking it on screen would take more than 6 game hours at
  this clock speed - a commuter watched from close by therefore walks the road for a long time before it leaves the
  camera's range (the HUD shows its destination and the distance left). **Validate World** therefore reports `HINRD.MAP.015` (speed) for their two profiles and
  `HINRD.MAP.014` (travel time) as information for their field entries; `HINRD.MAP.006` information may also appear while
  World Partition cells of the map are not loaded in the editor. Nothing else.
- **NPC map:** positions of virtual NPCs are the simulation's straight-line estimates, not navigation paths or actor
  positions. NPCs at the same spot overlap on the map.
- **Shared spots:** villagers at a shared spot each use their own slot of that spot - also when the village cells stream
  back in, after loading a save and after a time skip. If no slot can be used (all slots taken, a slot off the
  navigation mesh, or another character standing on it), the villager is not shown until the slot can be used; the
  plugin reports this as a `PlacementDeferred` diagnostic.
- **Lighting** is a fixed daytime setup; the game clock does not move the sun.
- The demo **HUD**, minimap, keys and Blueprints are examples. Its WHY line is built from the public routine status
  (active entry, fallback, interruption, retired, inside, unresolved reason, waiting/blocked notes); the resolver's full
  candidate-by-candidate explanation is in **Explain NPC Routine**, the labels, the Inspector and the Gameplay Debugger.
  The panel refreshes at most 4 times per second; NEXT is a prediction (current World Facts, no interruption, within 24
  game hours).
- Labels and the Gameplay Debugger are not available in Shipping builds; the NPC Inspector is an editor tool.
- **Smart Objects** are not part of this demo (the plugin has no Smart Objects dependency). The separate Smart Objects
  Blueprint kit has its own example map.

### Using the demo content in your project

The demo depends only on the engine and on the plugin's public API (and, for the StateTree example, on the StateTree and
GameplayStateTree plugins that NPC Routine Director itself requires). You can copy any Blueprint as a starting point. If
you do not want the demo in your packaged game, add `/HINPCRoutineDirector/Demo` to **Project Settings > Packaging >
Directories to never cook**. The demo is only active while its own map is played: enabling the plugin does not add
the demo's villagers, profiles or Routine Spots to your maps, and your own world manifests are discovered as before. When
the demo map ends (your game travels to another map, or play stops), the demo's villagers, Routine Spots and profiles
are removed again and the demo's clock speed is undone; your own NPC records keep surviving map travel as always. If
the demo map is opened from a running game that already has its own NPCs, the demo's F6/F7 save and load are refused
(the demo saves and loads everything, so it would otherwise store or replace your NPCs); start the demo as its own
session to try saving and loading. A refused save (F6) writes nothing: an earlier demo save stays exactly as it was, and the
message says "Save refused". The demo reports "Saved" only after the save slot was actually written ("Save failed"
otherwise). Its Save Demo graph (F6) shows the order to copy: call Export State first, and store and write only a successful
envelope. Time that passed while the demo was open is not undone.

### Credits

Demo art: Kenney (www.kenney.nl), CC0 - Fantasy Town Kit 2.0, Mini Characters 2.0, Nature Kit. Details:
`THIRD_PARTY_NOTICES.md` in this folder.

## Third-party notices

The plugin code (`Source/`), the editor icons (`Resources/`) and the documentation are original work of Hanke Interactive.
They are licensed to you under the terms of the marketplace you obtained the plugin from (Fab).

The shipped demo (`Content/Demo`, mount point `/HINPCRoutineDirector/Demo`) contains art derived from the following
packs by Kenney (www.kenney.nl). All of them are released under **Creative Commons Zero (CC0 1.0 Universal)**, a
public-domain dedication: you may use, modify and redistribute them, also commercially, without attribution.
CC0 1.0 legal code: <https://creativecommons.org/publicdomain/zero/1.0/>

| Pack | Source | Licence | Used in the demo |
|---|---|---|---|
| Fantasy Town Kit 2.0 | <https://kenney.nl/assets/fantasy-town-kit> | CC0 1.0 | 54 static meshes (`Demo/Environment/Town/Meshes`) and the town colour-map texture |
| Mini Characters 2.0 | <https://kenney.nl/assets/mini-characters> | CC0 1.0 | 8 skeletal meshes and their skeleton (`Demo/Characters`), 9 animations (`Demo/Animations`), the character colour-map texture |
| Nature Kit (licence file 2.1) | <https://kenney.nl/assets/nature-kit> | CC0 1.0 | 21 static meshes (`Demo/Environment/Nature/Meshes`), recoloured by the demo materials |

Credit (optional under CC0, given gladly): Demo art by Kenney (www.kenney.nl), CC0.

Everything else in the demo (Blueprints, materials and material instances, activities, schedules, profiles, the map
layout, the StateTree asset `Demo/StateTree/ST_NRD_DemoVillager` and the World Manifest) is original Hanke Interactive
content. The demo references a few engine assets
(basic shapes, default textures, the volumetric cloud material) without copying them, engine plugins that are enabled
by default in Unreal Engine 5.7 and 5.8, and the engine plugins StateTree and GameplayStateTree, which the plugin
enables itself. No other third-party content and no Fab marketplace content is included.

---

← [11 — Editor Tools and NPC Inspector](11_Editor_Tools_And_NPC_Inspector.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [13 — Project Settings](13_Project_Settings_Reference.md) →
