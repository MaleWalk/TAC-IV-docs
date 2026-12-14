# Breaking buildings

## What it does
Explosions make holes in buildings. When a building has no health left, it falls and leaves rubble. Damage lasts until the game is closed.

| Weapon | Effect |
|---|---|
| Rifles, machine guns | Small bullet marks only |
| Jet cannon, 30 mm gun | Small holes, little damage |
| Rockets, tank gun, ship gun | Big holes, can bring a building down |
| Mk 82 bomb | In tests: a house fell after 1, flats after 2, a 57 m tower after 3 |
| Crashing jet | Very strong |

## Files
- `Terrain/Scripts/Destruction.cs`: health, holes, falling, rubble
- `Terrain/Shaders/Broken.hlsl`: tells the normal drawing to skip damaged buildings
- `Structures.shader` (`_DAMAGED` parts): cuts the holes
- `StructureMeshes.cs`: `Rubble` and `Block` shapes

## How it works
1. A building that is hit goes into a small table. The normal drawing skips everything in it.
2. `Destruction` draws that building itself, with up to 32 holes.
3. Floors and inner walls are added near holes.
4. Boxes that stand inside each other (Taipei 101) share health and fall together.
5. After falling, the building's height becomes the height of the rubble.

## Settings
In `Destruction.cs`: `Strength` (building health), `Power` (weapon damage), `MaxBuildings` (1500 damaged buildings at most).

## What can be improved
- Walking through holes. Bullets go through, people do not.
- Rubble that blocks neighbouring roads or crushes trees.
- Saving damage.
