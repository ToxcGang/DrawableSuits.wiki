# Multiplayer Sync

DrawableSuits multiplayer sync uses Unity Netcode named messages.

## When sync happens

Designs sync when you press:

- `Apply`
- `Save`

Live brush strokes are **not** sent to other players.

## What gets synced

The edited texture is encoded as PNG bytes, chunked, sent reliably, rebuilt by other clients, and applied to the matching player and suit.

## Requirements

For another player to see edited suits, they need:

- DrawableSuits installed
- Network sync enabled
- A compatible DrawableSuits version

Players without DrawableSuits can still join, but they will see original suit textures.

## Late joins and respawns

Recent versions include active-design caching and retry reapplication so synced suit textures can be applied more reliably after player spawn, connect, suit switch, and late renderer creation events.

## Payload limits

Multiplayer sync has configurable payload and chunk limits. If a design is too large, it may fail or be skipped.

Relevant config entries:

- `MaxSyncBytes`
- `SyncChunkBytes`
- `EnableNetworkSync`
