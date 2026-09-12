# Get Variable

![Get Variable](images/blocks/values/cu_var_get.png)

## Overview

Reads the current numeric value of a variable.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| NAME | String slot (text field) | variable name (default `myVar`); must match the name used by `set variable` / `change variable` |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Number | the variable's current value |

## Generated Code

Emits `_<name>`.

**Block ID:** `cu_var_get`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_var_get-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)