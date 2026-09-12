# Custom Item

![Custom Item](images/blocks/values/cu_item_custom.png)

## Overview

References a custom item by ID. Produces an item ID string that plugs into any slot expecting an item.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| ID | String slot (text field) | custom item ID (default `myItem`); must match the ID registered in `register item` |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Item | an item ID reference |

## Typical Uses

- As the item argument of `spawn item` / `give item`
- As the ITEM slot of the `when item used` event

## Generated Code

Emits `"<ID>"`.

**Block ID:** `cu_item_custom`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_item_custom-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)