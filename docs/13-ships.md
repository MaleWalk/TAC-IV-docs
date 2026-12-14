# Ships

## What it does
Ships ride the same waves you see. They lean in turns, run aground in shallow water and can sail up deep rivers. Speed is in knots.

At speed, the bow throws spray: streaks of water, low foam and now and then some mist (`Guns.BowSpray`). There is more for faster and bigger ships, and much more when the bow slams into a wave. Small boats throw smaller, lower spray. White water runs along both sides of the hull. Behind the ship, `SeaFoam` draws a wake: churned white water in the middle and two side waves in a V. Running aground throws up spray with a crunch and leaves foam. See [Ocean](04-ocean.md).

Keys: W/S = throttle (stays where you leave it), A/D = rudder, X = stop.

## Scripts
- `Vehicles/Ship.cs`
- `Vehicles/ShipModels.cs`: shapes of the patrol boat, frigate and their guns, made with `MeshMaker`

Needs: `Vehicle` and `Ocean`. Through `Vehicle` it also asks `CDLODTerrain` for water level and depth.

## Use it elsewhere
Copy `Ship.cs`, `Vehicle.cs` and `Ocean.cs`. Replace the depth test with a fixed depth if you have no sea bed. If you use other water, replace `Ocean.Instance.WaveHeight(...)`.

The wake comes from `IWakeMaker` (in `WorldHooks.cs`): `Ship` has it and adds itself to `SeaFoam.Boats` while it is switched on. Any other boat script can do the same. The Ocean Kit has a simple floating `Boat` to start from.

## Settings
`length`, `width`, `draught` (depth of the hull under water), `topSpeedKnots`, `speedUpTime`, `turnCircle`, `leanInTurns`.

## What can be improved
- Engine smoke.
- Real floating forces, flooding and sinking.
- Wind and river currents.
- Ships do not bump into each other or into bridges.
- Enemy ships.
