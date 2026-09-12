# Give Item To Player

![Give Item To Player](images/blocks/worlds/cu_world_give_item.png)

## Overview

Adds an item to the player's inventory. The item spawns at the player's position and is picked up automatically.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| ITEM | Item slot | the item to give; fill with an `item`/`custom item` value block (default `bandage`) |
| COUNT | Number slot | the amount (the current implementation inserts a single item instance) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits instantiation of the item plus `body.PickUpItem(item, 0, true)`.

**Block ID:** `cu_give_item`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_give_item-zh) | [World Action Blocks](../Worlds-en) | [Block Reference](../Blocks-en)