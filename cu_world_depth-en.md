# World Depth

![World Depth](images/blocks/values/cu_world_depth.png)

## Overview

Gets the player's current world depth (in meters).

## Slots

This block has no slots.

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Number | the current depth (meters) |

## Typical Uses

- Trigger traps at a depth threshold
- Combine with `set blood pressure`/`set temperature` for a depth-based penalty curve

## Generated Code

Emits `WorldGeneration.world.PlayerTotalDepthMeters()`.

**Block ID:** `cu_world_depth`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_world_depth-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)