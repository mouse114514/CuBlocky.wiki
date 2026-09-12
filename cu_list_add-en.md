# Add To List

![Add To List](images/blocks/lists/cu_list_add.png)

## Overview

Appends an element to the end of a list.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| LIST | List slot | the target list |
| ITEM | any slot | the element to append |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `<list>.Add(<item>);`.

**Block ID:** `cu_list_add`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_list_add-zh) | [List Blocks](../Lists-en) | [Block Reference](../Blocks-en)