# Rivers

## What it does
Finds where water would run from every place to the sea. The largest flows become rivers that cut valleys into the land. The same seed always gives the same rivers.

## Scripts and shaders
- `Rivers.cs`: finds the rivers and shapes the land (Burst jobs)
- `RiverRenderer.cs`: draws the water near the camera
- `River.shader`: moving ripples, depth colour, foam in rapids
- `Rivers.hlsl`: what every shader knows about rivers: where they are, how deep, what colour

Needs: `TerrainGen`, `WorldLoader`, `FloatingOrigin`, `WorldWeather`.

## How the water looks
- Clear and blue-green in the mountains. Muddy and green in the lowlands.
- You see the bottom through shallow water. Deep water is darker.
- On fast, steep water the ripples stretch along the flow, and foam forms. The foam uses the same lace as the sea (see [Ocean](04-ocean.md)), so it looks the same near and far.
- Each river has a bed of stones and sand beside the water. In Taiwan its width comes from satellite pictures (`riverbeds.bin`). Rocks lie in the bed (see [Terrain](02-terrain.md)).
- Near the camera the water is its own surface. Further away the ground shader paints it.

## Use it elsewhere
The land part works together with `TerrainGen`:

```csharp
yield return Rivers.Build(settings, true, springSize);     // once, before making tiles
float h = Rivers.Carve(x, z, naturalHeight);               // land with rivers cut in
float edge = Rivers.BankDistance(x, z, out float water);   // below 0 = in the river
```

To use it on your own land, replace the calls to `TerrainGen.BaseHeight` in `Rivers.cs` with your height function.

`springSize` (on `CDLODTerrain`) sets how much land must drain into a stream before it counts. Smaller = more rivers.

## What can be improved
- Lakes and waterfalls. Water now always runs downhill to the sea.
- Rivers splitting into several arms at the coast.
- Very far rivers sit slightly above the simplified land. From high up this can look a little off.
- Floating things do not drift with the current.
