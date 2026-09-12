# Play Sound

![Play Sound](images/blocks/sounds/cu_play_sound.png)

## Overview

Plays a game sound at the player's current position (no coordinates needed).

## Slots

This block picks a sound from a dropdown; it has no input slots.

## Dropdown Options

| Field | Option | Value |
|-------|--------|-------|
| SOUND | Use item | `useItem` |
| SOUND | Crunch | `eatCrunch` |
| SOUND | Eat flesh | `eatFlesh` |
| SOUND | Drink | `drink` |
| SOUND | Combine | `combine` |
| SOUND | Hit | `hit` |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `Sound.Play("<sound>", body.transform.position);`.

**Block ID:** `cu_play_sound`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_play_sound-zh) | [Sound Blocks](../Sounds-en) | [Block Reference](../Blocks-en)