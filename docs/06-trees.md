# Trees

## What it does
Plants trees by climate: oak, birch, pine, spruce, palm, acacia, cactus and shrub. They reach 5 km and throw shadows. The graphics card chooses which to draw and how detailed.

## Scripts and shaders
- `TreeRenderer.cs`: plants 256 m squares on worker threads, picks the visible ones
- `TreeMeshes.cs`: builds the tree shapes in code, with three detail levels
- `Trees.shader`
- `TreeCull.compute`: skips trees outside the view or behind hills

Needs: `CDLODTerrain`, `FloatingOrigin`, `TerrainGen`, `Rivers`, `Towns`, `WorldWeather`.

## Use it elsewhere
Add `TreeRenderer`; set the camera, a material with `Custom/Trees`, and the compute shader.

For another terrain, change `PlantJob` in `TreeRenderer.cs`:
- `TerrainGen.Height` → your height (must work inside Burst)
- `TerrainGen.Climate` / `Forest` → your rules for where trees grow
- remove the `Rivers` and `Towns` tests
- in `TreeCull.compute`, remove the two parts that use `SampleLevel` and `HillShadow`
- in `Stream`, remove the `terrain.MinMax` line

**Own tree models:** give them in the format of `TreeMeshes.Vert` (position and normal, plus brightness and colour number). All kinds share one list, so one draw call shows them all.

## Settings
- `viewDistance`: 5000 (at most 5500)
- `nearDistance` 200, `middleDistance` 1200: where detail drops. Smaller = faster
- `shadowDistance`: keep equal to the shadow distance of the pipeline

## What can be improved
- Real tree models with leaf textures.
- Beyond 5 km the ground is only coloured like a forest. Flat pictures of trees ("impostors") would look better from the air.
- Trees have no collision. Vehicles drive through them.
- All trees within range are drawn into all four shadow layers. Sorting them by layer would save time.
