# Terrain

## What it does
Draws 524 km × 524 km of ground. Detail is 1 m up close and lower further away. The method is called **CDLOD**: one flat grid is drawn many times in different sizes, and the graphics card lifts it to the right height. Detail levels blend smoothly, so nothing pops.

## Scripts and shaders

| File | Job |
|---|---|
| `TerrainGen.cs` | The shape of the land, from noise. Also climate and forests |
| `CDLODTerrain.cs` | Picks which squares to draw. The main component |
| `TerrainTileStreamer.cs` | Makes height tiles on worker threads, keeps them on the graphics card |
| `MinMaxPyramid.cs` | Lowest and highest point of each area, to skip what you cannot see |
| `WorldLoader.cs` | Splits slow work into small steps |
| `CDLODTerrain.shader` | Ground colour, shadows, roads |
| `CDLODHeight.hlsl` | Reads the height in any shader |
| `Biome.hlsl` | Colours of deserts, grassland, snow and so on |
| `GroundTextures.hlsl` | Photos of grass, soil, stones, rock, sand and snow on the ground |
| `Ground.cs` | Fast answers about ground height and buildings, many times per frame (Burst) |
| `RockMeshes.cs` | Rock shapes made in code |
| `RockPlace.compute` | Places rocks around the camera, on the graphics card |
| `RockRenderer.cs`, `Rocks.shader` | Draw the rocks |

All are in `Terrain/Scripts` and `Terrain/Shaders`. It also uses `FloatingOrigin`, `Rivers`, `Towns`, `TownBuilder` and `WorldWeather`.

## How the ground looks
- **Photos.** 14 ground photos from Poly Haven (free to use for anything, CC0): grass, dry grass, mud with leaves, field soil, pebbles, river rocks, two kinds of cliff, mossy rock, sand, snow, asphalt, concrete and forest floor. `Tools/Textures/get.py` downloads them. `Tools/Textures/pack.py` packs them into two pictures in `Terrain/Textures`: one for colour, one for shape (bumps and height).
- **No visible repeating.** Two copies of each photo are moved by different amounts and mixed by slow noise. Further away, the same photo is shown eight times bigger, so the ground still has detail.
- **Steep ground** shows rock seen from the side, with layers. On high mountains the layers are bent and broken, so they do not form straight stripes.
- **Where layers meet** (grass on soil, sand on rock), the high parts of both stick out, like on real ground.
- **Rocks.** `RockPlace.compute` scatters rocks in river beds, on and below cliffs, on rocky shores, in high mountains, and a few in woods. Never on roads. There are four rings around the camera:

| Spacing | Reaches | Rock size |
|---|---|---|
| 0.5 m | 22 m | 7–20 cm |
| 1 m | 47 m | 16–55 cm |
| 4 m | 190 m | 0.5–1.5 m |
| 16 m | 820 m | 1.4–4.2 m |

Each rock sinks into the ground before it disappears, so nothing pops. Rocks cost about 0.1 ms on an RTX 3070.

## Use it elsewhere
**The easy way: the TerrainWorld package.** In the project, **Tools > Packages > Export Terrain** makes `TerrainWorld.unitypackage`. It holds the whole `Terrain` folder: ground, rivers, towns, trees, grass, rocks, sea, weather. Import it into any URP project and open `Terrain/Demo/WorldDemo.unity`. See `Assets/Terrain/README.txt`.

- The scripts have their own assembly (`TerrainWorld`). It allows unsafe code, so the new project needs no setting for that.
- The folder does not use the vehicles. Your player, sounds, smoke and damage plug in through `WorldHooks`; boats through `IWakeMaker`. All are optional.
- `WorldStarter` makes the world behind a loading text, then switches it on.
- **Tools > Terrain > Rebuild Demo Scene** makes the demo scene again. **Tools > Terrain > Set Up URP For The World** sets longer shadows and HDR colour in your URP asset (only when you ask).
- The Taiwan map is not in the package; its data is too large.

By hand:
1. Copy the whole `Terrain` folder.
2. Make a material with the shader `Custom/CDLODTerrain`.
3. Add `CDLODTerrain` to an object. Set the camera and material.
4. Add `WorldWeather`, `CloudRenderer` and `Ocean` (see the [weather document](05-weather.md)).
5. Choose a start point with **Start Position**. Turn off **Rivers** or **Towns** if you do not want them.

If there is no loading screen, the terrain loads by itself at start and the game freezes for that time.

Useful calls:

```csharp
var t = CDLODTerrain.Instance;
t.GroundHeight(position);    // ground, including the sea bed
t.WaterLevel(position);      // river or sea
t.SurfaceHeight(position);   // the higher of the two
TerrainGen.Height(mapX, mapZ, t.settings);   // works anywhere, also inside Burst jobs
```

**To use your own land:** change `TerrainGen.BaseHeight`. Everything else follows it. For a real-world height map, return the value from your data there.

## Main settings
- `firstRange` (560): how far the finest detail reaches. Higher = sharper and slower.
- `tileSlots` (512): how many tiles stay in memory.
- `settings`: seed, sea level, sizes of continents, mountains and hills.

## Limits
- No physics colliders. Vehicles ask for the height instead. This is fast, but Unity rigidbodies fall through the ground.
- Heights are stored with 16 bits.
- The ground has one height per point: no caves or overhangs.

## What can be improved
- More ground photos: there are 14 now, so some places look alike.
- Stronger erosion, cliffs and lakes.
- Colliders near the player, so normal Unity physics works.
- Save finished tiles to disk for a faster start.
