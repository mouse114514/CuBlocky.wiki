# Set Temperature

![Set Temperature](images/blocks/bodies/cu_set_temperature.png)

## Overview

Sets the player's body temperature. Temperature affects the character's physiology — too high or too low causes negative effects.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | temperature value (float) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `body.temperature = <value>f;`.

**Block ID:** `cu_set_temperature`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_set_temperature-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)