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

All are in `Terrain/Scripts` and `Terrain/Shaders`. It also uses `FloatingOrigin`, `Rivers`, `Towns`, `TownBuilder` and `WorldWeather`.

## Use it elsewhere
1. Copy the whole `Terrain` folder. This is the safest way.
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
- `firstRange` (400): how far the finest detail reaches. Higher = sharper and slower.
- `tileSlots` (512): how many tiles stay in memory.
- `settings`: seed, sea level, sizes of continents, mountains and hills.

## Limits
- No physics colliders. Vehicles ask for the height instead. This is fast, but Unity rigidbodies fall through the ground.
- Heights are stored with 16 bits.
- The ground has one height per point: no caves or overhangs.

## What can be improved
- Real textures up close. All colour now comes from noise.
- Stronger erosion, cliffs and lakes.
- Colliders near the player, so normal Unity physics works.
- Save finished tiles to disk for a faster start.
