# Talk

![Talk](images/blocks/bodies/cu_talk.png)

## Overview

Makes the player character speak the given text, displaying a speech bubble in-game.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| TEXT | String slot | the text to say |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `body.talker.Talk(<text>);`.

**Block ID:** `cu_talk`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_talk-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)