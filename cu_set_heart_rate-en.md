# Set Heart Rate

![Set Heart Rate](images/blocks/bodies/cu_set_heart_rate.png)

## Overview

Sets the player's heart rate. Heart rate reflects physical load; exertion, blood loss and drugs all change it.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | the heart rate value (float) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `body.heartRate = <value>f;`.

**Block ID:** `cu_set_heart_rate`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_set_heart_rate-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)