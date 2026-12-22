# Scripting API

The runtime classes are in the `FlyCat.PixelActionHero` namespace (assembly `PixelActionHero.Runtime`).

## HeroUnit

On every saved hero.

| Member | Description |
|---|---|
| `Play(string motion, float normalizedTime = 0)` | Plays a motion by name. |
| `displayName` | The name the hero was saved under. |
| `recipe` | Its parts and colors as a recipe text. |
| `code` | The code of the saved hero, the same as its prefab's name. |

## HeroEvents

On every saved hero. See [Events](game.md#events).

| Member | Description |
|---|---|
| `onHit`, `onEnd` | UnityEvents for the hit moment and the end of a one-shot motion. |
| `Fired` | `event Action<string, string>`: event name and motion name. |
| `returnToIdle` | Go back to idle after one-shot motions. |
| `Hit`, `End` | The event names `"hit"` and `"end"`. |

## HeroActionPlayer

Plays combos on a hero.

| Member | Description |
|---|---|
| `Play(string actionName)` | Plays a combo. Returns `false` if there is none with that name. |
| `Play(HeroAction action)` | Plays a combo made in code. |
| `PlayStepwise(string actionName)` | Plays one attack and waits. |
| `Continue()` | Goes on to the next attack of a stepwise combo. Returns `false` when it is too early in the attack or already too late. |
| `Stop()` | Stops the combo. |
| `IsPlaying`, `Current`, `StepIndex` | Whether a combo plays, which one, and its step. |
| `StepStarted`, `Finished` | Events for each step and for the end. |
| `library` | The `HeroActionLibrary` it plays from. |

## HeroAction and HeroActionLibrary

| Member | Description |
|---|---|
| `HeroAction.name`, `steps` | The name, and a list of `Step` (`motion` and `repeat`). |
| `HeroActionLibrary.actions` | All combos of the library. |
| `HeroActionLibrary.Find(name)`, `Put(action)`, `Remove(name)` | Look up, add or replace, and remove a combo. |

## HeroProjectileLauncher

On every saved hero. Fires for Cast and Throw.

| Member | Description |
|---|---|
| `choice` | A projectile id, `HeroProjectileLauncher.Auto` or `HeroProjectileLauncher.Off`. |
| `Launched` | `event Action<HeroProjectile>` for each shot. |
| `set` | The `HeroProjectileSet` it chooses from. |

## HeroProjectile

On every projectile prefab.

| Member | Description |
|---|---|
| `Launch(Vector3 feet, int facing, Transform owner = null, float size = 1)` | Sends off a copy and returns it. `facing` is 1 (right) or -1 (left). |
| `Hit` | `event Action<HeroProjectile, Collider2D>`. The collider is `null` when it only reached the end of its range. |
| `id`, `speed`, `range`, `radius` | Name in code, units per second, distance and thickness. |
| `hitMask`, `hitTriggers` | What it can hit. |
| `TimeScale` | Its own speed: 0 pauses it. |
| `Facing`, `Flying`, `Owner` | Its state. |

## HeroRecipe

| Member | Description |
|---|---|
| `static Parse(string text)` | Reads a [recipe](parts.md#recipes). |
| `OptionFor(string slot)`, `PaletteFor(string slot)` | The part and the color of a slot, or `null`. |
| `Set(string slot, string option, string palette = null)` | Changes a slot. |
| `SkinTone` | The skin tone id. |
| `ToString()` | Writes the recipe text. |

Heroes are put together in the Unity Editor. In a game build, use the saved prefabs.
