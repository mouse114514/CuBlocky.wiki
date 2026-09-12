# Set Variable

![Set Variable](images/blocks/variables/cu_var_set.png)

## Overview

Sets a variable to a numeric value.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| NAME | String slot (text field) | variable name (default `myVar`); must match the name used by `get variable` |
| VALUE | Number slot | the value to assign |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `_<name> = <value>;` (variables are declared with a `_` prefix).

**Block ID:** `cu_var_set`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_var_set-zh) | [Variable Blocks](../Variables-en) | [Block Reference](../Blocks-en)