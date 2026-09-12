# Math Function

![Math Function](images/blocks/values/cu_math_func.png)

## Overview

Applies a math function to a value: round, absolute, square root, or negate.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| NUM | Number slot | the input value |

## Dropdown Options

| Field | Option | Value | Meaning |
|-------|--------|-------|---------|
| FUNC | Round | `ROUND` | round to nearest integer |
| FUNC | Absolute | `ABS` | absolute value |
| FUNC | Square root | `SQRT` | square root |
| FUNC | Negate | `NEG` | change sign |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Number | the function result |

## Generated Code

- ROUND → `(int)System.Math.Round(NUM)`
- ABS → `System.Math.Abs(NUM)`
- SQRT → `System.Math.Sqrt(NUM)`
- NEG → `(-NUM)`

**Block ID:** `cu_math_func`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_math_func-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)