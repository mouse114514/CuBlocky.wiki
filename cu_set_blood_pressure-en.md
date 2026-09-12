# Set Blood Pressure

![Set Blood Pressure](images/blocks/bodies/cu_set_blood_pressure.png)

## Overview

Sets the player's blood pressure. Abnormal pressure (too high or too low) causes dizziness, fainting and other symptoms.

## Slots

| Slot | Type | Description |
|------|------|-------------|
| VALUE | Number slot | the blood pressure value (float) |

## Connections

| Connection | Type | Description |
|------------|------|-------------|
| Top | Statement | connects after a previous statement |
| Bottom | Statement | continues to the next statement |

## Generated Code

Emits `body.bloodPressure = <value>f;`.

**Block ID:** `cu_set_blood_pressure`

---

> [中文](https://github.com/mouse114514/CuBlocky/wiki/cu_set_blood_pressure-zh) | [Body Blocks](../Bodies-en) | [Block Reference](../Blocks-en)