# Aircraft

## What it does
A jet with a computer-assisted stick, like a modern fighter: let go and it holds its path. Numbers are in knots, feet and nautical miles.

Keys: arrows = pitch and roll, A/D = yaw, W/S = throttle, Space = drop a bomb (hold for more).

The jet carries six Mk 82 bombs (227 kg, not guided). A yellow ring shows where the next bomb will land, with the fall time beside it. New bombs are loaded 20 seconds after the last one is dropped. A bomb breaks buildings, and kills soldiers up to about 27 m away.

## Scripts
- `Aircraft/SimpleAircraft.cs`: flight
- `Aircraft/AircraftModel.cs`: the shape, a twin-engine jet made with `MeshMaker`
- `Aircraft/Bomb.cs`: the bomb (`Bomb`) and the part that carries and drops bombs (`BombRack`). The ring is drawn in `Vehicles/Sights.cs`, the blast in `Guns.BigBlast`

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
- Craters, bomb sounds while falling, guided bombs.
