# Get List Item

![Get List Item](images/blocks/lists/cu_list_get.png)

## Overview

Fetches the Nth element from a list by index. Indexing starts at 0.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| LIST | List slot | the target list (fill with a list block such as `create list`) |
| INDEX | Number slot | the index to fetch (0-based) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Output | any | the fetched element |

## Notes

- An out-of-range index causes a runtime error; guard it with `list length` first

## Generated Code

Emits `<list>[<index>]`.

**Block ID:** `cu_list_get`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_list_get-zh) | [List Blocks](../Lists-en) | [Block Reference](../Blocks-en)