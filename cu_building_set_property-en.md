# Set Building Property

![Set Building Property](images/blocks/buildings/cu_building_set_property.png)

## Overview

Modifies a property of a registered building (health, name, spawn parameters, etc.). Run it after `register building`.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| ID | String slot (text field) | target building ID (default `myBuilding`) |
| PROP | Dropdown slot | the property to change (see below) |
| VALUE | Combined slot | the new value (numbers for numeric stats, strings for `name`/`description`, booleans for `requireGround`/`metallic`/`animal`) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Dropdown Options

| Option | Value | Meaning |
|--------|-------|---------|
| Health | `health` | building health |
| Name | `name` | display name |
| Description | `description` | description |
| Require ground | `requireGround` | whether it must be placed on the ground |
| Metallic | `metallic` | whether the material is metallic |
| Animal | `animal` | whether animals can live in it |
| Drop chance multiplier | `dropChanceMultiplier` | drop probability multiplier |
| Spawn min per chunk | `spawnMinPerChunk` | minimum spawns per chunk |
| Spawn max per chunk | `spawnMaxPerChunk` | maximum spawns per chunk |

## Generated Code

Emits `BuildingEntityRegistry.GetDefinition("<ID>").<prop> = <value>;`.

**Block ID:** `cu_building_set_property`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_building_set_property-zh) | [Building Blocks](../Buildings-en) | [Block Reference](../Blocks-en)