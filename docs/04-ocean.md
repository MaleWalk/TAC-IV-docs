# Ocean

## What it does
Draws a sea that follows the camera, out to 62 km. The 12 biggest waves (180 m down to 27 m) are added up one by one; they lift the surface, and ships float on them. All smaller waves, from 26 m down to 7 cm, come from an **FFT**: thousands of waves made on the graphics card every frame. Waves get smaller in shallow water, and there is foam along the shore.

- **Sun on the water.** The sun's mirror image is much brighter than anything around it, so it glows. Waves too small to see spread it into a wide, glittering path.
- **Light through the waves.** When you look towards the sun, the tops of the waves glow green-blue.
- **White caps.** In a strong wind, foam forms where waves get steep and fold over. It stays a few seconds after the wave has passed.
- **Wakes.** Ships leave white water behind them, and two bow waves in a V shape. The bow waves really lift the water. The white water slowly turns into a long, lighter streak that fades.
- **Splashes.** Bombs and shells throw up a column of water. Drops fall back, mist rolls out over the water, a ring wave runs out, and a ring of foam stays for about a minute. Up close the spray is lit like round puffs, with a lumpy edge. Bullets make small spurts. See [Guns](14-guns.md).
- **Foam drifts.** Sea foam drifts slowly with the wind. On rivers, foam from wakes and splashes floats away with the current.

## Scripts and shaders

| File | Job |
|---|---|
| `Ocean.cs` | The 12 big waves, the wind, and runs the FFT. `WaveHeight` for things that float |
| `Resources/OceanWaves.compute` | The FFT: makes the small waves in two textures that repeat every 64 m and every 8 m |
| `Ocean.shader` | Colour, reflection, sun, foam |
| `SeaFoam.cs` | Remembers wakes, bow waves and blast rings, and draws them into a map around the camera |
| `Resources/SeaFoamMarks.shader` | Draws those marks, with ragged edges |
| `SeaFoam.hlsl` | Reads the map. Also the lace pattern of foam, which rivers use too |
| `SurfaceTextures.cs` | Makes the ripple and foam textures in code at start |
| `WorldHooks.cs` | `IWakeMaker`: anything that leaves a wake |

`Ocean` adds `SeaFoam` by itself.

Needs: `CDLODTerrain` (sea level and sea bed), `FloatingOrigin` (step size), and the shared shader files `CDLODHeight.hlsl`, `Biome.hlsl`, `Atmosphere.hlsl`. The graphics card must run compute shaders; without them only the big waves are drawn.

## Use it elsewhere
**The easy way: the Ocean Kit.** `OceanKit.unitypackage` (made with **Tools > Packages > Export Ocean Kit**) is this ocean on its own, for any URP project. It has its own demo scene with an island, boats and bombs. It needs nothing else from this project: it reads the sun, sky and fog from URP, and the shore from a normal Unity Terrain. Its classes are in the `OceanKit` namespace, so it can sit next to this project's ocean. See `Assets/OceanKit/README.txt`.

With the terrain: add `Ocean`, set the camera and a material using `Custom/Ocean`.

Make something float:

```csharp
float y = Ocean.Instance.WaveHeight(position, waterDepth);
```

Leave a ring of foam and a ring wave:

```csharp
SeaFoam.Instance.Splash(position, startRadius, endRadius, seconds);
```

Leave a wake: give your boat script `IWakeMaker` (length, width, speed) and add it to `SeaFoam.Boats` while it sails. `Ship` does this by itself.

## How the waves work
- **Big waves** are added up one by one in the shader and in `WaveHeight`, so ships float on exactly what you see.
- **Small waves** come from an FFT (the Tessendorf method). Each wave starts with a random height and direction. Most go with the wind, short ones go all ways. Each frame every wave moves on at its own speed, and the FFT adds them all up in two 256 × 256 textures: one 64 m wide (waves from 26 m to 1 m), one 8 m wide (1 m to 7 cm).
- The textures hold the slope, the slope squared, and how pointed the water is. Far away the texture is blurred; the blurred slope squared minus the square of the blurred slope tells how rough the water is there. That roughness spreads the sun's glare, instead of making sparkles that flicker.
- Where waves fold over, foam starts. It fades over a few seconds, so foam trails behind wave tops.
- Everything that repeats (waves, textures, lace, noise) fits a whole number of times into 4096 m. So nothing jumps when the world moves back to zero.

## How foam works
- Wakes and rings are kept as pieces: strips and round patches. Every frame they are drawn from above into a map around the camera (1024 × 1024 pixels). The map covers 2 km when the camera is low, and up to 8 km from high up.
- The map holds three amounts. **Foam** is the white water. **Stirred water** stays longer and makes the sea a little lighter and rougher. **Lift** is how high bow waves and blast rings raise the water (up to 3 m). Lift moves the surface up and also tilts it, so the light shows the wave.
- On rivers each piece drifts with the river's current (`Rivers.Current`), and the lace flows downstream like the river's own foam.
- The foam texture is a lace of patches with holes. Every value from 0 to 1 is equally common in it. Where the lace is above `1 − amount`, the water is white, so `amount` is the share of white water. Far away the lace blurs, and the colour simply becomes that share. So foam looks equally bright near and far.

## Settings
- `windDirection`: 0 = north, 90 = east
- `roughness`: 0 calm, 1 normal, 2 rough. Weather changes this by itself.
- `smallWaves`: how rough the FFT waves are (0.0004).

## Cost
Measured on an RTX 3070 at 2560 × 1200 (whole frame on the graphics card, with a patrol boat's wake on the water). The FFT version is a little faster than the old one, which added 28 waves in every pixel:

| View | Old | New |
|---|---|---|
| Looking at the sun | 8.3 ms | 8.0 ms |
| Looking away | 8.4 ms | 8.1 ms |
| 3 m above the water | 9.2 ms | 8.9 ms |
| From above a ship's wake | 13.2 ms | 12.3 ms |

The Ocean Kit's demo (island, three boats) runs the whole frame in about 2 ms at 1920 × 1000.

## What can be improved
- An underwater view. The camera should stay above water.
- Ships float on the 12 big waves only. The FFT waves (a few centimetres to half a metre) are not felt.
- Bow waves are one smooth ridge each. Real ones are a row of short crests, and there are also waves across the wake behind the stern.
- The FFT textures repeat every 64 m and 8 m. From high up over a calm sea the pattern may show.
