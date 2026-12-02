# Vehicles: shared parts

## What it does
`Vehicle` is the base of everything the player controls: jet, car, tank, ship and soldier. It gives them health, armour, a hit box, a title for the menu and a search for a good starting place.

## Scripts
| File | Job |
|---|---|
| `Vehicle.cs` | The base class |
| `VehicleSelect.cs` | The choosing menu (R) with picture cards, placing and swapping vehicles |
| `VehicleIcons.cs`, `VehicleIcon.shader` | Draws the side view of each vehicle for its card |
| `MeshMaker.cs` | Tools to build detailed shapes in code |
| `LandModels.cs`, `ShipModels.cs` | The truck, tank and ships, made with `MeshMaker` |
| `VehicleModels.cs` | Puts the shapes and materials on the vehicles |
| `GroundSampler.cs` | Exact ground height and slope under wheels and feet |
| `Solids.cs` | Walls of buildings |

All are in `Vehicles`.

## Make a new vehicle

```csharp
public class Hovercraft : Vehicle
{
    public override string Controls => "WASD: move";
    public override string HudText => $"Speed {Speed * 3.6f:0} km/h";
    public override string MapLabel => "Map";

    public override bool FindSpawn(double3 near, out double3 map, out float heading)
    {
        heading = 0;
        return Search(near, 50, 5000, (x, z) => MapHeight(x, z) > SeaLevel + 5, out map);
    }

    public override void Place(Vector3 p, float heading)
    {
        p.y = GroundSampler.Sample(p, out _) + 1;
        transform.SetPositionAndRotation(p, Quaternion.Euler(0, heading, 0));
    }

    void Update() { /* move, and set Velocity */ }
}
```

Add it to `VehicleSelect.vehicles`.

## Icons
`VehicleIcons.Make(vehicle, material)` draws the real model from the side into a transparent picture. It runs once when the game starts, so a new vehicle gets an icon by itself. If the model is only built when first used, override `BuildForPicture()` to build it early.

## Use it elsewhere
- `GroundSampler` needs `TerrainGen`, `Towns`, `CDLODTerrain` and `FloatingOrigin`. On another terrain, replace `Corner` with your height, and remove the small bumps in `At`.
- In `Vehicle.cs`, replace `VehicleSelect.Instance.Open(...)` (what happens on death) and the `Terrain` / `SeaLevel` helpers.

## What can be improved
- Real 3D models.
- Damage to single parts: engine, wheels, turret.
- Bumping into other vehicles and trees.
- Computer-controlled vehicles. `SetControls` / `SetStick` already allow it.
- Damage only knows two teams, and the player is always team 1.
