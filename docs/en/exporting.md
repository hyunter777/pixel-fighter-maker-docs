# Exporting

A hero can leave Unity as a frame sheet: a PNG with one row per motion, and a JSON file that describes it.

## From the editor

Press **Export**. The sheet is written to `Exports/Heroes/` in the project folder and that folder opens. It is outside `Assets/`, so the
Project window does not show it. A hero with unsaved changes is saved first.

## From the command line

The command line exports the heroes you saved. Close the project in Unity, then run:

```
Unity.exe -batchmode -quit -projectPath <your project>
  -executeMethod FlyCat.PixelActionHero.Editor.HeroBatchExport.Run
  -heroOut <folder> -heroHeroes all -heroFormat sheet,frames,gif -heroScale 2 -heroPadding 4
```

| Option | Meaning |
|---|---|
| `-heroOut <folder>` | Output folder. |
| `-heroHeroes all` | Every saved hero, or a comma-separated list of their codes (`HER_...`). |
| `-heroFolder <folder>` | Save folder to read, if not `Assets/PixelActionHero/Units/`. |
| `-heroFormat sheet,frames,gif` | Sheets, one PNG per frame, and animated GIFs. |
| `-heroScale 1..4` | Whole-number scale. `1` keeps the art pixels unchanged. |
| `-heroPadding 0..64` | Empty pixels around the art. |

## The sheet format

```json
{
  "frameWidth": 128,
  "frameHeight": 87,
  "originX": 64,
  "groundPx": 2,
  "clips": [
    { "name": "idle", "row": 0, "frames": 28, "loop": true, "fps": 11, "events": [] },
    { "name": "jump", "row": 2, "frames": 11, "loop": false, "fps": 12,
      "events": [ { "name": "end", "frame": 10 } ] }
  ]
}
```

- `row` counts from the top of the PNG, and frames run left to right.
- The feet are `originX` pixels from the left of a frame and `groundPx` pixels above its bottom.
- Each clip has its own `fps`.

The example shows the main fields only.

## Importing a sheet into another Unity project

The other project needs Pixel Action Hero Maker too. Copy the PNG and its JSON into its `Assets/`, select one of them and choose
**Assets ▸ Pixel Action Hero Maker ▸ Import Frame Sheet**. For a sheet outside the project, use **Import Frame Sheet From File…**.

The sprites, clips, controller and a prefab are written next to the sheet, into `<name>_Animations/`. Importing the same sheet again updates them in
place.
