# Register Tile

![Register Tile](images/blocks/tiles/cu_register_tile.png)

## Overview

Registers a new tile (ID, name, description). Tiles are the grid cells of the world and can be placed with `set tile`.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| ID | String slot (text field) | unique tile identifier (default `myTile`) |
| NAME | String slot (text field) | display name |
| DESC | String slot (text field) | description |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top / Bottom | - | no statement connections (declaration block) |

## Generated Code

Emits the registration marker `//REGISTER_TILE:{"Id":...,"Name":...,"Desc":...}`.

**Block ID:** `cu_register_tile`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_register_tile-zh) | [Tile Blocks](../Tiles-en) | [Block Reference](../Blocks-en)