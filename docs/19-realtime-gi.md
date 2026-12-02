# Realtime bounced light (global illumination)

## What it does
Light bounces off things onto other things, worked out again every frame. Sunny ground lights up the wall beside it. Corners and narrow streets get less light from the sky. Nothing is baked, so it works with changing weather and moving vehicles.

Players can switch it off: **Settings > Realtime bounced light**.

## Scripts and shaders

| File | Job |
|---|---|
| `Terrain/Scripts/RealtimeGI.cs` | Runs the work each frame |
| `Terrain/Shaders/RealtimeGI.compute` | The work itself, on the graphics card |
| `Terrain/Shaders/Atmosphere.hlsl` | `AmbientAt(n, pixel)`: reads the result |

## How it works
1. **Trace.** For every second pixel, send 3 rays into the picture's depth. If a ray hits something, take that thing's colour from the last frame. If it hits nothing, it sees the sky.
2. **Mix** with earlier frames, so there is less noise. Old light is thrown away when something moved in front of it.
3. **Smooth** three times, but not across edges.
4. **Grow** to full size. Shaders read it as `_GITex`: colour = bounced light, alpha = how much sky is seen.
5. **Keep** a small copy of the finished picture for the next frame.

## Why not Unity's own GI?
The land, trees and houses are drawn straight from buffers. They are not MeshRenderers, and Unity's Surface Cache GI and baked GI only see MeshRenderers.

## Use it elsewhere
1. Copy the two `RealtimeGI` files. Put the component on an object, and set the camera and compute shader.
2. In your shader, add `#pragma multi_compile_fragment _ _REALTIME_GI`, then use `AmbientAt` in place of your ambient light.
3. Remove `FloatingOrigin.Shifted` if you do not use it.
4. Set the global vectors `_AmbientTop` and `_AmbientBottom` (sky light from above and below).
5. URP Lit materials work by themselves. This uses an internal URP property through reflection (`irradianceTexture`), so check it after a URP update.
6. Every opaque shader needs a depth pass, because the rays read depth.

Put URP's ambient occlusion feature in `darkCorners`. It is switched off while GI is on, or corners get dark twice.

## Cost
Measured above Taipei at 1564 × 1063 on an RTX 3070: 10.8 ms per frame with it on, 11.3 ms with it off. It replaces ambient occlusion, so it costs about nothing extra. It was not measured at VR size.

## What can be improved
- **It only knows what is on screen.** Something outside the picture sends no light, and a soft change can be seen at the screen edges.
- Water does not use it.
- A voxel or distance-field version would see things outside the picture.
- Two eyes for VR.
