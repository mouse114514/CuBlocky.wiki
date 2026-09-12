# If ... Then ... Else

![If ... Then ... Else](images/blocks/flows/cu_if_else.png)

## Overview

Conditional: runs the "then" part when the condition is true, otherwise runs the "else" part.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| CONDITION | Boolean slot | the condition; fill with a boolean value |
| THEN | Statement slot | statements to run when true |
| ELSE | Statement slot | statements to run when false |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

```
if (<condition>) {
    <then statements>
} else {
    <else statements>
}
```

**Block ID:** `cu_if_else`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_if_else-zh) | [Flow Control Blocks](../Flows-en) | [Block Reference](../Blocks-en)