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

## Add it to your project, step by step
There are two ways:

- **A. The demo scene.** The whole world runs in a few minutes, with a free camera. That means ground, rivers, towns, trees, grass, rocks, the sea, the sky and the weather.
- **B. Your own scene.** The same parts, with your own player.

**You need:**
- Unity 6 and URP. It was tested in the editor with Unity 6000.4, URP 17.4 and Forward+. A standalone build has not been tested yet.
- A graphics card with compute shaders (DirectX 11/12, Vulkan or Metal).
- The packages **Burst**, **Collections**, **Mathematics** and **Input System**. URP brings the first three.
  - If Input System is missing, add it in **Window > Package Manager > Unity Registry**.
  - In **Project Settings > Player > Active Input Handling**, choose **Input System Package (New)** or **Both**.

### A. The demo scene

#### 1. Make the package
In this project, choose **Tools > Packages > Export Terrain**. It saves `TerrainWorld.unitypackage` (about 20 MB) in the folder that holds the project folder. The Taiwan map is not in it, because its data is too large.

#### 2. Import it
In your project, choose **Assets > Import Package > Custom Package…**, pick `TerrainWorld.unitypackage` and click **Import**. Everything goes into `Assets/Terrain`. Wait until Unity has finished compiling.

The scripts have their own assembly (`TerrainWorld`), which allows unsafe code. So you do not need to change that setting.

#### 3. Set up URP (optional, recommended)
Choose **Tools > Terrain > Set Up URP For The World**. It changes the URP asset in **Project Settings > Graphics**:
- shadows reach 1 400 m, with 4 cascades and a 4096 shadow map;
- colours are HDR.

Skip this step if you do not want your settings changed.

#### 4. Press Play
Open `Terrain/Demo/WorldDemo.unity` and press **Play**. "Making the world…" shows for 10 to 30 seconds. Then you start above low land near the sea, looking at mountains.

| Key | What it does |
|---|---|
| Right mouse | Look around |
| W A S D | Fly |
| Q / E | Down / up |
| Shift | 5 times faster |
| Mouse wheel | Change speed |

#### 5. Build on it
Save the demo scene under a new name (**File > Save As**) and add your own things to it.

**Tools > Terrain > Rebuild Demo Scene** makes `WorldDemo.unity` again from `TerrainSceneSetup.cs`. It overwrites that scene, so keep your work in a copy.

### B. Your own scene
`TerrainSceneSetup.cs` builds the demo scene in code. It is a full example of every step below.

#### 1. Camera, sun and sky
- **Camera.** Set Near to 0.3 and **Far to 90 000**. Tick **Post Processing**. Set **Anti-aliasing** to **Temporal (TAA)**, quality High; this stops far buildings from flickering.
- **Sun.** Add a Directional Light with soft shadows. The weather turns it and sets its colour by itself.
- **Sky.** In **Window > Rendering > Lighting > Environment**, set **Skybox Material** to `Terrain/Sky.mat`.

#### 2. The world objects
Make one object for each row of the table and fill in the fields. The materials are in `Assets/Terrain`. The compute shaders are in `Assets/Terrain/Shaders`.

| Object | Add Component | Fields |
|---|---|---|
| CDLOD Terrain | `CDLODTerrain` | Cam. Material = `CDLODTerrain.mat` |
| Ocean | `Ocean` | Cam. Material = `Ocean.mat` |
| Weather | `WorldWeather` and `CloudRenderer` | On WorldWeather: Cam. Sun = your light. Clouds = the CloudRenderer. Rain Material = `Rain.mat`. Bolt Material = `Lightning.mat`. On CloudRenderer: Material = `Clouds.mat` |
| Rivers | `RiverRenderer` | Cam. Material = `River.mat` |
| Towns and Roads | `TownRenderer` | Cam. Material = `Structures.mat`. Lamp Material = `Lamps.mat`. Wire Material = `Wires.mat`. Cull Shader = `CityCull.compute` |
| Trees | `TreeRenderer` | Cam. Material = `Trees.mat`. Cull Shader = `TreeCull.compute` |
| Grass | `GrassRenderer` | Cam. Material = `Grass.mat`. Placer = `GrassPlace.compute` |
| Rocks | `RockRenderer` | Cam. Material = `Rocks.mat`. Placer = `RockPlace.compute` |

- **The first three are needed.** Every world shader takes its light from the weather, and the weather sets the sea's wind.
- **You can leave out the others.** To have no rivers or no towns at all, also untick **Rivers** or **Towns** on CDLOD Terrain.
- **Switch all these objects off:** untick the box at the top of the Inspector. They must be off at the start. The world is made while loading, and then World Starter switches them on (step 3).

#### 3. Objects that stay on

| Object | Add Component | Fields |
|---|---|---|
| Floating Origin | `FloatingOrigin` | Focus = your player, or the camera |
| World Starter | `WorldStarter` | Terrain. Cam. **World** = the objects of step 2, with **CDLOD Terrain first**. **Enable After** = your player's scripts |
| Picture Settings (optional) | `Volume` (Global, priority 10, profile `Picture.asset`) and `PictureEffects` | On PictureEffects: Cam. Material = `SunRays.mat`. Measure = `Exposure.compute`. Gives sun rays, and eyes that adjust to the light |
| Realtime GI (optional) | `RealtimeGI` | Cam. Shader = `RealtimeGI.compute`. Gives light that bounces off the ground |

Untick the player scripts you put in **Enable After**, so that they wait until the ground exists.

#### 4. Where you start
Set **Start Position** on CDLOD Terrain. It is a map position in metres, from 0 to 524 288 on each side. To find low land near the sea, see `FindStart` in `TerrainSceneSetup.cs`.

After loading, put your player there. For example, add this script to the player, untick it, and put it in **Enable After**:

```csharp
using Unity.Mathematics;
using UnityEngine;

public class PutPlayerAtStart : MonoBehaviour
{
    void OnEnable()
    {
        var t = CDLODTerrain.Instance;
        Vector3 p = FloatingOrigin.Instance.ToLocal(new double3(t.startPosition.x, 0, t.startPosition.y));
        p.y = t.SurfaceHeight(p) + 2f;      // 2 m above the ground or the water
        transform.position = p;
    }
}
```

#### 5. Connect your game (all optional)
The world works on its own. Through `WorldHooks`, it can ask where your player is and send you sounds, smoke and damage:

```csharp
using UnityEngine;

public class ConnectMyGame : MonoBehaviour
{
    public Transform player;
    public Rigidbody body;

    void OnEnable()
    {
        WorldHooks.Player = () => player;                          // street lamps light up around it
        WorldHooks.PlayerVelocity = () => body.linearVelocity;     // rain streaks lean the right way
        WorldHooks.Sound = (kind, at, volume) => { /* kind: 2 big blast, 3 blast, 6 building falling */ };
        WorldHooks.Cloud = (at, velocity, seconds, startSize, endSize, colour) => { /* smoke or dust */ };
        WorldHooks.Crushed = (hurt, middle, by) =>
        {
            float damage = hurt(player.position);                  // 0 = safe
            if (damage > 0f) Debug.Log("Hit by a falling building: " + damage);
        };
    }

    void OnDisable()
    {
        WorldHooks.Player = null; WorldHooks.PlayerVelocity = null;
        WorldHooks.Sound = null; WorldHooks.Cloud = null; WorldHooks.Crushed = null;
    }
}
```

#### 6. Your own loading screen (optional)
World Starter shows plain text. Your own menu can do the same work as World Starter:

```csharp
IEnumerator LoadWorld(CDLODTerrain terrain, GameObject[] world)
{
    var loader = new WorldLoader(terrain.Prepare());
    try
    {
        while (loader.Step())
        {
            // show WorldLoader.Progress (0 to 1) and WorldLoader.Text here
            yield return null;
        }
    }
    finally { loader.Dispose(); }
    foreach (var g in world) g.SetActive(true);      // CDLOD Terrain first
}
```

Without any loader, a switched-on terrain makes the world inside `Awake`, and the game freezes for that time.

#### 7. Heights, water and damage
The ground has no colliders (see Limits below). Your vehicles and characters must ask for the height instead:

```csharp
var t = CDLODTerrain.Instance;
t.GroundHeight(position);    // ground, including the sea bed
t.WaterLevel(position);      // river or sea
t.SurfaceHeight(position);   // the higher of the two
TerrainGen.Height(mapX, mapZ, t.settings);    // works anywhere, also inside Burst jobs
if (Destruction.Instance)    // only when towns are on
    Destruction.Instance.Blast(position, 8f, 900f);   // like a tank shell: holes, and buildings may fall
```

For splashes, wakes and floating things, see [Ocean](04-ocean.md#b-with-the-terrain).

**Floating origin.** When the focus gets 4 km away from (0, 0, 0), every root object moves back by 4096 m. Positions you keep in your own scripts do not move. So either keep map positions (`FloatingOrigin.Instance.ToMap(...)`), or listen to `FloatingOrigin.Shifted`. For objects under `DontDestroyOnLoad`, call `FloatingOrigin.Instance.Track(transform)`.

#### 8. Your own land (optional)
Change `TerrainGen.BaseHeight`. Everything else follows it. For a real-world height map, return the value from your data there.

#### If something is wrong

| What you see | Why, and what to do |
|---|---|
| Errors about `UnityEngine.InputSystem` | Install the Input System package |
| "already contains a definition for …" | A script in your project has the same name as one here, for example `Ocean` or `FlyCamera`. Rename yours, or put it in a namespace |
| Pink ground or sea | The project does not use URP |
| A `NullReferenceException` in `WorldWeather` | There is no Ocean in the scene. The weather needs it |
| The game freezes at the start | The world objects were on at the start. Switch them off and list them in World Starter |
| Dark or strange colours | There is no Weather object, or it is off |
| The view ends close by | The camera's Far clipping plane is too short. Set it to 90 000 |
| Your player falls through the ground | There are no colliders. See step 7 |
| Something jumps 4096 m | A position kept in a script. See the floating origin note in step 7 |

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
