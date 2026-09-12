# Destroy Block

![Destroy Block](images/blocks/worlds/cu_world_destroy_block.png)

## Overview

Destroys the block at a world coordinate (sets the cell empty, tile = 0).

## Slots

| Slot | Type | Description |
|------|------|-------------|
| X | Number slot | world X coordinate |
| Y | Number slot | world Y coordinate |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `WorldGeneration.world.SetBlock(new Vector2Int(X, Y), 0);`.

**Block ID:** `cu_world_destroy_block`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_world_destroy_block-zh) | [World Action Blocks](../Worlds-en) | [Block Reference](../Blocks-en)