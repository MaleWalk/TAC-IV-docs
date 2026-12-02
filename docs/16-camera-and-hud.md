# Camera and screen display

## What it does
- **Chase camera:** follows the vehicle. The mouse aims turret guns. Scroll = zoom, C = driver view.
- **HUD:** speed and other numbers, weapon, aiming circle, friend marks and a small map of the world (on the Taiwan map: of Taiwan, with motorways in orange).
- **Map:** M opens a map in the top right corner. The game keeps running and the map follows you. + and - zoom. If the mouse is free: scroll to zoom, drag to look around, **Follow me** to come back. It shows land, rivers, every road, buildings, friends, and (on Taiwan) names.

## Scripts
- `Aircraft/ChaseCamera.cs`
- `Vehicles/VehicleHud.cs`
- `Vehicles/Sights.cs`: crosshairs, scopes and gunner sights
- `Vehicles/MapView.cs`: the map panel, controls, names and marks
- `Vehicles/MapTiles.cs`: draws the map pictures with Burst on quiet threads of its own, so driving stays smooth. Needs "Allow unsafe code"
- `Terrain/Scripts/FlyCamera.cs`: free camera for looking around

## Use it elsewhere
- `FlyCamera` needs only `CDLODTerrain` (to stay above the ground).
- `ChaseCamera`: call `SetTarget(vehicle)`. Replace the parts for `Car`, `Ship`, `Soldier` and `VehicleGun` if you do not have them.
- `VehicleHud` draws text from `Vehicle.HudText`, `Controls` and `Notice`, so a new vehicle needs no changes here. The map is made from `TerrainGen`, `Rivers` and `Towns`.

## What can be improved
- **VR:** both use a flat screen. The HUD must become a world-space panel or a helmet display, and the camera must follow the head.
- Cockpit views with working instruments.
- Big map: placing your own markers, road numbers, place names on the made-up world.
- Replace IMGUI with UI Toolkit. IMGUI makes some garbage memory every frame.
