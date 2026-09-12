# Set Immunity

![Set Immunity](images/blocks/bodies/cu_set_immunity.png)

## Overview

Sets the player's immunity. Immunity affects resistance to infection and disease.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | the immunity value (float) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `body.immunity = <value>f;`.

**Block ID:** `cu_set_immunity`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_set_immunity-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)