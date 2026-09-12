# Not

![Not](images/blocks/booleans/cu_not.png)

## Overview

Inverts a boolean: true becomes false and vice versa.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| BOOL | Boolean slot | the value to invert |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Boolean | the inverted result |

## Typical Uses

- Combine with `is alive`: a "when dead" branch is `not (is alive)`
- Invert any condition

## Generated Code

Emits `!<condition>`.

**Block ID:** `cu_not`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_not-zh) | [Boolean Blocks](../Booleans-en) | [Block Reference](../Blocks-en)