# Speed and VR

VR is **not** built yet. These changes make room for it.

## How it was measured
- Graphics card: RTX 3070
- Picture: 4128 × 2208 (about 9.1 million pixels, like two 2064 × 2208 eyes side by side)
- One camera, camera at eye height, no fighting
- Time = one whole picture, including waiting for the graphics card

| Place | Before | After | Saved |
|---|---|---|---|
| Forest | 14.0 ms | 7.7 ms | 45 % |
| City | 10.8 ms | 6.7 ms | 38 % |
| Grassland | 13.1 ms | 7.5 ms | 43 % |
| 300 m up | 12.2 ms | 7.5 ms | 39 % (and you see twice as far) |
| 4000 m up | 7.0 ms | 6.7 ms | 4 % (and you see six times as far) |

90 pictures per second need 11.1 ms or less.

**What this does not prove.** Real VR draws from two points of view, so shapes are processed twice. The game's own scripts (about 2–3 ms per frame in the editor), fighting and the headset software also need time. It must be measured again with a headset.

## What changed
1. **Depth first.** Shapes are drawn once for depth only. After that, only pixels you really see get their colour. Every opaque shader now has a `DepthOnly` pass, and its position is marked `precise` so both passes match exactly.
2. **Ambient occlusion** uses depth at half size. The extra pass for surface directions is gone.
3. **Terrain:** hill shadows, cloud shadows, climate and large noise are worked out per corner instead of per pixel. Small noise is skipped when far away.
4. **Trees:** hidden behind hills = not drawn. Shadow casters that cannot be seen are skipped. Cloud shadow per corner.
5. **Tree script:** a Burst job picks the squares. It only looks for new squares when you move into another one.
6. **Clouds:** drawn smaller on very large pictures and smoothed before enlarging.
7. **Bloom** at quarter size, **soft shadows** at medium.

## Rules when you add things
- A new opaque shader **must** have a `DepthOnly` pass with exactly the same positions as the colour pass, or it will not appear.
- Prefer working things out per corner.
- Use `[branch]` around costly parts that fade with distance.

## Before adding VR
- Choose **single-pass instanced** drawing. The custom shaders need `UNITY_VERTEX_INPUT_INSTANCE_ID` and stereo macros. The indirect draws (trees, grass) need twice the instance count.
- Cull trees, grass and terrain with a view that covers **both** eyes.
- Clouds, the cloud texture and the compute shaders must handle two eyes.
- Replace IMGUI menus and HUD.
- MSAA and depth priming do not work together in URP. Choose one.

## Since then
- **Bounced light** replaced ambient occlusion and costs about the same. See [Realtime bounced light](19-realtime-gi.md).
- **Taiwan** took 8.5–13 ms per frame at 1564 × 1063 in the Unity editor, measured in the mountains and above Taipei (45,000 houses drawn). The table at the top was not measured again.
- Houses have three shapes: full up to 750 m, box with shadow to about 1.4 km, then a plain box. Small ones disappear first.

- **Temporal AA** (high) replaced SMAA. Flashing pixels above a city at 500 m fell from 4.2 % to 0.08 %, with no measured extra frame time. At 25 m it only fell from 9.1 % to 6.2 %.
- **City buildings in Taiwan** are picked on the graphics card every frame, up to 92,000 in the list. They shrink away instead of popping.
- Over Taipei: 7.5–11.5 ms. Driving at night: about 9 ms. Jet at night: 8 ms. The frame where the world moves back to zero took about 52 ms then. It is fixed now (see below).

## Stutter and flicker (December 2026)
Measured in the Unity editor at 2560 × 1200 on an RTX 3070, without the profiler.

**Smooth play.** No frame took over 25 ms:

| Test, 20–24 seconds each | Usual frame | Slowest frame |
|---|---|---|
| Jet low over Taipei | 7.5 ms | 11.3 ms |
| Jet high | 7.0 ms | 11.2 ms |
| Car at 160 km/h through Taipei | 7.7 ms | 9.1 ms |
| Soldier in a battle | 7.2 ms | 9.6 ms |
| Tank firing, bombs falling | 7.7 ms | 9.3 ms |
| Opening map, stats, weather | 8.0 ms | 9.3 ms |
| Patrol boat, bombs and shells in the water | 6.6 ms | 7.6 ms |

**What fixed the stutter:**
- `WarmUp.cs` gets all the game's code ready during the loading screen. Before, each piece of code was prepared the first time it ran, which caused small hitches.
- `HudDraw.cs` draws the whole screen display in one go. Unity's own GUI text cost 1–2 ms per frame and left garbage for the garbage collector.
- `Ground.cs` answers questions about ground height and buildings in about a millionth of a second each (Burst).
- `TreeHiding.cs` skips trees hidden behind buildings, hills and other trees.
- Soldier models are built one by one while you choose a vehicle, and old ones are reused, so new soldiers do not cause a hitch.
- Moving the world back to zero now takes 0.1–2 ms instead of about 52 ms.

**Flicker test.** Each view was held still with time stopped, then turned very slowly (half a pixel per frame):
- Still: fewer than 0.2 % of the pixels changed by more than a little between frames.
- Turning: the only changes that came and went were leaves moving in the wind, rain, and the edges of moving things.
- One real fault was found and fixed: when the world moved back to zero, the whole picture shimmered for one frame. Edge smoothing (TAA) thought the camera had jumped 4 km (see [Floating origin](01-floating-origin.md)).

**Still open:**
- In some test runs, single slow frames (40 ms to 0.5 s) appeared in different places each time: switching weather, vehicles or time of day, and flying fast over the mountains at 450 m/s. They never came back in the same place. When profiled, most of the time was the Unity editor's own work or waiting for the graphics card, not the game's code. Other programs were open during these runs. A test in a built game would settle it.
- The first time each shader is used after it has been changed, the editor prepares it, which can cause a short hitch. A built game prepares all shaders in advance.

## More that could be saved
- Four shadow layers: draw each tree only where needed.
- Ocean: 28 waves per pixel → textures.
- Foveated rendering: fewer pixels at the edge of each eye.
