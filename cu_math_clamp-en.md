# Clamp

![Clamp](images/blocks/values/cu_math_clamp.png)

## Overview

Clamps a value between a minimum and maximum (below min becomes min, above max becomes max).

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | the value to clamp |
| MIN | Number slot | minimum |
| MAX | Number slot | maximum |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Number | the clamped result |

## Generated Code

Emits `Mathf.Clamp(VALUE, MIN, MAX)`.

**Block ID:** `cu_math_clamp`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_math_clamp-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)