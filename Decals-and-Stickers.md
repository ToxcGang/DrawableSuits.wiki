# Decals and Stickers

## Decals folder

User decals are loaded from:

```text
BepInEx/config/DrawableSuits/Decals
```

Supported image formats:

- `.png`
- `.jpg`
- `.jpeg`

## Adding decals

1. Open the Decals menu in the editor.
2. Use `Copy Folder Path`.
3. Place your image files into the Decals folder manually.
4. Press `Refresh`.

DrawableSuits does **not** launch an OS file picker, shell, Explorer window, or external helper process for decals.

## Decal editing

Decal placement supports temporary edit options such as:

- Crop
- Width / height stretch
- Flip X
- Flip Y
- Filters

These edits affect the placed stamp and preview. They do not modify the original decal image file.

## Sticker tool

The Sticker tool uses built-in shape stamps instead of user image files.

Sticker examples include stars, hearts, arrows, rings, shields, and other basic shapes.

## Placement rotation

Decal and Sticker placement can be rotated with:

- `,` and `.` on keyboard
- D-pad left/right on controller

## Tips

- Use PNG for transparent decals.
- Keep very large decals reasonable in size because the editable texture has a configured maximum size.
- Use the UV panel for precise placement.
- Use Mirror only when the mirrored target preview makes sense.
