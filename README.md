# TAC-IV: how the systems work

Documents for TAC-IV, a Unity combat simulator (it was called Test Terrain before). The world is 524 km wide: a made-up one, or the real Taiwan. You can fly, drive, sail or walk through it.

Each document covers one system and answers four questions:

1. What does it do?
2. Which scripts and shaders does it use?
3. How do I use it in another project?
4. What can be improved?

The Unity project itself is here: **https://github.com/MaleWalk/TAC-IV**

File paths such as `Terrain/Scripts/Ocean.cs` are inside the project's `Assets` folder.

## What you need

| | |
|---|---|
| Unity | 6000.4.9f1 |
| Render pipeline | URP 17.4, Forward+ |
| Graphics API | DirectX 12 (this is what was tested) |
| Packages | Input System, Burst, Collections, Mathematics |

## The systems

| Document | Easy to reuse alone? |
|---|---|
| [Floating origin](docs/01-floating-origin.md) | **Yes.** One script, needs nothing else |
| [Terrain](docs/02-terrain.md) | **Yes: TerrainWorld package** (the whole world, no vehicles) |
| [Rivers](docs/03-rivers.md) | Needs the terrain |
| [Ocean](docs/04-ocean.md) | **Yes: Ocean Kit package** (works on its own). In the game it needs the terrain |
| [Weather, sky, fog and clouds](docs/05-weather.md) | Medium |
| [Trees](docs/06-trees.md) | Needs the terrain and weather |
| [Grass](docs/07-grass.md) | Needs the terrain and weather |
| [Towns, roads and power lines](docs/08-towns-and-roads.md) | Needs the terrain and rivers |
| [Main menu, loading and settings](docs/09-menu-and-loading.md) | **Loader and settings: yes.** Menu: medium |
| [Vehicles: shared parts](docs/10-vehicles.md) | Medium |
| [Aircraft](docs/11-aircraft.md) | Medium |
| [Cars and tank](docs/12-cars-and-tank.md) | Medium |
| [Ships](docs/13-ships.md) | Needs the ocean |
| [Guns and turrets](docs/14-guns.md) | Medium. Turret: almost alone |
| [Soldier, infantry and battle](docs/15-infantry.md) | Needs guns and the terrain |
| [Camera and screen display](docs/16-camera-and-hud.md) | Medium |
| [Scene builder](docs/17-scene-builder.md) | Copy it as an example |
| [Realtime bounced light](docs/19-realtime-gi.md) | Medium. Two files and one line per shader |
| [Taiwan map](docs/20-taiwan-map.md) | Needs the terrain. Python tools: yes |
| [Breaking buildings](docs/21-destruction.md) | Needs towns and guns |
| [Speed and VR](docs/18-performance.md) | Read before changing graphics |

"Medium" means you must replace a few lines that use other systems. Each document lists those lines.

## Ready-made packages

Two parts come as Unity packages, each with a demo scene and a README. Make them in the project with **Tools > Packages**:

| Package | What is in it | Needs |
|---|---|---|
| `OceanKit.unitypackage` | The ocean alone: FFT waves, sun glare, foam, sharp wakes, splashes, floating boats with bow spray. Demo: an island with boats and bombs | URP |
| `TerrainWorld.unitypackage` | The whole world without vehicles: ground, rivers, towns, trees, grass, rocks, sea, weather. Demo: fly around | URP, Burst, Collections, Mathematics, Input System |

Both need a graphics card with compute shaders. They were tested by importing them into new, empty URP projects.

Step-by-step guides: [Terrain](docs/02-terrain.md#add-it-to-your-project-step-by-step) and [Ocean](docs/04-ocean.md#add-it-to-your-project-step-by-step).

## Three rules that apply everywhere

**1. There are two kinds of position.** A *map* position is exact and goes from 0 to 524,288 m. A *Unity* position is close to zero, because the world moves around the player. Convert with `FloatingOrigin.Instance.ToMap(...)` and `ToLocal(...)`.

**2. C# and shader code must match.** The C# code and the shaders both work out ground bumps and forests. If you change one, change the other. Comments in the code say where.

**3. World shaders need the weather script.** `WorldWeather` sends sun, sky, fog and cloud values to every shader. Without it they get no light values, so always add it to the scene.
