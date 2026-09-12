# While ... Loop

![While ... Loop](images/blocks/flows/cu_while.png)

## Overview

Repeatedly runs the inner statements while the condition is true.

> ⚠️ Warning: make sure the condition can eventually become false, otherwise you get an **infinite loop** that freezes the game.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| CONDITION | Boolean slot | loop condition |
| SUBSTACK | Statement slot | loop body |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `while (<condition>) { ... }`.

## Example

```
while [X < 10]
└── set X to X + 1
```

**Block ID:** `cu_while`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_while-zh) | [Flow Control Blocks](../Flows-en) | [Block Reference](../Blocks-en)