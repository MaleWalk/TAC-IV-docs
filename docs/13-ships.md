# Ships

## What it does
Ships ride the same waves you see. They lean in turns, run aground in shallow water and can sail up deep rivers. Speed is in knots.

Keys: W/S = throttle (stays where you leave it), A/D = rudder, X = stop.

## Scripts
- `Vehicles/Ship.cs`
- `Vehicles/ShipModels.cs`: shapes of the patrol boat, frigate and their guns, made with `MeshMaker`

Needs: `Vehicle` and `Ocean`. Through `Vehicle` it also asks `CDLODTerrain` for water level and depth.

## Use it elsewhere
Copy `Ship.cs`, `Vehicle.cs` and `Ocean.cs`. Replace the depth test with a fixed depth if you have no sea bed. If you use other water, replace `Ocean.Instance.WaveHeight(...)`.

## Settings
`length`, `width`, `draught` (depth of the hull under water), `topSpeedKnots`, `speedUpTime`, `turnCircle`, `leanInTurns`.

## What can be improved
- Wake, spray and engine smoke.
- Real floating forces, flooding and sinking.
- Wind and river currents.
- Ships do not bump into each other or into bridges.
- Enemy ships.
