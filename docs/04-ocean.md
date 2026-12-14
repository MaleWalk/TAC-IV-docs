# Ocean

## What it does
Draws a sea that follows the camera, out to 62 km. The 12 biggest waves (180 m down to 27 m) are added up one by one; they lift the surface, and ships float on them. All smaller waves, from 26 m down to 7 cm, come from an **FFT**: thousands of waves made on the graphics card every frame. Waves get smaller in shallow water, and there is foam along the shore.

- **Sun on the water.** The sun's mirror image is much brighter than anything around it, so it glows. Waves too small to see spread it into a wide, glittering path.
- **Light through the waves.** When you look towards the sun, the tops of the waves glow green-blue.
- **White caps.** In a strong wind, foam forms where waves get steep and fold over. It stays a few seconds after the wave has passed.
- **Wakes.** Ships leave churned white water behind them, and two bow waves in a V shape. The bow waves really lift the water. White water also runs along both sides of the hull, thickest at the bow and the stern. The white water slowly turns into a long, lighter streak that fades. Close up, wakes are sharp (25 cm a pixel). Fast ships throw spray from the bow; see [Ships](13-ships.md).
- **Splashes.** Bombs and shells throw up a column of water. Drops fall back, mist rolls out over the water, a ring wave runs out, and a ring of foam stays for about a minute. Up close the spray is lit like round puffs, with a lumpy edge. Bullets make small spurts. See [Guns](14-guns.md).
- **Foam drifts.** Sea foam drifts slowly with the wind. On rivers, foam from wakes and splashes floats away with the current.

## Scripts and shaders

| File | Job |
|---|---|
| `Ocean.cs` | The 12 big waves, the wind, and runs the FFT. `WaveHeight` for things that float |
| `Resources/OceanWaves.compute` | The FFT: makes the small waves in two textures that repeat every 64 m and every 8 m |
| `Ocean.shader` | Colour, reflection, sun, foam |
| `SeaFoam.cs` | Remembers wakes, bow waves and blast rings, adds the white water along moving hulls, and draws it all into two maps around the camera |
| `Resources/SeaFoamMarks.shader` | Draws those marks, with ragged edges and churned patches |
| `SeaFoam.hlsl` | Reads the maps. Also the lace pattern of foam, which rivers use too |
| `SurfaceTextures.cs` | Makes the ripple and foam textures in code at start |
| `WorldHooks.cs` | `IWakeMaker`: anything that leaves a wake |

`Ocean` adds `SeaFoam` by itself.

Needs: `CDLODTerrain` (sea level and sea bed), `FloatingOrigin` (step size), and the shared shader files `CDLODHeight.hlsl`, `Biome.hlsl`, `Atmosphere.hlsl`. The graphics card must run compute shaders; without them only the big waves are drawn.

## Add it to your project, step by step
There are two ways:

- **A. The Ocean Kit.** The sea on its own, for any URP project. Use this if you only want the ocean.
- **B. With the terrain.** The ocean that comes in the TerrainWorld package, with real coasts and rivers.

Both can be in one project, but use only one ocean per scene. The kit's scripts are in the `OceanKit` namespace; the terrain's have no namespace. So if a project has both, write the kit's names in full (`OceanKit.Ocean`, `OceanKit.SeaFoam`, `OceanKit.IWakeMaker`). Otherwise `Ocean` means the terrain's ocean, even with `using OceanKit;`.

### A. The Ocean Kit

**You need:** Unity 6 with URP, and a graphics card with compute shaders (any DirectX 11/12, Vulkan or Metal card). It was tested in the editor with Unity 6000.4, URP 17.4 and Forward+. A standalone build has not been tested yet.

#### 1. Make the package
In this project, choose **Tools > Packages > Export Ocean Kit**. It saves `OceanKit.unitypackage` (about 1 MB) in the folder that holds the project folder.

#### 2. Import it
In your project, choose **Assets > Import Package > Custom Package…**, pick `OceanKit.unitypackage` and click **Import**. Everything goes into `Assets/OceanKit`. Wait until Unity has finished compiling.

#### 3. Try the demo
Open `OceanKit/Demo/OceanDemo.unity` and press **Play**. You should see an island, three boats with wakes, and the sun shining on the water.

| Key | What it does |
|---|---|
| Right mouse | Look around |
| W A S D, Q / E | Fly. Shift = faster |
| Left click | A bomb where the mouse points |
| Space | A small shell |
| 1 / 2 / 3 | Calm, normal or rough sea |
| Z / X | Turn the wind |
| T | Time of day |

#### 4. Add the sea to your scene
1. Make an empty GameObject called `Ocean`. Its position does not matter: the sea follows the camera.
2. Choose **Add Component > Scripts > OceanKit > Ocean**, or type "Ocean" in the search box.
3. Fill in the fields:

| Field | What to put |
|---|---|
| Cam | Your camera. Empty = the camera tagged `MainCamera` |
| Material | `OceanKit/Materials/Ocean.mat`. Always set it (see the note below) |
| Sea Level | Height of the calm sea in your scene |
| Wind Direction | Where the waves go: 0 = towards +z, 90 = towards +x |
| Roughness | 0 calm, 1 normal, 2 rough. You can change it while playing |
| Small Waves | Leave it at 0.0004 |
| Shore | Optional: a Unity Terrain (step 6) |
| Sky Reflection | Leave it on, unless you have your own reflection probe |

4. Select your camera. Under **Projection > Clipping Planes**, set **Far** to between 20 000 and 60 000. The sea reaches 62 km. With the default of 1 000, it ends in a hard line.

**Note:** if Material is empty, the script makes its own material with `Shader.Find`. That works in the editor. In a build, the shader may be left out, because no material in the build uses it. Setting `Ocean.mat` avoids this.

#### 5. Light, sky and glow
The water reflects what is around it, so give it a sun and a sky. All of this is in **Window > Rendering > Lighting > Environment**.

1. **Sun.** Add a Directional Light. URP uses the brightest one for the glare. Also choose it as **Sun Source**, so the sky reflection is made again when the sun moves.
2. **Sky.** Set **Skybox Material**. `OceanKit/Demo/Sky.mat` is a good start.
3. **Fog (optional).** Under **Other Settings**, tick **Fog**. Choose mode **Linear**, start 1 500, end 30 000. The far sea then fades into the sky.
4. **Glow (optional, but the glare looks much better).** Tick **Post Processing** on the camera. Add a **Global Volume** and use `OceanKit/Demo/Look.asset` as its profile: it has bloom and ACES tone mapping. Keep **HDR** on in your URP asset. It is on by default.

Press **Play**. You should see waves, a bright path of sun on the water, and white caps when Roughness is high.

#### 6. A coast (optional)
Use a Unity Terrain whose ground goes below **Sea Level** along the coast, so that it forms the sea bed. Drag the terrain into the **Shore** field. Near land, the water turns lighter and clearer, the waves get smaller, and foam runs along the beach. Away from the terrain, the sea is deep.

#### 7. Boats and floating things
**The quick way.** Make an empty object and place it at the waterline, in the middle of the boat. Put your boat model under it. Add **Boat** to the empty object and set Length, Width and Top Speed. The boat floats, rocks on the waves, and leaves a wake with bow waves and white water along its hull. At speed it throws spray off its bow; untick **Bow Spray** to stop that. Steer it from your own code with `throttle` and `rudder` (−1 to 1). No model yet? `Boat.MakeModel(length, width)` makes a simple hull.

**Your own boat script.** Give it `IWakeMaker`, and put it in `SeaFoam.Boats` while it sails:

```csharp
using OceanKit;
using UnityEngine;

public class MyBoat : MonoBehaviour, IWakeMaker
{
    float speed;                          // your own code moves the boat and sets this

    public float Length => 30f;           // metres, bow to stern
    public float Width => 7f;             // metres
    public float SpeedNow => speed;       // metres a second, forwards
    public bool Aground => false;

    void OnEnable() => SeaFoam.Boats.Add(this);
    void OnDisable() => SeaFoam.Boats.Remove(this);
}
```

The wake and the white water along the hull come by themselves. For bow spray, call `SplashEffect.BowSpray(at, thrown, carried, size, water)` many times a second while the boat is fast. The `BowSpray` method in `Boat.cs` shows how.

**Anything that floats:**

```csharp
float y = Ocean.Instance.WaveHeight(position);       // height of the water here
Vector3 up = Ocean.Instance.WaveNormal(position);    // which way the water faces here
```

These use the 12 big waves, the same ones you see. The small waves are not felt.

#### 8. Splashes
1. Make an empty object, choose **Add Component > Scripts > OceanKit > SplashEffect**, and set **Spray** to `OceanKit/Materials/Spray.mat`. Without this object, `Spawn` and the boats' bow spray make one by themselves, with the same build problem as in step 4.
2. Where something hits the water, call one of these. The position should be on the water: use `WaveHeight` for its height.

```csharp
SplashEffect.Spawn(position, 1f);                  // a big bomb: column, jets, mist, foam ring and ring wave
SplashEffect.Spawn(position, 0.15f);               // a shell
SeaFoam.Instance.Splash(position, 3f, 15f, 40f);   // only the foam ring and ring wave: radius 3 m growing to 15 m, fading over 40 s
```

#### 9. A floating origin (only if your game has one)
If your game moves the whole world back towards (0, 0, 0), move it in steps of 4096 m. Then call `Ocean.Instance.Shift(move)`. The waves stay in place, and the foam marks move with the world.

#### 10. Make it yours
On `Ocean.mat` you can change:
- the **Shallow water**, **Deep water** and **Foam** colours,
- **How far you see into the water**,
- the **Brightness of the sun on the water**.

#### If something is wrong

| What you see | Why, and what to do |
|---|---|
| Pink water | The project does not use URP, or Unity is still compiling. The shaders work only in URP |
| The sea ends in a line | The camera's Far clipping plane is too short. Set it to 20 000 or more |
| Grey water with no glare | There is no Directional Light, or no skybox |
| The glare does not glow | Post Processing is off on the camera, there is no Bloom, or HDR is off |
| Only long, smooth waves | This graphics card has no compute shaders. The Console says so |
| No wake behind a boat | It is not in `SeaFoam.Boats`, or `SpeedNow` is 0 |
| The boat sits too high or too low | Its object is not at the waterline |
| Water or splashes are missing only in a build | A material was left empty (steps 4 and 8) |

### B. With the terrain
The TerrainWorld package already has the ocean. First follow [Terrain: add it to your project](02-terrain.md#add-it-to-your-project-step-by-step). Then:

1. **Sea level and coasts** come from the terrain: `settings.seaLevel` on `CDLODTerrain` (400 m in the made-up world). Shallow water, beaches and river mouths follow by themselves.
2. **Order.** The Ocean object must be switched on after the terrain. `WorldStarter` does this if `CDLOD Terrain` is first in its **World** list.
3. **Wind and roughness** come from the weather (`WorldWeather`). The weather needs the Ocean, so keep both in the scene.
4. **Floating origin.** Nothing to do: the foam listens to `FloatingOrigin.Shifted` by itself.
5. **Floating things, splashes and boats** work as in the kit, with two differences. The scripts have no namespace. There is no `SplashEffect` or `Boat`: the game makes splashes in `Guns.cs` and ships in `Ship.cs`.

```csharp
var t = CDLODTerrain.Instance;
float depth = Mathf.Max(0f, t.WaterLevel(p) - t.GroundHeight(p));
float y = Ocean.Instance.WaveHeight(p, depth);    // waves get smaller in shallow water
SeaFoam.Instance.Splash(p, 3f, 15f, 40f);          // foam ring and ring wave
SeaFoam.Boats.Add(myBoat);                         // anything with IWakeMaker (in WorldHooks.cs)
```

## How the waves work
- **Big waves** are added up one by one in the shader and in `WaveHeight`, so ships float on exactly what you see.
- **Small waves** come from an FFT (the Tessendorf method). Each wave starts with a random height and direction. Most go with the wind, short ones go all ways. Each frame every wave moves on at its own speed, and the FFT adds them all up in two 256 × 256 textures: one 64 m wide (waves from 26 m to 1 m), one 8 m wide (1 m to 7 cm).
- The textures hold the slope, the slope squared, and how pointed the water is. Far away the texture is blurred; the blurred slope squared minus the square of the blurred slope tells how rough the water is there. That roughness spreads the sun's glare, instead of making sparkles that flicker.
- Where waves fold over, foam starts. It fades over a few seconds, so foam trails behind wave tops.
- Everything that repeats (waves, textures, lace, noise) fits a whole number of times into 4096 m. So nothing jumps when the world moves back to zero.

## How foam works
- Wakes and rings are kept as pieces: strips and round patches. Every frame they are drawn from above into two maps:
  - The **far map** (1024 × 1024 pixels) is around the camera. It covers 2 km when the camera is low, and up to 8 km from high up.
  - The **near map** (2048 × 2048) covers 512 m where the camera looks, so 25 cm a pixel. It is used while the camera is less than 1.5 km above the sea. Towards its edges it fades into the far map. The water shader reads it with a smooth (cubic) filter, so foam edges close up show no pixel steps.
- The maps hold three amounts. **Foam** is the white water. **Stirred water** stays longer and makes the sea a little lighter and rougher. **Lift** is how high bow waves and blast rings raise the water (up to 3 m). Lift moves the surface up and also tilts it, so the light shows the wave.
- **Churned water** (the wake behind the stern, and the bands along the hull) is white in patches and streaks, with blue water between them. The streaks run along the ship's path and stay where they are on the water, so the hull slides past them. Small eddies (1 m and 50 cm) are drawn only in the near map; the far map gets their average.
- **Along the hull.** While a ship moves, a band of white water is drawn along each side of its hull every frame, from the bow to just behind the stern, plus a round cushion of foam at the bow. It is not remembered: the wake behind the ship takes over.
- **Ends of a strip.** Past its ends, a strip's foam fades out, and its raised water slopes down over several metres. Without this, the water in front of the bow would end in a step, which the sharp near map shows as a jagged wall.
- Foam is lit by the waves under it, so it is brighter on the sunny side of a wave.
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

The near foam map, the white water along hulls and the bow spray cost nothing measurable: the differences below are within the noise between runs. Frigate at full speed, whole frame:

| View | Before | After |
|---|---|---|
| Behind the ship | 8.3 ms | 8.3 ms |
| From the side, above | 10.0 ms | 9.9 ms |
| The bow close up | 8.3 ms | 8.0 ms |
| Along the hull | 8.1 ms | 7.9 ms |

The near map takes 16 MB of video memory (the far map 4 MB).

The Ocean Kit's demo (island, three boats) runs the whole frame in about 2.1 ms at 1920 × 1000, about 0.1 ms more than before the near map and bow spray.

## What can be improved
- An underwater view. The camera should stay above water.
- Ships float on the 12 big waves only. The FFT waves (a few centimetres to half a metre) are not felt.
- Bow waves are one smooth ridge each. Real ones are a row of short crests, and there are also waves across the wake behind the stern.
- The FFT textures repeat every 64 m and 8 m. From high up over a calm sea the pattern may show.
- More than about 400 m in front of the camera, wakes come from the far map (2 m a pixel) and are softer.
- The white water along the hull follows the ship's length and width, not its real hull shape.
- Bow spray is particles: streaks, low foam and mist. Real spray comes off the bow as thin sheets of water that break up; a sheet mesh would look better close up.
