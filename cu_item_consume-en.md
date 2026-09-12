# Consume Item

![Consume Item](images/blocks/items/cu_item_consume.png)

## Overview

Reduces the target item's durability (condition) by a given amount, consuming the item.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| AMOUNT | Number slot | durability to consume (float) |

## Dropdown Options

| Field | Option | Value | Description |
|-------|--------|-------|-------------|
| TARGET | Current item | `this` | consume the current handheld item |
| TARGET | Left hand | `left` | consume the left-hand item |
| TARGET | Right hand | `right` | consume the right-hand item |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `item.condition -= <value>f;` (directly reduces durability).

**Block ID:** `cu_item_consume`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_item_consume-zh) | [Item Action Blocks](../Items-en) | [Block Reference](../Blocks-en)