# Installation and Requirements

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 1. Installation and requirements

Fab delivers the plugin compiled for the Unreal Engine version you select; the delivered plugin contains a `Binaries`
folder. The source archive that is uploaded to Fab itself does not contain `Binaries`: Fab builds them for each engine
version.
1. **Install from Fab (recommended).** In the Epic Games Launcher, install NPC Routine Director for your engine version
   (Unreal Engine 5.7, 5.8 or 5.9) from your Fab library into your engine installation. It is installed as an **Engine plugin** inside that engine's
   `Engine/Plugins` folder (the Epic Games Launcher chooses the subfolder; it can differ between launcher versions) and
   is available to every project of that engine; you enable it per project. You do not need the folder path:
   **Edit > Plugins** finds the plugin wherever it is installed.
2. Open your project, choose **Edit > Plugins**, search for **NPC Routine Director** (listed under **Installed**), tick
   its checkbox and restart the editor when asked. The plugin adds a toolbar button and the **Tools > NPC Routine
   Director** entries.
3. **Content Browser:** the plugin's content (the demo) is shown when **Engine Content** and **Plugin Content**
   are enabled in the Content Browser settings (gear icon). For an Engine plugin it is under **Engine > Plugins > NPC
   Routine Director**; asset paths start with `/HINPCRoutineDirector/`.
4. Blueprint-only and C++ projects use the compiled binaries that Fab delivers; an Engine plugin is not rebuilt by your
   project, and a packaged Blueprint-only game includes it. To modify or rebuild the source, copy the plugin into
   `<YourProject>/Plugins/` of a C++ project (step 5): a C++ project compiles a project plugin with the project.
5. Alternative for **C++ projects**: close the editor and copy the complete, compiled `HINPCRoutineDirector` folder into
   `<YourProject>/Plugins/`; enable it as in step 2. A **Blueprint-only project** uses the Engine plugin from step 1:
   Unreal Engine packages a Blueprint-only project with its standard game executable, which does not contain the code of
   a plugin in the project's `Plugins` folder, so the packaged game stops at startup because it cannot load that plugin
   (the editor still works). To
   use the plugin from `<YourProject>/Plugins/`, first add a C++ class to the project (**Tools > New C++ Class**), which
   makes it a C++ project.
6. **Project Settings > Plugins > NPC Routine Director** shows the settings (section [16](13_Project_Settings_Reference.md#16-performance-settings)).

Requirements:
- Unreal Engine 5.7, 5.8 or 5.9 (the same features on all three). Platforms: Win64, Mac, Linux.
- The engine plugins **StateTree** and **GameplayStateTree** are enabled together with NPC Routine Director (required).
  StateTree in turn enables **PropertyBindingUtils** (marked **Beta** by Epic in Unreal Engine 5.7, 5.8 and 5.9),
  **PropertyAccessEditor** and **GameplayInsights**. In Unreal Engine 5.9, GameplayInsights also enables **DebugDraw**
  and **SlateIM** (both marked **Experimental** by Epic) and **UdpMessaging**.
- Only projects that use the Smart Objects Kit (section [11](14_AI_Integration_StateTree_And_Smart_Objects.md#11-interruptions-and-ai-integration)) also need the engine plugins **SmartObjects** (it enables
  **WorldConditions** - marked **Experimental** by Epic in Unreal Engine 5.7, 5.8 and 5.9 -, **TargetingSystem** - **Beta** -,
  **GameplayAbilities** - which enables **DataRegistry**, **Beta** -, **PropertyAccessEditor** and
  **PropertyBindingUtils**) and **GameplayBehaviorSmartObjects**
  (marked **Experimental**; it enables **GameplayBehaviors**, **Beta**). NPC Routine Director itself does not use them.
- Single-player games (standalone). Multiplayer replication is not part of 1.0.1 (section [17](09_Troubleshooting_And_Limitations.md#17-known-limitations)).
- A NavMesh where NPCs walk (section [7](05_NPC_Components_And_Routine_Spots.md#7-navigation)); Characters or pawns possessed by an AI controller.

---

[Documentation Index](INDEX.md) · [README](../README.md) · Next: [02 — Quick Start](02_Quick_Start.md) →
