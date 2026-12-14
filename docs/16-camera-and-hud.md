# Camera and screen display

## What it does
- **Chase camera:** follows the vehicle. The mouse aims turret guns. Scroll = zoom, C = driver view.
- **HUD:** health, weapons, compass, warnings, aiming circle, friend marks and a small map of the world. Each vehicle has its own instruments:
    - Jet: speed and height scales, lines that stay level with the horizon, a mark for where it is really going, throttle, climb, Mach, G and bombs
    - Cars and tank: speed dial, slope, wheels on the ground, brake and reverse lights. Sports car: engine dial and gear. With a turret: a picture from above
    - Ships: speed dial, engine lever, rudder, water under the ship
    - Soldier: four weapons, stance
- **Statistics:** Tab opens and closes a page: kills, shots, hits, damage, time, distance, top speed and more, for this vehicle and for all. It also lists the controls. The game keeps running. Numbers start at zero each time the game starts.
- **Map:** M opens a map in the top right corner. The game keeps running and the map follows you. + and - zoom. If the mouse is free: scroll to zoom, drag to look around, **Follow me** to come back. It shows land, rivers, every road, buildings, friends, and (on Taiwan) names.

## Scripts
- `Aircraft/ChaseCamera.cs`
- `Vehicles/VehicleHud.cs`: what every vehicle has
- `Vehicles/VehicleGauges.cs`: instruments of each kind of vehicle
- `Vehicles/HudParts.cs`: panels, text, lines, dials and scales
- `Vehicles/Stats.cs`: counts and the Tab page
- `Vehicles/Sights.cs`: crosshairs, scopes and gunner sights
- `Vehicles/MapView.cs`: the map panel, controls, names and marks
- `Vehicles/MapTiles.cs`: draws the map pictures with Burst on quiet threads of its own, so driving stays smooth. Needs "Allow unsafe code"
- `Terrain/Scripts/FlyCamera.cs`: free camera for looking around

## Use it elsewhere
- `FlyCamera` needs only `CDLODTerrain` (to stay above the ground).
- `ChaseCamera`: call `SetTarget(vehicle)`. Replace the parts for `Car`, `Ship`, `Soldier` and `VehicleGun` if you do not have them.
- A new vehicle gets health, compass, weapons, controls and warnings without changes. For its own dials, add to `VehicleGauges.Draw`.
- `Stats` is told by `Guns`, `Battle`, `Vehicle`, `BombRack` and `VehicleSelect` (for example `Stats.Shot(owner, 1)`). The map is made from `TerrainGen`, `Rivers` and `Towns`.

## What can be improved
- **VR:** both use a flat screen. The HUD must become a world-space panel or a helmet display, and the camera must follow the head.
- Cockpit views with working instruments.
- Big map: placing your own markers, road numbers, place names on the made-up world.
- Replace IMGUI with UI Toolkit. IMGUI makes some garbage memory every frame.
