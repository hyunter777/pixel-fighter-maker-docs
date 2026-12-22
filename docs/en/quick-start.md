# Quick start

## 1. Install

1. In **Window ▸ Package Manager**, make sure the project has **uGUI** and **2D Sprite**.
2. Import the Pixel Action Hero Maker package. Everything goes into `Assets/PixelActionHero/`.

**Tools ▸ Pixel Action Hero Maker** then holds three items:

| Menu item | What it does |
|---|---|
| **Open Editor** | Opens the editor scene. Press **Play** to use it. |
| **Open Game Sample** | Opens a scene that shows heroes and plays their motions. Press **Play** to try it. |
| **Online Documentation** | Opens this manual. |

## 2. Make a hero

Choose **Tools ▸ Pixel Action Hero Maker ▸ Open Editor** and press **Play**. The editor runs in the Game view.

1. Pick a slot on the left, for example **Outfit** or **Weapon**.
2. Click a part on the right to put it on. The hero in the centre changes at once.
3. Click a color above the parts to recolor the selected slot.
4. Click **Run**, **Slash A** or any other motion under the hero.

To start from a finished look, press **Heroes** in the top bar and click one of the 24 ready heroes. **Randomize** mixes a new
one.

## 3. Save it

Type a name in the top bar and press **Save**. The hero becomes a prefab in `Assets/PixelActionHero/Units/`.

## 4. Use it

Stop play mode and drag the prefab from `Units/` into your scene. To play its motions from code, see
[Using heroes in a game](game.md).

**Open Game Sample** shows your saved heroes side by side, with a button for every motion and combo. For a hero you can
control, open `Samples/HeroPlayerSample.unity`; see [the playable sample](game.md#the-playable-sample).
