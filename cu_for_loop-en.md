# For Loop (From ... To)

![For Loop](images/blocks/flows/cu_for_loop.png)

## Overview

Uses a loop variable that increments from a start value to an end value (inclusive), running the inner statements each iteration.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VAR | String slot (text field) | loop variable name (default `i`); read it inside the loop with a `variable` value block |
| FROM | Number slot | start value |
| TO | Number slot | end value (inclusive) |
| SUBSTACK | Statement slot | loop body |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `for (int <var> = <from>; <var> <= <to>; <var>++) { ... }`.

## Example

```
for i from 1 to 5
└── talk "Round "[i]
```

**Block ID:** `cu_for_loop`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_for_loop-zh) | [Flow Control Blocks](../Flows-en) | [Block Reference](../Blocks-en)