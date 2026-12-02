# Towns, roads and power lines

This is about the made-up world. For the real one, see [Taiwan map](20-taiwan-map.md).

## What it does
Plans the whole map once at start: 469 towns, 462 main roads (4884 km), 977 bridges, 166,000 buildings and the power lines between towns. The same seed always gives the same result. Planning uses worker threads.

## Scripts and shaders

| File | Job |
|---|---|
| `Towns.cs` | Stores the result, shapes the land under towns and roads |
| `TownBuilder.cs` | Plans everything |
| `TownRenderer.cs` | Draws what is near |
| `StructureMeshes.cs` | Shapes of buildings, bridges, pylons and poles |
| `Structures.shader` | Walls, windows, roofs |
| `Roads.hlsl` | Paints roads onto the ground |
| `Wires.shader` | Power lines that never flicker |
| `Solids.cs` (in `Vehicles`) | Bumping into walls, finding roads |

Needs: `TerrainGen`, `Rivers`, `WorldLoader`, `FloatingOrigin`, `WorldWeather`.

## How planning works
1. Find flat places for towns.
2. Link neighbouring towns.
3. Find the cheapest way for each road: avoid steep land and water.
4. Choose road heights: gentle slopes, bridges over rivers.
5. Lay out streets and buildings.
6. Put up power lines high enough above the ground.

## Use it elsewhere
`TownBuilder` asks only for land height and water. Replace `TerrainGen.Height` / `BaseHeight` and `Rivers.BankDistance` with your own functions, then:

```csharp
yield return TownBuilder.Build(settings, true, startPosition);
float h = Towns.Shape(x, z, naturalHeight);       // land under towns and roads
float edge = Towns.RoadEdge(x, z);                // below 0 = on a road
bool near = Towns.NearBuilding(x, z, 3f);
```

`Wires.shader` is easy to take alone: it only needs two end points, a sag and a thickness.

**Important for Burst:** do not give the static fields in `Towns` or `Rivers` a starting value such as `Array.Empty`. Burst then refuses to compile, and loading becomes about 8 times slower.

## Distances
- Buildings and roads: 6.5 km on the ground, 13.5 km from high up
- Small wooden poles: 3.2 km

## What can be improved
- Towns further than 13.5 km away cannot be seen. A simple far picture of each town would help.
- Going inside buildings, and buildings that can be destroyed.
- Traffic and people in towns.
- Road signs, street lamps, petrol stations.
- Buildings outside the view are still sent to the graphics card. The cost is small now (0.2–0.4 ms).
