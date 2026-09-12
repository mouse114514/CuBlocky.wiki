# Is Alive

![Is Alive](images/blocks/booleans/cu_is_alive.png)

## Overview

Checks whether the player is currently alive (not in the dying/death state).

## Slots

This block has no slots.

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Boolean | `true` when alive, `false` when dying/dead |

## Typical Uses

- Use as an `if` condition to run recovery logic when alive
- Combine with the `not` block for a death branch

## Generated Code

Emits `!body.isDying`.

**Block ID:** `cu_is_alive`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_is_alive-zh) | [Boolean Blocks](../Booleans-en) | [Block Reference](../Blocks-en)