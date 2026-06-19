# Release History

This page summarizes major recent changes. See the repository changelog for the full version-by-version history.

## 0.5.77

- Removed the JetpackWarning compatibility guard.
- Removed related log scanning, Harmony unpatching, config entry, and session-safety diagnostics.

## 0.5.76

- Removed the external decal picker path.
- The Decals menu now copies the Decals folder path and relies on manual PNG/JPG placement plus `Refresh`.
- Moved runtime components onto a dedicated hidden `DrawableSuitsRuntimeRoot`.
- Removed old closed-editor stray-object repair scans and repeated startup repair loops.
- Rewrote the README with safer decal instructions and clearer multiplayer sync notes.

## 0.5.75

- Fixed UV-panel Decal, Sticker, and Text placement at 90/270 degree panel rotations.
- Reflowed editor shortcut help text so UV rotation and placement shortcut instructions no longer clip.

## 0.5.74 to 0.5.73

- Improved rotated UV-panel Decal, Sticker, and Text placement.
- Added and improved dead-body/ragdoll texture reapplication.

## 0.5.72 to 0.5.71

- Fixed multiplayer sync chunk receiving.
- Added player-slot identity to sync payloads.
- Improved active-design caching.
- Improved late-join and late-renderer reapplication reliability.
- Raised the effective legacy multiplayer sync payload limit to 4 MB.

## 0.5.70

- Added view-only UV panel rotation in 90-degree steps.
- Updated UV panel mapping, overlays, zoom, and pan to respect rotated views.
- Replaced bumper camera rotation with UV panel rotation.

## Major feature milestones

- 0.5.60: Added Decal and Sticker placement rotation shortcuts.
- 0.5.51: Added temporary Decal and Sticker edit panels.
- 0.5.49: Added UV panel zoom and pan.
- 0.5.43: Added Sticker tool.
- 0.5.39: Restyled editor with red/dark terminal overlay.
- 0.5.34: Added Recent Colors.
- 0.5.33: Added Brush Shape dropdown.
- 0.5.32: Removed manual suit selector and locked editing to the local player's currently worn suit.
- 0.5.25: Made the UV texture panel visible alongside the third-person editor.
- 0.5.23: Added Fill tool.
- 0.5.14: Added compact `DSUIT2:` share codes.
- 0.5.9: Added Text tool.
- 0.5.8: Added Eyedropper tool.
- 0.5.7: Improved anatomical Mirror behavior.
