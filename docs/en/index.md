# Pixel Fighter Maker

**2D Action Character & Combo Creator**

Pixel Fighter Maker builds **animated pixel-art fighters for Unity 6** from swappable parts and colors. Pick an
outfit, a weapon and armor, recolor each part, and save a hero that already runs, slashes, casts and throws.

![The Pixel Fighter Maker editor window](assets/images/editor.png)

## What is in the package

- **Parts in 13 slots:** outfit, headgear, hair, face, shoulders, chest, gloves, belt, boots, cape, back, weapon and shield.
  See [Parts and recipes](parts.md) for every name and id.
- **Colors:** seven built-in palettes and your own colors for each part, plus five skin tones.
- **24 ready heroes** to start from, from Squire and Samurai to Frost Mage.
- **22 motions** on every hero, with events at the moment a hit lands. See [Motions and combos](motions.md).
- **Combos:** three ready ones, and a panel to build your own.
- **4 projectiles** with hit effects for the Cast and Throw motions. See [Projectiles](projectiles.md).
- **Two sample scenes** and a small [scripting API](api.md).

## Start here

1. Follow the [quick start](quick-start.md) to make and save your first hero.
2. See what every button does in [The editor window](editor.md).
3. Put the hero in your game with [Using heroes in a game](game.md).
4. Need the frames elsewhere? See [Exporting](exporting.md).

## Requirements

- Unity **6000.0** or newer.
- The Built-in render pipeline or URP (including the 2D renderer). No URP package is required. HDRP is not supported.
- The **uGUI** (`com.unity.ugui`) and **2D Sprite** (`com.unity.2d.sprite`) packages. The package does not compile without them.
- Only to run the included tests: **Test Framework** (`com.unity.test-framework`).
