# Random Integer

![Random Integer](images/blocks/values/cu_math_random.png)

## Overview

Generates a random integer between FROM and TO (both inclusive).

## Slots

| Slot | Type | Description |
|------|------|-------------|
| FROM | Number slot | minimum random value |
| TO | Number slot | maximum random value |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Number | the random integer |

## Generated Code

Emits `UnityEngine.Random.Range(FROM, TO + 1)`.

**Block ID:** `cu_math_random`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_math_random-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)