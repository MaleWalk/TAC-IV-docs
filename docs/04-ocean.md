# Ocean

## What it does
Draws a sea that follows the camera. It has 28 waves. The 12 largest lift the surface; the rest change how light reflects. Waves get smaller in shallow water, and there is foam along the shore.

## Scripts and shaders
- `Ocean.cs`
- `Ocean.shader`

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

## Settings
- `windDirection`: 0 = north, 90 = east
- `roughness`: 0 calm, 1 normal, 2 rough. Weather changes this by itself.

## What can be improved
- Wakes behind ships and splashes from bullets.
- An underwater view. The camera should stay above water.
- An FFT ocean (a method with thousands of waves) would look more natural.
- Each pixel adds up 28 waves. Storing them in a texture would be faster.
