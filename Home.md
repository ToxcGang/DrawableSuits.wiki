# DrawableSuits Wiki

DrawableSuits is a **Lethal Company BepInEx mod** that lets players draw on the suit they are currently wearing from inside the game.

Current documented version: **0.5.77**

## Main features

- Third-person suit editor with a frozen avatar pose for stable painting.
- Always-visible UV texture panel for direct texture editing.
- Paint, Erase, Fill, Decal, Sticker, Text, Eyedropper, and Mirror tools.
- Brush shapes, recent colors, undo history, saved designs, and portable `DSUIT2:` design codes.
- Decal and sticker temporary edits for crop, stretch, flip, and filters.
- Multiplayer Apply/Save sync for other players who also have DrawableSuits installed.
- Applied designs can be reused on matching dead bodies and ragdolls.

## Good first pages

- [Getting Started](Getting-Started)
- [Controls](Controls)
- [Tools](Tools)
- [Decals and Stickers](Decals-and-Stickers)
- [Designs and Codes](Designs-and-Codes)
- [Multiplayer Sync](Multiplayer-Sync)
- [Compatibility](Compatibility)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)

## Important notes

DrawableSuits is designed around the player's currently worn suit. Older workflows such as manual suit selection, part picking, and external decal file picker behavior are no longer part of the current public instructions.

DrawableSuits is **not compatible with ModelReplacementAPI**. Replacement models may use separate meshes, renderers, or materials that DrawableSuits cannot safely map to the original suit texture.
