# Sleep

![Sleep](images/blocks/bodies/cu_sleep.png)

## Overview

Puts the player to sleep. Sleeping restores stamina and some body stats, and advances time.

## Slots

This block has no parameter slots.

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `body.sleeping = true;`.

**Block ID:** `cu_sleep`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_sleep-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)