# Set Pain

![Set Pain](images/blocks/bodies/cu_set_pain.png)

## Overview

Sets the player's pain level. Pain reduces task precision and affects mood; it is a core body stat.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | the pain value (float) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `body.limbs[0].pain = <value>f;`.

**Block ID:** `cu_set_pain`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_set_pain-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)