# Weather, sky, fog and clouds

## What it does
Six kinds of weather: clear, cloudy, overcast, rain, storm and fog. It controls sun, sky, fog, clouds, wind, rain, snow and lightning. Rain turns into snow where it is cold. Press **N** in the game to choose, and to set the **time of day** with a slider.

**Time of day:** `WorldWeather.Hour`, 0 to 24. The sun moves as in Taiwan in February. At night a full moon takes over the one light, with stars, lit windows and street lamps. Time does not move by itself.

**You see further when you are higher.** On the ground in clear weather you see 6 km. Examples in clear weather:

| Height above the land | You see about |
|---|---|
| ground | 6 km |
| 100 m | 10 km |
| 500 m | 16 km |
| 2000 m | 27 km |
| 5000 m | 40 km |
| 12,700 m or more | 60 km (the limit) |

Bad weather still hides the distance until you climb above the clouds.

## Scripts and shaders

| File | Job |
|---|---|
| `WorldWeather.cs` | The main component. Sends values to all shaders |
| `CloudRenderer.cs` | Makes cloud textures, draws the clouds |
| `WeatherMenu.cs` (in `Vehicles`) | The panel opened with N |
| `Atmosphere.hlsl` | Shared sky, fog, cloud shadow and sun shadow code |
| `Sky.shader`, `Clouds.shader`, `Rain.shader` | Drawing |

`WorldWeather` needs `CDLODTerrain`, `FloatingOrigin`, `Ocean`, `TerrainGen` and `CloudRenderer`. `VehicleSelect` must exist in the project, but not in the scene.

## Picture effects
`PictureEffects.cs` sits on the **Picture Settings** object, next to the picture settings file `Terrain/Picture.asset`.

- **Sun rays and lens flare.** When the sun is on screen, rays of light spread from it past hills and trees, with a small lens flare (`SunRays.shader`).
- **Eyes that adjust.** The picture slowly gets brighter in dark places and darker in bright ones, by at most about half a stop, over about 1.3 seconds. `Exposure.compute` measures how bright the picture is.
- **Picture settings** (set by the scene builder): glow around very bright things (bloom), slightly lower brightness and more contrast, a little warmth in the light and coolness in the shade, and slightly darker corners.

## Use it elsewhere
1. Copy the files above.
2. Set the camera, the sun (a directional light), the cloud component and the materials for rain and lightning.
3. Use `Custom/Sky` as the skybox.
4. In your own shaders, include `Atmosphere.hlsl` and end with:

```hlsl
return half4(ApplyFog(color, positionWS, cameraWS), 1);
```

Without the terrain, replace these parts of `WorldWeather.cs`: `MeasureHeight`, `HillHides`, `Strike`, the cold check in `LateUpdate`, and the line with `Ocean.Instance`.

**Transparent things and clouds:** clouds are drawn last, so thin transparent things (wires, smoke, bullets) would be covered. Give them a pass with `"LightMode"="AfterClouds"` and multiply alpha by `ShowsPastClouds(...)`.

```csharp
WorldWeather.Instance.Pick(WeatherKind.Storm);               // the player chose it; it stays
WorldWeather.Instance.SetWeather(WeatherKind.Clear, true);   // at once
float sight = WorldWeather.FogDistance;                      // how far you can see now
float grip = WorldWeather.Instance.Grip;                     // slippery ground
```

## Settings
- `fogDistance`: sight on the ground (500–6000 m)
- `climbSight` (480): how much climbing helps. 0 turns it off
- `farthestSight`: 60 km
- The numbers for each kind of weather are in `Of(WeatherKind)`.

Extra sight = `climbSight × √(height − 20 m)`.

## What can be improved
- Fog that fills valleys. Fog now depends only on distance.
- From very high, cloud tops look a bit repeated, because the cloud pattern repeats every 4.8 km.
- Clouds can look grainy when you move fast. Mixing several frames together would smooth this.
- Different weather in different places.
- Several things (the sky, the fog) assume one camera. Check this before VR or split screen.
