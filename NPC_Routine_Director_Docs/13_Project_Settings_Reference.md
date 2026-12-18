# Project Settings

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 16. Performance settings

Project Settings > Plugins > NPC Routine Director: `Catch Up Frame Budget Ms`, `Catch Up Boundary Budget Per Frame`,
`Max Boundaries Per Record Per Job`, `History Retention Days`, `History Soft/Hard Budget Events`,
`Spot Slot Spacing`, `Day 0 Weekday`, `Game Seconds Per Real Second`. The in-world label limits are console variables
(section [14](11_Editor_Tools_And_NPC_Inspector.md#14-npc-inspector-and-diagnostics)), not entries on the Project Settings page. Facing (section [5](05_NPC_Components_And_Routine_Spots.md#5-routine-spots)): `Apply Routine Facing` (default on) and
`Arrival Turn Rate Deg Per Sec` (default 360; 0 = turn instantly). The embodiment distance of director-managed and
spawner NPCs is set on the world subsystem (section [6](06_World_Manifest_And_World_Partition.md#6-world-manifest-and-world-partition)), not in the Project Settings. The other settings on the page
(for example `Default Calendar`, `Max Interrupt Depth`, navigation retries, waiting at full spots, the default
acceptance radius and foreign moves) are explained by their tooltips.

---

← [12 — Demo Walkthrough](12_Demo_Walkthrough.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [14 — Interruptions and AI Integration (Behavior Tree, StateTree, Smart Objects)](14_AI_Integration_StateTree_And_Smart_Objects.md) →
