# Spawn Item

![Spawn Item](images/blocks/worlds/cu_world_spawn_item.png)

## Overview

Spawns (drops) an item entity at a world coordinate.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| ITEM | Item slot | the item to spawn; fill with an `item`/`custom item` value block (default `scrapmetal`) |
| X | Number slot | world X coordinate |
| Y | Number slot | world Y coordinate |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `CustomInstantiate.InstantiateReturn(<item>, new Vector3(X, Y, 0), Quaternion.identity, null);`.

**Block ID:** `cu_world_spawn_item`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_world_spawn_item-zh) | [World Action Blocks](../Worlds-en) | [Block Reference](../Blocks-en)