# Known Limitations

This page documents the current edge cases and limitations of DrawableSuits.

---

## Editor Preview Requires an In-Game Player Model

The 3D suit preview is built by baking the local player model mesh at runtime. If you open the editor in the main menu or before fully loading into a game session, the preview mesh may be unavailable or display incorrectly.

**Workaround:** Open the editor after joining a game and loading into a level or the ship.

---

## Cross-Suit UV Compatibility

Designs are stored as textures mapped to the UV coordinates of the suit they were painted on. Loading a design onto a suit with a different UV layout will cause the painted content to appear stretched, misaligned, or incorrectly placed.

**Workaround:** Create suit-specific designs, or use designs only on the same suit type they were originally painted on.

---

## Decal Downscaling

Very large decal images are automatically resized to fit within the configured `MaxTextureSize`. If a decal appears lower resolution than expected, either increase `MaxTextureSize` in the config or pre-scale the decal image to an appropriate size before importing.

---

## Multiplayer Sync Is Apply/Save Only

Texture sync does not happen on every brush stroke — it is triggered only when you press **Apply** or **Save**. Other players will not see intermediate painting states.

**This is by design** to prevent excessive network traffic during painting.

---

## Players Without DrawableSuits See Original Textures

Players who do not have DrawableSuits installed cannot receive synced textures and will always see the original unmodified suit textures.

---

## Windows-Only File Dialog

The optional OS file dialog import feature uses a Windows API and is not available on macOS or Linux.

---

## Large Textures May Exceed Sync Payload Limits

If `MaxTextureSize` is set to a high value, the resulting PNG payload may exceed `MaxSyncPayloadSize`, preventing the texture from being synced to other players.

**Workaround:** Either reduce `MaxTextureSize` or increase `MaxSyncPayloadSize` in the config to accommodate larger textures.
