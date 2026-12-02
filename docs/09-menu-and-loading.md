# Main menu, loading and settings

## What it does
Shows the main menu, then builds the world step by step behind a loading screen with a moving bar.

## Scripts
- `Vehicles/GameFlow.cs`: menu and loading screen
- `Terrain/Scripts/WorldLoader.cs`: runs slow work in steps
- `Vehicles/GameSettings.cs`: volume, mouse speed, VSync; kept between sessions

## Use it elsewhere

**WorldLoader** works in any project. Write slow work as a coroutine:

```csharp
IEnumerator BuildWorld()
{
    WorldLoader.Say(0.1f, "Making hills");
    yield return WorldLoader.Wait(myJob.Schedule());      // a Unity job
    WorldLoader.Say(0.6f, "Planting trees");
    yield return WorldLoader.Thread(() => SlowWork());    // a normal thread
}

var loader = new WorldLoader(BuildWorld());
// each frame: if (!loader.Step()) it is finished
// always call loader.Dispose() if you stop early
```

Without a loading screen: `WorldLoader.RunNow(BuildWorld());`

**GameSettings** works alone. Change the fields to what you need.

**GameFlow:** put the objects that should wait into `world` (switched off in the scene). Replace the parts that use `VehicleSelect`, `VehicleHud`, `TreeRenderer`, `Soldier` and `Guns`.

```csharp
GameFlow.Covering          // true while a menu or loading screen is shown
GameFlow.Instance.Play()   // start loading
GameFlow.Instance.Travel(3)   // go to vehicle 3 behind a loading screen
```

## Two maps
The main menu has **Map** (Taiwan or the made-up world) and **Start in** (a city). `GameFlow.Map` and `GameFlow.City` hold the choice. Changing the map after loading loads the scene again.

## What can be improved
- The menu uses IMGUI, Unity's old interface. **It will not work in VR.** Use a world-space canvas or UI Toolkit there.
- Gamepad support, key changing, graphics settings, other languages.
- Saved games.
