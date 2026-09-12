# Set Item Weight

![Set Item Weight](images/blocks/items/cu_item_set_weight.png)

## Overview

Sets a target item's weight (`Stats.weight`).

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | the weight value (float) |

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

Emits `item.Stats.weight = <value>f;`.

**Block ID:** `cu_item_set_weight`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_item_set_weight-zh) | [Item Action Blocks](../Items-en) | [Block Reference](../Blocks-en)