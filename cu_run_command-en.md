# Run Command

![Run Command](images/blocks/bodies/cu_run_command.png)

## Overview

Executes a game console command (string). Functions the same as typing a command in-game with the `~` key.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| COMMAND | String slot | the console command to execute |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `ConsoleScript.ExecuteCommand(<command>);`.

**Block ID:** `cu_run_command`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_run_command-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)