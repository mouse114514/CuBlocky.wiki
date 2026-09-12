# Set Stress

![Set Stress](images/blocks/bodies/cu_set_stress.png)

## Overview

Sets the player's stress level. Stress affects mood and behavioral stability.

> ⚠️ **Currently a placeholder block**: the underlying `body.stress` field does not exist. The generator currently only emits a comment (`/* body.stress does not exist; use averagePain or another field */`) and does not actually change game state. A future version will implement it using an available field such as average pain.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | the stress value (float) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Currently emits `/* body.stress does not exist; use averagePain or another field */`.

**Block ID:** `cu_set_stress`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_set_stress-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)