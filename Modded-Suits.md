# Modded Suits

DrawableSuits is designed to work with both vanilla Lethal Company suits and suits added by other mods.

---

## Compatibility Requirements

DrawableSuits detects modded suits by looking for unlockable items that expose a `suitMaterial`. For a modded suit to be fully compatible, it must:

- Use a standard Lethal Company suit material (`suitMaterial`).
- Use a readable texture assigned to that material.

If a modded suit meets these conditions, you can paint on it and apply designs just like a vanilla suit.

---

## UV Layout Compatibility

Saved designs are stored as flat PNG textures mapped to the UV coordinates of the suit they were painted on. When you load a design onto a **different suit**, the result depends on whether the UV layouts match:

| Situation | Result |
|-----------|--------|
| Same suit type as the original | Design appears correctly |
| Different suit with a similar UV layout | Design may appear slightly offset |
| Different suit with a completely different UV layout | Design may appear stretched or misplaced |

This is an inherent limitation of UV-based texture transfer and cannot be fully automated without knowing the target suit's UV map in advance.

---

## Vanilla Suit Patches

DrawableSuits includes patches that handle reapplying materials to vanilla suits so that custom textures persist through suit switches and scene transitions.

---

## Tips for Modded Suit Authors

If you are creating a Lethal Company suit mod and want DrawableSuits compatibility:

- Expose your suit's texture via the standard `suitMaterial` property on the unlockable item.
- Use a UV layout that is close to the vanilla suit UV map for the best cross-design compatibility.
- Test with DrawableSuits installed to confirm the editor can detect and paint your suit.
