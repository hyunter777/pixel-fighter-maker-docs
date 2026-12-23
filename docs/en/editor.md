# The editor window

Choose **Tools ▸ Pixel Action Hero Maker ▸ Open Editor**. It is a normal Unity window: it works without Play mode, can be docked and
resized, and leaves the scene you have open alone.

![The editor window](assets/images/editor.png)

- **Left:** the slots, with the part each one wears.
- **Centre:** the hero, with motions, projectiles and combos below.
- **Right:** the parts of the selected slot.
- **Top:** the hero's name and the buttons for the whole hero.

## Choosing parts

- Click a slot, then click a part. **None** takes the part off. Outfit and Hair always wear something.
- **Search** filters the parts by name. The star on a card marks a favourite, and the star button next to the search box shows
  only favourites.
- The **lock** on a slot keeps it when you press **Randomize**.
- **Undo** steps back one change. After loading another hero it brings back the one you had, with its name.

### Covered parts

A Helm or a Samurai Helmet covers the hair and the face. A Hood or a Straw Kasa covers the hair. The covered slot is dimmed and says
what covers it. Your choice is kept, and shows again when you take the headgear off.

![A slot covered by the hood](assets/images/covered.png)

## Colors

![The color row, skin tones and custom color sliders](assets/images/colors.png)

- The round swatches recolor the **selected slot**. The first one (`/`) brings back the original colors.
- **+** opens the hue (**H**), saturation (**S**) and brightness (**B**) sliders. The hero follows while you move them.
- **Save Color** keeps the color under the row, for any slot. With a saved color selected, the same button reads **Remove**.
- **Skin** sets the skin tone of the whole hero.

The pictures on the slots and the cards show the colors and the skin tone the hero wears.

## The preview

![The preview with a light background](assets/images/preview.png)

- **Motions** plays one move. **Combos** plays several in a row and shows which step it is on.
- **Projectile** picks what **Cast** and **Throw** fire: **Auto**, one of the four projectiles, or **Off**. It is saved with the hero.
- A motion or combo repeats until you press **Pause**. The timeline steps through a motion frame by frame.
- **−**, **+** and the mouse wheel zoom, always in whole pixels. **Background** changes the backdrop and **Flip** mirrors the hero.

Changing a part keeps the motion, the zoom and the pause, so you can compare parts in the middle of a motion. Zoom, background and
flip belong to the preview only and are not saved.

## Saving and loading

- **Save** writes the hero to `Assets/PixelActionHero/Units/`. Saving the same hero again updates its prefab, also under a new name.
- Closing the window with unsaved changes asks whether to save them.
- **Save Copy** saves the hero on stage as another hero and leaves the first one as it was. It is available once the hero has been saved.
- **Heroes** lists the 24 ready heroes and everything you saved. Click one to load it. **Delete** asks once more before it
  removes a saved hero.
- **Export** writes the hero's frame sheet and opens the folder. See [Exporting](exporting.md).

![The Heroes panel](assets/images/heroes.png)

## Building combos

Press **+ New Combo** under the preview, or **Combos** in the top bar to change one.

![The combo steps](assets/images/combo.png)

1. Click motions under **Add a motion**. Each click adds a step; the same motion again raises its **×** count.
2. **↑** and **↓** change the order, **−** and **+** the repeat count, and **✕** removes a step.
3. To insert a motion in the middle, click a step first. New motions go right after it. Click the step again to go back to adding
   at the end.
4. **Play** shows the combo on the hero, and **Save Combo** adds it to the **Combos** row.

Combos belong to the project, so every hero can play them.
