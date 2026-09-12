# String Contains

![String Contains](images/blocks/values/cu_string_contains.png)

## Overview

Checks whether string STR contains the substring SUB.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| STR | String slot | the string to check |
| SUB | String slot | the substring to look for |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Boolean | `true` when the string contains the substring |

## Typical Uses

- Check if an item name includes a specific character
- Check if a command starts with a prefix

## Generated Code

Emits `STR.Contains(SUB)`.

**Block ID:** `cu_string_contains`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_string_contains-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)