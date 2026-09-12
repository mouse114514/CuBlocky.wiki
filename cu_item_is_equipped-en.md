# Item Is Equipped

![Item Is Equipped](images/blocks/booleans/cu_item_is_equipped.png)

## Overview

Checks whether the current item is worn/equipped by the player. This block judges based on the "current item" context, so it only makes sense inside item events such as `when item used`.

## Slots

This block has no slots.

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Boolean | `true` when the current item is equipped |

## Generated Code

Emits `PlayerCamera.main.body.HasWearable(item.id)`.

**Block ID:** `cu_item_is_equipped`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_item_is_equipped-zh) | [Boolean Blocks](../Booleans-en) | [Block Reference](../Blocks-en)