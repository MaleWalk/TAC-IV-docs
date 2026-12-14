# Soldier, infantry and battle

## What it does
- **Soldier:** you on foot, with four weapons.
- **Infantry:** computer soldiers. They move in squads, look for enemies, crouch, sidestep and shoot.
- **Battle:** keeps a small fight going near you. It brings squads and new waves.

Keys: WASD, mouse, Shift = run, Ctrl = crouch, Space = jump, 1–4 = weapon, R = reload.

## Scripts
All are in `Vehicles`.
- `Soldier.cs`, `SoldierModel.cs`, `GunModel.cs` (gun and arms you see)
- `Infantry.cs`
- `Battle.cs`

Needs: `Vehicle`, `Guns`, `GroundSampler`, `Solids`, `CDLODTerrain`, `FloatingOrigin`, `WorldWeather`, `VehicleSelect`. The soldier also uses `GameSettings`, `GameFlow`, `WeatherMenu`, `Rivers` and `Towns`.

## Use it elsewhere
`SoldierModel` works alone:

```csharp
var model = new SoldierModel(parent, cloth, skin, gear, weapon: 0);
model.Pose(Time.deltaTime, speed, crouching: false, aimPitch: 0);   // every frame
```

For the rest, replace:
- `GroundSampler.Sample` and `Solids.Wall` → raycasts or a CharacterController
- `CDLODTerrain.Instance.WaterLevel` → your water, or nothing
- in `Battle`, the search for empty ground (`Rivers`, `Towns`, `TerrainGen`)

```csharp
Battle.Instance.on = false;      // no fighting
Battle.Instance.ClearAll();
Battle.Instance.Alive(2);        // enemies left
```

## Settings
On `Battle`: `friendlySquads`, `enemySquads`, `squadSize`, `waveDelay`.

On `Infantry.cs`:
- `SightOn`: how far soldiers see. 150 m for a person, more for vehicles, moving targets and gun flashes. Less when crouching, at night, in rain, fog and woods.
- `FieldOfView`: how wide they see.
- `NewBurst`: how badly they aim. Moving targets are harder to hit.
- `Learn` and `Listen`: what they hear and remember.

## What can be improved
- Recorded animations. The body is detailed, but the script moves it in stiff parts.
- Finding the way around large buildings. They now turn until the way is clear.
- Using cover, grenades, medics, squad orders.
- Getting in and out of vehicles.
- Hits on the head or legs.
- In the last automatic test, a soldier killed by the player's rocket did not add to the kill count. Not checked further.
