# Register Building

![Register Building](images/blocks/buildings/cu_register_building.png)

## Overview

Registers a new building (ID, name, description). Once registered you can tune its properties with `set building property` and place it in the world.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| ID | String slot (text field) | unique building identifier (default `myBuilding`) |
| NAME | String slot (text field) | display name |
| DESC | String slot (text field) | description |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top / Bottom | - | no statement connections (declaration block) |

## Generated Code

Emits the registration marker `//REGISTER_BUILDING:{"Id":...,"Name":...,"Desc":...}`.

**Block ID:** `cu_register_building`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_register_building-zh) | [Building Blocks](../Buildings-en) | [Block Reference](../Blocks-en)