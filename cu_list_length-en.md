# List Length

![List Length](images/blocks/lists/cu_list_length.png)

## Overview

Returns the number of elements in a list.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| LIST | List slot | the target list |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | Number | the element count |

## Typical Uses

- Guard the index of `get list item`
- Check for an empty list (`length == 0`)

## Generated Code

Emits `<list>.Count`.

**Block ID:** `cu_list_length`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_list_length-zh) | [List Blocks](../Lists-en) | [Block Reference](../Blocks-en)