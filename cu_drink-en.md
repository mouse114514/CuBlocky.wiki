# Drink

![Drink](images/blocks/bodies/cu_drink.png)

## Overview

Simulates the player drinking: restores hydration. Commonly used inside a custom drink's "when item used" behavior.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| AMOUNT | Number slot | hydration restored |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Typical Uses

- Custom drink use effect
- Force the player to drink during an event

## Generated Code

Emits a `body.Drink(...)` call with the amount.

## Example

```
when cleanWater item used
└── drink amount 25
```

**Block ID:** `cu_drink`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_drink-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)