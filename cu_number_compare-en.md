# Number Compare

![Number Compare](images/blocks/booleans/cu_number_compare.png)

## Overview

Compares two numbers and returns a boolean.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| A | Number slot | left operand |
| B | Number slot | right operand |

## Dropdown Options

| Field | Option | Value | Meaning |
|-------|--------|-------|---------|
| OP | Greater than | `>` | A > B |
| OP | Less than | `<` | A < B |
| OP | Equals | `=` | A == B |
| OP | Greater or equal | `≥` | A >= B |
| OP | Less or equal | `≤` | A <= B |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Boolean | comparison result |

## Generated Code

Emits `A OP B` (the `=` option produces `==`).

**Block ID:** `cu_number_compare`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_number_compare-zh) | [Boolean Blocks](../Booleans-en) | [Block Reference](../Blocks-en)