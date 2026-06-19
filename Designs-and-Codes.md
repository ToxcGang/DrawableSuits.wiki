# Designs and Codes

## Saved designs

`Save` writes the current design to disk.

Saved design data is stored under:

```text
BepInEx/config/DrawableSuits/Saves
BepInEx/config/DrawableSuits/Textures
```

The design metadata and texture file work together to restore a saved design later.

## Loading designs

`Designs` opens saved designs for the current suit.

Designs are safest when loaded onto a suit with the same or matching texture layout.

## Apply

`Apply` updates the visible runtime suit.

In multiplayer, `Apply` also broadcasts the design to other players who have DrawableSuits installed, network sync enabled, and a compatible version.

## Export Code

`Export Code` copies a portable `DSUIT2:` share code.

Use this when you want to share a design through text instead of manually sending save files.

## Import Code

`Import Code` loads a `DSUIT2:` code locally.

Importing does not broadcast to multiplayer by itself. Press `Apply` or `Save` after importing if you want the design to become active.

## Clear History

`Clear History` clears undo/redo history without changing the current texture.
