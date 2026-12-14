# Floating origin

## What it does
Unity stores positions as 32-bit numbers. Far from zero they become rough, and things start to shake. This script keeps the player near zero. When the player is more than 4096 m away, everything in the scene moves back together.

## Scripts
- `Terrain/Scripts/FloatingOrigin.cs`. It needs no other script from this project.

It moves:
- all root objects in all loaded scenes (not `RectTransform` UI)
- rigidbodies, with smoothing paused during the move
- trails, world-space lines and world-space particles
- what edge smoothing (TAA) remembers about the camera. Without this, the whole picture shimmers for one frame each time the world moves.

## Use it elsewhere
1. Copy the file.
2. Add it to an empty root object. Set **Focus** to the player.
3. Convert positions:

```csharp
double3 map = FloatingOrigin.Instance.ToMap(transform.position);
Vector3 here = FloatingOrigin.Instance.ToLocal(map);
```

4. If a script stores its own Unity positions, move them too:

```csharp
void OnEnable()  => FloatingOrigin.Shifted += Moved;
void OnDisable() => FloatingOrigin.Shifted -= Moved;
void Moved(Vector3 d) => savedPoint += d;
```

5. For objects in `DontDestroyOnLoad`, call `Track(transform)`.

Do not mark objects as static for batching. Static batches cannot move.

## Limits
- It only moves sideways (X and Z), not up.
- The step must stay 4096 in this project, because waves and noise repeat at that size. If you use it without the terrain, you may change it.
- Unity keeps the camera memory of edge smoothing hidden, so `MoveCameraMemory` finds it by name. If a Unity update renames it, this part quietly stops working. You would then see a one-frame shimmer at each move again.

## What can be improved
- Finding every rigidbody, trail and particle system is slow in a crowded scene. A list that objects join themselves would be faster.
- VFX Graph, cloth and NavMesh are not moved.
- Multiplayer: every player would need their own origin, so send map positions over the network.
