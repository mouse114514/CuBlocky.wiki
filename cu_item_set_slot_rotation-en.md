# Set Item Slot Rotation

![Set Item Slot Rotation](images/blocks/items/cu_item_set_slot_rotation.png)

## Overview

Sets a target item's rotation inside its inventory slot (`Stats.slotRotation`). Can make an item appear rotated in the inventory.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | rotation angle (float) |

## Dropdown Options

| Field | Option | Value | Description |
|-------|--------|-------|-------------|
| TARGET | Current item | `this` | current handheld item |
| TARGET | Left hand | `left` | left-hand item |
| TARGET | Right hand | `right` | right-hand item |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `item.Stats.slotRotation = <value>f;`.

**Block ID:** `cu_item_set_slot_rotation`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_item_set_slot_rotation-zh) | [Item Action Blocks](../Items-en) | [Block Reference](../Blocks-en)