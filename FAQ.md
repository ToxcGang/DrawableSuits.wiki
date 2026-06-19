# FAQ

## Does everyone need the mod to see edited suits?

Yes. Players who should see edited suits need DrawableSuits installed, network sync enabled, and a compatible version.

Players without DrawableSuits can still join, but they will see original suit textures.

## Are brush strokes synced live?

No. Designs sync when you press `Apply` or `Save`.

## Where do I put decals?

Put decals here:

```text
BepInEx/config/DrawableSuits/Decals
```

Then press `Refresh` in the Decals menu.

## Does DrawableSuits open a file picker for decals?

No. The current decal workflow uses `Copy Folder Path`, manual file placement, and `Refresh`.

## What image formats can decals use?

- `.png`
- `.jpg`
- `.jpeg`

## Can I share a design without sending files?

Yes. Use `Export Code` to copy a portable `DSUIT2:` design code.

## Does importing a code broadcast it?

No. `Import Code` loads the design locally. Use `Apply` or `Save` afterward to make it active.

## Does it work with ModelReplacementAPI?

No. ModelReplacementAPI is unsupported.

## Why does a design look wrong on another suit?

The other suit may have a different UV layout. Use the UV panel to fix it or create a design specifically for that suit.
