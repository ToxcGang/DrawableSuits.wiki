# Troubleshooting

## Decals do not appear

Make sure your files are in:

```text
BepInEx/config/DrawableSuits/Decals
```

Then press `Refresh` in the Decals menu.

Supported file types are:

- `.png`
- `.jpg`
- `.jpeg`

DrawableSuits does not open an external file picker or Explorer window for decals.

## Multiplayer designs do not appear

Check that:

- All players who should see edited suits have DrawableSuits installed.
- Everyone is using compatible versions.
- Network sync is enabled.
- The design was actually sent with `Apply` or `Save`.

Brush strokes are not synced live.

## A modded suit displays incorrectly

Use the UV panel where possible.

DrawableSuits works best with vanilla-style suit material and texture layouts. ModelReplacementAPI is unsupported.

## A design looks stretched or misplaced

The target suit may use a different UV layout.

Try applying the design to the same suit type it was created on, or fix the design manually in the UV panel.

## The editor fails to open normally

Try the emergency open key:

```text
F10
```

This is meant to open the editor even when suit/player detection is incomplete.

## Where to find logs

DrawableSuits diagnostics log:

```text
BepInEx/config/DrawableSuits/Logs/diagnostics.log
```

Main BepInEx / Gale profile log:

```text
BepInEx/LogOutput.log
```

When reporting a bug, include both logs when possible.
