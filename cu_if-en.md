# If ... Then

![If ... Then](images/blocks/flows/cu_if.png)

## Overview

Conditional: runs the inner statement sequence when the condition is true.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| CONDITION | Boolean slot | the condition; fill with a boolean value (comparison, variable, etc.) |
| THEN | Statement slot | statements to run when true |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

```
if (<condition>) {
    <statements>
}
```

**Block ID:** `cu_if`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_if-zh) | [Flow Control Blocks](../Flows-en) | [Block Reference](../Blocks-en)