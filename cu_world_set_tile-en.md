# Set Block

![Set Block](images/blocks/worlds/cu_world_set_block.png)

## Overview

Places a block/tile (a full grid cell) at a world coordinate by writing directly into the block system.

> ⚠️ Note: colliders may not update until the next frame after `SetBlock`; a raycast right after may pass through. Follow the project's usual fixed-center placement practice.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| X | Number slot | world X coordinate |
| Y | Number slot | world Y coordinate |
| TILE | Number slot | tile type ID (e.g. lightrock = 1) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `WorldGeneration.world.SetBlock(new Vector2Int(X, Y), TILE);`.

**Block ID:** `cu_world_set_tile`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_world_set_tile-zh) | [World Action Blocks](../Worlds-en) | [Block Reference](../Blocks-en)