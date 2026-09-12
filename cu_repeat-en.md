# Repeat ... Times

![Repeat ... Times](images/blocks/flows/cu_repeat.png)

## Overview

Repeats the inner statements a given number of times.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| TIMES | Number slot | number of repetitions |
| SUBSTACK | Statement slot | statements to repeat |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `for (int _i = 0; _i < <times>; _i++) { ... }`.

## Example

```
repeat 3 times
└── play sound "hit"
```

**Block ID:** `cu_repeat`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_repeat-zh) | [Flow Control Blocks](../Flows-en) | [Block Reference](../Blocks-en)