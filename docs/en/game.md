# Using heroes in a game

A saved hero is an ordinary prefab in `Assets/PixelActionHero/Units/`. It carries its own sprites, animation clips and controller. Drag it
into a scene, or create it from code:

```csharp
using FlyCat.PixelActionHero;
using UnityEngine;

public class Spawner : MonoBehaviour
{
    public GameObject heroPrefab;   // a hero saved in the editor (Assets/PixelActionHero/Units/)

    void Start()
    {
        var root = Instantiate(heroPrefab, transform);
        var unit = root.GetComponent<HeroUnit>();
        unit.Play("slash_a_strike");                       // any motion name from the table above
        var events = root.GetComponent<HeroEvents>();
        events.returnToIdle = true;                        // back to idle after one-shot motions
        events.Fired += (evt, state) =>
        {
            if (evt == HeroEvents.Hit) Debug.Log("Deal damage now: " + state);
        };
        var actions = root.GetComponent<HeroActionPlayer>();
        actions.Play("combo_3hit");                        // a combo by its name in code (3-Hit Combo)
        Debug.Log(unit.recipe);                            // "Outfit=base Headgear=headgear_helm Hair=hair_shaved ..."
    }
}
```

## Playing motions

`HeroUnit.Play(name)` plays any motion from [the list](motions.md). `HeroActionPlayer.Play(name)` plays a combo by its name in code and returns
`false` when there is none with that name.

## Events

`HeroEvents` sits on the hero's root:

- **`onHit`** (UnityEvent): the frame an attack lands, or a projectile leaves the hand. Deal damage here.
- **`onEnd`** (UnityEvent): the last frame of a one-shot motion.
- **`Fired(eventName, stateName)`** (C# event): every event, with the motion it came from.
- **`returnToIdle`**: when on, one-shot motions go back to idle by themselves.

## Projectiles

Cast and Throw fire on their own, in the hero's facing direction. See [Projectiles](projectiles.md) for damage and for choosing another one.

## Moving the hero

Motions play in place; your game moves the hero. For an example, use the playable sample below.

## The playable sample

Open `Assets/PixelActionHero/Samples/HeroPlayerSample.unity` and press **Play**.

| Keys | Action |
|---|---|
| A / D or arrows | Move |
| Space or Z | Jump (hold to jump higher) |
| J or X | Attack; press again during a strike to continue the combo |
| Left Shift or C | Dash |
| K or right mouse button | Block |
| L or E | Roll |
| 1–9 | Choose what the attack key plays: a combo, Cast or Throw |

`HeroPlayerController` in the same folder is the controller it uses. Add it to a saved hero to start from working movement. It
reads the keys through Unity's `Input` class, so **Active Input Handling** in the Player settings must include the Input Manager.
