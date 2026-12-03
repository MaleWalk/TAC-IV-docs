# Cars and tank

## What it does
One script drives the truck, the sports car and the tank. Each wheel has a spring. It needs no colliders: it asks the ground for its height. Rain and snow make it slide.

Keys: W/S = go and brake, A/D = steer, Space = handbrake, F = flip upright.

## Scripts
- `Vehicles/Car.cs`
- `Vehicles/TankTracks.cs`: moving tracks and road wheels
- `Vehicles/LandModels.cs`: shapes of the truck and tank, made with `MeshMaker`
- `Vehicles/VehicleModels.cs`: puts the shapes on the vehicles

Needs: `Vehicle`, `GroundSampler`, `Solids`, `TerrainGen`, `WorldWeather`, `VehicleSelect`.

## Use it elsewhere
1. Copy `Car.cs`, `Vehicle.cs`, `GroundSampler.cs`, `Solids.cs`.
2. Replace `GroundSampler.Sample(point, out normal)` with a raycast onto your ground.
3. Replace `WorldWeather.Instance.Grip` with 1.
4. Remove the wall test (`Solids.Wall`) or use your own.

An AI driver can use `SetControls(go, turn, brake)`.

**Make a tank:** set `tracked = true`, then set mass, power and `pivotSpeed` (how fast it turns on the spot). Add `TankTracks`.

## Settings
`mass`, `power` (watts), `maxDrive` (newtons), `topSpeedKmh`, `grip`, `size`, axle positions, `wheelRadius`, `springTravel`.

## What can be improved
- Engine sound, gears, dust and tyre marks.
- Collisions with trees and other vehicles.
- Weak spots on the tank: sides and back should have thinner armour.
- `TankTracks` assumes one tank shape. The number of wheels is fixed.

## Sports car
- Everything is in `Assets/SportsCar`: model with a full inside, materials, scripts and a demo scene. It also works alone in other projects.
- Made by `Vehicles/Editor/SportsCarBody.cs`, `SportsCarCabin.cs` and `SportsCarBuilder.cs`. After a change: Tools > Sports Car > Build Model, then Tools > Terrain > Rebuild Combat Sim Scene.
- Package for other projects: Tools > Sports Car > Export Package.
- Gears: `SportsCarGearbox.cs`. Keys in this game: 1-6, 7 = reverse, 0 = neutral, E/Q = up/down, G = automatic.
- Moving parts (steering wheel, stick, pedals, needles): `SportsCarParts.cs`.
- `Vehicle.invincible`: no damage. A car with it goes back to land when it falls into deep water.
