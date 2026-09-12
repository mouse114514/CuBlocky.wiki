# Logic Compare

![Logic Compare](images/blocks/booleans/cu_logic_compare.png)

## Overview

Performs a logical operation on two booleans: AND or OR.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| A | Boolean slot | left operand |
| B | Boolean slot | right operand |

## Dropdown Options

| Field | Option | Value | Meaning |
|-------|--------|-------|---------|
| OP | And | `AND` | true only when both A and B are true |
| OP | Or | `OR` | true when either A or B is true |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Boolean | logical result |

## Generated Code

- AND → `A && B`
- OR → `A || B`

**Block ID:** `cu_logic_compare`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_logic_compare-zh) | [Boolean Blocks](../Booleans-en) | [Block Reference](../Blocks-en)