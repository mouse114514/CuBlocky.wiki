# Math Operation

![Math Operation](images/blocks/values/cu_math_op.png)

## Overview

Performs an arithmetic operation on two numbers.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| A | Number slot | left operand |
| B | Number slot | right operand |

## Dropdown Options

| Field | Option | Value | Meaning |
|-------|--------|-------|---------|
| OP | Add | `ADD` | A + B |
| OP | Subtract | `SUB` | A − B |
| OP | Multiply | `MUL` | A × B |
| OP | Divide | `DIV` | A ÷ B |
| OP | Modulo | `MOD` | A % B |
| OP | Power | `POW` | A to the power of B |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Number | the result |

## Generated Code

Emits `(A +|-|*|/|%|** B)`.

**Block ID:** `cu_math_op`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_math_op-zh) | [Value Reporter Blocks](../Values-en) | [Block Reference](../Blocks-en)