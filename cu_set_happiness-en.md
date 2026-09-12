# Set Happiness

![Set Happiness](images/blocks/bodies/cu_set_happiness.png)

## Overview

Sets the player's happiness value. Happiness affects mood and character behavior.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | happiness value (float) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `body.happiness = <value>f;`.

**Block ID:** `cu_set_happiness`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_set_happiness-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)