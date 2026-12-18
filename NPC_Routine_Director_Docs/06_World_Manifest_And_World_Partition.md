# World Manifest and World Partition

> NPC Routine Director 1.0.1 · Unreal Engine 5.7, 5.8 and 5.9 · This page is part of the documentation that also ships inside the plugin (`Docs/NPC_Routine_Director_Documentation.md`); section numbers are the same in both.

## 6. World Manifest and World Partition

- One manifest per map (toolbar menu or **Tools > NPC Routine Director > Build World Manifest**; console
  `HINRD.BuildManifest <path>` for advanced use): spots, placed NPCs, spawner NPCs, data layers. Rebuild after changes.
  The builder never overwrites another map's manifest or an asset of another type, and refuses unsaved levels and Play In
  Editor sessions. Two manifests for the same map are reported (delete one).
- **Packaged games (no setup):** a manifest is not referenced by its map, so the plugin adds it to the cook itself: every
  placed **NPC Routine** component, **Routine Spot** and **NPC Routine Spawner** reports its map's manifest to the cooker as a
  cook dependency. A map's manifest is therefore cooked exactly when the map (or, with World Partition, one of its
  streaming cells) is cooked. No `DefaultGame.ini` edit and no Asset Manager entry are needed, and your project's cook
  settings are not changed. Manifests of maps you do not package are not cooked; the shipped demo's manifest is only
  cooked when you package the demo map.
- Maps with streaming sublevels: if you cook an explicit list of maps, keep at least one Routine Spot, NPC or spawner of
  the map in its persistent level, so that the manifest is part of the cook.
  - **Check before packaging:** toolbar menu > **Check Packaging Readiness** (same as the console command
    `HINRD.CheckPackaging`; editor only, read-only). It lists every manifest with its map and reports errors (manifest
    without a map key, several manifests for one map) and warnings (map renamed or deleted, manifest build issues,
    unsaved manifests). All lines are written to the Output Log.
  - **In game:** if a map has NPC Routine content but no manifest is found, the first NPC Routine object logs one warning
    (`no World Manifest was found`, diagnostic `ManifestMissing`) instead of failing silently.
  - **Rebuild after updating the plugin:** if a future plugin version changes the manifest format, older manifests keep
    working and the director reports the diagnostic `ManifestOutdated` once per world until you run **Build World
    Manifest** again.
  - No Asset Manager entry for `HINRDWorldManifest` is needed. If your project strips asset
    registry tags from cooked builds, the runtime finds manifests by loading them (correct, slightly slower world start).
- NPCs in unloaded cells continue virtually. When a cell loads, its NPCs are placed at their current record position (not
  where they were last seen). `HomeBound` NPCs must keep their schedule inside their home cell's footprint; NPCs that
  travel between distant areas must be `DirectorManaged`.
- Navigation in World Partition: walking NPCs need navigation data where they are embodied. Recommended layout (as in the
  demo): a static navmesh that is always loaded over the walkable area, with houses, props, spots and NPCs in streamed
  cells.
- Level Instances: NPCs inside a Level Instance register when it streams in (identity from the instance). They are
  never listed in the World Manifest; the diagnostic `ManifestStale` that each of them reports is expected, and a rebuild
  does not remove it.
- **Embodiment distance of director-managed and spawner NPCs:** in a World Partition map the director embodies them
  within **Materialize Radius** (default 6000 cm) minus **Source Margin** (default 500 cm) of a streaming source (normally
  the player), so at 55 m, and releases them beyond **Dematerialize Radius** (default 8000 cm). In a level without World
  Partition the distance is not checked: they are embodied wherever they are and are not released because of distance.
  These are properties of the world subsystem: in a
  Blueprint use **Get HINRDDirectorSubsystem** (listed under **World Subsystems**) and set **Materialize Radius**,
  **Dematerialize Radius** or **Source Margin**, for example in your player controller's Begin Play (the demo does this).
  Placed `HomeBound` NPCs are embodied whenever their cell is loaded.

---

← [05 — Routine Spots, Navigation and NPC Identity](05_NPC_Components_And_Routine_Spots.md) · [Documentation Index](INDEX.md) · [README](../README.md) · Next: [07 — Time, World Facts and the Off-Screen Simulation](07_Time_Simulation_And_External_Clocks.md) →
