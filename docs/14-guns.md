# Guns and turrets

## What it does
Every bullet is a real moving point that falls with gravity and adds the shooter's speed. It handles hits, explosions, tracers, smoke, dust and sound. Sound arrives late from far away (340 m/s).

## Scripts and shaders

| File | Job |
|---|---|
| `GunModel.cs` | Detailed hand guns with moving parts, arms and reload animation |
| `Sights.cs` | Scope, red dot and gunner sight pictures on screen |
| `Guns.cs` | `Weapon` (numbers), `Trigger` (rounds and reload), `Guns` (bullets and effects) |
| `GunTurret.cs` | Turns and lifts a barrel towards a point, at limited speed |
| `VehicleGun.cs` | Connects mouse, camera and turret on a vehicle |
| `Terrain/Shaders/Effects.shader` | Flashes, smoke, tracers, water spray |

The scripts are in `Vehicles`.

## Hitting water
- **Bombs and shells** throw up a white column of water (about 70 m for a Mk 82, less for a shell). Thin jets of water fall back as drops. Mist rolls out along the water, and a ring of foam stays for about a minute. Small shells make little mist.
- **Bullets** make a small spurt and a little ring of foam.
- **Aircraft** that crash into land or water explode.
- Spray and mist fade out softly at the water line. Each puff has a `floor` height for this, so the water surface does not cut it in a hard line.
- Falling drops are drawn as long as the distance they move in a moment. So at the top of their flight they are round drops, not lines.

## Reloading and sights
- Each hand gun has its own reload: magazine swap, belt change, bolt, or a new rocket. Parts move with `Trigger.Progress` (0 to 1), so the animation always takes as long as the reload.
- `Trigger.Reload()` starts one, `Cancel()` stops it. Changing weapon stops it too.
- Vehicle guns reload with **G**. The barrel lifts while loading, and the aim does not change.
- Right mouse looks through the sight.

## Use it elsewhere

**GunTurret** needs only the `Weapon` class. Make a mount object and a barrel object under it:

```csharp
turret.Aim(targetPoint, Weapon.AutoCannon, carrierVelocity, Time.deltaTime);
if (turret.OnTarget) Shoot(turret.Muzzle, turret.Forward);
```

It already allows for the bullet's fall and your own speed. `CanReach` is false if the target is outside its arc. The turret must have a parent.

**Fire a weapon:**

```csharp
var trigger = new Trigger(Weapon.Rifle);
// call every frame while the button is held
trigger.Pull(from, direction, carrierVelocity, team, owner, muzzle);
```

Needs one `Guns` object in the scene, with a camera and a material using `Custom/Effects`.

**A new weapon** is one line:

```csharp
public static Weapon Shotgun => new Weapon { name = "Shotgun", roundsPerMinute = 70, speed = 400, damage = 60, spread = 2f, reload = 3f, magazine = 8 };
```

**To use `Guns` without this world,** replace:
- people: `Battle.Soldiers` / `Infantry` → your characters
- the player: `VehicleSelect.Instance.Current` → your player
- ground and walls: `CDLODTerrain`, `Solids` → raycasts. The places are the bullet step, `LookPoint` and `Clear`
- `FloatingOrigin.Shifted`: remove if you do not use it

## What can be improved
- Air drag: bullets keep their speed now.
- Armour with thickness and angle, and bullets that bounce off.
- `VehicleGun` always fires for team 1 and reads the mouse. Split the input off, so computer vehicles can use it.
- Weapons as assets (ScriptableObjects), so they can be edited without code.
- Recorded sounds. All sounds are made from noise now.
- Bullet holes and guided missiles.
