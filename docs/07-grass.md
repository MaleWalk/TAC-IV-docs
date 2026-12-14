# Grass

## What it does
Grass, ferns and flowers around the camera. The graphics card plants them again every frame, so no memory is needed for the whole world. Grass stays off roads, rock, snow and beaches. It is off when you are more than 130 m above the ground.

## Scripts and shaders
- `GrassRenderer.cs`
- `GrassPlace.compute`: decides where each tuft grows
- `Grass.shader`: builds each blade up close, and cards with a grass picture farther away
- `PlantTextures.cs`: paints the pictures (shared with trees)

Needs: `CDLODTerrain`, the terrain's height texture, `Roads.hlsl`, `WorldWeather`.

## Use it elsewhere
Add `GrassRenderer`; set the camera, a material with `Custom/Grass`, and the compute shader.

For another terrain, change `GrassPlace.compute`:
- `SampleLevel(map, 0)` → your height map
- `SampleClimate`, `GroundColor`, `CanopyColor`, `ForestAmount` → your own colours and rules
- remove the road test and `HillShadow`

In `GrassRenderer.cs`, replace `CDLODTerrain.Instance.GroundHeight(c)`.

## Settings
- `density` (0–1)
- Number of tufts and blades: constants at the top of `GrassRenderer.cs`
- Four grids, one on top of another: 0.125 m, 0.25 m, 0.5 m and 1 m between tufts. They reach 16, 32, 64 and 127 m. Each tuft has its own distance where it sinks into the ground, so no edge is seen
- Between 12 and 21 m (ferns and flowers: 19 to 28 m) a tuft changes from blades to a picture: the picture grows first, then the blades go
- Far grass slowly takes the colour of the ground
- In towns, `Paved` in `Biome.hlsl` decides what is lawn and what is paved. The ground uses it too

## What can be improved
- Grass that bends away from people and wheels.
- Grass does not grow near building walls only because towns are flat; there is no real test for buildings.
- Crops, bushes and stones using the same system.
