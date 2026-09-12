# Block At Position

![Block At Position](images/blocks/values/cu_world_block_at.png)

## Overview

Gets the block type ID (a number) at a world coordinate.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| X | Number slot | world X coordinate |
| Y | Number slot | world Y coordinate |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Number | the block type ID at that cell |

## Typical Uses

- Probe the block under/above the player for environment checks
- Combine with an `if` to react to specific terrain

## Generated Code

Emits `WorldGeneration.world.GetBlock(new Vector2Int(X, Y))`.

**Block ID:** `cu_world_block_at`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_world_block_at-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)