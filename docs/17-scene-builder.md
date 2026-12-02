# Scene builder

## What it does
Builds the whole game scene from code: camera, sun, terrain, weather, vehicles, guns, menu. Menu: **Tools > Terrain > Rebuild Combat Sim Scene**.

**Careful:** it replaces `Assets/Scenes/CombatSim.unity`. Changes made by hand in that scene are lost, so put them into the builder.

## Scripts
- `Terrain/Editor/CombatSceneSetup.cs`: the game
- `Terrain/Editor/TerrainSceneSetup.cs`: a small scene with terrain and a free camera. It is older and has no weather, so use the first one

## Use it elsewhere
It is the best list of how everything connects. Copy the lines for the system you want. It also changes pipeline settings (`SetUpShadows`) and picture settings (`MakeVolume`):

| Setting | Value |
|---|---|
| Shadow map | 4096, four layers, 1200 m |
| Soft shadows | medium |
| Depth priming | forced |
| Ambient occlusion | from depth, half size. Off while bounced light is on |
| Bloom | quarter size |
| Far clip plane | 90 km |

## What can be improved
- Save vehicles as prefabs, so they can be edited without code.
- Keep hand-made changes when rebuilding.
