# When Healed

![When Healed](images/blocks/events/cu_when_heal.png)

## Overview

Triggers when the player is healed (health restored). Good for heal feedback, heal enhancement, or healing statistics.

This is a **hat block**: it must be placed at the top of a script.

## Slots

This block has no parameter slots.

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | - | hat block, cannot connect |
| Bottom | Statement | connected blocks run when the player is healed |

## Typical Uses

- Play a sound or shout when healing
- Stack extra buffs on top of a heal
- Count total healing amount

## Example

```
when healed
├── play sound "heal"
├── change healCount by 1
└── talk "Feeling better"
```

## Generated Code

Emits the event marker `//EVENT:OnHeal`, wired into the plugin's event handling.

**Block ID:** `cu_when_heal`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_when_heal-zh) | [Event Blocks](../Events-en) | [Block Reference](../Blocks-en)