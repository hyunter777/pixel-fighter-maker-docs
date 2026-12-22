# Motions and combos

Every hero has the same 23 motions, each at its own frame rate (frames are 128×87 px, the ground 2 px above the bottom under originX 64):

| Motion | Frames | Frames per second | Plays | Event |
|---|---|---|---|---|
| `idle` | 28 | 11 | loop | |
| `run` | 8 | 12 | loop | |
| `jump` | 11 | 12 | once | `end` |
| `land` | 6 | 8 | once | `end` |
| `dash` | 8 | 12 | once | `end` |
| `hurt` | 6 | 18 | once | `end` |
| `slash_a_strike` / `slash_a_recover` | 6 / 6 | 14 / 6 | once | `hit` at frame 3 / `end` |
| `slash_b_strike` / `slash_b_recover` | 7 / 6 | 13 / 6 | once | `hit` at frame 3 / `end` |
| `slash_c_strike` / `slash_c_recover` | 8 / 6 | 7 / 7 | once | `hit` at frame 5 / `end` |
| `heavy_strike` / `heavy_recover` | 7 / 4 | 7 / 9 | once | `hit` at frame 5 / `end` |
| `block` | 8 | 7 | once | `end` |
| `roll` | 13 | 9 | once | `end` |
| `dash_slash` | 8 | 12 | once | `hit` at frame 2, `end` |
| `cast` | 13 | 9 | once | `hit` at frame 5 (the projectile leaves the hand), `end` |
| `throw` | 16 | 12 | once | `hit` at frame 4 (the projectile leaves the hand), `end` |
| `slash_a_enter`, `slash_b_enter`, `slash_c_enter`, `heavy_enter` | 4 each | 12 | once | `end` |

To play a motion faster or slower, set the `Animator` speed or the speed of its state.

## Attacks in two halves

The slashes and the heavy attack are a **strike** and a **recover** motion. A combo plays the strikes one after another and
the recover of the last one, so the hero only returns to its stance at the end. `Dash Slash` is one motion.

The `_enter` motions are short links between attacks. Combos use them where two attacks would not join smoothly, so you do not need
to play them yourself.

## Ready combos

| Combo | Name in code | Steps |
|---|---|---|
| 3-Hit Combo | `combo_3hit` | Slash A, Slash B, Slash C |
| Heavy Finisher | `heavy_finisher` | Slash A, Slash B, Heavy |
| Roll Slash | `roll_slash` | Roll, Slash C |

Build your own in [the editor](editor.md#building-combos). They are stored in `Units/HeroActions.asset`.

## Facing and size

- Heroes face **right**. To face left, set the root's `localScale.x` to `-1`.
- The pivot is at the feet, bottom centre, so place the root on the ground line.
- The art is 32 pixels per unit, with Point filtering and no compression.
