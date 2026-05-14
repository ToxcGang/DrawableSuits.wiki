# Decals

Decals let you stamp existing images onto your suit texture without drawing them by hand.

---

## Supported Formats

- `.png`
- `.jpg` / `.jpeg`

---

## Adding Decals

1. Locate the decal folder created by DrawableSuits after first launch:
   ```
   BepInEx/config/DrawableSuits/Decals/
   ```
2. Copy any `.png`, `.jpg`, or `.jpeg` image files into that folder.
3. In the editor, press the **Refresh** button to reload the decal list — no game restart required.
4. Select a decal from the list, then click on the suit preview to stamp it.

---

## Importing via File Dialog (Optional)

If the **OS file dialog import** option is enabled in the BepInEx config, a button will appear in the decal panel that opens a standard Windows file picker. This lets you import images from anywhere on your disk without manually copying them to the Decals folder first.

The imported file is copied into the Decals folder automatically.

> This feature is Windows-only and can be toggled in the [Configuration](Configuration) settings.

---

## Decal Sizing

Very large images are automatically downscaled to fit within the **maximum texture size** set in the BepInEx config. If a decal looks lower quality than expected, check that the configured max texture size is large enough for the image you're using.

---

## Tips

- Use images with transparent backgrounds (`.png` with alpha) for clean decal placement — the transparency is preserved on the suit.
- Decals respect the current **opacity** slider in the editor.
- You can place multiple decals on the same suit and layer them with paint strokes.
- If a decal looks stretched or misplaced on a modded suit, this is likely a UV layout mismatch — see [Modded Suits](Modded-Suits).
