# Ocean

## What it does
Draws a sea that follows the camera. It has 28 waves. The 12 largest lift the surface; the rest change how light reflects. Close up, small ripples drift with the wind. Waves get smaller in shallow water, and there is foam along the shore.

- **Sun on the water.** The sun's mirror image is much brighter than anything around it, so it glows. Waves too small to see spread it into a wide, glittering path.
- **Light through the waves.** When you look towards the sun, the tops of the waves glow green-blue.
- **White caps.** In a strong wind, foam forms on steep waves.
- **Wakes.** Ships leave white water behind them, and two side waves in a V shape. The white water slowly turns into a long, lighter streak that fades.
- **Splashes.** Bombs and shells throw up a column of water. Drops fall back, mist rolls out over the water, and a ring of foam stays for about a minute. Bullets make small spurts. See [Guns](14-guns.md).

## Scripts and shaders

| File | Job |
|---|---|
| `Ocean.cs` | Waves and wind. `WaveHeight` for things that float |
| `Ocean.shader` | Colour, reflection, sun, foam |
| `SeaFoam.cs` | Remembers wakes and foam rings, and draws them into a map around the camera |
| `Resources/SeaFoamMarks.shader` | Draws those marks, with ragged edges |
| `SeaFoam.hlsl` | Reads the map. Also the lace pattern of foam, which rivers use too |
| `SurfaceTextures.cs` | Makes the ripple and foam textures in code at start |

`Ocean` adds `SeaFoam` by itself.

Needs: `CDLODTerrain` (sea level), `FloatingOrigin` (step size), and the shared shader files `CDLODHeight.hlsl`, `Biome.hlsl`, `Atmosphere.hlsl`.

## Use it elsewhere
With the terrain: add `Ocean`, set the camera and a material using `Custom/Ocean`.

Without the terrain:
1. In `Ocean.cs`, replace `CDLODTerrain.Instance.settings.seaLevel` with your own number, and `FloatingOrigin.Step` with 4096.
2. In `Ocean.shader`, replace both `SampleHeight(...)` calls with a deep value such as `-1000`. You lose the shore.
3. Keep `WorldWeather` for light and fog, or replace `SkyColor`, `ApplyFog`, `CloudShadow` and `NearShadow` with your own.

Make something float:

```csharp
float y = Ocean.Instance.WaveHeight(position, waterDepth);
```

Leave a ring of foam that spreads out and fades:

```csharp
SeaFoam.Instance.Splash(position, startRadius, endRadius, seconds);
```

`SeaFoam` finds the ships in `VehicleSelect` by itself. Without `VehicleSelect`, change the ship list in `SeaFoam.LateUpdate`.

## How foam works
- Wakes and rings are kept as pieces: strips and round patches. Every frame they are drawn from above into a map around the camera (1024 × 1024 pixels). The map covers 2 km when the camera is low, and up to 8 km from high up.
- The map holds two amounts. **Foam** is the white water. **Stirred water** stays longer and makes the sea a little lighter and rougher.
- The foam texture is a lace of patches with holes. Every value from 0 to 1 is equally common in it. Where the lace is above `1 − amount`, the water is white, so `amount` is the share of white water. Far away the lace blurs, and the colour simply becomes that share. So foam looks equally bright near and far.
- Everything that repeats (waves, ripples, lace, noise) fits a whole number of times into 4096 m. So nothing jumps when the world moves back to zero.

## Settings
- `windDirection`: 0 = north, 90 = east
- `roughness`: 0 calm, 1 normal, 2 rough. Weather changes this by itself.

## Cost
Measured on an RTX 3070 at 2560 × 1200, with wakes on the water: one picture of open sea takes 6.3–8.5 ms on the graphics card. A patrol boat firing its gun while bombs and shells hit the water every 1.2 seconds ran at 6.6 ms per frame. The slowest frame took 7.6 ms.

## What can be improved
- An underwater view. The camera should stay above water.
- An FFT ocean (a method with thousands of waves) would look more natural.
- Each pixel adds up 28 waves. Storing them in a texture would be faster.
- The side waves of a wake are only foam. They do not lift the water.
- Foam does not drift with the waves or with river currents.
- Splashes are flat pictures that face the camera. From very close they look soft.
