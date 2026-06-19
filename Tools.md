# Tools

DrawableSuits includes several editor tools. Some tools work from both the third-person surface and the UV texture panel.

## Paint

Draws with the current brush color, opacity, and brush shape.

Useful for freehand suit art, outlines, corrections, and detail work.

## Erase

Restores pixels toward the base suit texture.

Use this when you want to remove edits without resetting the whole design.

## Fill

Flood-fills a contiguous matching color region.

Fill uses the current brush color and opacity. It is useful for changing large suit areas quickly.

## Decal

Stamps user-supplied `.png`, `.jpg`, or `.jpeg` images from the Decals folder.

Decals support temporary edit options such as crop, stretch, flip, and filters before placement.

## Sticker

Stamps built-in shapes such as:

- Circle
- Square
- Triangle
- Diamond
- Star
- Heart
- Arrow
- Lightning bolt
- Plus / cross
- Ring
- Crescent
- Shield

Stickers support similar temporary edit behavior to decals.

## Text

Stamps one line of Arial text using the current brush color and opacity.

Text can be useful for names, numbers, labels, jokes, clan tags, or suit themes.

## Eyedropper

Samples a color from the suit or UV panel, then updates the active brush color.

## Mirror

Mirrors supported edits to the opposite suit surface when a matching target can be found.

Mirror is useful for symmetrical suit designs, but it depends on whether DrawableSuits can resolve the opposite surface safely.

## Undo and redo

The editor keeps undo history for recent actions. You can also clear undo/redo history without changing the current texture by using `Clear History`.
