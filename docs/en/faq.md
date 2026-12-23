# FAQ and troubleshooting

## The text in the editor is too large or too small

The window follows Unity's own **UI Scaling**. Change it in **Edit ▸ Preferences ▸ UI Scaling** and restart Unity.

## The editor says the part library did not load

Reimport the Pixel Action Hero Maker package, then open the window again.

## Compile errors after import

Install **uGUI** and **2D Sprite** from the Package Manager. For the included tests, also install **Test Framework**.

## I changed the hair but nothing happens

The headgear covers it. The Hair slot is dimmed and says which part covers it. Take the headgear off, or choose one that leaves
the hair visible, such as the Headband.

## Where is my exported sheet?

In `Exports/Heroes/` in the project folder, next to `Assets/`. The full path is also in the Console.

## How do I keep the old hero and save a changed one?

Press **Save Copy** instead of **Save**.

## The hero looks blurry or uneven in my game

Keep the sprites on **Point** filtering and **no compression**, and use a camera size that maps 32 pixels per unit to whole screen
pixels, or a pixel-perfect camera.

## Can players change parts during the game?

Not with the package alone. Parts are put together in the Unity Editor and saved as prefabs. Save the looks you need and
switch between the prefabs.

## Can a hero fight without a weapon?

Yes. Choose **None** in the Weapon slot. Every motion still plays, and Throw sends a dagger.

## Does it work with URP?

Yes, including the 2D renderer. HDRP is not supported.
