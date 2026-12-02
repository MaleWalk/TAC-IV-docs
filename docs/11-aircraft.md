# Aircraft

## What it does
A jet with a computer-assisted stick, like a modern fighter: let go and it holds its path. Numbers are in knots, feet and nautical miles.

Keys: arrows = pitch and roll, A/D = yaw, W/S = throttle.

## Scripts
- `Aircraft/SimpleAircraft.cs`: flight
- `Aircraft/AircraftModel.cs`: the shape, a twin-engine jet made with `MeshMaker`

Needs: `Vehicle`, `CDLODTerrain`, `TerrainGen`, `Towns`, `Solids`, `VehicleSelect`.

## Use it elsewhere
Put `SimpleAircraft` on an object. The flight part is in `Update` and moves the object itself, without a rigidbody. Replace:
- the ground test (`CDLODTerrain`) and the building test (`Solids`) with raycasts
- `FindSpawn`, which looks for a nice place near towns and mountains
- `VehicleSelect.Instance.Open(...)`, called after a crash

An AI pilot can use `SetStick(pitch, roll, yaw, throttle)`.

## Settings
`mass`, `maxThrust`, `wingArea`, `maxG`, `minG`, `rollRate`, `upArrowRaisesNose`.

## What can be improved
- Landing and take-off: wheels, flaps, brakes, runways.
- Missiles, radar, flares.
- Engine sound, a cockpit, control surfaces that move.
- Fuel, and drag that rises near the speed of sound.
- Enemy aircraft.
